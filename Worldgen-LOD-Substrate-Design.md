# Worldgen: records as an LOD substrate

**Status:** Design. Supersedes the presence-tier framing in `Worldgen-Revamp-Design`.
**Scope:** the substrate that carries worldgen debris. Does not cover POIs, dungeons or player ships, which stay outside this system exactly as they are today.

This page captures the second iteration of the records design. The shipped phase-1 system (`Worldgen-Records` and its sub-pages) remains an accurate description of what runs today; this describes where it is going and why.

## Why this exists

Three goals, in priority order.

**Extend radar reach without paying for it.** The sector should read as populated far past the point where simulating it is affordable. A hundred concurrent players with the current burst-spawn placer is not feasible, and the grid churn is the reason.

**Keep world state coherent within a round.** If a player touched something, it is the same when they come back. If they never touched it, the landscape still looks the same, because they will navigate by it.

**Encourage movement.** Depletion has to persist, or players in the know will circle one area farming regenerated ore instead of ranging outward. This is not polish. It is the only thing standing between the design and a trivially exploitable economy.

## The inversion

The shipped system treats a record as a placeholder for a grid. The grid is the real object; the record describes one that has not spawned yet.

That framing is the source of most of the friction. Capture becomes a cache, caches need eviction, eviction is silent data loss, and only the roller can mint records because a record is a spawn hint.

**Invert it. The record is the object. The grid is a level of detail.**

A rock exists as a record for its whole life. When something needs to touch it at tile resolution, the detail level is raised by building a grid. When nothing does, it drops back down. The grid is a rendering of the record, not the other way round.

## Three layers

The system splits into three pieces with different lifetimes. Getting the seams right matters more than getting any one layer right, because two of the three are expected to be replaced.

| Layer | Owns | Lifetime |
|---|---|---|
| **Substrate** | Records, the index, deltas, residency, LOD transitions, streaming | Permanent |
| **Topology** | What the sector *is*: where rock may exist, how dense, how large, where the voids are | Long-lived, designer-facing |
| **Generator** | How rock is placed given that definition | Explicitly disposable |

### Substrate

Owns the record index, id allocation, cell membership, the spatial query surface, and every LOD transition in both directions.

Note the last part. Today the down-transition is borrowed from the upstream placer: materialized debris registers in `OwnedDebris` so the placer's unload handler garbage-collects it. That is an artifact of records having started as a bolt-on, and it has to move. De-materialization is an LOD transition, which makes it substrate work by definition, and owning it is also what lets the upstream placer be left genuinely unreferenced.

### Topology

Answers three questions, sampled at a position:

- permitted radii, as a hard gate that reserves space
- density, driving the roll budget
- voids and carve-outs

Rings implement all three as radial step functions. A lane graph implements them as distance-to-polyline. The generator never knows which it is talking to.

This layer already exists in primitive form as `BiomeSelectionSystem` with `distanceRange` bands. We are generalising it and giving it an interface, not inventing it.

> **Important:** every field must be a pure function of position and world seed. Revisit stability, off-thread generation and derived identity all rest on this single property. Break it once and all three go.

### Generator

Disposable by decision. The current noise-channel plus Poisson-scatter placer will be replaced. What survives a replacement is not the algorithm but the **contract**, which belongs in a conformance suite the generator must pass:

- pure function of world seed and cell index
- path-independent, with no dependence on visit order
- no shared mutable state, no engine state reads
- integer-only shape maths, no `sin`/`cos`/`pow`

The existing worldgen tests split along this line. The determinism tests are contract tests and survive; the tests that pin `BlobShapeGen`'s specific walk do not.

## Persistence

The governing rule, and it explains where every line falls:

**Modifying the derived set is cheap and exact. Adding to it is expensive and lossy.**

Removals and adjustments are a short enumerable list applied to a roll we can reproduce perfectly. Additions introduce arbitrary entity state, which is precisely the state SS14's serialization drops.

| Change | Mechanism | Guarantee |
|---|---|---|
| Tiles mined | record delta | ours, exact |
| Spawner consumed | record delta | ours, exact |
| Damage taken | record delta | ours, exact |
| Position shifted | record delta | ours, exact |
| **Anything added** | live residency | exact by never serializing |

### Depletion is a tile delta, not an ore count

An ore-count model ("this rock has 40% left") costs a handful of bytes but loses the tunnel a player carved. A tile delta stores the set of removed tiles, so regeneration is the deterministic roll minus the delta, and the tunnel comes back.

