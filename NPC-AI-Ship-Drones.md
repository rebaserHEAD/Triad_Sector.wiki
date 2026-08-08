**Status:** committed
**Verified:** 2026-08-08 against `origin/main` @ `ec7d1b0096`
**Scope:** the ship body: steering, gunnery, the two ship operators and their knobs, the brain catalog, how drones reach the sector, the player drone console, and the failure modes. The planner is on [NPC AI HTN Core](NPC-AI-HTN-Core); target selection is on [NPC AI Utility Queries](NPC-AI-Utility-Queries).

A combat drone is a grid with a fragile 100 HP entity anchored to it. That entity carries the `HTN` component, and everything the ship does is a consequence of its plan. Destroy it and the hull becomes debris.

Every ship brain reduces to the same shape: **acquire a target, move to a range from it, optionally shoot it.** There is no tactical branching. The one exception is the player-commanded `DroneCompound`, which branches on an order from a console.

## The stack, top to bottom

1. **Target acquisition.** `UtilityOperator` runs `NearbyShuttleTargets` at plan time and writes `Target` plus `TargetCoordinates`, anchored to the target entity.
2. **Branch selection.** The attack compound gates on `KeyExistsPrecondition` for one of those keys. No target means no valid branch, the plan comes back null, and the planner retries.
3. **Operators.** `ShipMoveToOperator` copies its authored fields onto a `ShipSteererComponent`; `ShipFireGunsOperator` copies onto a `ShipTargetingComponent`. Both then poll for status.
4. **Steering.** `ShipSteeringSystem.Steer` calls `MoverController.AddPilot`, registering the brain as a pilot of the grid. It answers `GetShuttleInputsEvent` with a `ShuttleInput(strafe, rotation, brake)`, which is **the same signal a human at a helm console produces**.
5. **Gunnery.** `ShipTargetingSystem.Update` runs per tick, solves an intercept per cannon, and fires through `FireControlSystem.AttemptFire(..., noServer: true)`, bypassing the manned fire-control server and its processing budget.
6. **Thrust.** `MoverController` turns `ShuttleInput` into force and torque against `ShuttleComponent.LinearThrust`, populated by powered anchored thrusters.

Step 4 is why every steering change also lands on player autopilot.

## `ShipMoveToOperator`

Authored on a primitive task. `Startup` writes 17 settings onto the steerer component; every other field on that component keeps its own default and is reachable only through ViewVariables (see Component-only knobs, below).

| Field | Default | Effect |
|---|---|---|
| `mode` | `GoToRange` | `GoToRange`, `Orbit`, or `OrbitCW` |
| `range` | 5 | target standoff distance |
| `rangeTolerance` | `null` | band around `range`; null means finish as soon as in range |
| `inRangeMaxSpeed` | 0.1 | speed below which arrival counts; null means arrive on distance alone |
| `maxRotateRate` | `null` | angular speed below which arrival counts |
| `brakeThreshold` | 0.75 | dot-product threshold before braking; higher means less willing to brake |
| `avoidCollisions` | `true` | run the grid obstacle scan |
| `avoidProjectiles` | `false` | also scan for `ShipWeaponProjectileComponent` |
| `evasionSectorCount` | 24 | outer-ring evasion sectors |
| `evasionSectorDepth` | 2 | evasion sector layers |
| `leadingEnabled` | `true` | match the target's velocity |
| `alwaysFaceTarget` | `false` | keep the nose on the target |
| `targetRotation` | 0 | hull rotation relative to the movement vector; 90 is broadside |
| `orbitOffset` | 30 | degrees of lead on the orbit destination |
| `finishOnCollide` | `true` | ramming the target counts as arrival |
| `removeKeyOnFinish` | `true` | scrub the target keys on teardown |
| `shutdownState` | `TaskFinished` | `PlanFinished` keeps steering in the background |
| `targetKey` | `ShipTargetCoordinates` | overridden to `TargetCoordinates` by every ship compound, and to `Target` by autopilot |
| `angleKey` | `ShipTargetAngle` | world angle to hold on arrival |
| `requireAnchored` | `true` | fail if anchorable and unanchored |
| `requirePowered` | `true` | fail if it has an `ApcPowerReceiver` and is unpowered |
| `requireSolo` | `false` | finish if another pilot is active on the grid; autopilot sets this so it yields to a human |

