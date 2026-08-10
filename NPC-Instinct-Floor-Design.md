**Status:** published
**Verified:** 2026-08-09 against `origin/main` @ `26b590699d`
**Scope:** mob NPC behavior on the inherited planner: obstacle traversal, patrol, perception, and the authoring surface a contributor needs to extend it. Ship drones, the clean-sheet core, and the orchestration tiers are out of scope and stay on [NPC and Drone AI Rewrite Design](NPC-and-Drone-AI-Rewrite-Design).

Build the agent tier's base-instinct floor now, on the inherited planner, rather than waiting for the clean-sheet core. Instinct means patrol, investigate, alert, and search, plus the door traversal that makes any of it possible, plus the authoring surface someone needs to add more of it. The tiered design already names that floor as its foundation and as its only sensory input, so building it early is building the bottom of the stack, not working around it.

> **Read this page for the mob work.** [NPC and Drone AI Rewrite Design](NPC-and-Drone-AI-Rewrite-Design) still owns the clean-sheet core and the orchestration tiers, and remains parked.

## Why now, and why mobs

The rewrite's locked sequencing is core first, then tiers. Two things argue for taking the instinct floor out of that order.

The core is gated on a spike that has never been run, and its Phase 0 list has sat half-finished since 2026-07-11. "Core first" is currently a synonym for "not yet", and mob behavior is what a player actually meets in a VGRoid, an expedition, or a POI.

The tiered design also names this floor as load-bearing in two places. Its graceful-collapse decision puts a base-instinct floor under every agent and has soft orders gate coordinated branches above it, never as a hard override. Its telemetry decision makes member reports mandatory, because nullspace orchestrators are spatially blind. Following the Killzone 3 precedent the tier design cribs from, a squad perceives nothing directly and builds its world state entirely from member messages. So mob perception is not a mob feature that the tiers will later duplicate. It is the only sensory input the tiers will ever have.

## What is wrong with what we have

**The obstacle system is two hand-maintained copies of one decision table, and they have drifted.** `GetTileCost` in `Content.Server/NPC/Pathfinding/PathfindingSystem.Common.cs` decides at plan time whether a door tile is passable and what it costs. `TryHandleFlags` in `Content.Server/NPC/Systems/NPCSteeringSystem.Obstacles.cs` decides at arrival time whether the body can actually get through. They share no code and their predicates disagree: cost gates smashing on `end.Data.Damage > 0f`, the handler gates it on `DestructibleComponent` plus a melee weapon plus combat mode. Cost has no bump-open case at all; the handler has one that falls through to failure. The result is a planner allowed to be optimistic about a body it does not model, which is why a mob with `NavPry` but no `PryingComponent` gets a route costed through an airlock it cannot open, walks there, and parks.

**The parked mob never gives up.** In the prying arm of `TryHandleFlags`, a failed `TryPry` leaves the do-after id null, assigns it to `DoAfterId`, and returns `Continuing`. On the next tick `GetStatus(null)` returns `Invalid`, which is neither `Running` nor `Cancelled`, so the arm retries forever. The click-open arm discards the return of `InteractionActivate` and returns `Continuing` the same way. There is no attempt counter and no timeout in that method.

**There is no memory, so there can be no state.** `NPCBlackboard` declares no last-known-position, no alert level, and no time-since-contact key. Every perception is a fresh radius query, which is why a mob cannot become alerted: there is nowhere for alertness to persist between plans.

**Hearing does not exist.** `ListeningSystem.PingListeners` fires only on in-character speech, and its consumers are bombs, radios, surveillance cameras, and telephones. Nothing raises it for gunfire, explosions, prying, or breaking glass, and no NPC subscribes to it.

**The authoring surface fails silently.** Every key-typed field on every operator is a raw `string`, for example `[DataField("targetKey")] public string TargetKey` on `MoveToOperator`. Nothing validates it, so a typo in YAML makes the branch quietly never fire, with no error and no log line. Operators are singletons shared by every NPC using a compound, so a field added to one is cross-NPC shared state, and `ShipMoveToOperator._raisedEvent` and `ShipFireGunsOperator.wasTarget` are two people who already fell in. The debug trace that `HTNSystem` builds shows the branch traversal record and the task tree, but carries no per-precondition result and no blackboard values, so an author learns which branch won and never learns why the others lost.

