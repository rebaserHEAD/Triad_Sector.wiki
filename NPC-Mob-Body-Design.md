**Status:** discussion
**Verified:** 2026-08-09 against `origin/main` @ `26b590699d`, plus a literature pass on 2026-08-09 whose two primary sources were then read in full the same day, correcting the D* Lite reasoning and downgrading the multi-threaded Recast paper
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

F.E.A.R. is direct prior art for the failure half of this. Its planner replans when "the A.I. discovers obstacles that invalidate his plan", and Orkin's own worked example is a door: if a door blocks escape the agent replans to kick it, and if that fails, replans to dive through a window. Knowledge of the failure is written to shared working memory so the next plan does not repeat it. Our `TryHandleFlags` has neither half. It cannot replan to an alternative and it remembers nothing, which is why the standing TODO one file over reads "Blacklist the poly for next query". The resolver should record failures somewhere the next path request can read.

> **Important:** this cannot be compiler-enforced. The cost side runs on a path job seeing only breadcrumb flags; the attempt side runs on the main thread with real entities. The resolver makes drift visible at review rather than invisible until a mob is standing in a doorway. Closing it properly needs the snapshot model, which is the core's job.

## Can we beat A*

No, and the literature pass on 2026-08-09 strengthened that rather than weakening it. The stronger result is that a survey of dynamic multi-agent methods finds decentralized per-agent search plus local reactive avoidance outscales coordinated planning in dense dynamic environments. Per-agent A* plus context steering is that shape. We are not settling for the inherited architecture; it is the one the literature recommends for these conditions.

| Candidate | Verdict | What killed it |
|---|---|---|
| Jump Point Search | Ruled out | Requires a uniform grid. The navmesh exists precisely because diagonal walls and thindows cannot be expressed on one |
| Flow fields | Rejected | Crossover is hundreds to thousands of agents per shared destination. The AI stack was benchmarked at 248 agents, `npc.max_updates` caps brain updates at 256, and a POI encounter is 10 to 20 mobs rarely sharing one target. The field build is one Dijkstra pass regardless of readers, so below crossover it costs more than the A* calls it replaces |
| D* Lite / LPA* | Rejected | Not for map churn: the survey puts the repair-beats-replan threshold at roughly 10 to 20% of nodes changed per cycle, and a cycling door touches a handful of polys in one chunk, so we are likely inside its favorable band. It is rejected because repair-based planners degrade when the **goal** moves frequently, and our mobs chase players who move every tick |
| Coordinated MAPF (CBS, WHCA*, Space-Time A*, M*) | Rejected | Centralized collision-free planning scales poorly past about 20 agents, and it solves a problem we do not have: mobs need to not look stupid, not to be provably collision-free. The survey finds decentralized per-agent search plus local reactive avoidance scales better and that the trade favors it in dense dynamic environments, which is the shape we already run |
| Hierarchical (HPA*) | Deferred | Payoff scales with path length, and the abstraction becomes a second structure to invalidate on top of breadcrumbs that already dominate cost. Revisit only if a profile shows long paths dominating |
| Theta* / any-angle | Marginal | Smoothing already happens in `PathfindingSystem.Splines.cs` and `.Widen.cs` |

> **Note:** the framing that matters more than any of these. The system's own file comment puts graph maintenance at 90% of its cost. A better search optimizes the remaining 10%. This is why the whole table above is less important than the next section.

## The opportunity: cut against add

Recast's `dtTileCache` stores a compressed heightfield rather than the finished navmesh, so adding or removing a temporary obstacle recalculates a tile in milliseconds without rebuilding from input geometry. The load-bearing detail is an asymmetry: a full rebuild from geometry is only required when something introduces **new walkable area**. Cutting walkable area out is cheap.

That maps onto what the system says is its own largest cost, though nobody here has profiled it. A door closing cuts area; a door opening adds it. `BuildBreadcrumbs` currently rebuilds the whole chunk for both, on `CollisionChangeEvent`, every cycle, behind a 0.45 s cooldown. The standing TODO in `PathfindingSystem.Grid.cs` already admits the whole-chunk invalidation is wrong; the tile-cache pattern says the two directions should also not cost the same.

### What the graph actually is

Read on 2026-08-10, having previously cited this function without opening it. It is not a general navmesh. A comment inside `BuildBreadcrumbs` says so directly: "If we wanted to create a larger navmesh we could triangulate these points but in our case we're just going to treat them as tile-based."

What it does is point-sample 4×4 per tile, then merge runs of equivalent samples into `Box2i` rectangles **within a tile**. It is a sub-tile rectangle decomposition. For a tile game with edge features that is a good match: a plain tile graph cannot express a thindow, and a triangulated navmesh costs more to build and is far harder to update incrementally.

