Materialize is the phase that turns a described record into a real grid, under a per-tick time budget instead of building a whole cell's worth in the tick it loads. It runs in `DebrisMaterializeQueueSystem`. While the sensed tier is enabled, **nothing else spawns worldgen debris**: the stock burst-spawn placer is gated off, and the queue is the only path from record to rock.

Part of the [sensed tier](Worldgen-Sensed-Tier). Records come from [Describe](Worldgen-Sensed-Tier-Describe).

## The record's life

```mermaid
stateDiagram-v2
    [*] --> Dormant : describe mints the record
    Dormant --> Dormant : cell loads, record queued
    Dormant --> Materialized : queue drain spawns the grid
    Materialized --> Dormant : cell unloads (GC teardown = rollback)
    Materialized --> [*] : destroyed in play (record deleted)
    Dormant --> Dormant : spawn point blocked (attempts++, ghost at 3)
```

The two exits from `Materialized` are the heart of the design. A grid torn down by cell unload rolls back to `Dormant`, and the same point, prototype, and seed rebuild the same rock later. A grid destroyed **while its cell is still loaded** is gameplay destruction: the record is deleted outright, the contact disappears, and the belt does not restock for the rest of the round.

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

A clean spawn stamps `PredeterminedShapeComponent { Seed }` into the entity's component registry before `SpawnAttachedTo`, which is how the builder rolls the described shape rather than a fresh one. The new grid is then handed to the **upstream placer's bookkeeping** (`OwnedDebrisComponent`, `placer.OwnedDebris[point]`), so cell-unload GC, moved-debris reparenting, and GC cancellation on reload all keep working untouched.

## Ghost rocks

A record blocked `DebrisRecord.MaxBlockedAttempts` (3) times in one load cycle gives up: something durable is parked on its point, and retrying every pass is wasted work. `record.GaveUp` is the one predicate for this state, and it is enforced as **one rule everywhere the player could meet the rock**:

- The contact channel stops painting it (and existence-removes it from client charts).
- The segment query stops blocking shots on it.

**Important:** what radar will not paint must never stop a shot. A ghost rock that still blocked would be an invisible wall, which is the exact failure the one-predicate rule exists to prevent. The attempts zero on the next cell load, so the contact comes back if the way clears.

## Teardown: which exit is this?

`OnDebrisTerminating` has to tell gameplay destruction from GC teardown, and the discriminator is whether the cell is still loaded. There is a trap in that check: the world controller unloads with `RemCompDeferred`, which runs the component's shutdown immediately but leaves it visible to `HasComp` until the end-of-tick cull. A debris grid deleted inside that window would read as "cell still loaded" and take the destroyed-in-play exit, deleting a record that should have gone dormant. The check therefore requires `LoadedChunkComponent` to exist **and be running**, which closes the window without needing to know who did the deleting.

## Unload grace

Load and unload share one boundary, quantized to the loader's floored cell and led by velocity. A ship parked on a cell boundary line, or wobbling on station-keeping thrusters, flips rim cells every pass and pays grid teardown plus rebuild each flip; the stock placer pays a full re-roll on top.

`unload_grace_s` (default 3) makes unload a grace window instead of a knife edge: each wanted cell is stamped `LastWanted` every load pass, and the unload sweep only takes cells unwanted for the whole window. This is the KSP pack/unpack-distance lesson, and it applies on **both arms** of the master switch, because boundary thrash predates the tier.

## Interior determinism

The same rock coming back means the *inside* comes back too. Three mechanisms pin it, all downstream of the record seed:

- **Shape and sprite variants**: the builder rolls tiles through `BlobShapeGen` seeded with the record seed, then picks tile sprite variants by *continuing the same stream*. Variant draws happen after the walk returns, so they cannot disturb describe/client shape parity.
- **Loot markers**: `SimpleFloorPlanPopulatorSystem` stamps `PredeterminedSpawnComponent` onto spawner-type markers (conditional, random, and entity-table spawners), seeded `SaltFor(Seed, LootStage, tile) + markerIndex` so same-tile markers de-correlate. `ConditionalSpawnerSystem` rolls those markers on their own seeded stream and **every other marker in the game on the shared RNG, unchanged**: the system serves dungeons, salvage, and ghost roles game-wide, and their behaviour must not shift.
- **Stage separation**: see [seeds and stages](Worldgen-Sensed-Tier-Describe#seeds-identity-not-persistence). Adding a roll to one stage cannot shift another.

Two things re-roll per materialization **by design**: `RoomFill` decoration (it never consults the seed, and can lay tiles a little past the rolled blob; the painted outline is a view, not a promise of every decorated tile) and container fills. Both are accepted until debris persistence lands.

## Belts do not restock

The stock placer re-rolled fresh debris into cells after a GC sweep; the sensed tier deliberately does not. Destroyed-in-play means gone for the round. This is a mining-economy change, documented at the call site, and it is what makes "rocks do not grow back rock" true in play rather than just in the data model.
