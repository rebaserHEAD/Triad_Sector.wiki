# Worldgen: records as an LOD substrate

**Status:** steering document. This is where worldgen is going.
**Scope:** the substrate carrying worldgen debris. Not POIs, dungeons or player ships, which stay outside it as they are today.

> **Read this page for direction.** [Worldgen Records](Worldgen-Records) and its sub-pages describe the system that runs today and remain accurate. [Worldgen Revamp Design](Worldgen-Revamp-Design) is canonical for phase one's vocabulary and decisions. Where this page disagrees with either, this page is the newer decision.

## The whole idea

Three sentences. Everything else on this page is an implementation of one of them or an edge case within one.

1. **A rock is data until something needs to touch it.**
2. **If you changed it, we remember the change. If you didn't, we regenerate it.**
3. **If you added something we cannot reproduce, that thing stays real.**

## Why

**Extend radar reach without paying for it.** The sector should read as populated far past the point where simulating it is affordable. A hundred concurrent players against the burst-spawn placer is not feasible, and the grid churn is why.

**Keep world state coherent within a round.** Touched things stay touched. Untouched things still look the same, because players navigate by them.

**Encourage movement.** Depletion must persist or players will circle one area farming regenerated ore. This is not polish; it is the only thing between the design and a trivially exploitable economy.

## The inversion this rests on

Today a record is a placeholder for a grid, so capture is a cache, caches need eviction, and eviction is silent data loss.

Invert it. **The record is the object; the grid is a level of detail.** A rock exists as a record for its whole life, and detail is raised when something needs tile resolution. That single change is what turns persistence from a cache into state.

## Four independent tracks

These share a substrate but do not depend on each other. Any one can ship alone.

| Track | Delivers | Depends on |
|---|---|---|
| **1. Persistence** | Closes the circle-farm hole; removes the eviction budget | nothing |
| **2. Streaming** | Deletes the hand-rolled contact channel; inherits PVS | nothing |
| **3. Combat residency** | Rocks that are shot at behave correctly past the load radius | nothing |
| **4. Topology and generator** | A real field interface; replaces the placer | nothing |

## Start here

**Derived ids, then tile-delta depletion.** Two changes, one outcome, and none of the other tracks needed.

Record ids come from a monotonic counter today, so a cell that is retired and re-described mints new ids for the same physical rocks. Any delta keyed to a record then orphans, the rock silently returns whole, and it looks exactly like correct behaviour. Derive the id instead: pack cell index with index-within-cell, 64-bit so sector growth never forces a migration. Identity then encodes birth, and revisiting is idempotent by construction.

With stable identity, depletion can be a delta, which is what lets the capture store's eviction budget go away. That closes the exploit. Everything else is optional after this.

---

## Track 1: Persistence

The rule that decides where every line falls:

**Modifying the derived set is cheap and exact. Adding to it is expensive and lossy.**

Removals and adjustments are a short enumerable list against a roll we reproduce perfectly. Additions are arbitrary entity state, which is exactly what SS14 serialization drops.

| Change | Mechanism | Guarantee |
|---|---|---|
| Tiles mined | record delta | ours, exact |
| Spawner consumed | record delta | ours, exact |
| Damage taken | record delta | ours, exact |
| Position shifted | record delta | ours, exact |
| **Anything added** | live residency | exact by never serializing |

### Depletion is a tile delta, not an ore count

An ore count loses the tunnel a player carved. A tile delta stores removed tiles, so regeneration is the roll minus the delta. A heavily mined rock runs to a few hundred bytes as a `Vector2i` set, one to two orders below a whole-grid blob, which is what makes an **uncapped** store affordable. Uncapped is the point: budget tuning never closes the exploit, it only makes it rarer and harder to notice.

### Additions become resident, at object granularity

An object is derived until someone adds to it, then it becomes resident and never de-materializes. Granularity is the object, not the rock: a dropped crate does not pin thousands of wall entities.

> **Important:** reparenting is work the down-transition must do, not behaviour we inherit. `LinkedLifecycleGridParent` links split-child grids and reparents players and mobs only. Loose items are not in that set, so today a crate goes away with the grid. That system is the pattern to copy, not a mechanism to rely on.

### Promotion

`GridClaimerComponent` is documented as "prevent this grid from despawning", defaults to `RequireAnchored`, is player-invoked through a verb, and already does `RemComp<OwnedDebrisComponent>`. That is a promotion mechanic, already built and already player-facing. **Adopt it rather than inventing an anchored-entity heuristic.** Opt-in beats inference: residency cost lands where somebody asked for it.

Promotion buys ship-grade fidelity, not ship-grade lifetime. A promoted rock still dies at round end, which needs no in-fiction framing since everything regenerates at round start.

### Do not route through ship saving