`requireAnchored` and `requirePowered` exist inside `Update` because HTN has no way to continuously evaluate a precondition during execution. Both default true, so an unanchored or unpowered brain silently fails its op.

## `ShipFireGunsOperator`

| Field | Default | Effect |
|---|---|---|
| `leadingAccuracy` | 1 | how well the lead solution tracks; shipped values run 0.2 (dumb) to 1.0 (perfect) |
| `targetKey` | `ShipTargetCoordinates` | again overridden to `TargetCoordinates` in practice |
| `removeKeyOnFinish` | `true` | |
| `shutdownState` | `TaskFinished` | |
| `requireAnchored` / `requirePowered` | `true` | same as above |

`ShipTargetingSystem` refreshes its cannon list every `WeaponCheckSpacing` (3 s) by intersecting the grid AABB for `FireControllableComponent`, then per cannon computes a lead solution from the projectile prototype: hitscan checks max range only; a `TargetSeeking` projectile uses proportional-navigation time-to-target; anything else solves a closing-velocity intercept and rejects the shot if the target's lateral speed exceeds projectile speed, if it is outrunning the round, or if flight time exceeds the round's `TimedDespawn` lifetime.

`leadingAccuracy` is applied as an exponential smoothing factor toward the target's true velocity, `1 - pow(1 - accuracy, frameTime)`, so it reads as tracking lag rather than as scatter. Off-grid targets use `OffgridLeadingAccuracy` (1, component-only) on the grounds that a loose target is small and maneuverable.

## Steering internals

`ShipSteeringSystem.OnSteererGetInputs` runs once per physics frame per steering ship.

`ResolveDestination` turns mode plus range into a destination point and decides whether the ship has arrived. `GoToRange` arrives when distance is inside the tolerance band, relative speed is under `inRangeMaxSpeed`, angular speed is under `maxRotateRate`, and any required facing is within `RotationTolerance` (0.0333 rad). Orbit modes never arrive; they project the ship's position onto the target radius and rotate it by `orbitOffset`.

`ProcessMovement` then runs a fixed pipeline:

```mermaid
flowchart LR
    B[brake context<br/>accel, stopping distance] --> N[navigation vector<br/>proportional navigation]
    N --> A[obstacle scan<br/>+ sector avoidance]
    A --> R[rotation PID]
    R --> BR[brake decision]
    BR --> I[ShuttleInput]
```

The navigation vector comes from `TargetSeekingSystem.CalculateAdvancedTracking`, the same proportional-navigation solver missiles use. If the remaining braking distance exceeds the distance to the destination, it returns a pure deceleration vector instead.

Avoidance builds a fan of `evasionSectorCount` directions across `evasionSectorDepth` layers, plus one extra sector holding the raw wish direction. For each obstacle it solves, analytically, when the ship would enter the obstacle's bounding circle under that sector's acceleration, and whether the resulting path segment actually intersects it. Obstacles carry a threat weight: grids score `gridThreat * deltaVelocity^2 * mass`, projectiles score their damage, EMPs score `empThreat * duration * radius^2`, explosives score intensity times damage per intensity.

Selection is then: take the wish sector if it is clear; otherwise take the clear sector closest to the wish direction; otherwise take the blocked sector with the best `impactTime / threat` and set `AllBad`.

`AllBad` does not stop the ship on its own. It feeds `CalculateBrake(aggressive: true)`, which drops the brake dot threshold from `brakeThreshold` to 0, so the ship brakes whenever it is moving at all against its wish vector. If it is still above `AnchorMaxVelocity` (5) while braking, the dampening logic sets `InertiaDampeningMode.Anchor`. Net effect: **a cornered ship parks.**

### The scan throttle

