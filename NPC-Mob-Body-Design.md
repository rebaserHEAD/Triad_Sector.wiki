**Status:** discussion
**Verified:** 2026-08-09 against `origin/main` @ `26b590699d`, plus a literature pass dated 2026-08-09
**Scope:** what happens to the inherited mob body, meaning `NPCSteeringSystem` and `PathfindingSystem`, once the clean-sheet core replaces the brain. Covers the obstacle layer, the search algorithm, navmesh maintenance, and parallelism. The planner, blackboard, sensors, and orchestration tiers are out of scope and live on [NPC and Drone AI Rewrite Design](NPC-and-Drone-AI-Rewrite-Design).

The clean-sheet core replaces the **brain**. Mob steering and pathfinding are the **body**, and the rewrite's own layout puts them outside it by listing `Actuation/` as adapters onto mob steering rather than a replacement for it. This page decides what we keep, what we replace, and what we measure before deciding.

> **The boundary question is open.** Whether the body is in scope for the clean sheet at all has not been settled. This page argues it should not be, and records the evidence either way.

## The audit

A scan of `Content.Server` at a cognitive threshold of 18 returns 405 scored methods with an average cognitive complexity of 34. The NPC entries, sorted worst-first by cognitive:

| Method | Cyclomatic | Cognitive | Nesting |
|---|---|---|---|
| `BuildBreadcrumbs` (`PathfindingSystem.Grid.cs:401`) | 40 | 148 | 8 |
| `GetScore` (`NPCUtilitySystem.cs:187`) | 77 | 96 | 4 |
| `TryHandleFlags` (`NPCSteeringSystem.Obstacles.cs:40`) | 38 | 90 | 5 |
| `BuildNavmesh` (`PathfindingSystem.Grid.cs:709`) | 20 | 82 | 7 |
| `TrySeek` (`NPCSteeringSystem.Context.cs:88`) | 63 | 77 | 3 |

`UpdateAStarPath` does not appear at that threshold. `PathfindingSystem.AStar.cs` is 150 lines end to end: textbook A* with time-slicing and a node limit. The complexity concentrates in **navmesh construction** and in the **obstacle chain**, not in pathfinding.

> **Note:** `TrySeek` has a high branch count at 63 but a nesting depth of only 3, which reads as many flat special cases rather than tangled control flow. That is refactorable in place and is not an argument for replacing it.

Every defect found in this subsystem sits in the obstacle chain. None are in A*, in polygon generation, or in the steering maths.

## The obstacle chain is the thing to replace

`GetTileCost` decides at plan time whether a door tile is passable and what it costs. `TryHandleFlags` decides at arrival time whether the body can get through. They share no code and their predicates disagree: cost gates smashing on `end.Data.Damage > 0f`, the handler gates it on `DestructibleComponent` plus a melee weapon plus combat mode. Cost has no bump-open case; the handler has one that falls through to failure. The planner is therefore allowed to be optimistic about a body it does not model, which is why a mob with `NavPry` but no `PryingComponent` is routed through an airlock it cannot open, walks there, and parks.

The park is permanent. A failed `TryPry` leaves the do-after id null, assigns it, and returns `Continuing`. Next tick `GetStatus(null)` returns `Invalid`, which is neither `Running` nor `Cancelled`, so the arm retries forever. The click-open arm discards the return of `InteractionActivate` and does the same. There is no attempt counter and no timeout in the method.

The replacement is one resolver where each capability declares both answers, cost and attempt, in a single class.

```mermaid
flowchart LR
    PF[PathfindingSystem<br/>GetTileCost] -->|flags only| R[ObstacleResolver]
    ST[NPCSteeringSystem<br/>TryHandleFlags] -->|real entities| R
    R --> H1[Door handler]
    R --> H2[Climb handler]
    R --> H3[Smash handler]
```

> **Important:** this cannot be compiler-enforced. The cost side runs on a path job seeing only breadcrumb flags; the attempt side runs on the main thread with real entities. The resolver makes drift visible at review rather than invisible until a mob is standing in a doorway. Closing it properly needs the snapshot model, which is the core's job.

## Can we beat A*

No, and the literature pass on 2026-08-09 strengthened that rather than weakening it. Two candidates that looked promising were killed by it.