Ship saving re-runs `MapInit` on load, which is why a stashed magazine refills: `SharedVendingMachineSystem.OnMapInit` calls `RestockInventoryFromPrototype` unconditionally over correctly serialized state. The debris capture path preserves lifestage and does not have this bug. Ours is the correct path; consolidating toward ship saving would consolidate toward the defect.

---

## Track 2: Streaming

`ChunkEntitySystem` (engine 285) manages nullspace entities keyed to a map chunk, streamed by PVS, serialization-aware. `WorldControllerSystem.CreateChunkEntity` already does `Spawn(controller.ChunkProto, MapCoordinates.Nullspace)`, so upstream cell entities **are already nullspace entities**. Upstream independently arrived at the representation the engine later shipped.

**Add `ChunkEntityComponent` to the cell entity that already exists.** One entity in two indexes: `WorldControllerComponent.Chunks` at 128 m for activity, `ChunkContainerComponent.Chunks` at engine granularity for streaming. Point `chunkProto` at a Triad prototype so there is no upstream edit.

Chunk entities follow PVS at `net.pvs_range` (25 m), far short of a kilometres-deep picture, so visibility comes from an override set:

| Set | Budgeted | Verdict |
|---|---|---|
| `SessionForceSend` | **No**, budget becomes `int.MaxValue` | Never. Reproduces the entity-burst hang by construction. |
| `SessionOverrides` | Yes, but per entity per session | Does not scale to 100 players |
| `GlobalOverride` | Yes, flattened once per tick | **Use this** |

Both are the same API, so the choice is reversible.

**Fade versus remove falls out of the structure.** The client already keeps deletion, PVS detach and chunk-entity detach on three separate lists. A record vanishing from an attached cell is a remove; a cell detaching is a fade; a cell deleted is bookkeeping, treat as fade. One case needs care: materializing must be a state transition on the record, not a removal, or the handoff to a real grid reads as remove.

**The chunk-loading substrate stays out of scope.** `WorldChunkLoadedEvent` has three subscribers and `WorldChunkUnloadedEvent` two, and only one of the five is upstream code we are retiring. Replacing that layer would reimplement loader tracking for a consumer set that is essentially us.

---

## Track 3: Combat residency

A record cannot answer a shot: `TileOutline` traces the hull, so a donut rock's interior void sits inside the outline and record-granularity blocking would stop a shot flying through a hole. Shots are blocked by walls, not floors.

So the record query is demoted to a **broad phase**. Miss the hull and the shot never interacts. Touch it and the rock materializes and resolves against tiles. The existing block systems become trigger systems: same query, opposite conclusion. Because cover degrades, blocked and damaged are the same event, so there is no cheap geometry-only tier.

### Corridor leasing

Weapons outrange materialization by roughly three times: projectiles run 1 to 5 second lifetimes at up to 350 speed, so reach approaches 1750 m against a load radius of 256 to 640 m. The materialize queue refuses to build a record whose cell lacks `LoadedChunkComponent`, and bypassing that gate would build rocks nothing keeps alive.

**When a projectile spawns, walk its vector across the cell grid and lease the corridor**, bounded at the first hull intersection. About 14 cells at a 128 m stride, one cheap DDA.

The payoff is more than churn avoidance. Crossing a cell takes roughly 11 ticks at 30 Hz, so **the projectile's flight time is the materialization budget window.** Combat materialization becomes a scheduled job rather than a hitch, and the panic escape stays a genuine last resort.

This is a third residency state, with its own marker so we can tell why a cell is live:

| State | Released when |
|---|---|
| Chunk entity exists | never, within a round |
| `LoadedChunkComponent` | the loader departs |
| **Combat lease** | no player within weapons range |

### Splits and movement

Observed live: ramming an asteroid both breaks it into pieces and moves it. Grids spawn static and stay put until struck.

The consequence is a simplification. **A ship can only strike a materialized rock, and a rock is only materialized when a loader is close.** Movement and splitting always happen to a live grid with a player present, never to a dormant record. No record ever coasts, so position needs no momentum model. Whatever state the rock is in when the cell drains is what gets captured, and splits are handled live through `PostGridSplitEvent`.

---

## Track 4: Topology and generator

Three layers with different lifetimes. Getting the seams right matters more than getting any layer right, because two of the three are expected to be replaced.

| Layer | Owns | Lifetime |
|---|---|---|
| **Substrate** | records, index, deltas, residency, LOD transitions, streaming | permanent |
| **Topology** | where rock may exist, how dense, how large, where the voids are | long-lived |
| **Generator** | how rock is placed given that definition | disposable |

**Topology** answers three questions sampled at a position: permitted radii, density, voids. Rings implement them as radial step functions; a lane graph as distance-to-polyline. It already exists in primitive form as `BiomeSelectionSystem` with `distanceRange` bands, so this is generalising, not inventing.

