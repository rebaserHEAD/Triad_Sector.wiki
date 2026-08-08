**Status:** committed
**Verified:** 2026-08-08 against `origin/main` @ `ec7d1b0096`
**Scope:** the mob body: context steering, pathfinding, melee and ranged combat, the supporting behavior components, and the roster of mob brains. The planner driving it is on [NPC AI HTN Core](NPC-AI-HTN-Core); ship brains are on [NPC AI Ship Drones](NPC-AI-Ship-Drones).

The mob body is what runs when an HTN plan reaches a `MoveToOperator`, a `MeleeOperator`, or a `GunOperator`. It is entirely upstream Wizden code with a handful of Monolith and Frontier edits, and it is the layer the whole HTN design was originally built around.

## The seam

An operator does not move anything. `MoveToOperator.Startup` registers an `NPCSteeringComponent` on the NPC with a destination, and then `Update` polls that component's `Status` every brain tick, translating `InRange` into `Finished` and `NoPath` into `Failed`. `NPCSteeringSystem` is what actually produces movement, once per frame, for every NPC carrying both `ActiveNPCComponent` and `NPCSteeringComponent`.

Combat works the same way. `MeleeOperator` and `GunOperator` add `NPCMeleeCombatComponent` or `NPCRangedCombatComponent` and read a `CombatStatus` back off them; `NPCCombatSystem` swings and shoots.

## Context steering

`NPCSteeringSystem` uses context steering rather than a direct move vector. Every NPC keeps two arrays of `InterestDirections` (12) slots, one **interest** map and one **danger** map, each covering 30 degrees.

Per frame, per steering NPC:

1. clear the danger points, raise `NPCSteeringEvent` so other systems (notably `NPCJukeSystem`) can write interest before seeking
2. `TrySeek` fills interest toward the next path node, unless the event cleared `CanSeek`
3. `CollisionAvoidance` writes danger for static obstacles such as walls
4. `Separation` writes danger for other mobs
5. `Blend` mixes this frame's maps with the previous frame's, which is the anti-twitch damper
6. pick the slot with the highest `interest - danger`, clamped to 0 to 1, and emit that direction as sprint input

`forceSteer` is the short-circuit: when nothing has changed, the last direction is reused rather than recomputed.

The whole sweep runs inside a `Parallel.For` whose `MaxDegreeOfParallelism` is pinned to **1**, with the comment "Dependency issues across threads." It is a parallel loop that does not run in parallel.

| Knob | Default | Effect |
|---|---|---|
| `Radius` | 0.35 | agent radius for avoidance and separation |
| `Range` | 0.2 | arrival distance |
| `RepathRange` | 1.5 | how far the last path node may be before re-pathing |
| `StuckDistance` | 1 | anti-stuck displacement threshold, a constant |
| `FailedPathLimit` | 3 | consecutive path failures before the status latches to `NoPath` |
| `ArriveOnLineOfSight` | `false` | count as arrived once the target is visible |
| `LineOfSightTimeRequired` | 0.5 | how long that sight must hold |
| `InRangeMaxSpeed` | `null` | Mono: also require this speed before arriving |
| `DirectMove` | `false` | Mono: skip pathfinding, beeline the target |

`AntiStuck` is a public field on the system, defaulting true, that re-paths an NPC that has not moved `StuckDistance` in a while.

> **Note:** `RequestPath` short-circuits entirely when the target is within `RepathRange`, or when the target polygon exists and the target is unobstructed within 30 m. Mobs beeline when close, which is both cheaper and looks better than stutter-stepping along path nodes.

## Pathfinding

`PathfindingSystem` maintains a navigation graph of polygons per grid and answers path requests against it. Its own file comment explains the choice: grid-based hierarchical pathfinding cannot express diagonal walls and thindows, and Recast was judged overkill.