## The decisions

### Locked

| Decision | Consequence |
|---|---|
| Mobs first, drones unchanged | The ship layer is not touched by any slice here |
| Instinct floor before the core | A departure from core-first sequencing, taken deliberately |
| Brain and body are separate trees | Layout below; the resolver is body and survives the rewrite |
| One obstacle resolver, not a fifth `PathFlags` bit | Cost and attempt colocate in one file |
| Archetype roots are order-gateable from day one | Instinct branches at the bottom, order-gated branches above |
| Blackboard keys become a validated type | Typos fail at prototype load with file and line |
| Our operators must not override `Plan()` | They satisfy the rewrite's purity gate today |
| A stimulus is a record, not a flag | Position, kind, strength, and timestamp, with decay |
| The migration unit is the archetype root compound | If an archetype has a folder under `_Triad/AI/`, it has migrated |

### Open

- Whether behavior integration tests ship in the pull requests or stay untracked, which is the current house pattern.
- Slice ordering: doors, then authoring, then patrol, against doing behavior first and authoring second.
- Which archetypes migrate first. The VGRoid asteroid table (`MobGoliath` at weight 65, `MobHivelord` at 35) is the obvious candidate because neither sets any `Nav` key today.

## The resolver

The single architectural change. Each capability declares both answers in one class, and the two callers ask it rather than reimplementing it.

```mermaid
flowchart LR
    PF[PathfindingSystem<br/>GetTileCost] -->|flags only| R[ObstacleResolver]
    ST[NPCSteeringSystem<br/>TryHandleFlags] -->|real entities| R
    R --> H1[Door handler]
    R --> H2[Climb handler]
    R --> H3[Smash handler]
```

> **Important:** this cannot be compiler-enforced. The cost side runs on a path job that sees only breadcrumb flags, while the attempt side runs on the main thread with real entities, so a resolver cannot make the two agree by construction. What it does is put both answers in one file, so drift is visible at review instead of invisible until a goliath is standing in a doorway. Closing the gap properly needs the snapshot model, which is the rewrite's job.

## Layout

The dividing line is brain against body. The rewrite layout lists `Actuation/` as adapters onto mob steering, which puts mob steering itself permanently outside `_Triad/AI/`.

| Concern | Path | Why there |
|---|---|---|
| Typed keys | `Content.Server/_Triad/AI/Core/` | The first real `Core/` file, backed by the old dictionary |
| Sensors | `Content.Server/_Triad/AI/Sensors/` | Main-thread gather is what a sensor is in this model |
| Operators | `Content.Server/_Triad/AI/Behaviors/Movement/` | These are the files that stay after migration |
| Trace extension | `Content.Server/_Triad/AI/Debug/` | Ships with the first slice, not last |
| Stimulus record and event | `Content.Shared/_Triad/AI/` | Raised from shared-side sites |
| Obstacle resolver | `Content.Server/_Triad/NPC/Steering/` | Body, shared by both planners |
| Instinct compounds | `Resources/Prototypes/_Triad/AI/Instinct/` | Shared across archetypes |
| Archetype roots | `Resources/Prototypes/_Triad/AI/<archetype>/` | One folder per migrated brain |

Fork-namespaced operators resolve from YAML by type name, not by folder: `_Mono`'s `ShipMoveToOperator` lives in `Content.Server._Mono.NPC.HTN` and is referenced as `!type:ShipMoveToOperator` from `Resources/Prototypes/_Mono/NPCs/Shuttle/shuttle.yml`. Ours behave identically.

> **Note:** for a while `_Triad/AI/` will hold brain code driven by the inherited planner. That is what the rewrite already prescribes, since the new core coexists beside upstream HTN at the `NPCSystem.Update` seam. The folders describe what the code is, not which planner is currently driving it.

## Slices

| Slice | Brain | Body |
|---|---|---|
| Doors | none | resolver plus inline upstream edits |
| Authoring | key type, operator base, trace extension, example archetype | none |
| Patrol | operator, instinct compound, first archetype root | none |
| Body discovery | sensor and query, instinct compound | none |
| Stimulus and search | record, event, sensor, keys | noise raise sites |

The doors slice creates no brain files at all, which is the sanity check on the dividing line: that fix would still be needed if the rewrite never happened.