A heavily mined rock runs to a few hundred bytes as a `Vector2i` set. That is one to two orders of magnitude below a whole-grid blob, and it is what makes an **uncapped** depletion store affordable. Uncapped matters: budget tuning never closes the circle-farm hole, it only makes it rarer and harder to notice.

### Additions become resident, at object granularity

An object is derived until someone adds to it, then it becomes resident and never de-materializes again. Perfect fidelity by never round-tripping through serialization.

Granularity is the object, not the rock. A player dropping a crate on an asteroid does not pin thousands of wall entities; the crate is reparented to the map and stays live while the terrain around it stays a record and regenerates identically. A populator-spawned loot crate stays derived while a player empties it, and becomes resident the moment they put something in.

The line between residency and full promotion is **loose versus anchored**. Loose items can survive their grid going away. Anchored construction cannot, so it forces the whole rock to promote.

> **Important:** reparenting is work the down-transition has to do, not behaviour we inherit. `LinkedLifecycleGridParent` on debris links *split-child grids* back to a parent, and on teardown it reparents players and mobs only (`GetEntitiesToReparent` queries humanoids). Loose items are not in that set, so today a crate on a debris grid goes away with the grid. The substrate must detect additive artifacts and reparent them before teardown; that system is the pattern to copy, not a mechanism to rely on.

> **Note:** artifact residency depends on terrain regeneration being exact, including deltas. A crate resting in a carved tunnel needs that tunnel back. The determinism contract is load-bearing for two features, not one.

### Promotion

`NFBaseDebris` already carries `ClaimableGrid`, and the matching `GridClaimerComponent` is documented as "causes this entity to be able to be used to prevent this grid from despawning". It defaults to `RequireAnchored`, it is invoked by a player through an alt-verb, and `ClaimGrid` does `RemComp<OwnedDebrisComponent>` so the grid stops being the placer's to collect. It even records `WasDebris` for the unclaim path.

That is a promotion mechanic, already built, already player-facing. **Adopt it rather than inventing an anchored-entity heuristic.** It is opt-in, which is better than inference: a player who wants their hideyhole to persist plants a claimer, so the residency cost lands where somebody asked for it, and dropping a crate does not silently promote a rock.

Promotion buys ship-grade fidelity, not ship-grade lifetime. A promoted rock still dies at round end, and per the round-scoped decision that needs no in-fiction framing; everything regenerates and is re-placed at round start.

### What we are not doing

Do **not** route promoted rocks through the ship-save path. Ship saving re-runs `MapInit` on load, which is why a stashed magazine refills and a depleted vendor restocks: `SharedVendingMachineSystem.OnMapInit` calls `RestockInventoryFromPrototype` unconditionally, overwriting correctly serialized state.

The debris capture path does not have this bug. It loads through `EntitySerialization` with lifestage preserved, so no fill, spawner or loot table runs a second time. Our path is the correct one. Consolidating toward ship saving would consolidate toward the defect.

## Identity and determinism

Record ids are currently allocated from a monotonic counter. That makes identity a function of visit order, so a cell that is retired and re-described mints new ids for the same physical rocks. Any delta keyed by record id then orphans, the rock silently comes back whole, and it looks exactly like correct behaviour.

**Derive the id instead.** Pack cell index with index-within-cell; use 64 bits so sector growth never forces a migration. Identity then encodes *birth*, and revisiting a cell is idempotent by construction rather than by careful bookkeeping.

Position is state, not identity. A rock knocked into a neighbouring cell keeps its id and changes its membership, which means the cell-to-records mapping is a maintained index rather than something recomputable from the seed.

## Streaming

The engine shipped `ChunkEntitySystem` in 285.0.0: nullspace entities keyed to a map or grid chunk, streamed by PVS, excluded from `EntityLookupSystem`. Its topology is isomorphic to what this system already built, a dictionary of chunk index to entity with a payload component on each. Migrating is a backing swap that inherits PVS streaming, detach routing and async parallelism rather than hand-rolling all three.

### One entity, two indexes

`WorldControllerSystem.CreateChunkEntity` already does `Spawn(controller.ChunkProto, MapCoordinates.Nullspace)`. Upstream's cell entities **are already nullspace entities**, which is exactly what `ChunkEntitySystem` exists to manage. Upstream independently arrived at the same representation the engine later shipped.