The obstacle broadphase (`FindGridsIntersecting` plus the projectile lookup) was the steering hot path, running every physics frame per NPC ship. Triad gates it on `AvoidanceScanInterval` (0.1 s) and reuses the cached avoidance vector and `AllBad` flag between scans. Navigation, rotation, and braking still recompute every frame.

`AvoidanceScanInterval` is the only `[DataField]` on `ShipSteererComponent`, so it is settable per brain entity in YAML. Set it to 0 to scan every frame.

> **Important:** caching `AllBad` means one all-blocked scan latches the parked state for up to 0.1 s, which can miss a dodge window. The remaining Phase 0 fix in [NPC and Drone AI Rewrite Design](NPC-and-Drone-AI-Rewrite-Design) is to keep moving on the least-bad sector rather than brake-to-anchor, and to stop caching the verdict.

### Component-only knobs

These live on `ShipSteererComponent` and are **not** exposed as `ShipMoveToOperator` fields, so they cannot be authored in YAML at all. To use one, add a `[DataField]` to the operator and a copy line in its `Startup`.

| Knob | Default | Effect |
|---|---|---|
| `AvoidanceNoRotate` | `false` | avoidance changes thrust but not facing |
| `GridThreat` | 5 | damage assumed per tile of an impacting grid at 1 m/s |
| `EmpThreat` | 50 | damage assumed for a 1 s, 1 m EMP |
| `MaxObstructorDistance` | 800 | avoidance scan reach |
| `MinObstructorDistance` | 20 | ignore obstacles this close to the destination grid |
| `EvasionBuffer` | 3 | how much larger to treat the ship for evasion |
| `BaseEvasionTime` | 4 | look this far ahead even when stationary |
| `AnchorMaxVelocity` | 5 | do not anchor below this speed |
| `GridSearchBuffer` | 312 | scan bounds enlargement |
| `GridSearchDistanceBuffer` | 96 | scan forward-distance enlargement |
| `ProjectileSearchBounds` | 896 | projectile lookup radius |
| `RotationCompensationGain` | 0.1 | integral gain on the rotation PID |
| `RotationTolerance` | 0.0333 | accepted facing error, radians |
| `BrakeThreshold` | 0.3 | overwritten to 0.75 by the operator on every authored brain |

## Brain catalog

Brain entities live in `Resources/Prototypes/_Mono/Entities/Mobs/NPCs/ai.yml`, all inheriting from `NpcStationAiRammer`, which supplies the 100 HP `Destructible`, `Anchorable`, `ApcPowerReceiver` (powerLoad 1000), `ExtensionCableReceiver`, `TargetSeekingTarget`, `NpcFactionMember` with the `ShipDrone` faction, and `sleepPlayerCheckRangeOverride: 2000`.

| Brain | Root compound | Behavior | Dodges projectiles |
|---|---|---|---|
| `NpcStationAiRammer` | `RammerShuttleCompound` | ram, then back off into a 200 to 400 m band (`range: 300`, `rangeTolerance: 100`) | no |
| `NpcStationAiRammerSmart` | `RammerShuttleSmartCompound` | ram with velocity leading | no |
| `NpcStationAiRammerSmartDodging` | `RammerShuttleSmartDodgingCompound` | ram, leading, dodging | yes |
| `NpcStationAiRammerStraight` | `RammerShuttleStraightCompound` | ram with avoidance off entirely | no |
| `NpcStationAiAttacker` | `AttackerShuttleCompound` | orbit 850 m, fire at accuracy 0.4 | no |
| `NpcStationAiAttackerSmart` | `AttackerShuttleSmartCompound` | orbit 850 m, fire at accuracy 1.0 | yes |
| `NpcStationAiAttackerStaticSmart` | `AttackerShuttleSmartStaticCompound` | slow approach to 750 m, accuracy 0.6 | yes |
| `NpcStationAiAttackerBroadside` | `AttackerShuttleBroadsideCompound` | clockwise orbit 450 m at 90 degrees, accuracy 0.4 | no |
| `NpcStationAiShooter` | `ShooterShuttleCompound` | fire only, never moves | no |
| `NpcStationAiApproacher` | `ApproacherShuttleCompound` | close to 250 m, no guns | no |
| `NpcStationAiApproacherDodger` | `ApproacherShuttleCompoundDodger` | close to 700 m with 36 sectors and depth 5 | yes |
| `NpcDroneAiMedusa` | `DroneCompoundMedusa` | orbit 250 m, accuracy 0.2, `brakeThreshold: 1` | no |
| `NpcDroneAiMPulsar` | `DroneCompoundMPulsar` | close to 45 m, accuracy 0.7 | yes |
| `NpcDroneAiLance` | `DroneCompoundLance` | hold 350 m, accuracy 0.4 | yes |
| `NpcDroneAiAssembly` | `DroneCompoundAssembly` | slow clockwise orbit 200 m at 90 degrees, accuracy 0.2 | no |
| `NpcDroneAiQuake` | `DroneCompoundQuake` | hold 400 m, accuracy 0.6, acquires at 4000 m | yes |

