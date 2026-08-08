**Status:** committed
**Verified:** 2026-08-08 against `origin/main` @ `ec7d1b0096`

To give something new a behavior, you write a compound task in YAML, point an entity's `HTN` component at it, and reuse existing operators. Writing C# is the exception, not the rule.

This guide covers the two shapes that come up: a mob behavior and a ship or drone behavior. For what any given field does, see [NPC AI HTN Core](NPC-AI-HTN-Core), [NPC AI Utility Queries](NPC-AI-Utility-Queries), and [NPC AI Ship Drones](NPC-AI-Ship-Drones).

## Before you start

Check whether an existing compound already does it. There are 89 `htnCompound` prototypes; most new mobs need no new domain at all, only a root task and some blackboard values:

```yaml
- type: entity
  id: MobYourThing
  parent: SimpleMobBase
  components:
  - type: HTN
    rootTask:
      task: SimpleHostileCompound
    blackboard:
      VisionRadius: 6
      AggroVisionRadius: 12
      NavSmash: true
```

That is the whole of most mob authoring. Read on only if the behavior genuinely does not exist yet.

## Writing a compound

A compound is a priority-ordered list of branches. The planner takes the **first** branch whose preconditions all pass, so put the most specific behavior first and a fallback last.

```yaml
- type: htnCompound
  id: YourThingCompound
  branches:
  # highest priority: we have a target, fight
  - preconditions:
    - !type:KeyExistsPrecondition
      key: Target
    tasks:
    - !type:HTNCompoundTask
      task: MeleeAttackTargetCompound
  # fallback: wander
  - tasks:
    - !type:HTNCompoundTask
      task: IdleCompound
```

Branch selection happens once per plan, at planning time. If you need a condition re-checked while the plan runs, it has to live inside an operator's `Update` instead. That is why the ship operators carry `requireAnchored` and `requirePowered` fields rather than using preconditions.

Tasks inside a branch run in sequence. A primitive task carries one operator; a compound task nests another compound.

> **Important:** a compound that can reach itself will blow the `maximumTasks` budget (1000) and throw during planning, which on this fork quarantines the NPC rather than taking the frame down. The `CompoundRecursion` integration test catches this; set `allowRecursion: true` only if you genuinely need it and know why.

## Adding a target source

To pick something from the world, add a `utilityQuery` and drive it with `UtilityOperator`:

```yaml
- type: utilityQuery
  id: NearbyYourTargets
  query:
  - !type:NearbyHostilesQuery
  considerations:
  - !type:TargetIsAliveCon
    curve: !type:BoolCurve
  - !type:TargetDistanceCon
    curve: !type:PresetCurve
      preset: TargetDistance
  - !type:TargetInLOSOrCurrentCon
    curve: !type:BoolCurve
```

Then, as the first task of your branch:

```yaml
- !type:HTNPrimitiveTask
  operator: !type:UtilityOperator
    proto: NearbyYourTargets
```

This writes `Target` and `TargetCoordinates` as plan effects. A later branch can then gate on `KeyExistsPrecondition`.

Three things to get right:

- **Order the `query` list.** Filters remove from what is already gathered, so a filter listed before its gatherer does nothing.
- **Cheap considerations first.** Scoring early-outs once a candidate falls below the running best, so listing `TargetInLOSCon` before `TargetDistanceCon` wastes raycasts.
- **Any consideration scoring 0 eliminates the candidate.** That is the intended way to write a hard gate; pair the consideration with `BoolCurve`.

To re-select a target *while* the plan runs, attach a service to the task that needs it:

```yaml
  services:
  - !type:UtilityService
    id: TargetsService
    proto: NearbyYourTargets
    key: Target
    coordinatesKey: TargetCoordinates
```

Services only fire on brains with `constantlyReplan: true` (the default), and they fire at planning cadence, roughly once per `planCooldown`. `minCooldown` and `maxCooldown` on the service look like the pacing knob and are dead; do not set them expecting an effect.

