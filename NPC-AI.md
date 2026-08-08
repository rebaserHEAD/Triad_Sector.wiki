**Status:** committed
**Verified:** 2026-08-08 against `origin/main` @ `ec7d1b0096`
**Scope:** how NPC decision-making is put together in this fork, why it is shaped this way, and which layer owns what. Field-level detail lives on the reference pages linked below. The proposed replacement is [NPC and Drone AI Rewrite Design](NPC-and-Drone-AI-Rewrite-Design), not this page.

Everything in Triad that thinks for itself runs on the same machine: a space carp, a security turret, a combat drone the size of a shuttle, and the autopilot on a player's helm console. That is not an accident of naming. They all carry the same `HTN` component, plan through the same planner, and are woken and slept by the same loop.

What differs is the **body** the plan drives. There is one brain and two bodies.

## One brain, two bodies

```mermaid
flowchart TD
    subgraph BRAIN["Brain (shared)"]
        BB[NPCBlackboard<br/>Dictionary&lt;string, object&gt;]
        PL[HTNPlanJob<br/>decompose to a task list]
        EX[HTNSystem.Update<br/>run current operator]
        BB --> PL --> EX --> BB
    end
    subgraph MOB["Mob body"]
        MS[NPCSteeringSystem<br/>context steering]
        PF[PathfindingSystem<br/>A* over nav polys]
        CB[NPCCombatSystem<br/>melee + ranged]
    end
    subgraph SHIP["Ship body"]
        SS[ShipSteeringSystem<br/>sector avoidance + thrust]
        ST[ShipTargetingSystem<br/>per-cannon intercept]
    end
    EX -->|MoveToOperator, MeleeOperator, GunOperator| MOB
    EX -->|ShipMoveToOperator, ShipFireGunsOperator| SHIP
```

The brain is upstream Wizden's hierarchical task network. An `htnCompound` prototype is a list of **branches**, each branch a list of **tasks** guarded by **preconditions**. The planner walks that tree depth-first, backtracking when a branch fails, and emits a flat queue of primitive tasks. Each primitive task carries one **operator**, which is the C# that actually does something. Full mechanics: [NPC AI HTN Core](NPC-AI-HTN-Core).

Operators do not usually act directly. The movement and combat operators are thin: they copy their authored settings onto a runtime component (`NPCSteeringComponent`, `ShipSteererComponent`, `ShipTargetingComponent`) and then poll it for a status. The component is what a body system picks up and drives every tick. This split is the single most important thing to understand about the stack, because it means **the body keeps running when the brain stops**, which is the root of more than one shipped bug (see Where it leaks, below).

Target selection is a third mechanism again, the utility system: a scored query over nearby entities, run either once at plan time or repeatedly by a **service** attached to a task. See [NPC AI Utility Queries](NPC-AI-Utility-Queries).

## Where each page picks up

| Page | Covers |
|---|---|
| [NPC AI HTN Core](NPC-AI-HTN-Core) | blackboard, compounds, branches, operators, the planner, the update loop, sleep and wake, throttles, debug surface |
| [NPC AI Utility Queries](NPC-AI-Utility-Queries) | how a target gets picked: queries, filters, considerations, curves, scoring, services |
| [NPC AI Factions](NPC-AI-Factions) | who counts as hostile, the relation model, per-entity exceptions, and ship IFF |
| [NPC AI Mob Behavior](NPC-AI-Mob-Behavior) | the mob body: context steering, pathfinding, melee and ranged combat, the mob brain roster |
| [NPC AI Ship Drones](NPC-AI-Ship-Drones) | the ship body: steering and gunnery, the brain catalog, where drones spawn, the drone console |
| [Authoring an NPC Brain](Authoring-an-NPC-Brain) | the practical recipe for adding a new behavior |

## Why it is shaped this way

**HTN came from upstream and was never replaced.** Wizden's implementation is derived from Troy Humphreys' Game AI Pro chapter on HTN planners. It landed with mobs in mind: an entity that walks, holds things, and hits things. Every design assumption follows from that. Blackboard defaults like `MeleeRange` (1 m) and `VisionRadius` (10 m) are baked into `NPCBlackboard` as globals, and the lazy key defaults reach into hands, inventory, and `ActionBlockerSystem` mid-lookup.

**The ship layer was bolted on by Monolith without changing the brain.** Rather than build a second planner, the Mono layer added two operators (`ShipMoveToOperator`, `ShipFireGunsOperator`) and two body systems, and reused everything above them. This is why a 200-tile combat drone is, structurally, a mouse: a fragile 100 HP entity anchored to a grid, carrying an `HTN` component whose plan happens to steer a shuttle instead of a pair of legs.

That reuse bought a lot. It also means the ship layer inherits every mob-shaped assumption, and the mob layer inherits every workaround the ship layer needed. `RequireAnchored` and `RequirePowered` exist on the ship operators purely because HTN cannot continuously evaluate a condition during execution, so the check had to be smuggled into the operator's `Update`.