Requests are queued and drained in `Update`: at most `PathTickLimit` (256) per tick, time-sliced against a `PathTime` budget of 3 ms, fanned out through `IParallelManager` at the engine's full parallel width. Graph maintenance is the larger half of the system's cost; the comment in `PathfindingSystem.cs` puts it at roughly 90 percent.

The algorithm files are split by role: `AStar`, `BFS`, `Breadth`, `Distance`, `Simple`, `Grid` (the graph itself), `Splines` and `Widen` (path smoothing), `Helper`, and `Common`.

What an NPC is allowed to path through comes from four blackboard booleans, read by `PathfindingSystem.GetFlags`:

| Blackboard key | `PathFlags` | Meaning |
|---|---|---|
| `NavPry` | `Prying` | may pry airlocks |
| `NavSmash` | `Smashing` | may break walls and obstacles |
| `NavClimb` | `Climbing` | may climb tables and railings |
| `NavInteract` | `Interact` | may click doors open |

`PathFlags.Access` is declared but never set by `GetFlags`, so access-gated pathing is not currently reachable from YAML.

These keys are the main per-mob authoring lever. A carp sets `NavSmash: true` and nothing else; a xeno sets all four.

## Combat

`NPCCombatSystem` is split into `Melee` and `Ranged` partials, each with its own component, update, and status enum.

**Melee.** `NPCMeleeCombatComponent` carries the target, a `CombatStatus`, and a `MissChance` seeded from the `MeleeMissChance` blackboard default (0.3). The system swings when in range and reports back through the status.

**Ranged.** `NPCRangedCombatComponent` is mostly there to make turrets behave:

| Field | Default | Effect |
|---|---|---|
| `RotationSpeed` | `null` | null turns instantly; set from the `RotateSpeed` blackboard key |
| `AccuracyThreshold` | 30 degrees | how far off-aim the NPC will still fire |
| `ShootDelay` | 0.2 | pause after the target enters line of sight before firing |
| `ShotsThreshold` | 2 | Mono: seconds of fire it will spend destroying an obstacle in the way |
| `SoundTargetInLOS` | `null` | played when the target comes into sight; set per prototype |
| `ObstructedMask` / `BulletMask` | from the gun | Mono: separate collision groups for the sight check and for what a bullet ignores |

`CombatStatus` has six values (`Normal`, `NotInSight`, `TargetUnreachable`, `TargetOutOfRange`, `NoWeapon`, `Unspecified`) and is how the operator learns why it cannot attack.

The Mono `ShotsThreshold` and mask split are what let a turret decide that a window between it and its target is worth shooting through, which is the same call `GunTargetGoodCon` makes at query time via `NPCCombatSystem.InRangeGoodTarget`.

## Supporting systems

| System | Trigger | Effect |
|---|---|---|
| `NPCJukeSystem` | `NPCSteeringEvent` | writes interest for evasive movement. `Away` moves directly away from a melee target; `AdjacentTile` picks a random free neighbor tile, holds it for `jukeDuration` (0.5 s), and clears `CanSeek` so seeking does not fight it |
| `NPCRetaliationSystem` | `DamageChangedEvent`, `DisarmedEvent` | aggros the attacker through a faction exception, with optional `attackMemoryLength` expiry. See [NPC AI Factions](NPC-AI-Factions) |
| `NPCImprintingOnSpawnBehaviourSystem` | `MapInit` | marks nearby whitelist matches as ignored, optionally sets `FollowTarget` |
| `NPCUseActionOnTargetSystem` | per tick | reads `targetKey` off the blackboard and fires an entity-world-target action at it; this is how tentacle-style attacks work without an operator |
| `NPCPerceptionSystem` | per tick | despite the name, only ages `NPCRecentlyInjectedComponent` timers. There is no perception system; sight is checked inline by considerations and preconditions |
| `HostileNPCDeletionSystem` | `ComponentStartup`, `EntParentChangedMessage` on `ActiveNPCComponent` | Frontier: gibs any NPC hostile to `NanoTrasen` that lands on a grid with `ProtectedGridComponent.KillHostileMobs` |