Per chunk rebuild that is 64 broadphase lookups, one per tile, then up to 1,024 sub-step points, each testing every hard fixture of every entity in its tile through `_fixtures.TestPoint`.

> **Note:** the complexity score misleads here. Cognitive 148 at nesting 8 is chunk to tile to substep to entity to fixture to proxy. That is structural loop depth, not tangled logic, and it is not on its own a reason to replace anything.

### The waste is granularity, and the plumbing is already present

`GridPathfindingChunk` stores `Polygons` as `List<PathPoly>[ChunkSize * ChunkSize]`, sixty-four lists, one per tile, and `BufferPolygons` is the same shape and exists to diff a rebuild against the previous state. `DirtyChunkArea` already receives the bounds of whatever changed, which for a door is one tile, and then rounds to chunk origin and discards the precision.

So a door toggling rebuilds 1,024 sample points to update 16, and both ingredients needed to avoid that are already in hand. This is a granularity left coarse, not a missing system. Upstream was unsure about it too: the comment on `OnCollisionChange` reads "This will also rebuild on door open / closes which I think is good?", question mark theirs.

The real work is neighbor linking. Rebuilding one tile's polygons means re-linking its neighbors' connections, and while those neighbors' breadcrumbs are cached in `Points`, that is where the difficulty lands rather than in the sampling.

Candidate changes, in order: per-tile dirty tracking, a fast path for homogeneous tiles (a full-tile wall currently runs 16 point tests to conclude "blocked"), and caching `DestroyedAt` per prototype rather than per rebuild.

**Chunk size is not the lever, and it was worth checking.** Unreal's navigation documentation puts the runtime-rebuild sweet spot at 32 to 128 cells per tile side, because rebuilding a tile recreates every cell in it. Ours is `ChunkSize` 8 tiles at `SubStep` 4, so 32 breadcrumbs per side and 1,024 per chunk, which sits at the bottom of that band already. Resizing chunks is not the fix.

That sharpens the problem to its real shape: we rebuild 1,024 breadcrumbs because one door toggled. It is a dirty-tracking granularity problem, not a sizing one, and the candidate fixes are sub-chunk dirty tracking or the cut-against-add split above. Unity offers a third contrast worth noting: it gates recalculation on more than 1% of the mesh having changed, a magnitude threshold, where we gate only on a 0.45 s cooldown.

This is unmeasured and it is the single highest-value profiling target in the subsystem.

> **Note:** an earlier revision of this page recommended a three-mechanism synchronization taxonomy from the multi-threaded Recast paper. On full reading that taxonomy is three names for a full synchronization barrier, with no detail on how in-flight searches are interrupted or what happens to partially computed paths. It is not a design worth copying. See Verification status for the rest of that paper's problems.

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

**Raycasts stay main-thread.** This is the constraint the core's Phase 1 spike is gated on. The multi-threaded Recast paper does the same, keeping rendering, movement finalization, and physics raycasting on the main thread while fanning A* to a pool, but that is a Unity API constraint rather than independent corroboration of ours, and the paper is weak (see Verification status). Treat this as our own assumption to test in the spike, not as an externally validated one.

> **Important:** skip before you parallelize. Ship brains set `ConstantlyReplan` and re-decompose the whole tree every 0.45 s, usually discarding the result, because the MTR early-out is an unimplemented TODO in `HTNPlanJob`. Deleting that work beats spreading it, needs no thread pool, and needs no spike.

## Decisions

### Proposed, not settled

| Component | Call |
|---|---|
| Obstacle chain | Replace with the resolver. Small, and it holds every known defect |
| A*, polygons, portals | Keep, drive through an `Actuation/` adapter |
| Context steering maths | Keep. Revisit the parallelism pin under the core's module contract |
| Navmesh construction | Keep the representation, fix the granularity. Profile first. See below |
| Utility scoring | Brain. Replaced by the core regardless |

### Open

- Whether the body is in scope for the clean sheet at all. This page argues no; the decision has not been made.
- Whether the cut-against-add asymmetry is worth building, pending a profile of `BuildBreadcrumbs` under a POI with cycling firelocks.
- Whether removing the steering parallelism pin pays anything measurable, given the 4% ceiling.

## Verification status

