**Status:** committed
**Verified:** 2026-08-08 against `origin/main` @ `ec7d1b0096`
**Scope:** the planner and its runtime: blackboard, prototype shapes, the plan cycle, the update loop, sleep and wake, throttles, and the debug surface. Target selection is on [NPC AI Utility Queries](NPC-AI-Utility-Queries); the systems operators drive are on [NPC AI Mob Behavior](NPC-AI-Mob-Behavior) and [NPC AI Ship Drones](NPC-AI-Ship-Drones).

Every NPC in the fork is an entity with an `HTN` component. The component names one root compound task and carries one blackboard. Everything else on this page is what happens between those two facts. Start at [NPC AI](NPC-AI) for the shape of the whole stack.

## The blackboard

`NPCBlackboard` is a `Dictionary<string, object>` with string keys, unchecked casts on read, and a `ReadOnly` flag the planner sets while decomposing. It is declared in `Content.Server/NPC/NPCBlackboard.cs`.

Reads fall through three tiers in order:

1. the NPC's own dictionary
2. **entity defaults**, computed live from the world by `TryGetEntityDefault`
3. **global defaults**, a static table shared by every NPC in the game

Tier 2 is the one to know about. These six keys have no stored value; asking for them runs code against the live world.

| Key | Resolves to |
|---|---|
| `Access` | `AccessReaderSystem.FindAccessTags(Owner)` |
| `ActiveHand` | the owner's active `Hand` |
| `ActiveHandFree` | whether that hand is empty |
| `CanMove` | `ActionBlockerSystem.CanMove(Owner)` |
| `FreeHands` | ids of the owner's empty hands |
| `Inventory` | identical body to `FreeHands`, which is a known copy-paste bug |
| `OwnerCoordinates` | the owner's `TransformComponent.Coordinates` |

Tier 3 is `BlackboardDefaults`, a static dictionary applying to every NPC unless overridden per prototype:

| Key | Default | Key | Default |
|---|---|---|---|
| `BufferRange` | 10 | `MeleeRange` | 1 |
| `FollowCloseRange` | 3 | `MinimumIdleTime` | 2 |
| `FollowRange` | 7 | `MovementRangeClose` | 0.2 |
| `IdleRange` | 7 | `MovementRange` | 1.5 |
| `InteractRange` | `SharedInteractionSystem.InteractionRange` | `RangedRange` | 10 |
| `MaximumIdleTime` | 7 | `RotateSpeed` | `float.MaxValue` |
| `MedibotInjectRange` | 4 | `VisionRadius` | 10 |
| `MeleeMissChance` | 0.3 | `AggroVisionRadius` | 10 |

Per-prototype overrides go in the component's `blackboard:` mapping, which is how `MobGoliath` gets `VisionRadius: 6` and `AggroVisionRadius: 10`.

`GetVisionRadiusKey` swaps between the two vision keys based on whether a `Target` key exists, so an NPC that has acquired something sees further than one that has not.

`Owner` is set in `OnNPCStartup` on `ComponentStartup`, not on `MapInit`. That is a Triad port of Wizden #40244: components on pre-mapinit maps such as the shipyard hold are live and can be woken before `MapInit` fires, and every operator assumes `Owner` is present.

> **Important:** there is no type safety and no way to find a key's readers or writers except a text search for the string. Key names are also inconsistent by convention: `ShipMoveToOperator` defaults to `ShipTargetCoordinates` but every authored ship compound overrides it to `TargetCoordinates`, and autopilot overrides it again to `Target`.

## Prototype shapes

Four YAML-facing types make up a domain.

`htnCompound` (`HTNCompoundPrototype`) is the unit a root task names. It holds `branches`, an ordered list; earlier branches are higher priority. `allowRecursion` (default `false`) excludes it from the `CompoundRecursion` integration test.

`HTNBranch` (an entry under `branches`) holds optional `preconditions` and a required `tasks` list. A branch is selected only if every precondition passes.

`HTNCompoundTask` names another compound by id, which is how domains nest.

`HTNPrimitiveTask` is the leaf. It carries:

| Field | Default | Meaning |
|---|---|---|
| `operator` | required | the C# that runs |
| `preconditions` | empty | checked during planning, before the operator's `Plan` |
| `services` | empty | `UtilityService` entries that refresh keys during execution |
| `applyEffectsOnStartup` | `true` | re-apply the operator's planning effects when the task starts, so expensive planning work such as a pathfind is not repeated |