## The mob brain roster

113 entity prototypes declare an `HTN` component with a root task. Most route into a small set of shared compounds:

| Root compound | Shape | Typical users |
|---|---|---|
| `SimpleHostileCompound` | melee, else idle | carps, spiders, animals, most hostile mobs |
| `SimpleRangedHostileCompound` | innate ranged, else melee, else idle | hivelord, watchers, behonker, spitters |
| `SimpleHumanoidHostileCompound` | ranged with weapon pickup, else melee, else idle | salvagers, pirates, syndicate footsoldiers |
| `IdleCompound` | wander only | shadows, argocyte barriers, basic space mobs |
| `MouseCompound` | food and drink seeking, `constantlyReplan: false` | mice, cockroaches, snails |
| `RuminantCompound` / `RuminantHostileCompound` | grazing, optionally hostile | cows, crabs, pigs, goats, foxes |
| `TurretCompound` / `EnergyTurretCompound` / `StunTurretCompound` | acquire in line of sight, fire, else idle-spin | every turret |
| `XenoCompound` | full navigation flags plus melee | xenos, dragons, Frontier argocytes |
| `ChimeraHostileCompound` | Mono chimera behavior | letoferol variants |
| `MedibotCompound`, `CleanbotCompound`, `FirebotCompound`, `HonkbotCompound` | job bots | silicons |
| `GoliathCompound`, `DragonCarpCompound`, `KillerTomatoCompound`, `GlockroachCompound`, `RatServantCompound` | one-off behaviors | named mobs |
| `DebugCounterCompound` and friends | math-operator test domains | `Resources/Prototypes/NPCs/debug.yml` |

The composition pattern is uniform: a root compound lists fallback branches in priority order, each delegating to a sub-compound, and the last branch is always idle. That last branch is why a mob with no target wanders instead of freezing, and it is precisely what the ship compounds lack.

> **Important:** `constantlyReplan: false` appears on `MobMouse`, `MobCockroach`, `MobSnail`, and `MobGoliath`. Those brains plan once and run the plan to completion, which also means their `UtilityService` entries never fire, because services only run when a planning job is discarded in favor of the current plan.

## Where the code lives

| Concern | Path |
|---|---|
| Context steering | `Content.Server/NPC/Systems/NPCSteeringSystem.cs`, `.Context.cs`, `.Obstacles.cs` |
| Steering component and status | `Content.Server/NPC/Components/NPCSteeringComponent.cs` |
| Interest direction count | `Content.Shared/NPC/SharedNPCSteeringSystem.cs` |
| Pathfinding | `Content.Server/NPC/Pathfinding/` |
| Path flags | `Content.Server/NPC/Pathfinding/PathFlags.cs` |
| Combat | `Content.Server/NPC/Systems/NPCCombatSystem.cs`, `.Melee.cs`, `.Ranged.cs` |
| Combat components | `Content.Server/NPC/Components/NPCMeleeCombatComponent.cs`, `NPCRangedCombatComponent.cs` |
| Movement and combat operators | `Content.Server/NPC/HTN/PrimitiveTasks/Operators/MoveToOperator.cs`, `Operators/Combat/` |
| Juke | `Content.Server/NPC/Systems/NPCJukeSystem.cs`, `Components/NPCJukeComponent.cs` |
| Retaliation, imprinting, actions | `Content.Server/NPC/Systems/NPCRetaliationSystem.cs`, `NPCImprintingOnSpawnBehaviourSystem.cs`, `NPCUseActionOnTargetSystem.cs` |
| Protected-grid deletion | `Content.Server/_NF/NPC/Systems/HostileNPCDeletionSystem.cs` |
| Mob compounds | `Resources/Prototypes/NPCs/` |
| Mob brain entities | `Resources/Prototypes/Entities/Mobs/NPCs/`, plus the fork trees under `_NF/`, `_Mono/`, `_Goobstation/`, `Nyanotrasen/` |
