Materialize is the phase that turns a described record into a real grid, under a per-tick time budget instead of building a whole cell's worth in the tick it loads. It runs in `DebrisMaterializeQueueSystem`. While the records system is enabled, **nothing else spawns worldgen debris**: the stock burst-spawn placer is gated off, and the queue is the only path from record to rock.

Part of the [records system](Worldgen-Records). Records come from [Describe](Worldgen-Records-Describe).

## The record's life

```mermaid
stateDiagram-v2
    [*] --> Dormant : describe mints the record
    Dormant --> Dormant : cell loads, record queued
    Dormant --> Materialized : queue drain spawns the grid (seed roll or blob restore)
    Materialized --> Dormant : cell unloads (untouched = rollback, touched = blob capture first)
    Materialized --> [*] : destroyed in play (record and blob deleted)
    Dormant --> Dormant : spawn point blocked (attempts++, ghost at 3)
```

The two exits from `Materialized` are the heart of the design. A grid torn down by cell unload goes back to `Dormant`, and what rebuilds later depends on one bit: an untouched grid re-rolls free from the same point, prototype, and seed, while a touched grid was serialized to a blob on the way out and restores exactly as left (see [the capture rung](#capture-the-second-rung)). A grid destroyed **while its cell is still loaded** is gameplay destruction: the record is deleted outright, the blob with it, the contact disappears, and the belt does not restock for the rest of the round.

## Getting into the queue

Three producers enqueue dormant records:

- **Cell load**: `WorldChunkLoadedEvent` on a described cell queues every dormant, unqueued record in it, and zeroes their blocked-attempt counts (giving up is per load cycle, not permanent).
- **Cell load that outran the sweep**: the same event on an *undescribed* chunk calls `EnsureDescribed` first, so records stay the only thing that decides what a cell contains even when a projectile loads a chunk kilometres from anyone.
- **Confirmed data-space hit**: `ExpediteHit` queues a dormant rock a shot just stopped on, but only if its cell is loaded. A hit in an unloaded cell leaves the record dormant on purpose: the shot stopping is the promise, and a grid built out there would only be swept back out by the drain's own loaded-cell guard.

## The drain

Each tick the queue works from the head under `materialize_budget_ms` (default 2 ms), with three protections:

- **The budget is a smoothing device, not a correctness one.** A record within `materialize_panic_range` (default 96 m, measured to the loader's hull edge) builds now, however long the tick runs. A rock that loads late in front of a ship is a rock the ship flies through.
- **The walk is snapshot-bounded.** A blocked record re-queues onto the tail of the same list; a live bound would walk straight into the retry and burn all its attempts, and all their broadphase queries, in one tick.
- **Stale-cell skip.** A record whose cell drained while it sat queued is left dormant.

Ordering runs on a 0.25 s interval, not per tick, and sorts by **time to arrival** (distance over closing speed against every loader) rather than raw distance, so a ship at speed gets the space ahead of it built first even when something closer sits off its beam. Keys are computed once per record per pass; a comparator that recomputed both operands was over a million square roots in exactly the tick where a deep queue was already in trouble. The ordering is not cosmetic: the drain breaks at the first over-budget, out-of-panic-range record, so the sort is what keeps urgent records where the panic escape can see them.

## Spawning

`Materialize` checks the spawn point against the placer's safety zone first. Something parked there means skip, not spawn-on-top; the point stays described and retries next cell load.

A captured record loads its blob instead of spawning from the prototype: the yaml carries the grid's pose and full state, so it comes back exactly where and exactly as the cell let go of it. A pristine spawn stamps `PredeterminedShapeComponent { Seed }` into the entity's component registry before `SpawnAttachedTo`, which is how the builder rolls the described shape rather than a fresh one. Either way, the new grid is then handed to the **upstream placer's bookkeeping** (`OwnedDebrisComponent`, `placer.OwnedDebris[point]`), so cell-unload GC, moved-debris reparenting, and GC cancellation on reload all keep working untouched.

## Ghost rocks

A record blocked `DebrisRecord.MaxBlockedAttempts` (3) times in one load cycle gives up: something durable is parked on its point, and retrying every pass is wasted work. `record.GaveUp` is the one predicate for this state, and it is enforced as **one rule everywhere the player could meet the rock**:

- The contact channel stops painting it (and existence-removes it from client charts).
- The segment query stops blocking shots on it.

**Important:** what radar will not paint must never stop a shot. A ghost rock that still blocked would be an invisible wall, which is the exact failure the one-predicate rule exists to prevent. The attempts zero on the next cell load, so the contact comes back if the way clears.

## Teardown: which exit is this?

`OnDebrisTerminating` has to tell gameplay destruction from GC teardown, and the discriminator is whether the cell is still loaded. There is a trap in that check: the world controller unloads with `RemCompDeferred`, which runs the component's shutdown immediately but leaves it visible to `HasComp` until the end-of-tick cull. A debris grid deleted inside that window would read as "cell still loaded" and take the destroyed-in-play exit, deleting a record that should have gone dormant. The check therefore requires `LoadedChunkComponent` to exist **and be running**, which closes the window without needing to know who did the deleting.

## Unload grace

Load and unload share one boundary, quantized to the loader's floored cell and led by velocity. A ship parked on a cell boundary line, or wobbling on station-keeping thrusters, flips rim cells every pass and pays grid teardown plus rebuild each flip; the stock placer pays a full re-roll on top.

`unload_grace_s` (default 3) makes unload a grace window instead of a knife edge: each wanted cell is stamped `LastWanted` every load pass, and the unload sweep only takes cells unwanted for the whole window. This is the KSP pack/unpack-distance lesson, and it applies on **both arms** of the master switch, because boundary thrash predates the records system.

## Interior determinism

The same rock coming back means the *inside* comes back too. Three mechanisms pin it, all downstream of the record seed:

- **Shape and sprite variants**: the builder rolls tiles through `BlobShapeGen` seeded with the record seed, then picks tile sprite variants by *continuing the same stream*. Variant draws happen after the walk returns, so they cannot disturb describe/client shape parity.
- **Loot markers**: `SimpleFloorPlanPopulatorSystem` stamps `PredeterminedSpawnComponent` onto spawner-type markers (conditional, random, and entity-table spawners), seeded `SaltFor(Seed, LootStage, tile) + markerIndex` so same-tile markers de-correlate. `ConditionalSpawnerSystem` rolls those markers on their own seeded stream and **every other marker in the game on the shared RNG, unchanged**: the system serves dungeons, salvage, and ghost roles game-wide, and their behaviour must not shift.
- **Stage separation**: see [seeds and stages](Worldgen-Records-Describe#seeds-identity-not-persistence). Adding a roll to one stage cannot shift another.

Two things re-roll per materialization **by design**: `RoomFill` decoration (it never consults the seed, and can lay tiles a little past the rolled blob; the painted outline is a view, not a promise of every decorated tile) and container fills. Both only ever apply to untouched rocks, which nobody has taken anything from; a touched rock restores from its blob and re-rolls nothing.

## Capture: the second rung

Seeding is identity, not persistence, and identity alone has a hole in it: a seed re-roll restores *consumed* state too. Loot a wreck's ammo crate, fly three cells out, fly back, and the crate re-fills, which is an infinite duplication loop. `DebrisCaptureSystem` closes it with the two-rung ladder from the [design page](Worldgen-Revamp-Design): untouched rocks roll back free, touched rocks serialize.

**The Touched flag** lives on the materialized grid and is event-driven and trigger-happy, across four trigger families: a tile changed (`TileChangedEvent`); anything anchored or unanchored on the grid (`AnchorStateChangedEvent`, which is also what pure wall-mining raises, since destructible deletion detaches the wall on the way out and never changes the tile under it); anything re-parented *under* the grid (`EntParentChangedMessage`, checked at grid altitude rather than direct-parent altitude on purpose: taking loot from a crate reparents crate-to-hand and the grid never appears as either parent, so a direct-parent check misses every container transfer, and a refilled crate is exactly the dupe this closes); and any click interaction with something aboard (`ActivateInWorldEvent` / `InteractUsingEvent` / `InteractHandEvent`, the funnel that catches in-place depletion like siphoning a canister or draining a battery, which mutates component data without moving a tile, an anchor or a parent). Verb-only paths that mutate state with no click and no other trigger are the known, accepted gap. All triggers share a natural spawn guard: initial population runs inside the spawn or load call, before the grid gets its `RecordedDebrisComponent`, so building the rock never marks it. The costs are asymmetric by design; a false positive is a few KB of blob, a false negative regenerates someone's loot or loses their construction.

**Capture queues at unload and drains under a budget.** The cell-unload event (ordered before the placer's GC handler) only files touched grids into a pending queue; the actual serialization drains in `Update` against `capture_budget_ms` (default 2), so a fleet leaving a belt spreads its captures over ticks instead of stacking whole-grid serializes into one. The deferral is safe because every queued grid **holds itself against the GC**: the capture system answers the GC queue's `TryCancelGC` for any grid that still owes a capture, and re-queues the grid for collection once the capture resolves (a cancelled GC entry leaves the queue for good, so the hold is a debt that must be paid back, tracked per grid). A touched grid serializes through the engine's `SerializeEntitiesRecursive` with `MissingEntityBehaviour.Ignore` (same profile as the shipyard save path, and never a hand-rolled diff), compresses with Deflate, and lands in a round-scoped in-memory store keyed by record id. The serializer stamps `mapInit` on every entity and the deserializer honours the stamp, which is the whole anti-dupe property on the restore side: no fill, no spawner, and no loot table runs a second time. Entities with minds are the one deferral: a mind serialized into a blob is a worse dupe than the one being closed, so a rock with someone aboard re-queues (held alive, body and all) and captures once the mind moves on.

**The dormant projection re-derives at capture.** The contact outline, the data-space collision tiles, and the coarse bound all rebuild from the grid's *real* tiles (mining shrinks a rock, construction can grow one past its rolled bound), rasterized into the dormant frame around the record point. The record's `Version` bumps, and every viewer's next poll re-sends the contact on the wire's `Explicit` arm with the as-captured silhouette. If the outline trace fails, the tile cache is nulled along with it, so the rock neither paints nor blocks in data space: the [one-rule law](#ghost-rocks) about invisible walls holds for captured shapes too, and the valve nulls both halves together rather than trusting two code paths to agree.

**Records follow their grids.** A rammed or towed rock that drifts across a chunk boundary migrates its record to the cell it actually occupies (riding the same move event the stock placer uses for its own bookkeeping). Without that, every load-state decision made against the stale cell goes wrong at once: a destroyed-in-play kill reads as a routine unload and the dead rock later resurrects from its blob, and the old cell's unload captures a grid the new cell still has in play.

**Failure valves, all loud.** A serialize error keeps the previous blob and retries on later ticks, with the GC hold keeping the grid alive in the gap; at the attempt cap (three) the grid is released uncaptured, the loss logs as an error and counts on the `capture_giveups` metric, because pinning an entity forever against a deterministically failing serializer is a worse leak than a logged regen. A restore error falls back to the pristine roll after reverting the projections, so the painted shape is always the shape that spawns; regenerating loot on a corrupt blob is accepted, painting one rock and materializing another is not. The store budget (`capture_budget_mb`, default 64, thousands of rocks' worth) evicts oldest-first (a priority queue, not a scan) with the same revert. A wrinkle worth knowing: a restore leaves its blob resident, since it doubles as the capture for an untouched-since-restore unload, so the oldest blob can belong to a rock currently alive in the world. Evicting one of those re-arms the live grid's Touched flag so the next unload recaptures fresh, instead of silently keeping the pristine revert and regenerating everything a visit later. Any eviction in production means the budget is undersized and says so in the log.

**One warm-grid seam was live and is closed.** `BlobFloorPlanBuilderSystem` builds on `ComponentStartup`, startup fires for deserialized entities too, and the builder component rides back in from the *prototype* on every restore, so the first round-trip test came back with the blob's entities intact but the seed shape re-rolled over the restored chunk data (mined tiles regrown, changed tiles reverted). The builder now skips any grid that already has chunks: its job is to put a floor plan where none exists, and a deserialized grid arrives built. The populate side needs no equivalent guard because `LocalityLoaderComponent` removes itself after firing, so a populated rock serializes with `missingComponents` and never re-populates; an unpopulated rock captured early keeps the loader and populates once on first approach, both correct. This is exactly the "edge-triggered activation re-fires on load" seam class from the design page's methodology list, caught by the round-trip test doing the seam audit it was built to do.

## Belts do not restock

The stock placer re-rolled fresh debris into cells after a GC sweep; the records system deliberately does not. Destroyed-in-play means gone for the round. This is a mining-economy change, documented at the call site, and it is what makes "rocks do not grow back rock" true in play rather than just in the data model.