## Authoring a ship or drone behavior

A new drone is three stacked artifacts, not one. Missing any of them produces an inert hull with no error.

**1. The grid.** A real `ShuttleComponent` grid, saved as a map under `Resources/Maps/_Mono/Shuttles/World/`. `ShipSteeringSystem.Steer` returns null and the operator fails immediately if the brain's parent is not a shuttle. It needs thrusters on opposing cardinals, power, and anchored cannons carrying `FireControllable` plus `Gun`.

**2. The brain entity.** Parent from `NpcStationAiRammer` and you inherit the destructible core, anchoring, power draw, `TargetSeekingTarget`, the `ShipDrone` faction, and the sleep override. Override only the root task:

```yaml
- type: entity
  id: NpcDroneAiYourThing
  parent: [NpcStationAiAttacker, BaseFactionGearOtherFactionT2]
  suffix: AI, Drone-YourThing
  components:
  - type: HTN
    rootTask:
      task: DroneCompoundYourThing
```

**3. The behavior.** Acquisition compound plus an attack compound:

```yaml
- type: htnCompound
  id: DroneCompoundYourThing
  branches:
  - tasks:
    - !type:HTNPrimitiveTask
      operator: !type:UtilityOperator
        proto: NearbyShuttleTargets
    - !type:HTNCompoundTask
      task: ShuttleAttackDroneCompoundYourThing

- type: htnCompound
  id: ShuttleAttackDroneCompoundYourThing
  branches:
  - preconditions:
    - !type:KeyExistsPrecondition
      key: TargetCoordinates
    tasks:
    - !type:HTNPrimitiveTask
      operator: !type:ShipMoveToOperator
        shutdownState: PlanFinished   # keep flying while the gun task runs
        removeKeyOnFinish: false
        alwaysFaceTarget: true
        inRangeMaxSpeed: 20
        avoidProjectiles: true
        range: 300
        rangeTolerance: 50
        targetKey: TargetCoordinates
        mode: Orbit
    - !type:HTNPrimitiveTask
      operator: !type:ShipFireGunsOperator
        shutdownState: TaskFinished
        removeKeyOnFinish: false
        leadingAccuracy: 0.5
        targetKey: TargetCoordinates
      services:
      - !type:UtilityService
        id: TargetsService
        proto: NearbyShuttleTargets
        key: Target
        coordinatesKey: TargetCoordinates
```

The pattern that matters: **the move operator uses `PlanFinished` and the gun operator uses `TaskFinished`.** The move task reports finished immediately so the plan advances, while its steerer keeps flying in the background; the gun task holds the plan open and its service refreshes the target. Reverse them and the drone stops moving the moment it arrives.

`targetKey: TargetCoordinates` is not optional boilerplate. The operator default is `ShipTargetCoordinates`, which nothing writes.

### Tuning

Use the knob tables in [NPC AI Ship Drones](NPC-AI-Ship-Drones). The behavior-defining choices are `mode` (`GoToRange`, `Orbit`, `OrbitCW`), `range` with `rangeTolerance`, `inRangeMaxSpeed` (null means orbit at full speed and never brake), `avoidProjectiles`, and `leadingAccuracy`.

If you need a knob that only exists on `ShipSteererComponent` (`avoidanceNoRotate`, `gridThreat`, `empThreat`, the obstructor distances, the evasion buffers), you must plumb it: add a `[DataField]` to `ShipMoveToOperator` and a copy line in its `Startup`, alongside the 17 settings it already writes.

### Deploying

Add a `SpawnDrone*` prototype in `Resources/Prototypes/_Mono/Entities/World/Debris/drone.yml` pointing at the map, then add it to the tier table for the distance band you want. A `SpawnDrone*` prototype that no table references never appears in game; `SpawnDroneNeedle` and `SpawnDroneWedge` are both in that state today.

Inherit from `SpawnDroneBase` so the grid gets its IFF marker, its randomized name, and its `GridCleanupGrid`. Skipping cleanup means abandoned hulls accumulate; keeping the inherited `distanceOverride: 1024` means it will not despawn while a player can see it.