Per-archetype migration is what buys the rewrite's stated authoring goal of adding a behavior without touching existing files. Attaching a behavior to an unmigrated brain is always an upstream YAML edit. Once an archetype's root lives in our tree, adding a behavior to it touches only our files, one archetype at a time.

## Rejected

**A fifth `PathFlags` bit for bump-open.** Killed by the divergence above: with cost and attempt already two copies of one table, a fifth flag is a fifth place for them to disagree. The resolver costs more and removes the class of bug rather than adding to it.

**Building the stimulus as a local blackboard flag.** Killed by the tier design's telemetry decision. An `AlertLevel` boolean produces the same visible behavior for the same effort and produces none of the substrate the squad tier needs, and the squad tier has no other sensory input.

**Keeping `Content.Server/_Triad/AI/` empty until the core exists.** Killed by churn: the operators, sensors, and compounds written here are exactly the files that live there after migration. Any other home is a move later for no gain.

**Leaving upstream's `PickPathfindPointOperator` live in `Operators/Test/` beside ours.** Killed by the authoring goal. It picks a marker at random, its `NPCPathfindPointComponent` has its only field commented out, and leaving both live means a contributor picks the wrong one. It gets commented out with a `// Triad:` marker pointing at the replacement, per the fork's no-deletion rule.

## Verification status

**Verified against `origin/main` @ `26b590699d`.** The two divergent obstacle tables and their differing predicates. The `Continuing` retry loop and the absence of any attempt counter. `GetStatus(null)` returning `Invalid`. `PathFlags.Access` being declared but never set by `GetFlags`. The `PathfindingBreadcrumbFlag.Access` breadcrumb being set for the presence of an `AccessReaderComponent` with no check on `Enabled` or on empty `AccessLists`, against `AccessReaderSystem` returning allowed in both cases. `Firelock` composing `AccessReader` with `access: [[Maintenance]]`. `TryPry` resolving `PryingComponent` from its `tool` argument, which the steering call site passes as the NPC itself. `MobGoliath` carrying an `HTN` component with no `Nav` keys and no `PryingComponent`. Every key-typed operator field being a raw `string`. The debug trace carrying the branch traversal record and task tree only.

**Reasoned, unmeasured.** That patrol and search will raise per-mob repath and line-of-sight load materially at POI scale. That the per-door-cycle navmesh chunk rebuild becomes significant once more mobs route through doors; the cost is acknowledged in a standing comment in `PathfindingSystem.Grid.cs` but has never been profiled.

**Not measured at all.** Everything about the resolver's cost against the current inline branches.

## Open questions

- Does the instinct floor make a better Phase 1 spike subject than the ship archetypes? Patrolling and searching mobs stress gather-phase line of sight continuously, which is the spike's make-or-break question, and idle mobs do not.
- What decay curve a stimulus record should use, and whether decay is per-kind.
- Whether alert state is a scalar or a small enumerated ladder, given that soft orders must gate above it without overriding it.

## Upstream surface

What this touches that we do not own, and what a future merge will fight.

| File | Change |
|---|---|
| `Content.Server/NPC/Systems/NPCSteeringSystem.Obstacles.cs` | `TryHandleFlags` delegates to the resolver |
| `Content.Server/NPC/Components/NPCSteeringComponent.cs` | attempt counter field |
| `Content.Server/NPC/Pathfinding/PathfindingSystem.Common.cs` | `GetTileCost` asks the resolver |
| `Content.Server/NPC/Pathfinding/PathfindingSystem.Grid.cs` | breadcrumb flag set |
| `Content.Server/NPC/Pathfinding/PathFlags.cs` | new bit |
| `Content.Shared/NPC/PathfindingBreadcrumb.cs` | new bit |
| `Content.Server/NPC/HTN/HTNSystem.cs` | trace carries precondition results and key values |
| `Content.Server/NPC/HTN/PrimitiveTasks/Operators/Test/PickPathfindPointOperator.cs` | commented out, superseded |
| `Resources/Prototypes/NPCs/`, `_NF/`, `_Mono/` mob files | one-line `rootTask` repoint per migrated archetype |
| gun, explosion, prying, and glass-break sites | raise the stimulus event |

Every edit carries a `// Triad:` or `# Triad:` marker, and upstream code is commented out rather than deleted, so a future merge surfaces a conflict rather than silently dropping our change.