Every attack compound sets the move operator to `shutdownState: PlanFinished` and the gun operator to `TaskFinished`, so movement continues in the background while the gun task holds the plan open and the `UtilityService` refreshes the target.

## Deployment

Drones are grids, not entities. A `GridSpawner` loads a ship map from `Resources/Maps/_Mono/Shuttles/World/`, and that map places a brain spawner, so the brain arrives already wired. No runtime component addition is involved.

| Ship map | Places | Brain |
|---|---|---|
| `ramdronesmall.yml`, `ramdronemedium.yml` | `SpawnMobRammerCore` | `NpcStationAiRammer` |
| `mpulsar.yml` | `SpawnMobDroneAiMPulsar` | `NpcDroneAiMPulsar` |
| `lance.yml` | `SpawnMobDroneAiLance` | `NpcDroneAiLance` |
| `wasp.yml` | `SpawnMobRammerCoreSmartDodging` | `NpcStationAiRammerSmartDodging` |
| `crown.yml` | `SpawnMobAttackerCore` | `NpcStationAiAttacker` |
| `gust.yml`, `piercer.yml`, `bracket.yml` | `SpawnMobAttackerCoreStaticSmart` | `NpcStationAiAttackerStaticSmart` |
| `medusa.yml` | `SpawnMobDroneAiMedusa` | `NpcDroneAiMedusa` |
| `assembly.yml` | `SpawnMobDroneAiAssembly` | `NpcDroneAiAssembly` |
| `mauler.yml` | both brains directly | `NpcDroneAiMedusa` **and** `NpcStationAiRammerStraight` |
| `quake.yml` | `SpawnMobDroneAiQuake` | `NpcDroneAiQuake` |
| `needle.yml`, `wedge.yml`, `lens.yml` | rammer or approacher cores | no live spawner references them; debug only |

**Ten brains are actually deployed, and five of them dodge projectiles.** The common rammers, the Crown, the Medusa, and the Assembly do not.

Placement is positional, by worldgen biome distance band:

| Biome | Distance | Spawner | Probability |
|---|---|---|---|
| `NFAsteroidsNear` | 0 to 5000 | none | |
| `NFAsteroidsMid` | 5000 to 9500 | none | |
| `NFAsteroidsFar` | 9500 to 18000 | `MonoDroneSpawnerT1` | 0.15 |
| `MonoWorldgenVeryFarT1` | 18000 to 22000 | `MonoDroneSpawnerT1` | 3 |
| `MonoWorldgenVeryFarT2Inner` | 22000 to 25000 | `MonoDroneSpawnerT2Inner` | 1.5 |
| `MonoWorldgenVeryFarT2Middle` | 25000 to 30000 | `MonoDroneSpawnerT2Middle` | 1.5 |
| `MonoWorldgenVeryFarT2Far` | beyond 30000 | `MonoDroneSpawnerT2Far` | 1 |