## Adding an operator

Only when no existing operator does the job. Subclass `HTNOperator`, resolve systems in `Initialize`, and put anything that needs coordination between NPCs into a system driven by a component rather than into the operator itself.

```csharp
public sealed partial class YourOperator : HTNOperator, IHtnConditionalShutdown
{
    [Dependency] private IEntityManager _entManager = default!;
    private YourSystem _yourSystem = default!;

    [DataField] public HTNPlanState ShutdownState { get; private set; } = HTNPlanState.TaskFinished;
    [DataField] public string TargetKey = "Target";

    public override void Initialize(IEntitySystemManager sysManager)
    {
        base.Initialize(sysManager);
        _yourSystem = sysManager.GetEntitySystem<YourSystem>();
    }

    public override async Task<(bool Valid, Dictionary<string, object>? Effects)> Plan(
        NPCBlackboard blackboard, CancellationToken cancelToken)
    {
        if (!blackboard.TryGetValue<EntityUid>(TargetKey, out var target, _entManager))
            return (false, null);

        return (true, null);
    }

    public override HTNOperatorStatus Update(NPCBlackboard blackboard, float frameTime)
    {
        // Continuing, Finished, or Failed
        return HTNOperatorStatus.Continuing;
    }

    public void ConditionalShutdown(NPCBlackboard blackboard) { /* tear down here */ }

    public override void PlanShutdown(NPCBlackboard blackboard)
    {
        base.PlanShutdown(blackboard);
        ConditionalShutdown(blackboard);
    }
}
```

> **Important:** one operator instance is shared by every NPC running that compound. Do not store per-NPC state in a field. Put it on the blackboard or on a component. `ShipMoveToOperator._raisedEvent` and `ShipFireGunsOperator.wasTarget` are both existing violations of this and both misbehave with several NPCs on one compound.

Two more rules follow from where operators run:

- `Plan` executes inside the planning job. It may read the world, but it should not write to it, and anything expensive there is paid on every replan cycle.
- Return effects from `Plan` and set `applyEffectsOnStartup` if you want to reuse expensive planning work (a pathfind result, for example) during execution rather than redoing it.

## Testing

| Step | How |
|---|---|
| Check the domain expands as intended | `npcdomain <YourCompound>` in the server console, admin `Debug` |
| Watch a live brain | `npc` opens the NPC EUI; the plan trace shows the branch traversal record and the annotated tree |
| Attach a brain to something at runtime | `addnpc <netEntity> <rootTask>`, admin `Fun` |
| Inspect keys | ViewVariables the entity's `HTNComponent.Blackboard` |
| Iterate on YAML | prototype reload re-initializes every operator and precondition and re-plans every NPC, so domains are hot-reloadable |

For ship behaviors, none of this substitutes for flying two of them at each other and watching. There is no offline plan test.

Two traps that look like broken behavior and are not:

- **The brain sleeps.** With `npc.pause_when_no_players_in_range` on (the default), a brain with no player inside `npc.player_pause_distance` (32) sleeps within 2 s. Set a high `sleepPlayerCheckRangeOverride` on your test entity, or stand next to it.
- **The op fails silently.** `requireAnchored` and `requirePowered` both default true on the ship operators. An unanchored or unpowered brain returns `Failed` with no log line.

## Checklist

- The behavior does not already exist as a compound.
- Branches are ordered most-specific first, with a fallback last.
- Every ship operator sets `targetKey` explicitly.
- Movement uses `PlanFinished`, gunnery uses `TaskFinished`.
- Any task needing live target updates has a `UtilityService`, and the brain has `constantlyReplan: true`.
- No per-NPC state on a new operator's fields.
- A new drone has all three artifacts: grid, brain entity, compound, plus a spawn-table entry.
- `sleepPlayerCheckRangeOverride` is set high enough for headless or unattended testing.
