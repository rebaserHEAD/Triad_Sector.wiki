Describe is the phase that decides **what exists**, as pure data, ahead of and independently of any entity. It runs in `CellDescribeSystem` and produces one `DebrisRecord` per rock. Everything downstream (radar contacts, materialization, shot blocking) reads these records; nothing downstream re-decides them.

Part of the [sensed tier](Worldgen-Sensed-Tier). Design rationale: [Worldgen Presence Tiers Design](Worldgen-Presence-Tiers-Design).

## Cells

A cell is one 128 m world chunk entity, minted by the upstream `WorldControllerSystem` (`WorldGen.ChunkSize` feeds the loader radius conversion `ceil(range / ChunkSize) + 1`, which is why raising it is not a free knob; see the design page).

Two components on the cell entity carry the tier's state, with different lifetimes:

- **`SensedCellComponent`** marks the cell described and holds its records, keyed by spawn point. It lives as long as the cell entity does (the round, in practice). Its shutdown drains the cell's records out of the flat index, so there is exactly one bookkeeping path.
- **`LoadedChunkComponent`** comes and goes with load range. Unloading a cell removes this component and tears down debris grids, but touches neither `SensedCellComponent` nor the records: revisiting the same space finds the same rocks.

**Note:** describing is idempotent and one-way per cell per round. A cell with `SensedCellComponent` is never re-rolled, which is the invariant everything else leans on.

## Sources: what makes space real

`CollectSources` gathers everything whose presence anchors the world, all measured to the same reach:

- **Ships**: anything carrying a `WorldLoaderComponent` (not disabled). Reach is `describe_range` plus the hull extent, measured from the loader to the grid's farthest AABB corner, so a kilometre-long capital does not outrun its own halo.
- **People**: any minded, non-ghost mob. A miner on a jetpack anchors the world exactly like a ship; the extent term folds to zero off-grid, so it is the same formula rather than a weaker special case.
- **Stations and POIs**: anything carrying `DescribeAnchorComponent`, with an optional per-anchor `Range` override so a large station can hold more space real than a shuttle.

Each source centre is led by its map velocity times `describe_lead_s` (default 3 s), so a ship at speed describes the space it is about to be in rather than the space it is leaving.

**Important:** no sensor is ever a source. A `RadarConsole` decides what a screen is *told* (see [Radar Contacts](Worldgen-Sensed-Tier-Radar-Contacts)); it never decides what is out there. This is the tier's founding lesson: when consoles were sources, ghosts, mechs, and hardsuit helmets were minting asteroids. A mutation-tested regression test guards it.

## The sweep

The sweep is a two-stage pump with one shared time budget:

1. **Collect**, once per second: walk every source's cell disc, drop cells already described, and rebuild the pending list nearest-first (so the picture fills outward from people, not in map order). The collect pass itself is budget-capped with a truncation valve; a truncated pass just leaves cells undescribed until next second.
2. **Drain**, every tick: describe cells from the head of the pending list until the tick's budget pool runs dry.

The budget pool (`describe_budget_ms`, default 1.5 ms) is shared per tick between the drain and **demand describes**: `EnsureDescribed` serves callers who need a cell's contents right now, chiefly the materialize queue when a chunk loads before the sweep reached it (a fast ship outrunning its own halo, or a projectile loading a chunk kilometres from anyone). Past the budget, `EnsureDescribed` returns null and the next sweep picks the cell up like any other; the cap is soft by at most the one describe in flight when the pool runs dry.

Worth flagging the throughput story: draining a slice per tick rather than once per second is what sets the fill rate. The opening picture around a spawn is roughly 2600 cells, and a once-a-second slice took minutes to paint what a slice a tick paints in seconds, at the identical worst case per tick.

## What a describe rolls

`Describe` mirrors the stock placer's spawn decision point-for-point, minus the spawn: same density noise channel, same Poisson disk sampling, same clip and cancel rolls, and the same `PrePlaceDebrisFeatureEvent` per candidate point. That last one is why FTL and POI carve zones mint no records: both carver systems answer the same event for describe that they answered for the placer, by construction.

Each surviving point becomes a `DebrisRecord` with a freshly minted `Seed`, and `FillShape` rolls the shape once to set two derived facts:

- **`Shaped`**: the roll produced tiles, so the record gets a radar contact. Non-blob debris (bare spawner markers) stays unshaped and unpainted.
- **`Bound`**: the farthest tile-corner distance from the blob origin, the coarse gate for [data-space collision](Worldgen-Sensed-Tier-Collision).

No outline geometry is kept server-side. The client re-rolls the identical shape from `(Proto, Seed)` through the shared generator; the walk here exists only to size the bound.

## The record

`DebrisRecord` is the tier's atom. Field by field:

| Field | What it is |
|---|---|
| `Id` | Round-stable identifier; the contact channel diffs by it. Never recycled. |
| `Cell`, `Map`, `Point` | Where it lives: owning cell entity, map entity, spawn position in map coordinates. |
| `Proto` | Debris prototype id. |
| `Seed` | The identity of the rock. Every procedural roll derives from it, directly or salted. |
| `Shaped` | Whether the shape roll produced tiles (the radar send gate). |
| `Version` | Bumped when client-facing data changes. Nothing bumps it yet; the bump site, when debris persistence lands, is unload capture. |
| `Bound` | Bounding radius of the rolled tiles around `Point`, for collision's coarse gate. |
| `State` | `Dormant` (data only) or `Materialized` (a grid currently backs it). |
| `Entity` | The backing grid while materialized, else null. |
| `Queued`, `BlockedAttempts`, `GaveUp` | Materialize queue bookkeeping; see [Materialize](Worldgen-Sensed-Tier-Materialize). |
| `ArrivalKey` | Scratch sort key for the queue's ordering pass. Nothing else may read it. |

## Seeds: identity, not persistence

The seeding law has two halves that must not be confused:

- **Within a round**, a rock is one fixed thing. Shape, sprite variants, and loot markers all derive from `Seed`, so a rock that unloads and reloads comes back identical. Rocks do not grow back rock: unload is a rollback of the *entities*, never a re-roll of the *decision*.
- **Across rounds**, everything re-rolls. Seeds are minted fresh (`_random.Next()`) at describe time, so no layout is learnable between rounds and players cannot farm known rocks.

Seeding alone is not persistence: a seeded re-roll would regrow taken loot. Consumption capture is a separate, future mechanism (the capture ladder on the design page).

### Stages and salting

Stages keep one rock's rolls from sharing a stream, so adding a roll in one stage cannot shift another:

| Stage | Constant | Used by |
|---|---|---|
| `ShapeStage` | `0` | Shape rolls use the raw seed (`new Random(Seed)`); the constant reserves the slot. |
| `InteriorStage` | `0x5f37` | Reserved for interior layout passes. |
| `DepositStage` | `0x2b91` | Reserved for ore deposit passes. |
| `LootStage` | `0x71c3` | Loot marker spawns, salted per tile. |

`SeededRandom.SaltFor(seed, stage, pos)` produces the per-position sub-seed with a fixed-constant mix (`h = seed ^ stage; h = h * 31 + X; h = h * 31 + Y`, unchecked).

**Important:** never swap that mix for `HashCode.Combine`. It is randomized per process, and these values must reproduce for as long as a record can live. The same reasoning makes `BlobShapeGen`'s walk a frozen compatibility surface the moment anything persists (the No Man's Sky lesson, on the design page).

## The recipe

`DebrisRecipe.TryFrom(EntityPrototype)` is the **single site** where a prototype's `BlobFloorPlanBuilder` parameters become a `SensedProtoRecipe` (radius, placements, draw probability, tileset count). Describe sizing, the contact channel's legend, the collision tile cache, and the tests all roll from recipes minted here, and every recipe roll goes through the one `BlobShapeGen.Roll(rng, recipe)` overload that owns the degenerate-tileset guard.

That single mint is what keeps four independent rollers of the same walk on one stream. A builder field that starts mattering to the roll gets picked up here or nowhere.

## Records queries

The flat `Records` index (id to record) serves the contact channel's per-console diff. The per-cell dictionaries serve the spatial consumers, with cells as the index: `TryQuerySegment` resolves a segment to the first tile-level hit (shots, beams), and `CollectIntersecting` returns every record whose bounding circle touches a box (FTL arrival, NPC steering), tiles never rolled. Full mechanism on the [collision page](Worldgen-Sensed-Tier-Collision).