**Verified against `origin/main` @ `26b590699d`.** The complexity figures. The two divergent obstacle tables and their differing predicates. The `Continuing` retry loop and `GetStatus(null)` returning `Invalid`. `PathFlags.Access` declared but never set by `GetFlags`. The `Access` breadcrumb set for the presence of an `AccessReaderComponent` with no check on `Enabled` or empty `AccessLists`, against `AccessReaderSystem` returning allowed in both cases. `Firelock` composing `AccessReader` with `access: [[Maintenance]]`. `TryPry` resolving `PryingComponent` from its `tool` argument, which the call site passes as the NPC itself. `MobGoliath` carrying `HTN` with no `Nav` keys and no `PryingComponent`. Which stages are parallel and which are not.

**Taken from the code's own comments, not re-measured.** The 90% graph-maintenance figure, from the class comment on `PathfindingSystem`.

**Taken from [NPC and Drone AI Rewrite Design](NPC-and-Drone-AI-Rewrite-Design), not re-verified here.** The 248-agent benchmark and the 4% share of tick. The `ConstantlyReplan` behavior of ship brains and the unimplemented MTR early-out in `HTNPlanJob`. The physics arc's 15 to 16% parallel-broadphase result, which comes from [Potential Future Projects](Potential-Future-Projects).

**Literature, 2026-08-09.** The flow-field crossover, the D* Lite thresholds and moving-goal weakness, the decentralized-outscales-coordinated finding, and the `dtTileCache` asymmetry.

Source quality is uneven and the difference matters:

- The **dynamic multi-agent pathfinding survey** is the load-bearing source for the algorithm table. Its own stated limits bound how far it transfers: it is grid-focused where we are on a navmesh, most surveyed methods are tested at 10 to 50 agents, and it assumes uniform movement costs and static heuristics. Its proposed hybrid and windowed modifications are the authors' own unreplicated results and are not relied on here.
- The **multi-threaded Recast paper is weak and should not be cited as evidence for anything.** Full reading found no hardware specification, no statement of whether measurements are client FPS or server simulation time, an undescribed single-threaded baseline, no isolation of pathfinding from rendering cost, no comparison against any established system, single runs with no confidence intervals, and an internal contradiction between a headline claim of 350 FPS at 1000 agents and a table reporting 10 FPS at 5000.
- The **`dtTileCache` asymmetry** comes from Recast's own documentation rather than that paper, and is unaffected by the above.
- The **chunk-size band** is Unreal engine documentation, not research. It is used here only to rule out a change, which is the safe direction to lean on a vendor doc. Our own `ChunkSize` and `SubStep` values were read from `Content.Shared/NPC/SharedPathfindingSystem.cs`.

Nothing SS14-specific or from comparable simulation-heavy games was found.

**Not measured at all.** The resolver's cost against the current inline branches. Whether the cut-against-add split pays. Path length distribution in our game, which is what would settle the hierarchical question.

## Open reading

Both items previously listed here were read on 2026-08-09 and are folded into the sections above. What is still unread and would be worth it: any primary source on navmesh maintenance cost in a continuously mutating world, since the `dtTileCache` asymmetry is the one idea here aimed at our actual cost center and it currently rests on documentation rather than a measurement.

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

- [On dynamic multi-agent pathfinding methods: review, simulations and modifications](https://arxiv.org/pdf/2606.03735), the load-bearing source for the algorithm table
- [dtTileCache Class Reference, Recast Navigation](https://recastnav.com/classdtTileCache.html)
- [Optimizing Navigation Mesh Generation Speed, Unreal Engine](https://dev.epicgames.com/documentation/unreal-engine/optimizing-navigation-mesh-generation-speed-in-unreal-engine), for the tile-size band
- [Three States and a Plan: The A.I. of F.E.A.R.](https://www.gamedevs.org/uploads/three-states-plan-ai-of-fear.pdf), Jeff Orkin, GDC 2006, for replanning on a discovered obstacle and recording the failure
- [Multi-threaded Recast-Based A* Pathfinding for Scalable Navigation in Dynamic Game Environments](https://arxiv.org/html/2602.04130v1), read in full and assessed as weak; cited here only so the assessment is checkable
- [Recast: dynamically update or regenerate navmesh](https://groups.google.com/g/recastnavigation/c/F9mRO_eimEI)
- [Comparison of Flow Field and A-Star Algorithm](https://ijmra.in/v5i9/Doc/20.pdf)
- [RTS Pathfinding 1: Flowfields](https://www.jdxdev.com/blog/2020/05/03/flowfields/)
- [D* Lite, Koenig and Likhachev](http://idm-lab.org/bib/abstracts/papers/aaai02b.pdf)
- [Conflict-based search with D* Lite in unknown dynamic environments](https://www.sciencedirect.com/science/article/abs/pii/S0045790622006887)