Every task inherits `maximumTasks` (default 1000) from `HTNTask`. Exceeding it throws, which is the guard against a badly written recursive compound.

There are 89 `htnCompound` prototypes in the tree.

## Operators

An operator is a `[DataDefinition]` class deriving from `HTNOperator`, with five hooks:

| Hook | When | Notes |
|---|---|---|
| `Initialize(sysManager)` | once per prototype reload | injects dependencies; the only place to resolve systems |
| `Plan(blackboard, token)` | during planning | returns `(Valid, Effects)`; returning `false` fails the branch |
| `Startup(blackboard)` | first execution frame of the task | where ship operators copy their fields onto the runtime component |
| `Update(blackboard, frameTime)` | every brain update | returns `Continuing`, `Finished`, or `Failed` |
| `TaskShutdown` / `PlanShutdown` | on task or plan teardown | |

An operator may additionally implement `IHtnConditionalShutdown`, which adds a `ShutdownState` flag (`TaskFinished`, `PlanFinished`, or both) and a `ConditionalShutdown` callback. `PlanFinished` is the "keep running in the background" mode: the task reports `Finished` immediately so the plan advances, while its runtime component keeps driving. Every ship attack compound uses this so movement continues while the gun task runs.

There are 33 operator implementations. 31 are upstream (`Content.Server/NPC/HTN/PrimitiveTasks/Operators/`), grouped into combat, interactions, math, and specific; 2 are the Mono ship operators.

> **Note:** operator instances are owned by the prototype, not the NPC. One instance serves every NPC running that compound, so any field on an operator is shared mutable state. `ShipMoveToOperator._raisedEvent` and `ShipFireGunsOperator.wasTarget` are both this pattern and both misbehave with more than one NPC on the same compound.

## Preconditions

A precondition is a `HTNPrecondition` subclass with one method, `IsMet(blackboard)`. There are 22 implementations: 21 upstream and one Mono (`KeyEqualsPrecondition`, which compares a string key and is what the player drone console branches on).

They fall into three families:

- **key predicates**: `KeyExistsPrecondition`, `KeyNotExistsPrecondition`, `KeyEqualsPrecondition`, and the four under `Math/` (`KeyBoolEquals`, `KeyFloatEquals`, `KeyFloatGreater`, `KeyFloatLess`)
- **world predicates**: `TargetInLOSPrecondition`, `TargetInRangePrecondition`, `CoordinatesInRangePrecondition` and its inverse, `GunAmmoPrecondition`
- **owner state**: `BuckledPrecondition`, `PulledPrecondition`, `HandcuffedPrecondition`, `InContainerPrecondition`, `HungryPrecondition`, `ThirstyPrecondition`, `HasOrdersPrecondition`, and the three `ActiveHand*` variants

The world and owner families read live state during planning, which is the other half of why planning cannot leave the main thread.

## The plan cycle

```mermaid
sequenceDiagram
    participant U as NPCSystem.Update
    participant H as HTNSystem.UpdateNPC
    participant Q as JobQueue(0.004)
    participant J as HTNPlanJob
    U->>H: once per tick, budget npc.max_updates
    H->>Q: Process() time-sliced jobs
    H->>H: PlanAccumulator -= frameTime
    Note over H: at <= 0, and (ConstantlyReplan or no plan)
    H->>J: RequestPlan, blackboard.ShallowClone()
    J-->>H: HTNPlan or null
    H->>H: compare branch traversal records
    H->>H: adopt plan, or keep old and set CheckServices
    H->>H: run current operator until it Continues
```

**Requesting.** `RequestPlan` resets `PlanAccumulator` to `PlanCooldown` (default 0.45 s), shallow-clones the blackboard, and enqueues an `HTNPlanJob` with a 0.02 s per-job slice into a shared `JobQueue(0.004)`. The queue name is misleading: this is main-thread time-slicing, not a worker thread.

**Decomposing.** `HTNPlanJob.Process` walks the tree with an explicit `Queue<HTNTask>` and a `Stack<DecompositionState>`:

- a compound task calls `TryFindSatisfiedMethod`, which scans branches from the current index up and enqueues the first whose preconditions all pass
- taking a branch pushes a decomposition state holding a **shallow clone of the whole blackboard**, so the search can roll back
- a primitive task runs its preconditions and then `Operator.Plan`; on success its effects are written to the blackboard so later tasks in the same plan see them
- any failure calls `RestoreTolastDecomposedTask`, which pops the last state, restores the blackboard, trims the plan back, and advances that compound's branch index by one so the next attempt tries the next branch
- a plan with zero primitive tasks returns `null`