| Candidate | Verdict | What killed it |
|---|---|---|
| Jump Point Search | Ruled out | Requires a uniform grid. The navmesh exists precisely because diagonal walls and thindows cannot be expressed on one |
| Flow fields | Rejected | Crossover is hundreds to thousands of agents per shared destination. The AI stack was benchmarked at 248 agents, `npc.max_updates` caps brain updates at 256, and a POI encounter is 10 to 20 mobs rarely sharing one target. The field build is one Dijkstra pass regardless of readers, so below crossover it costs more than the A* calls it replaces |
| D* Lite / LPA* | Rejected | Incremental repair beats replanning only when the map changes slightly; when changes are large, repair costs more than a fresh search. Walls smashed, airlocks cycling, and grids splitting mid-combat is the bad regime for repair-based planners |
| Hierarchical (HPA*) | Deferred | Payoff scales with path length, and the abstraction becomes a second structure to invalidate on top of breadcrumbs that already dominate cost. Revisit only if a profile shows long paths dominating |
| Theta* / any-angle | Marginal | Smoothing already happens in `PathfindingSystem.Splines.cs` and `.Widen.cs` |

> **Note:** the framing that matters more than any of these. The system's own file comment puts graph maintenance at 90% of its cost. A better search optimizes the remaining 10%. This is why the whole table above is less important than the next section.

## The opportunity: cut against add

Recast's `dtTileCache` stores a compressed heightfield rather than the finished navmesh, so adding or removing a temporary obstacle recalculates a tile in milliseconds without rebuilding from input geometry. The load-bearing detail is an asymmetry: a full rebuild from geometry is only required when something introduces **new walkable area**. Cutting walkable area out is cheap.

That maps onto what the system says is its own largest cost, though nobody here has profiled it. A door closing cuts area; a door opening adds it. `BuildBreadcrumbs` currently rebuilds the whole chunk for both, on `CollisionChangeEvent`, every cycle, behind a 0.45 s cooldown. The standing TODO in `PathfindingSystem.Grid.cs` already admits the whole-chunk invalidation is wrong; the tile-cache pattern says the two directions should also not cost the same.

The multi-threaded Recast paper contributes a synchronization taxonomy for the same problem: flush graph updates (pause threads, apply), flush work items (queue for between searches), and queue graph updates (schedule, deduplicated). We have one mechanism, a dirty-chunk set on a cooldown.

This is unmeasured and it is the single highest-value profiling target in the subsystem.

## Parallelism

More exists than expected. Measured from the code:

| Stage | State |
|---|---|
| Path solve | Parallel, `_parallel.ParallelProcessCount` at `PathfindingSystem.cs:109` |
| Navmesh rebuild | Parallel, three `Parallel.For` over the dirty-chunk array in `UpdateGrid` |
| Steering | Serial, pinned to `MaxDegreeOfParallelism = 1` at `NPCSteeringSystem.cs:292`, comment "Dependency issues across threads" |
| HTN planning | Not threaded. Cooperative main-thread slicing via `JobQueue(0.004)` |

Two unexploited seams, steering and planning, both already on the core's roadmap. Three constraints bound what they buy.

**Amdahl.** The AI stack is about 4% of tick. Perfect parallelization saves at most 4%. The core design already frames the goal as population headroom at 4 to 8 times the agent count, not tick relief. Parallelism here is a capability play.

**The pool is shared** with physics broadphase and PVS, which saturate cores in their phases. The fork's own physics arc is the cautionary data: parallel broadphase rebuild measured 15 to 16% on distributed-tree loads and break-even on a single grid, because one tree cannot parallelize. A POI with every mob on one grid is the single-tree case.

**Raycasts stay main-thread.** Independently confirmed by the multi-threaded Recast paper, which keeps rendering, movement finalization, and physics raycasting on the main thread while fanning A* to a pool. This is the constraint the core's Phase 1 spike is gated on.

> **Important:** skip before you parallelize. Ship brains set `ConstantlyReplan` and re-decompose the whole tree every 0.45 s, usually discarding the result, because the MTR early-out is an unimplemented TODO in `HTNPlanJob`. Deleting that work beats spreading it, needs no thread pool, and needs no spike.

## Decisions

### Proposed, not settled

| Component | Call |
|---|---|
| Obstacle chain | Replace with the resolver. Small, and it holds every known defect |
| A*, polygons, portals | Keep, drive through an `Actuation/` adapter |
| Context steering maths | Keep. Revisit the parallelism pin under the core's module contract |
| Navmesh construction | Profile before deciding. Ugliest code, stated cost center, separate project |
| Utility scoring | Brain. Replaced by the core regardless |