So do not build a parallel grid. Add `ChunkEntityComponent` to the cell entity that already exists:

- `WorldControllerComponent.Chunks` keys it at 128 m for activity and loading. Upstream's job, untouched.
- `ChunkContainerComponent.Chunks` keys it at engine granularity for streaming. Engine's job, inherited.

That is one entity registered in two indexes for two purposes, not two grids. `ChunkEntitySystem.AddChunk` takes whatever carries the component, so we never touch its `GetOrCreateChunk` or its own `ChunkEntity` prototype.

Do this by pointing `chunkProto` at a Triad chunk prototype rather than editing the upstream `WorldChunk` one, which inherits `MarkerBase` and carries a sprite. `chunkProto` is already a DataField, so that is a change in our own config with no upstream edit.

**The chunk-loading substrate stays out of scope.** `WorldControllerSystem`, `WorldLoaderComponent` and the GC queue keep doing residency; replacing them would mean reimplementing loader tracking and the load and unload events for a consumer set that is essentially us. The event surface confirms the scale: `WorldChunkLoadedEvent` has three subscribers and `WorldChunkUnloadedEvent` has two, and only one of the five is upstream code we are retiring.

Chunk entities follow normal PVS visibility at `net.pvs_range`, which is 25 m against a describe range measured in kilometres, so visibility comes from the override path instead. There are three, and the difference is not cosmetic:

| Set | Budgeted | Cost shape | Verdict |
|---|---|---|---|
| `SessionForceSend` | **No**, sets budget to `int.MaxValue` | per session | Never. Reproduces the entity-burst client hang by construction. |
| `SessionOverrides` | Yes | per entity per session, with a parent walk | Workable, does not scale to 100 players |
| `GlobalOverride` | Yes | flattened once per tick, tight send loop | **Use this** |

The two are the same API, so the choice is reversible by changing which set cells register in.

### Fade versus remove falls out of the structure

The client already distinguishes three signals: deletion, PVS detach, and chunk-entity detach, each on its own list. That maps onto the semantics better than the server-side heuristic we currently compute:

| Engine signal | Meaning | Semantics |
|---|---|---|
| Record vanishes from an **attached** cell | We are being told about this cell and the rock is not in it | **Remove.** Drop from chart. |
| Cell entity **detaches** | We stopped being told about this cell | **Fade.** Chart keeps last-known. |
| Cell entity **deleted** | Cell retired server-side | Bookkeeping. Treat as fade. |

One case needs care. Materializing must be a **state transition on the record**, not a removal from the collection, or the handoff to a real grid reads as "remove" and wrongly drops the chart entry.

## Combat

A record cannot answer a shot. `TileOutline` traces the hull, so a donut-shaped rock's interior void sits inside the outline and record-granularity blocking would stop a shot flying through a hole. Shots are blocked by walls, not floors.

So the record query is demoted to a **broad phase**. Segment against hull is a cheap reject; miss it and the shot never interacts. Touch it and the rock materializes and populates, then resolves properly against tiles. Cost stays proportional to shots that actually meet rock.

The existing block systems become trigger systems: same query, opposite conclusion.

Because cover degrades, blocked and damaged are the same event, so there is no cheap geometry-only tier to add.

### Combat residency: corridor leasing

Ship weapons outrange materialization by roughly three times. Projectiles run 1 to 5 second lifetimes at speeds up to 350, so reach approaches 1750 m, against a materialization horizon of 256 to 640 m. A rock shot at 1500 m sits outside every loader's radius, and the materialize queue currently refuses to build a record whose cell lacks `LoadedChunkComponent`.

Bypassing that gate is the wrong fix, because a rock built with no loader nearby has nothing keeping it alive and would be torn down before the next shot. So combat gets its own residency mechanism.

**When a projectile spawns, walk its vector across the cell grid and lease the corridor.** At 350 m/s over 5 seconds that is about 14 cells at a 128 m stride, one cheap DDA. Bound the walk at the first record whose hull the segment intersects, since that is where the projectile probably stops.

The payoff is more than churn avoidance. Crossing a single cell takes roughly 11 ticks at 30 Hz, so leasing the corridor up front gives the far end over a hundred ticks of notice. **The projectile's flight time is the materialization budget window**, which turns combat materialization from a hitch into a scheduled job and keeps the panic escape as a genuine last resort rather than the common path.

This is a third residency state, distinct from the two that already exist:

| State | Meaning | Released when |
|---|---|---|
| Chunk entity exists | The cell exists | Never, within a round |
| `LoadedChunkComponent` | A loader is in range | The loader departs |
| **Combat lease** | A projectile crossed this cell | No player within weapons range |

Give it its own marker rather than reusing `LoadedChunkComponent`, so we can tell why a cell is live, both for metrics and because the down-transition must refuse to tear down a leased cell.

> **Open:** hitscan has zero flight time and therefore no warning. Either resolve it against the tile mask, which is pure computation with no entities, and let materialization catch up so damage lands a tick or two later; or accept a hitch for hitscan specifically.

### Splits and movement

Observed on the live server: ramming an asteroid with a ship both breaks it into pieces and moves it. Grids spawn static and stay put until a ship strikes them.

An earlier revision of this page recommended `canSplit: false` on the grounds that debris is static and split halves could not move apart, so a split would be unobservable. That was wrong and is withdrawn.

The useful consequence is a simplification rather than a complication. **A ship can only strike a materialized rock, and a rock is only materialized when a loader is close.** So movement and splitting always happen to a live grid with a player present, and never to a dormant record. There is no case of a record coasting through space, so position needs no momentum model and no integration while dormant. Whatever position and shape the rock is in when the ship leaves and the cell drains is simply what gets captured.

Splits are handled live too, through `PostGridSplitEvent`, which `ChunkEntitySystem`'s documentation explicitly hands to us.

That reduces the identity problem to a single question asked at one moment: **when the cell drains, what does a split rock become?** The pieces are no longer reproducible from a seed, so either each becomes its own record with captured position and geometry on the `Explicit` arm, or the pieces stay promoted as real grids. That is a decision about capture, and it only fires when somebody has actually broken something.

## Measurements

### Cell size: 128 m

Records-per-cell decides whether cell-scoped dirtying amplifies writes under mining. Measured by driving an occupancy packer with ring-band fields across four density profiles, binning rock centres at three strides against an identical field.

| Band | Coverage | 64 m mean/max | 128 m mean/max | 256 m mean/max |
|---|---|---|---|---|
| inner-sparse | 7.4% | 1.00 / 1 | 1.02 / 2 | 3.39 / 5 |
| mid-mixed | 19.6% | 1.00 / 1 | 1.19 / 3 | 4.61 / 8 |
| outer-dense | 39.3% | 1.00 / 1 | 1.44 / 3 | 5.67 / 8 |
| gravel-saturate | 40.0% | 1.03 / 2 | 2.83 / 5 | 11.33 / 15 |

At 128 m even a deliberately hostile gravel band re-sends a mean of 2.83 records when one rock changes. Write amplification is not a problem at this stride. At 256 m it is three to four times worse.

The bound is the **rock-to-cell size ratio**, not the placement algorithm: with the smallest rung at radius 24 you cannot fit many rock centres in a 128 m box however you place them. That survives replacing the generator, which is why it is worth relying on.

Keep 128 m, but declare it as a substrate constant rather than reusing `WorldGen.ChunkSize`. The generator's roll cell and the substrate's record cell are different concepts that happen to share a number today.

### Coverage ceiling

Random sequential adsorption of discs saturates near 45%. A config declaring more cannot validate at any roll budget. All four bands landed under their declared target, consistent with this.

## Verification status

Which claims here are checked against the tree and which are still inference. Two decisions in the first revision were wrong because they were reasoned from a base prototype rather than measured, so this section exists to stop that happening quietly.

**Confirmed by reading the code or measuring:**

- Chunk entities and PVS overrides compose; no chunk special-casing in the override path, and detach still routes through `LeftViewChunkEntities`.
- `SessionForceSend` sets the budget to `int.MaxValue`; `GlobalOverride` is flattened once per tick and is publicly reachable via `SharedPvsOverrideSystem.AddGlobalOverride`.
- The client distinguishes deletion, PVS detach and chunk-entity detach on three separate lists.
- Vending stock is a serialized DataField destroyed by an unconditional `MapInit` restock; the debris capture path preserves lifestage and does not have this bug.
- Upstream cell entities are already nullspace.
- Records per cell at three strides, from the packer sim.
- Weapons reach against the materialization horizon.
- The placer's unload handler and its subscriber count.

