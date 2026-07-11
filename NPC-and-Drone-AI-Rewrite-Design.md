# NPC and Drone AI Rewrite — Design

This page is the working design for rebuilding our NPC and ship drone AI. It exists so the next person who touches AI code has a map, a contract, and a way to verify they didn't break anything. The current system is largely untouched because nobody can predict what a change will break. Fixing that is a design goal, not a side effect.

Status: **design parked, not started**. Phase 0 items are individually shippable today.

## Why rewrite

The inherited stack is one brain and two bodies. The brain is upstream Wizden HTN (`Content.Server/NPC/HTN/`), planning over a per-NPC blackboard. The mob body is `NPCSteeringSystem` + `PathfindingSystem` + `NPCCombatSystem`. The ship body is the Mono layer (`ShipSteeringSystem`, `ShipTargetingSystem`) with the Crescent drone console as the only command input.

The problems are structural, not cosmetic. All of these are verified against current main:

- **The blackboard is a `Dictionary<string, object>`.** String keys, boxing, unchecked casts (`NPCBlackboard.cs`). No typo safety, no type safety, and no way to find who reads or writes a key except grepping a string across 88 HTN compounds.
- **Blackboard reads touch the live world.** The lazy defaults run `FindAccessTags` and `ActionBlockerSystem.CanMove` mid-lookup. This is why planning can never leave the main thread in its current shape.
- **Operators are singletons owned by the prototype.** Per-NPC state has nowhere to live except smeared onto the shared blackboard. This is a bug factory; the blackboard `Owner` startup fix (Wizden #40244) patched one instance of a whole class.
- **The planner re-decomposes the entire tree every cycle.** The early-out that would skip planning when the existing plan is still best is an unimplemented TODO in `HTNPlanJob.cs`. Ship AI sets `ConstantlyReplan`, so every drone replans everything every ~0.45s and usually discards the result. Each decomposition also shallow-clones the whole blackboard.
- **"Off-thread" planning is not off-thread.** The `JobQueue(0.004)` time-slices planning onto the main tick. It smooths spikes; it relieves nothing.
- **Failures jump containment.** If a planning job throws, `HTNSystem.UpdateNPC` removes the NPC's brain and then **rethrows into the system update**. One malformed compound or operator exception costs, at minimum, every other NPC's update that frame.
- **No IFF.** `NearbyNpcTargetsQuery` picks the nearest `ShipNpcTarget` with no faction check (two separate `TODO: factions` comments in the tree). Two armed NPC ships always fight. Escorts, wingmen, and neutral traffic are not expressible.
- **No idle behavior.** A drone with no target has a failing plan and coasts on residual momentum. Any patrol or wander behavior must be built from scratch.
- **Steering and gunnery run per tick per drone outside the NPC update throttle.** `NPCMaxUpdates` bounds the brains only.

### Why NOT a perf rewrite

At 248 agents the whole AI stack measured roughly 1ms average / 3.4ms peak per tick, about 4% of the frame. Physics is 7 to 10 times larger. The payoff here is **reliability and capability** (IFF, patrol, coordination, failures that don't spread) plus population-scaling headroom for future PvE. If a change is justified purely as a perf win, it is probably the wrong change.

## Goals

1. **Safe to touch.** A contributor can add or modify one behavior with confidence that the blast radius is that behavior.
2. **Population headroom.** Keep AI main-thread cost at or below today's peak at 4 to 8 times the agent count, by moving planning off-thread.
3. **Capability floor.** Faction-aware targeting, idle/patrol behaviors, and a path to coordinated multi-ship AI.
4. **Keep the YAML authoring surface.** Contributors keep writing compounds, branches, and preconditions in prototypes. Nobody relearns authoring.

### Non-goals

- Deleting or rewriting upstream HTN in place. It stays functional beside the new core (see Migration).
- Client-side prediction of NPC movement.
- A behavior-tree or GOAP conversion. HTN is fine; this implementation is not.

## The module contract

The rewrite is a pipeline with enforced seams. Data flows one direction and each stage only speaks to its neighbors:

```mermaid
flowchart LR
    W[World] -->|snapshot, read-only| S[Sensors]
    S -->|typed keys| B[Blackboard]
    B --> P[Planner<br/>pure, off-thread]
    P -->|plan| X[Behaviors<br/>operators]
    X -->|intent| A[Actuators<br/>steering, gunnery, interaction]
    A -->|writes| W
```

### Typed keys with single writers

The blackboard becomes a typed contract. Keys are declared as strongly typed constants (`BlackboardKey<EntityUid> Target`) in the module that owns them, and each key has exactly one writer module. Finding the wiring of any key is find-references on a symbol, not a string grep. The compiler catches typos and type mismatches at build time.

### Adding a behavior touches zero existing files

A new behavior is one operator class implementing one small interface, plus one YAML compound, in your own folder. There is no central switch to extend and no shared file to edit. If your behavior is broken, your behavior is broken; nothing else is.

### Blast doors

Per-NPC exception containment. A brain that throws is quarantined: it goes dormant, keeps its last plan trace for inspection, and is flagged admin-visible. Nothing rethrows into the tick. The worst case for any change is one visibly-parked NPC that tells you why.

### Purity by construction

Sensors and preconditions receive a snapshot type that physically has no write methods. Only actuators receive the real world, and only in the apply phase. This is what makes off-thread planning safe permanently, including against contributors who never read this page. If the wrong access doesn't compile, the invariant can't rot.

> **Note:** this is the make-or-break constraint. An audit of the current tree found 12 of ~20 preconditions and 11 operators touching the live world during planning. The Phase 1 spike must prove the gather step (including line-of-sight checks, which stay main-thread) scales before anything else is built on top.

### Testable without a server

A pure planner over a snapshot means golden tests per archetype: given this recorded snapshot, the Medusa brain must produce this plan. CI becomes the "did I break something" oracle. Today the only verification is spawning drones in-game and watching.

## Layout

One root, grouped by pipeline role rather than by fork of origin:

```
Content.Server/_Triad/AI/
  Core/         planner, scheduler, typed blackboard, quarantine
  Sensors/      one file per world query (targets, threats, waypoints)
  Behaviors/    operators by domain: Movement/ Combat/ Ship/
  Actuation/    adapters onto ship steering, gunnery, mob steering
  Debug/        plan traces, overlay, admin commands

Resources/Prototypes/_Triad/AI/
  <archetype>/  brain entity + compounds + queries, co-located
```

Contrast with today: a single drone's definition is spread across `ai.yml`, `specific.yml`, and C# in three namespaces (`NPC/`, `_Mono/NPC/HTN/`, `_Mono/Shuttles/Systems/`).

`Debug/` ships in the first phase, not last. People stop fearing machinery they can see into: per-NPC plan trace, current key values, and why the last plan failed, inspectable in-game.

## Orchestration tiers (later phase)

HTN all the way down: Director / Commander / Squad / Agent, each a server-only nullspace entity with its own blackboard as its information domain. Orders flow down through a per-tier order component (single writer per subordinate); telemetry flows up. Per-tier isolation gives both parallelism and imperfect-information gameplay.

Collapse is graceful in both directions: every agent has a base-instinct floor (the lone carp case is the common case), and coordinated branches gate on soft orders above it. Succession is eligibility-gated; orphaned agents either degrade to instinct or re-attach to a surviving tier.

## Migration and coexistence

The new core registers beside upstream HTN at the `NPCSystem.Update` seam. Adoption is **per entity**: an archetype migrates by swapping its brain component. Everything else keeps running on upstream HTN.

This is not temporary scaffolding. Upstream merges will keep importing mobs wired to Wizden compounds, and those keep working untouched, forever if need be. Nothing is big-banged, and any migrated archetype can fall back by reverting its brain component.

Ship archetypes migrate first. They are the simplest brains in the tree (three operators, no pathfinding, no interaction ladder) and they are where the pain reports come from.

## Phasing

### Phase 0 — no-regrets fixes (shippable now, independent PRs)

Each of these stands alone and none is wasted if the rewrite stalls:

1. **Contain the planning-job rethrow** so one bad NPC cannot take the frame down.
2. **Wire factions into ship targeting.** Faction lives on the grid; route `NearbyNpcTargetsQuery` through the faction system it already ignores.
3. **Fix the avoidance park.** When every evasion sector is blocked, pick the least-bad sector and keep moving instead of brake-to-anchor, and don't cache the all-blocked verdict.
4. **Hoist the player enumeration** out of the per-NPC sleep-check loop.
5. **Land the blackboard `Owner` startup fix** (Wizden #40244 port).
6. **Upstream the `Inventory`/`FreeHands` copy-paste fix** in `NPCBlackboard`.

### Phase 1 — core, gated by a spike

Spike first: prove snapshot gather (especially LOS) scales. If it does, build Core/ + Sensors/ and migrate the ship archetypes. Verification is the plan benchmark (main-thread time and allocations), a deliberate parallel stress test (integration tests force single-threaded execution and will never catch races), and two-client in-game checks.

### Phase 2 — orchestration tiers

Director/Commander/Squad/Agent on top of a proven core, plus the first coordinated encounter built on it.

## Open questions

- Director shape: encounter/wave pacer vs fleet tactical coordinator.
- The concrete agent-count scaling target.
- Whether patrol/wander lands in Phase 1 (as the first new sensor + behavior pair, it is a good proof of the authoring loop).

## How to contribute a behavior (once Phase 1 lands)

To add a new ship behavior:

1. Create `Behaviors/Ship/YourBehaviorOperator.cs` implementing the operator interface.
2. Declare any new blackboard keys next to the module that writes them.
3. Add your compound under `Resources/Prototypes/_Triad/AI/<archetype>/`.
4. Add a golden plan test with a recorded snapshot.

If step 2 tempts you to write to a key another module owns, stop and add a sensor instead. That rule is what keeps this system safe to touch.