The comment where the early-out belongs is still a `TODO`. There is no cull against the existing plan during the search, so a domain re-decomposes fully every cycle.

**Adopting.** When a job finishes, `HTNSystem.UpdateNPC` compares the new plan's branch traversal record against the current one, element by element. The new plan wins at the first index where the old record's value is *higher*, meaning the old plan sits on a lower-priority branch there. Otherwise the old plan is kept and `CheckServices` is set to `true`, which is how services get their chance to refresh keys without a replan.

**Running.** `HTNSystem.Update` loops the current operator until it returns `Continuing`:

- `Failed` tears the task and the plan down
- `Finished` shuts the task down, advances the index, fires `ConditionalShutdown` for `TaskFinished` operators, and starts the next task
- running off the end of the task list ends the plan

`StartupTask` re-applies the operator's planning effects if `applyEffectsOnStartup` is set.

## Services

A `UtilityService` on a primitive task refreshes a blackboard key without replanning. On any update where `CheckServices` is true, each service runs its `UtilityQueryPrototype`, takes the highest-scoring entity, writes it to `key`, and if `coordinatesKey` is set writes `new EntityCoordinates(result, Vector2.Zero)` there too. The coordinates field is a Mono addition and is what makes ship targets track a moving hull.

| Field | Default | Notes |
|---|---|---|
| `id` | required | intended as a cooldown identifier |
| `proto` | required | the utility query to run |
| `key` | required | blackboard key for the winning entity |
| `coordinatesKey` | `null` | Mono: also write coordinates anchored to that entity |
| `minCooldown` | 0.25 | **dead**, nothing reads it |
| `maxCooldown` | 0.60 | **dead**, nothing reads it |

> **Important:** `CheckServices` is only set when a finished planning job is discarded in favor of the current plan. Services therefore fire at planning cadence, roughly once per `planCooldown`, and only on brains with `constantlyReplan: true`. The `minCooldown` and `maxCooldown` fields look like the pacing knob and are not; a reference search finds them only in serializer-generated code.

## Update loop, sleep, and wake

`NPCSystem.Update` runs once per tick and does three things: the periodic player-distance sweep, `HTNSystem.UpdateNPC`, and a Prometheus gauge (`npc_active_count`).

`UpdateNPC` iterates `ActiveNPCComponent` + `HTNComponent`, skipping ahead by a persisted `_count` so a budget-truncated tick resumes where it stopped rather than restarting at the head. It stops after `npc.max_updates` entries.

Only entities carrying `ActiveNPCComponent` update. Adding and removing it is the whole of wake and sleep:

| Trigger | Effect |
|---|---|
| `MapInitEvent` | wake |
| `MobStateChangedEvent` to `Alive` | wake |
| `MobStateChangedEvent` to `Critical` or `Dead` | sleep |
| `PlayerAttachedEvent` | sleep, a player is driving now |
| `PlayerDetachedEvent` | wake, unless incapacitated or still minded |
| `ComponentShutdown` | sleep |
| player-distance sweep | wake or sleep |

`SleepNPC` shuts the current task and plan down and removes `ActiveNPCComponent`. It does **not** touch any runtime body component, which is the leak `ShipNpcSleepSystem` exists to close (see [NPC AI Ship Drones](NPC-AI-Ship-Drones)).

The player-distance sweep is a Monolith addition, gated on `npc.pause_when_no_players_in_range` (default `true`) and running every 2.0 s (`PlayerDistanceCheckInterval`, a private constant). For every HTN entity it skips anything pre-mapinit, player-controlled, minded, or incapacitated, then wakes or sleeps based on whether any live non-ghost player is within `npc.player_pause_distance` (default 32) or the per-entity `sleepPlayerCheckRangeOverride`. The sweep enumerates every player for every NPC, with no caching.

`sleepMaxGridSpeed`, also Monolith, forces an NPC awake if its grid is moving faster than the given value. It is set nowhere in the current tree; the one use (`NpcStationAiRammer`) is commented out because an always-moving rammer never slept, and would self-pilot into the core.

## Failure containment

If a planning job throws, upstream logs `Fatal`, sleeps the NPC, strips its brain, and then **rethrows into the system update**, which aborts every remaining NPC's update that frame.