T1 is a flat `RandomSpawner` over BasicSmall, BasicMedium, MPulsar, and Lance. T2Inner is a flat spawner over Wasp, Crown, Gust, and Piercer. T2Middle and T2Far use weighted `entityTable` selectors nesting three groups: `DroneTableT21` (the T2Inner set), `DroneTableT22` (Medusa, Assembly, Bracket), and `DroneTableT23` (Mauler, Quake). See [World Generation Debris](World-Generation-Debris) for how the placer itself works.

Every spawned drone grid gets a red `IFF` marker and a `GridCleanupGrid` with `distanceOverride: 1024` and `cleanupAcceleration: 3`, so an abandoned hull despawns rather than accumulating. It also gets a `RandomMetadata` name of the form `<title> 0xNNNNNN`.

## The player drone console

Crescent's carrier drones share the whole stack below the target source, but their orders come from a human.

```mermaid
flowchart LR
    UI[DroneConsoleWindow<br/>radar click] -->|Move or Target message| C[DroneControlConsoleComponent]
    C -->|device net, freq 3547| D[DroneControlComponent]
    D -->|writes DroneCommand + DroneTarget| BB[blackboard]
    D -->|ShutdownPlan on command change| HTN
```

A radar click hit-tests: hitting a grid issues `Target`, empty space issues `Move`. `DoTargetedDroneOrder` rejects anything beyond `maxOrderRadius` (4000 on `ComputerDroneControl`, null and therefore unlimited on `ComputerDroneControlStation`) with a popup, then queues a device-net packet to every selected drone on the `DroneControl` frequency (3547).

`DroneControlSystem.OnPacketReceived` writes the command string to `OrderKey` and the coordinates to `TargetKey`, and calls `HTNSystem.ShutdownPlan` **only if the command actually changed**, which forces an immediate replan onto the other branch.

`DroneCompound` is the one genuinely branching ship domain:

| Branch precondition | Compound | Behavior |
|---|---|---|
| `DroneCommand == drone_cmd_move` | `DroneMoveCompound` | move to within 15 m, facing the destination |
| `DroneCommand == drone_cmd_target` | `DroneAttackCompound` | hold 200 to 300 m and fire at accuracy 0.4 |

The `DroneController` entity sets `sleepPlayerCheckRangeOverride: 100000`, so it never sleeps, with a matching `WirelessNetworkConnection` range. `TryAutolink`, an alt-verb on the console, walks the console grid's docks and links every `DroneControl` entity on any docked grid.

Steering is server-authoritative with no client prediction.

## Triad edits and the failure modes they close