**Observed on the live server, mechanism not located:** rocks move and split when struck by a ship. Nothing in 52 `SetBodyType` call sites flips a debris grid to dynamic, so the movement is not a body-type change. The design does not depend on which mechanism it is.

**Not yet verified, and load-bearing:** that a chunk entity registered as a global override actually reaches a client whose eye is nowhere near it. The code paths compose on inspection, but nothing proves it end to end, and the streaming migration rests on it. An integration test exists in draft and is still fighting test-pool setup.

## Rejected

**Adaptive power-of-two cells.** Sound idea; the packing concern it raises is avoidable by alignment. Rejected because the measurement shows almost no variance to exploit (1.02 to 2.83 across every band, max 5), and because coarsening sparse bands makes them worse, so the tree could only ever subdivide. If a future band does push records-per-cell up, the cheap version is a **per-band record stride declared by the topology**, which stays a pure function of position and needs no tree, no subdivision logic and no depth dimension on ids.

**`canSplit: false` on debris.** Proposed in the first revision on the grounds that debris is static, so split halves could not move apart and the split would be unobservable. Withdrawn: ramming an asteroid on the live server both breaks it into pieces and moves it. The premise was wrong.

**Routing promoted rocks through ship saving.** Rejected: that path re-runs `MapInit` and loses mutated state. The debris capture path already preserves lifestage.

**`SessionForceSend` for record streaming.** Rejected: bypasses the PVS enter budget entirely.

**Soft affinity between rocks for clumping.** Measured inert at every setting tested, across densities and attractor layouts. Clumping needs a void or density field, which belongs to topology.

## Open questions

1. **What does a split rock become at capture time?** One record per piece with captured geometry on the `Explicit` arm, or the pieces stay promoted as real grids. The sharpest unresolved item, since a split piece has no derived id to inherit.
2. **Hitscan under corridor leasing.** Zero flight time means no warning; resolve against the tile mask and accept a tick of damage latency, or hitch.
3. **Forced materialization is player-triggerable at range.** Spraying fire into a dense belt leases corridors on demand. Corridor leasing bounds this to a line rather than a volume, but it is still a cost a player controls.
4. **Records per cell against the real generator.** The measurement below used size rungs chosen for the sim. The bound argument is robust; the absolute numbers are not.

Closed since the first revision:

- *Drift while dormant.* Not applicable. Motion only comes from a ship strike, which requires the rock to be materialized and the ship present, so no record ever coasts.
- *Weapons range versus materialization horizon.* Answered: combat outreaches materialization by about 3x, which is what motivates corridor leasing.
- *Budget exceeded in combat.* Decided: the budget stays and the existing panic escape is the "if we must" path. No general bypass. Corridor leasing is what makes that affordable.
- *Round-end lifetime framing.* Decided: none needed, round-start regeneration covers it.
- *Chunk-loading substrate scope.* Decided: out of scope, see above.

## Build order

1. **Serialization fidelity harness.** Spawn, mutate, round-trip, diff, across the prototype set. `PrototypeSaveTest` already has the machinery, though it asserts the opposite invariant (that a freshly spawned entity matches its prototype, which is the *authoring* round trip). This produces the empirical list of what cannot be serialized faithfully, which is the input to every promote-versus-persist decision.
2. **Split the index from the roller.** The substrate takes ownership of the record index, the id space, the query surface and a mint API. The describe system becomes its first client rather than its owner. Doing this before the backing swap means one thing moves at a time.
3. **Substrate owns the down-transition.** Take de-materialization and GC off the upstream placer so it can be left unreferenced. Smaller than it sounds: the placer's unload handler is a loop over `OwnedDebris` calling `TryGCEntity`. The new work is capturing deltas on the way down and reparenting additive artifacts before teardown.
4. **Derived ids.**
5. **Synthetic generator.** Produces exactly N records per cell with trivial geometry. Second producer against the mint API, which is the only way to prove the seam is real, and gives controlled scaling curves.
6. **Backing swap to `ChunkEntitySystem` with `GlobalOverride`.**

Steps 1 and 2 are independent and can run in parallel.

## Upstream surface

The upstream placer is left **intact and unreferenced** rather than deleted or commented out. Zero merge conflicts against future downstream merges, and a porter can take the substrate without reconstructing what we removed. This requires step 3 above, because records currently depend on the placer's unload handler.

Net upstream edit surface after that is one marked line repointing the worldgen config cvar default. The stock worldgen config files stay untouched; the exclusion lives in our own config.