Triad quarantines instead (`// Triad:` block in `HTNSystem.UpdateNPC`, PR #330): log an error naming the entity and its root task, sleep it, `RemComp<HTNComponent>`, `DebugTools.Assert(false, ...)` so development builds still crash loudly, then `continue`. One malformed domain costs one NPC.

## Configuration

| CVar | Default | Effect |
|---|---|---|
| `npc.enabled` | `true` | master switch for both the HTN loop and mob steering |
| `npc.max_updates` | 256 | HTN brains updated per tick; Frontier raised this from 128 |
| `npc.pathfinding` | `true` | mob pathfinding, debug switch |
| `npc.pause_when_no_players_in_range` | `true` | Mono: run the distance sweep |
| `npc.player_pause_distance` | 32 | Mono: sweep radius when no per-entity override is set |
| `npc.movement_check_player_distances` | `false` | Mono: makes `MoveToOperator` fail planning if the nearest player is over 2000 away |

Per-entity overrides on `HTNComponent`:

| Field | Default | Effect |
|---|---|---|
| `rootTask` | required | the compound to plan from |
| `blackboard` | empty | starting key values |
| `planCooldown` | 0.45 | seconds between planning attempts |
| `constantlyReplan` | `true` | keep replanning while a plan is running |
| `checkServices` | `true` | initial service check state |
| `enabled` | `true` | `SetHTNEnabled` toggles this at runtime |
| `sleepPlayerCheckRangeOverride` | `null` | Mono: per-entity sweep radius |
| `sleepMaxGridSpeed` | `null` | Mono: never sleep above this grid speed |

## Debug surface

| Tool | Access | What it gives |
|---|---|---|
| `npc` | `AdminFlags.Debug` | opens the NPC EUI, an overlay of live brains |
| `npcdomain <compound>` | `AdminFlags.Debug` | prints the fully expanded domain tree for a compound |
| `addnpc <netEntity> <rootTask>` | `AdminFlags.Fun` | attaches an `HTN` component at runtime |
| plan trace | admin with `Debug`, via `RequestHTNMessage` | per-NPC branch traversal record plus the annotated task tree, pushed as `HTNMessage` |
| ViewVariables | any admin | `HTNComponent.Plan`, `PlanAccumulator`, `Planning`, and the whole blackboard |

Prototype reloads re-run `OnLoad`, which cancels every in-flight planning job, tears down current plans, and re-initializes every operator and precondition. Domains are therefore hot-reloadable.

## Where the code lives

| Concern | Path |
|---|---|
| Blackboard | `Content.Server/NPC/NPCBlackboard.cs` |
| Blackboard serializer | `Content.Server/NPC/NPCBlackboardSerializer.cs` |
| Component | `Content.Server/NPC/HTN/HTNComponent.cs` |
| Prototype and task types | `Content.Server/NPC/HTN/HTNCompoundPrototype.cs`, `HTNBranch.cs`, `HTNTask.cs`, `HTNCompoundTask.cs`, `PrimitiveTasks/HTNPrimitiveTask.cs` |
| Planner | `Content.Server/NPC/HTN/HTNPlanJob.cs`, `HTNPlan.cs` |
| Runtime and quarantine | `Content.Server/NPC/HTN/HTNSystem.cs` |
| Operator base and conditional shutdown | `Content.Server/NPC/HTN/PrimitiveTasks/HTNOperator.cs`, `HTN/IHtnConditionalShutdown.cs`, `HTN/HTNPlanState.cs` |
| Operators | `Content.Server/NPC/HTN/PrimitiveTasks/Operators/`, `Content.Server/_Mono/NPC/HTN/Operators/` |
| Preconditions | `Content.Server/NPC/HTN/Preconditions/`, `Content.Server/_Mono/NPC/HTN/Preconditions/` |
| Update loop, sleep and wake | `Content.Server/NPC/Systems/NPCSystem.cs`, `Systems/NPCSystem.Blackboard.cs` |
| Active marker | `Content.Shared/NPC/ActiveNPCComponent.cs` |
| Service definition | `Content.Server/NPC/Queries/UtilityService.cs` |
| CVars | `Content.Shared/CCVar/CCVars.NPC.cs` |
| Commands and EUI | `Content.Server/NPC/Commands/`, `Content.Server/NPC/UI/NPCEui.cs` |
| Client debug overlay | `Content.Client/NPC/HTN/HTNSystem.cs` |
| Mob compounds | `Resources/Prototypes/NPCs/` |