**The generator** is disposable by decision. What survives replacement is the contract, which belongs in a conformance suite: pure function of world seed and cell index, path-independent, no shared mutable state, no engine state reads, integer-only shape maths. The existing tests split along that line; the determinism ones survive and the ones pinning `BlobShapeGen`'s specific walk do not.

> **Important:** every topology field must be a pure function of position and world seed. Revisit stability, off-thread generation and derived identity all rest on that one property.

### Cell size: 128 m, measured

Records per cell decides whether cell-scoped dirtying amplifies writes under mining. Measured by driving an occupancy packer with ring-band fields across four density profiles, binning rock centres at three strides against an identical field.

| Band | Coverage | 64 m mean/max | 128 m mean/max | 256 m mean/max |
|---|---|---|---|---|
| inner-sparse | 7.4% | 1.00 / 1 | 1.02 / 2 | 3.39 / 5 |
| mid-mixed | 19.6% | 1.00 / 1 | 1.19 / 3 | 4.61 / 8 |
| outer-dense | 39.3% | 1.00 / 1 | 1.44 / 3 | 5.67 / 8 |
| gravel-saturate | 40.0% | 1.03 / 2 | 2.83 / 5 | 11.33 / 15 |

Even a hostile gravel band re-sends a mean of 2.83 records when one rock changes. The bound is the **rock-to-cell size ratio**, not the placement algorithm, so it survives replacing the generator. Keep 128 m, but declare it as a substrate constant rather than reusing `WorldGen.ChunkSize`; the generator's roll cell and the record cell are different concepts sharing a number.

Coverage saturates near 45% (random sequential adsorption of discs). A config declaring more cannot validate at any roll budget.

Script and results: kept in private notes.

---

## Verification status

Two decisions in the first draft were wrong because they were reasoned from a base prototype rather than measured. This section exists so the next wrong one is visible before it gets built on.

**Confirmed by reading code or measuring:** chunk entities and overrides compose, and detach still routes correctly; `SessionForceSend` sets the budget to `int.MaxValue` while `GlobalOverride` is flattened once per tick and publicly reachable; the client separates deletion, detach and chunk-detach; vending stock is serialized then destroyed by an unconditional `MapInit` restock while the debris capture path preserves lifestage; upstream cell entities are already nullspace; records per cell; weapons reach versus load radius; the placer's unload handler and its subscriber count.

**Observed live, mechanism not located:** rocks move and split when struck. None of 52 `SetBodyType` call sites flips a debris grid to dynamic, so it is not a body-type change. The design does not depend on which mechanism it is.

**Not verified, and load-bearing:** that a chunk entity registered as a global override actually reaches a client whose eye is nowhere near it. The code paths compose on inspection; nothing proves it end to end, and Track 2 rests on it.

## Rejected

**Adaptive power-of-two cells.** Sound, and alignment avoids the packing problem. Rejected because the measurement shows almost no variance to exploit and coarsening sparse bands makes them worse, so a tree could only ever subdivide. If a future band pushes records-per-cell up, the cheap version is a per-band record stride declared by topology: still a pure function of position, no tree, no depth on ids.

**`canSplit: false` on debris.** Proposed on the grounds that debris is static so splits would be unobservable. Withdrawn: ramming both breaks and moves rocks on the live server. The premise was wrong.

**Routing promoted rocks through ship saving.** That path re-runs `MapInit` and loses mutated state.

**`SessionForceSend` for record streaming.** Bypasses the PVS enter budget entirely.

**Soft affinity between rocks for clumping.** Measured inert at every setting across densities and attractor layouts. Clumping needs a void or density field, which belongs to topology.

## Open questions

1. **What does a split rock become at capture time?** Records per piece with captured geometry on the `Explicit` arm, or pieces stay promoted. The sharpest unresolved item: a split piece has no derived id to inherit.
2. **Hitscan under corridor leasing.** Zero flight time means no warning. Resolve against the tile mask and accept a tick of damage latency, or hitch.
3. **Forced materialization is player-triggerable.** Corridor leasing bounds it to a line rather than a volume, but it is still a cost a player controls.
4. **Records per cell against the real generator.** The size rungs above were chosen for the sim; the bound argument is robust, the absolute numbers are not.

Closed: drift while dormant (not applicable, motion needs a live grid); weapons range versus horizon (about 3x, motivates leasing); budget exceeded in combat (budget stays, existing panic escape is the "if we must" path, no general bypass); round-end lifetime framing (none needed); chunk-loading substrate scope (out).

## Upstream surface

The upstream placer is left **intact and unreferenced** rather than deleted or commented out: no merge conflicts on future downstream merges, and a porter can take the substrate without reconstructing what we removed. This requires the substrate to own the down-transition first, since records currently depend on the placer's unload handler for GC.

Net upstream edit surface after that is one marked line repointing the worldgen config cvar default. Stock config files stay untouched; the exclusion lives in our own config.
