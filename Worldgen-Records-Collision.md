A dormant rock has no entity and no physics, so without help a shot flies straight through a rock the radar is painting. The collision layer resolves that **in data space**: sweep each ship-weapon projectile's per-tick segment against the record tile sets, kill the shot at the intersection, and let materialization be a *consequence* of the confirmed hit rather than a prerequisite for the block.

Part of the [records system](Worldgen-Records). This is the X4 lesson from the design page: resolve cross-fidelity interactions against the abstract data; never force the concrete form to exist just to answer a question.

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

Server-side, the collision surface is the record's **tile set**, not its outline polygon. A supercover line walk over tiles is exact and allocation-free; the outline is purely client display data. For a pristine record the tiles are the seed roll; for a captured record they are the grid's real tiles rasterized at capture, so a tunnel mined through a rock stays shot-transparent while it is dormant. The painted silhouette and the block surface derive from the same tile set in both cases, which is the agreement the system is built on.

## TileWalk

`TileWalk.TraceSegment(start, end, tiles, out hitTile, out hitT)` is an Amanatides-Woo grid traversal in grid-local space (callers translate by the record's `Point` first). It visits every tile the segment passes through in order, uses exact crossing arithmetic rather than accumulated stepping, and reports the entry parameter `t` of the first solid tile. A segment that *starts* inside a solid tile reports `t = 0`.

## TryQuerySegment

`CellDescribeSystem.TryQuerySegment(map, start, end, out record, out hitPoint)` resolves a world-space segment to the first shaped, dormant, non-ghost record whose tiles it enters. Cost discipline, outside in:

1. **Cells are the spatial index.** Only cells overlapping the segment's bounding box, enlarged by one cell of slack (which exceeds any shipping rock's `Bound`), are consulted. A per-tick projectile segment touches one or two cells holding a handful of records; the flat record index is never walked on worldgen maps.
2. **Coarse gate.** A record whose centre sits farther from the segment than `Bound` cannot be touched, and its tile set is never rolled.
3. **Tile cache.** Tile sets are cached per record id, filled the first time a query reaches a record's fine test and dropped when the record's cell retires, so the cache only ever holds rocks something interacted with. Captured records never re-roll on a miss: their entry is whatever capture installed, and a missing one is the trace-failure valve, which blocks nothing on purpose.
4. **Best hit wins.** Among candidates, lowest entry `t` along the segment.

Maps without a world controller fall back to a flat map-filtered walk of the record index. In practice only non-worldgen maps land there and they hold few or no records; the branch chiefly serves tests that inject records directly.

**Important:** ghost rocks never block (`record.GaveUp` is skipped). What radar will not paint must not stop a shot; blocking on something players cannot see is an invisible wall. This is the same single predicate the contact channel filters on, by design.

## RecordProjectileBlockSystem

The consumer. Every tick it walks entities carrying `ShipWeaponProjectileComponent` (which every Mono ship-artillery round already has; small-arms fire never crosses kilometres of belt and never pays the loop) and sweeps the segment from last tick's position to this tick's.

- **First sighting skips.** With no previous position there is no segment; the spawn tick's muzzle-to-here gap goes unswept. The gap is at most one tick of travel from a muzzle that is almost always in loaded space, and sweeping it would need a muzzle position this system never sees. From the next tick on, the chain is continuous.
- **Blocking is the physical impact's exit, minus the damage**: mark the projectile spent, raise the networked impact effect at the data-space hit point (so the shot visibly stops rather than vanishing), delete it, and `ExpediteHit` the record.
- **`ExpediteHit` materializes only into loaded cells.** The block is the promise; the grid is a consequence for whoever is close enough to see it. A grid built in an unloaded cell would only be swept back out by the queue's own guard.
- Last-position bookkeeping prunes as projectiles die, so the dictionary tracks only live rounds.

## Ship beams: interception, not duplication

Hitscan resolves in one frame with no entity to sweep per tick, so `RecordHitscanBlockSystem` blocks it at the raycast result instead. The upstream pipeline publishes each beam's raycast as a mutable `HitscanRaycastFiredEvent` before damage, visuals, radar, and gathering consume it; the block system runs first for prototypes carrying `ShipWeaponHitscanComponent`, asks `TryQuerySegment` for a data hit along the beam, and on a closer hit truncates `DistanceTried` and nulls `HitEntity`. Every downstream consumer then does the right thing unmodified: damage finds no target, the beam and impact flash draw at the rock face, and the rock's build is expedited exactly like a projectile hit.

The marker gates the same population the projectile marker does: the SpaceArtillery laser rounds (Phalanx, Apollo and its Prometheus child, Tachyon, Sunder, Gauss). Handheld energy weapons never cross kilometres of belt and never pay the check. One caveat inherits from the pipeline being shared code: a predicting client may briefly draw an overshooting beam, but ship artillery fire is server-driven, so in practice it does not.

## The box query: FTL and steering

`CollectIntersecting(map, worldBox, results)` is the coarse sibling of the segment query: every shaped, dormant, non-ghost record whose bounding circle touches the box, cells as the index, tiles never rolled. Both consumers want stand-off distance, not surface contact, which is why tile precision is deliberately not offered.

- **FTL arrival**: the clear-spot search in `TryGetFTLProximity` pools dormant-record bound-boxes with the grid AABBs it already slides away from, so a jump aimed at a charted rock lands beside it, not inside it. Before this, arrival inside a dormant rock degraded safely (the rock burned its attempts and ghosted) but left a hole in the belt nobody asked for.
- **NPC steering**: `ShipSteeringSystem`'s obstacle scan adds dormant rocks to its avoidance pool as circles at `Point` with radius `Bound`, zero velocity, infinite lifetime, under the same `AvoidCollisions` flag that governs grids. An NPC ship no longer plots through a belt that materializes onto it. The obstacle candidates snapshot velocity and lifetime at scan time to make entity-less obstacles possible; the scan and the avoidance calculation run back-to-back, so the snapshot changes nothing for grids and projectiles.

## Known edges

- **The one-tick muzzle gap** on projectile first sighting: accepted, degenerate in practice.
- **Decoration overhang**: `RoomFill` can lay tiles slightly past the rolled blob, and those tiles are not in the record's tile set. The block surface is the seeded baseline, same as the painted outline.
- **Player autopilot** consumes the same steering avoidance when piloted by `ShipSteererComponent`; manual flying gets no assist, which is working as intended. Radar paints the rock; the pilot dodges it.