**Sleep teardown (`ShipNpcSleepSystem`, PR #434).** `SleepNPC` only removes `ActiveNPCComponent`; the steerer and targeting components survive and keep piloting via the mover, chasing coordinates anchored to a target entity. A drone whose target jumped away could sleep mid-chase and then fly itself across the sector once the target's map matched again, waking hot in the core. The system subscribes to `ActiveNPCComponent` shutdown and, for ship brains only, shuts the plan down, scrubs `Target` and `TargetCoordinates` (the combat compounds set `removeKeyOnFinish: false`, so the keys outlive the plan), and stops steering and targeting. Entities with `ShuttleConsoleComponent` are explicitly exempt.

**Dampening restore on stop.** Steering leaves inertia dampening `Off` while thrusting, so a mid-flight teardown left hulls ballistic at combat speed. `ShipSteeringSystem.Stop` now restores `InertiaDampeningMode.Dampen` for NPC cores so they bleed off velocity and park for cleanup. Consoles are exempt.

**The dampening gate (`ManageDampening`).** Monolith's #4064 added a per-tick `SetInertiaDampening(Anchor/Off)` in `ProcessMovement` for drone coast-then-brake behavior. It also stomped the player's Drive, Cruise, or Park selection every tick and left ships stuck in Cruise. Triad gates it on `!_consoleQuery.HasComp(steerer)`.

> **Important:** the steerer entity is the tell. It sits on the shuttle console for autopilot and on the NPC core for drones. If any #4064-area code re-merges from Monolith, reapply this gate.

**Targeting-range reverts.** `NearbyNpcTargetsQuery.Range` was reverted 4000 back to 2000 (revert of Mono #3728), and `sleepPlayerCheckRangeOverride` on the rammer root and the Quake was reverted 4000 back to 2000 (revert of Mono #4075). `sleepMaxGridSpeed: 10` from the same PR is commented out because an always-moving rammer never slept, self-piloted into safe zones, and over-despawned in the far reaches.

### Diagnosing "the drone stopped moving"

Check in this order.

| Symptom | Cause | Confirm |
|---|---|---|
| stops moving **and** shooting, fully inert | power loss or EMP: `RequirePowered` fails on both operators | check the brain's `ApcPowerReceiver` |
| stops moving, **keeps shooting**, resumes when fire lets up | avoidance `AllBad`, aggressive brake to anchor | ViewVariables `ShipSteererComponent.CachedAvoidAllBad` against `LinearVelocity` |
| permanently inert, no rotation | brain destroyed | the core entity is gone from the grid |

Only the five dodging brains can hit the second case, and only under dense fire.

## Other known behavior

**No idle.** With no target, every attack branch's precondition fails, the plan goes null, the steerer stops receiving input, and the hull coasts on residual momentum. Nothing brakes it. Any patrol or wander behavior has to be built from scratch.

**Grid splits.** The controller follows its own tile to one fragment; the other half is a pilotless hulk. Steering and targeting simply re-read `Transform.GridUid` on the next tick. Only `FireControlSystem` explicitly handles `GridSplitEvent`. "One grid, one controller" is convention, not enforcement: two controllers on one grid both pilot and both fire, fighting each other through input averaging.

**Power is not prioritized.** Thrust and guns both poll `IsPowered` with no load shedding between them, and there is no self-recharge shortcut, so a drone can out-shoot its own generator and go inert.

**`ShuttleBackOffCompound` has a key mismatch.** Its precondition checks `Target` while its operator reads `TargetCoordinates`. It works only because the ram service writes both. It is latent fragility, not a live bug.

**Throttling does not cover this layer.** `npc.max_updates` bounds HTN brains only. `ShipSteeringSystem` (via `GetShuttleInputsEvent`) and `ShipTargetingSystem.Update` run every tick per entity. Sleep is the only mechanism bounding fleet-scale cost.

**No wreck or loot.** A destroyed drone leaves nothing but the hull, which grid cleanup eventually removes.

## Where the code lives

| Concern | Path |
|---|---|
| Steering | `Content.Server/_Mono/NPC/HTN/ShipSteeringSystem.cs` |
| Steering component and modes | `Content.Server/_Mono/NPC/HTN/ShipSteererComponent.cs` |
| Gunnery | `Content.Server/_Mono/NPC/HTN/ShipTargetingSystem.cs`, `ShipTargetingComponent.cs` |
| Ship operators | `Content.Server/_Mono/NPC/HTN/Operators/` |
| String-key precondition | `Content.Server/_Mono/NPC/HTN/Preconditions/KeyEqualsPrecondition.cs` |
| Target marker | `Content.Server/_Mono/NPC/HTN/ShipNpcTargetComponent.cs` |
| Sleep teardown | `Content.Server/_Triad/NPC/ShipNpcSleepSystem.cs` |
| Player drone control | `Content.Server/_Crescent/DroneControl/DroneControlSystem.cs`, `Content.Shared/_Crescent/DroneControl/`, `Content.Client/_Crescent/DroneControl/` |
| Ship compounds and queries | `Resources/Prototypes/_Mono/NPCs/Shuttle/shuttle.yml`, `specific.yml` |
| Player drone compounds and machines | `Resources/Prototypes/_Crescent/NPCs/Shuttle/control.yml` |
| Brain entities and spawners | `Resources/Prototypes/_Mono/Entities/Mobs/NPCs/ai.yml` |
| Grid spawners and spawn tables | `Resources/Prototypes/_Mono/Entities/World/Debris/drone.yml` |
| Biome placement | `Resources/Prototypes/_Mono/Entities/World/Biome/basic.yml`, `Resources/Prototypes/_NF/World/Biomes/basic.yml` |
| Ship maps | `Resources/Maps/_Mono/Shuttles/World/` |
