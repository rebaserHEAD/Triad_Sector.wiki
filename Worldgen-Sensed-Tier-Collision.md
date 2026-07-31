A dormant rock has no entity and no physics, so without help a shot flies straight through a rock the radar is painting. The collision layer resolves that **in data space**: sweep each ship-weapon projectile's per-tick segment against the record tile sets, kill the shot at the intersection, and let materialization be a *consequence* of the confirmed hit rather than a prerequisite for the block.

Part of the [sensed tier](Worldgen-Sensed-Tier). This is the X4 lesson from the design page: resolve cross-tier interactions against the abstract data; never force the concrete tier to exist just to answer a question.

## The load path

```mermaid
flowchart LR
    P[ShipWeaponProjectile<br/>per-tick segment] --> Q{TryQuerySegment}
    Q -->|cells as spatial index| C[Cells overlapping<br/>segment box + slack]
    C -->|coarse gate: Bound| G[Candidate records]
    G -->|rolled tiles, cached| W[TileWalk.TraceSegment]
    W -->|first hit by t| B[Block: spend shot,<br/>impact effect, delete]
    B --> E[ExpediteHit:<br/>build the rock if cell loaded]
```

Server-side, the collision surface is the record's rolled **tile set**, not its outline polygon. A supercover line walk over tiles is exact and allocation-free; the outline is purely client display data.

## TileWalk

`TileWalk.TraceSegment(start, end, tiles, out hitTile, out hitT)` is an Amanatides-Woo grid traversal in grid-local space (callers translate by the record's `Point` first). It visits every tile the segment passes through in order, uses exact crossing arithmetic rather than accumulated stepping, and reports the entry parameter `t` of the first solid tile. A segment that *starts* inside a solid tile reports `t = 0`.

## TryQuerySegment

`CellDescribeSystem.TryQuerySegment(map, start, end, out record, out hitPoint)` resolves a world-space segment to the first shaped, dormant, non-ghost record whose tiles it enters. Cost discipline, outside in:

1. **Cells are the spatial index.** Only cells overlapping the segment's bounding box, enlarged by one cell of slack (which exceeds any shipping rock's `Bound`), are consulted. A per-tick projectile segment touches one or two cells holding a handful of records; the flat record index is never walked on worldgen maps.
2. **Coarse gate.** A record whose centre sits farther from the segment than `Bound` cannot be touched, and its tile set is never rolled.
3. **Tile cache.** Rolled tile sets are cached per record id, filled the first time a query actually reaches a record's fine test and dropped when the record's cell retires, so the cache only ever holds rocks something interacted with.
4. **Best hit wins.** Among candidates, lowest entry `t` along the segment.

Maps without a world controller fall back to a flat map-filtered walk of the record index. In practice only non-worldgen maps land there and they hold few or no records; the branch chiefly serves tests that inject records directly.

**Important:** ghost rocks never block (`record.GaveUp` is skipped). What radar will not paint must not stop a shot; blocking on something players cannot see is an invisible wall. This is the same single predicate the contact channel filters on, by design.

## SensedProjectileBlockSystem

The consumer. Every tick it walks entities carrying `ShipWeaponProjectileComponent` (which every Mono ship-artillery round already has; small-arms fire never crosses kilometres of belt and never pays the loop) and sweeps the segment from last tick's position to this tick's.

- **First sighting skips.** With no previous position there is no segment; the spawn tick's muzzle-to-here gap goes unswept. The gap is at most one tick of travel from a muzzle that is almost always in loaded space, and sweeping it would need a muzzle position this system never sees. From the next tick on, the chain is continuous.
- **Blocking is the physical impact's exit, minus the damage**: mark the projectile spent, raise the networked impact effect at the data-space hit point (so the shot visibly stops rather than vanishing), delete it, and `ExpediteHit` the record.
- **`ExpediteHit` materializes only into loaded cells.** The block is the promise; the grid is a consequence for whoever is close enough to see it. A grid built in an unloaded cell would only be swept back out by the queue's own guard.
- Last-position bookkeeping prunes as projectiles die, so the dictionary tracks only live rounds.

## Known edges

- **Hitscan ship lasers pass through dormant rocks.** They resolve in one frame with no entity to sweep; wiring them into `TryQuerySegment` is a separate, currently unhandled integration point.
- **The one-tick muzzle gap** above: accepted, degenerate in practice.
- **Decoration overhang**: `RoomFill` can lay tiles slightly past the rolled blob, and those tiles are not in the record's tile set. The block surface is the seeded baseline, same as the painted outline.

## Who else should ask the records

The segment query is deliberately a general records-as-spatial-index API, because the same "ask the data first, physics second" move has two more customers queued (tracked as follow-up work, not yet built):

- **AI pathing**: drones and autopilot must consult records or NPC ships will plot through belts that materialize onto them.
- **FTL arrival**: the clear-spot search sees physics only, so a ship can arrive inside a dormant rock today. It degrades safely (the rock burns its attempts, ghosts, and returns when the ship leaves), but consulting records in the proximity search is the real fix.