### Open

- Whether the body is in scope for the clean sheet at all. This page argues no; the decision has not been made.
- Whether the cut-against-add asymmetry is worth building, pending a profile of `BuildBreadcrumbs` under a POI with cycling firelocks.
- Whether removing the steering parallelism pin pays anything measurable, given the 4% ceiling.

## Verification status

**Verified against `origin/main` @ `26b590699d`.** The complexity figures. The two divergent obstacle tables and their differing predicates. The `Continuing` retry loop and `GetStatus(null)` returning `Invalid`. `PathFlags.Access` declared but never set by `GetFlags`. The `Access` breadcrumb set for the presence of an `AccessReaderComponent` with no check on `Enabled` or empty `AccessLists`, against `AccessReaderSystem` returning allowed in both cases. `Firelock` composing `AccessReader` with `access: [[Maintenance]]`. `TryPry` resolving `PryingComponent` from its `tool` argument, which the call site passes as the NPC itself. `MobGoliath` carrying `HTN` with no `Nav` keys and no `PryingComponent`. Which stages are parallel and which are not.

**Taken from the code's own comments, not re-measured.** The 90% graph-maintenance figure, from the class comment on `PathfindingSystem`.

**Taken from [NPC and Drone AI Rewrite Design](NPC-and-Drone-AI-Rewrite-Design), not re-verified here.** The 248-agent benchmark and the 4% share of tick. The `ConstantlyReplan` behavior of ship brains and the unimplemented MTR early-out in `HTNPlanJob`. The physics arc's 15 to 16% parallel-broadphase result, which comes from [Potential Future Projects](Potential-Future-Projects).

**Literature, 2026-08-09.** The flow-field crossover, the D* Lite change-rate threshold, and the `dtTileCache` asymmetry. This was one search pass, not a review: results were heavily polluted with engine-tutorial content, the multi-threaded paper is Unity-based and reports FPS rather than server tick, its single-threaded baseline looks implausibly weak, and it was read as a fetched summary rather than full text. Nothing SS14-specific or from comparable simulation-heavy games was found.

**Not measured at all.** The resolver's cost against the current inline branches. Whether the cut-against-add split pays. Path length distribution in our game, which is what would settle the hierarchical question.

## Open reading

[On dynamic multi-agent pathfinding methods: review, simulations and modifications](https://arxiv.org/pdf/2606.03735) surfaced as directly on topic and has not been read. The full text of the multi-threaded Recast paper has not been read either.

## Upstream surface

| File | Change |
|---|---|
| `Content.Server/NPC/Systems/NPCSteeringSystem.Obstacles.cs` | `TryHandleFlags` delegates to the resolver |
| `Content.Server/NPC/Components/NPCSteeringComponent.cs` | attempt counter field |
| `Content.Server/NPC/Pathfinding/PathfindingSystem.Common.cs` | `GetTileCost` asks the resolver |
| `Content.Server/NPC/Pathfinding/PathfindingSystem.Grid.cs` | breadcrumb flag set, and any cut-against-add split |
| `Content.Server/NPC/Pathfinding/PathFlags.cs` | new bit |
| `Content.Shared/NPC/PathfindingBreadcrumb.cs` | new bit |

Every edit carries a `// Triad:` marker and upstream code is commented out rather than deleted, so a future merge surfaces a conflict rather than silently dropping our change.

## Sources

- [Multi-threaded Recast-Based A* Pathfinding for Scalable Navigation in Dynamic Game Environments](https://arxiv.org/html/2602.04130v1)
- [dtTileCache Class Reference, Recast Navigation](https://recastnav.com/classdtTileCache.html)
- [Recast: dynamically update or regenerate navmesh](https://groups.google.com/g/recastnavigation/c/F9mRO_eimEI)
- [Comparison of Flow Field and A-Star Algorithm](https://ijmra.in/v5i9/Doc/20.pdf)
- [RTS Pathfinding 1: Flowfields](https://www.jdxdev.com/blog/2020/05/03/flowfields/)
- [D* Lite, Koenig and Likhachev](http://idm-lab.org/bib/abstracts/papers/aaai02b.pdf)
- [Conflict-based search with D* Lite in unknown dynamic environments](https://www.sciencedirect.com/science/article/abs/pii/S0045790622006887)