**Player autopilot is an NPC.** `BaseComputerShuttle` carries an `HTN` component running `AutopilotShuttleCompound`. When a pilot clicks a destination, the console writes it onto its own blackboard and plans a single-branch move. The steering that results is the same `ShipSteeringSystem` code path a drone uses, answering the same `GetShuttleInputsEvent` a human at the helm answers. Every steering change lands on player ships, which is why three separate console carve-outs now exist in the code (see [NPC AI Ship Drones](NPC-AI-Ship-Drones)).

> **Important:** the steerer entity is the tell. For autopilot it sits on the shuttle console; for a drone it sits on the NPC core. Any new behavior that keys off "is this an NPC" must test that, not the presence of steering.

## The fork stack

Four forks contributed to what runs today, and the folder a file sits in tells you which.

| Layer | Path | What it owns |
|---|---|---|
| Wizden | `Content.Server/NPC/`, `Content.Shared/NPC/` | the whole HTN core, utility queries, mob steering, pathfinding, mob combat, factions |
| Frontier | `Content.Server/_NF/NPC/` | two stun considerations, hostile-mob deletion on protected grids, the `npc.max_updates` bump to 256 |
| Monolith | `Content.Server/_Mono/NPC/` | the entire ship layer, faction `neutral` and `defaultHostile`, the sleep-when-no-players loop |
| Crescent | `Content.Server/_Crescent/DroneControl/` | player-commanded carrier drones and their console |
| Triad | `Content.Server/_Triad/NPC/`, inline `// Triad:` edits | ship IFF, planner-failure quarantine, sleep teardown, the dampening gate, the avoidance scan throttle, the targeting-range reverts |

Monolith edits inside upstream files are marked `// Mono`, Frontier's `// Frontier`, ours `// Triad:`. There is no separate `_Triad/NPC` prototype tree; our YAML changes are inline edits to Mono files plus `Resources/Prototypes/_Triad/ai_factions.yml`.

## Where it leaks

These are the seams that have actually produced bugs, listed because knowing them is most of what makes this stack safe to touch.

**The body outlives the brain.** `SleepNPC` removes `ActiveNPCComponent`, which stops the HTN update. It does not stop `ShipSteeringSystem` or `ShipTargetingSystem`, which run off their own components on every tick regardless. Before `ShipNpcSleepSystem` landed, a drone whose target jumped away would sleep mid-chase and then fly itself across the sector on stale coordinates. The fix tears the steering and targeting components down on sleep, and deliberately exempts consoles, because autopilot depends on exactly this behavior to keep flying while its console brain is asleep.

**Operators are singletons owned by the prototype.** One `ShipMoveToOperator` instance is shared by every NPC using that compound. Any field on the operator is therefore shared state across all of them; `ShipMoveToOperator._raisedEvent` and `ShipFireGunsOperator.wasTarget` are both live examples. Per-NPC state has nowhere to go except the blackboard.

**Blackboard reads touch the live world.** `NPCBlackboard.TryGetEntityDefault` calls `AccessReaderSystem.FindAccessTags` and `ActionBlockerSystem.CanMove` during a lookup, including from the planning job. This is the constraint that keeps planning on the main thread.

**A failing plan does not stop the ship.** With no target, every attack branch's precondition fails, the plan goes null, and the planner retries on a loop. The steerer stops receiving input but the hull keeps its momentum, because nothing brakes it. There is no patrol, idle, or flee behavior on any ship brain.

**Throttling only covers the brain.** `npc.max_updates` (256) bounds how many HTN brains update per tick. Ship steering and gunnery run per tick per entity outside that budget, so the real fleet-scale cost is the per-drone obstacle broadphase scan, and sleep is the only thing that bounds it.

> **Note:** the fix for most of these is the parked rewrite, not another patch. If you are about to add a fourth "except consoles" carve-out or a second place that scrubs blackboard keys on teardown, read [NPC and Drone AI Rewrite Design](NPC-and-Drone-AI-Rewrite-Design) first.

## Where the code lives

| Concern | Path |
|---|---|
| HTN planner, tasks, operators, preconditions | `Content.Server/NPC/HTN/` |
| Blackboard | `Content.Server/NPC/NPCBlackboard.cs` |
| Update loop, sleep and wake | `Content.Server/NPC/Systems/NPCSystem.cs` |
| Utility queries, considerations, curves | `Content.Server/NPC/Queries/`, `Content.Server/NPC/Systems/NPCUtilitySystem.cs` |
| Mob steering, pathfinding, combat | `Content.Server/NPC/Systems/`, `Content.Server/NPC/Pathfinding/` |
| Factions | `Content.Shared/NPC/Systems/NpcFactionSystem.cs` |
| Ship steering, gunnery, ship operators | `Content.Server/_Mono/NPC/HTN/` |
| Player-commanded drones | `Content.Server/_Crescent/DroneControl/` |
| Triad sleep teardown | `Content.Server/_Triad/NPC/ShipNpcSleepSystem.cs` |
| Mob compounds and utility queries | `Resources/Prototypes/NPCs/` |
| Ship compounds | `Resources/Prototypes/_Mono/NPCs/Shuttle/` |
| Drone brain entities | `Resources/Prototypes/_Mono/Entities/Mobs/NPCs/ai.yml` |
| Factions | `Resources/Prototypes/_Triad/ai_factions.yml`, `Resources/Prototypes/NPCs/factions.yml` |
