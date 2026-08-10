**Status:** published
**Verified:** 2026-08-07 against `origin/main`. Three Phase 0 fixes shipped 2026-07-11; nothing else here is built. The IFF bullet under Why rewrite was corrected 2026-08-08 against `origin/main` @ `ec7d1b0096`. Status moved from `parked` to `published` on 2026-08-09 when the clean-sheet core was adopted as the agreed direction; the body of the page has not been re-checked since 2026-08-07.
**Scope:** the content-side NPC and ship drone AI brain, plus the orchestration layer above it. Mob steering and pathfinding are the body and are out of scope; they live on [NPC Mob Body Design](NPC-Mob-Body-Design). Upstream HTN stays in place for every archetype that has not migrated.

This page is the working design for rebuilding our NPC and ship drone AI. It exists so the next person who touches AI code has a map, a contract, and a way to verify they didn't break anything. The current system is largely untouched because nobody can predict what a change will break. Fixing that is a design goal, not a side effect.

> **Adopted 2026-08-09, and mobs are now in scope.** Nothing new is built on the inherited planner; the clean sheet is the foundation for mob behavior as well as ships, registered beside upstream HTN at the `NPCSystem.Update` seam (`Content.Server/NPC/Systems/NPCSystem.cs:175`). The mob body is a separate decision and lives on [NPC Mob Body Design](NPC-Mob-Body-Design).

**What runs today is documented separately**, starting at [NPC AI](NPC-AI) and continuing through [NPC AI HTN Core](NPC-AI-HTN-Core), [NPC AI Utility Queries](NPC-AI-Utility-Queries), [NPC AI Factions](NPC-AI-Factions), [NPC AI Mob Behavior](NPC-AI-Mob-Behavior), and [NPC AI Ship Drones](NPC-AI-Ship-Drones). Read those for the current shape; read this one for where it should go.

Resumption notes and the branch state live in [Potential Future Projects](Potential-Future-Projects).

## Why rewrite

The inherited stack is one brain and two bodies. The brain is upstream Wizden HTN (`Content.Server/NPC/HTN/`), planning over a per-NPC blackboard. The mob body is `NPCSteeringSystem` + `PathfindingSystem` + `NPCCombatSystem`. The ship body is the Mono layer (`ShipSteeringSystem`, `ShipTargetingSystem`) with the Crescent drone console as the only command input.

The problems are structural, not cosmetic. All of these are verified against current main:

- **The blackboard is a `Dictionary<string, object>`.** String keys, boxing, unchecked casts (`NPCBlackboard.cs`). No typo safety, no type safety, and no way to find who reads or writes a key except grepping a string across 88 HTN compounds.
- **Blackboard reads touch the live world.** The lazy defaults run `FindAccessTags` and `ActionBlockerSystem.CanMove` mid-lookup. This is why planning can never leave the main thread in its current shape.
- **Operators are singletons owned by the prototype.** Per-NPC state has nowhere to live except smeared onto the shared blackboard. This is a bug factory; the blackboard `Owner` startup fix (Wizden #40244) patched one instance of a whole class.
- **The planner re-decomposes the entire tree every cycle.** The early-out that would skip planning when the existing plan is still best is an unimplemented TODO in `HTNPlanJob.cs`. Ship AI sets `ConstantlyReplan`, so every drone replans everything every ~0.45s and usually discards the result. Each decomposition also shallow-clones the whole blackboard.
- **"Off-thread" planning is not off-thread.** The `JobQueue(0.004)` time-slices planning onto the main tick. It smooths spikes; it relieves nothing.
- **Failures jump containment.** If a planning job throws, `HTNSystem.UpdateNPC` removes the NPC's brain and then **rethrows into the system update**. One malformed compound or operator exception costs, at minimum, every other NPC's update that frame.
- **Only negative IFF.** This originally read "no IFF"; PR #332 fixed the hard part, and `NearbyNpcTargetsQuery` now skips targets friendly to the querying entity or to its grid. What is still missing is positive allegiance: a friendly faction makes a drone ignore you, and there is no way to express "defend this grid". Neutral traffic is expressible now, escorts and wingmen are not.
- **No idle behavior on ships.** A drone with no target has a failing plan and coasts on residual momentum. Any patrol or wander behavior must be built from scratch.
- **No memory or perception on mobs.** A mob cannot become alerted, because `NPCBlackboard` has no key for alertness to live in and every perception is a fresh radius query. Mob idle exists (`IdleCompound` picks a random accessible tile and waits) but there is no patrol, no investigate, and no search. Detail on [NPC Perception Design](NPC-Perception-Design).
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

Additionally, split state into two stores by role (a rule cribbed from Fluid HTN): the **predictive world state** holds only what the planner needs to predict outcomes, and it is the only thing snapshotted for planning. Object lists, lookup tables, and general getters live in a separate non-predictive store the planner never sees. A small predictive snapshot is a cheap clone, and cheap clones are what keep off-thread planning viable as key count grows.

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

## Threading model

Every AI stage follows one contract: **gather (main, cheap) → compute (parallel, pure) → apply (main, ordered)**. The main-thread slices are thin bookends; the fat middle fans out to the thread pool.

What computes in parallel, per agent:

- **Planning:** snapshot in, plan out. Pure function of the snapshot.
- **Steering:** the avoidance solve (sector fan, rotation, intercept heading) over already-gathered obstacle candidates, returning a thrust input.
- **Gunnery:** per-cannon intercept solves over gathered cannon transforms and target kinematics.
- **Sensors:** scoring and filtering over gathered candidate lists.

What stays on the main thread, always: broadphase and lookup queries, raycasts/LOS, all world writes, all event raising.

The module contract is what makes this safe permanently: the snapshot type has no write methods, so compute-stage code physically cannot touch the live world from a worker thread; single-writer keys and per-agent state isolation mean no cross-agent races by construction. Tier isolation adds another axis: Director, squads, and agents plan against separate blackboards and parallelize against each other.

> **Important:** three constraints govern this. (1) The thread pool is shared with physics broadphase and PVS, which already saturate cores in their phases; parallel AI wins only if it schedules into the gaps. Measure during the Phase 1 spike, don't assume. (2) Skip before you parallelize: continuation conditions and sensor time-slicing eliminate work, parallelism only spreads what's left. (3) Integration tests force single-threaded execution and will never catch a race; the deliberate parallel stress test in Phase 1 verification is the only pre-production place races can surface.

### Threading is invisible from the module layer

Contributors never write threading code; the scheduler owns all of it. Three surfaces keep it that way:

- **Pure stage functions.** A sensor or solver is snapshot in, result out. No parallel primitives, no thread decisions, and no system injection into compute-stage code; only actuators receive real systems. The stage signature is the threading contract, enforced by the compiler.
- **Declared inputs, not gather code.** Sensors declare what they need ("candidates with component X within range R", "LOS to my candidates") and the framework's gather phase fulfills the requests on the main thread. This is the Killzone 3 request-primitive pattern, and it lets the framework batch and dedupe queries across agents: thirty drones wanting nearby grids share one spatial query result, not thirty broadphase scans.
- **System-level knobs only.** A global `ai.parallel` kill switch (serial fallback, same results on one thread: the debugging and race-bisection mode), per-stage toggles, and a minimum batch size. Nothing threading-related is ever authored per-behavior in YAML.

The one place expertise can't be abstracted away: a genuinely new world-query type needs a new gather provider written framework-side by someone who understands the main-thread boundary. That cost is per query type, not per behavior, and it is the right place for the knowledge to live.

## Replan policy

The inherited planner replans on a fixed cadence, re-decomposes the whole tree, and has no working early-out. The replacement policy, taken from shipped systems (see Prior art):

- **Fixed-rate replanning is fine**; Killzone 3 shipped it. What makes it cheap is what surrounds it.
- **Continuation conditions:** each domain gets authored high-priority branches that check "is the current plan still valid" and decompose to a single `continue` task, telling the planner to stop. The common case becomes a shallow check, not a full decomposition.
- **MTR pruning, both modes:** compare method-index records so a new plan only replaces the current one when *every* index is equal-or-higher priority, and pass the current plan's MTR into the search so lower-priority branches are culled during decomposition instead of after it.
- **Never replan off your own effects.** A task applying its planned effects is not new information; the plan was found with those changes in mind. Only external world-state changes (and plan completion/failure) count.
- **A variety knob from day one.** Production experience (Ubisoft's GOAP postmortem) says "always pick the optimal plan" reads as robotic; recency-based cost penalties on recently-used methods beat pure priority order for pacing. Build the hook now even if the first archetypes don't use it.
- **Commit windows:** for actions that must not be interrupted (a ship mid-burn, an animation), gate *sensing* rather than special-casing the planner; a plan that receives no new facts has no reason to change.

## Orchestration tiers (later phase)

HTN all the way down: Director / Commander / Squad / Agent, each a server-only nullspace entity with its own blackboard as its information domain. Orders flow down through a per-tier order component (single writer per subordinate); telemetry flows up. Per-tier isolation gives both parallelism and imperfect-information gameplay.

Collapse is graceful in both directions: every agent has a base-instinct floor (the lone carp case is the common case), and coordinated branches gate on soft orders above it. Succession is eligibility-gated; orphaned agents either degrade to instinct or re-attach to a surviving tier.

**Halo 3's leadership system is close prior art and it is cheaper than this design assumes.** Reviewed 2026-08-10. Four things transfer:

- **Leadership is emergent from rank, not authored.** "When a group of characters shares an objective, the highest ranked character in that group will be assigned the leadership of all the other characters in that objective." Ties produce one leader and the rest become peers; everyone else is a follower. A squad forms from a per-prototype rank plus a shared objective, with no squad entity to construct or maintain. That is a materially cheaper starting point than building the Squad tier as an entity first.
- **Hierarchy is expressed spatially through position filtering.** The leader draws from a restricted subset of firing positions toward the back of the encounter and near whatever the group is protecting; followers fan out in front. The visible command structure is a filter over existing positions, not new behavior.
- **Orders synchronize phase, not action.** The group pauses before engaging until the leader orders the attack, and the leader likewise orders the search and the grenade barrage. Orders gate transitions between phases rather than dictating what each member does inside one, which is consistent with the soft-order rule above.
- **Killing the leader breaks the group, per archetype and temporarily.** See the break table on [NPC Agent Behaviors Design](NPC-Agent-Behaviors-Design). This is the succession question answered from the other direction: rather than promoting a replacement, the group degrades visibly and then recovers.

One small feature worth stealing outright: Halo's squad patrol slows faster units so they do not outrun slower ones. Trivial, and it is most of what makes a mixed group read as a group.

**Halo 2 also specifies the order mechanism itself, which is the part this design leaves vaguest.** An order is an association of a location and a style, given to a squad, carrying a set of **ending conditions** that say when it is complete. The published conditions are: more or fewer than X actors alive in the squad, squad at X strength, enemy sighted, unopposable enemy within X distance, after X ticks, alerted by squad X, and an arbitrary script-specified condition. Any combination can end an order, and each set of ending conditions names the **next order**, so orders link into an **order tree** with branches for different battle outcomes.

Two mechanics on top of that are worth carrying. Orders given to a node in the squad tree **filter down to its children**, unless an order is **locked**, in which case no parent-level order can override it; when a locked order ends, its next order takes over, and if there is none the squad falls back to the nearest ancestor's order. That is a concrete, tested answer to the order-reconciliation question this page currently resolves only in principle. Orders also carry an explicit debug flag that logs start and stop.

> **Note:** the ending-condition list is the useful half. Our Director is procedural rather than designer-scripted, so the authoring model does not transfer, but "an order is a location, a style, and a set of conditions naming what comes next" is a data shape we can generate as easily as a designer can write it.

**Player modeling, recorded as an idea rather than a decision.** Bungie floated mapping a player's recent behavior to a discrete style ("sniper mode", "aggressive mode"), exposed to script and usable as an order ending-condition. For a persistent multiplayer sector that is a Director-tier input with obvious appeal and obvious risk, and it is noted here only so it is not re-derived from scratch later.

**The instinct floor is patrol, investigate, alert, and search, and it is load-bearing twice over.** It is what every agent falls back to, and following the Killzone 3 precedent this design cribs from, a squad perceives nothing directly and builds its world state entirely from member messages. Mob perception is therefore not a mob feature the tiers will duplicate later; it is the only sensory input the tiers will ever have. That has a consequence for how it is built: a stimulus must be a record carrying position, kind, strength, and timestamp with decay, not a boolean alert flag, because a flag produces the same visible behavior and none of the substrate.

None of it exists today, and both halves are designs in their own right: [NPC Perception Design](NPC-Perception-Design) for how an agent comes to know something, and [NPC Agent Behaviors Design](NPC-Agent-Behaviors-Design) for what it does about it.

## Prior art (verified sources)

Researched 2026-07-10: a multi-source pass with adversarial claim verification, plus a direct read of the primary texts. What we crib, per source:

**Killzone 3 multiplayer bots (Straatman/Verweij et al., Game AI Pro ch. 29; the ancestor of Guerrilla's Decima HTN).** The closest shipped match to this design. Three-layer hierarchy (commander → squad → individual), every layer an HTN agent with its own world state. Squads perceive nothing directly; their world state is built entirely from member status messages, and their primitive tasks are orders pushed into members' RTS-style command queues (new orders overwrite unless sequenced). Specialized solvers (position picking, path queries) are exposed to the domain as precondition-callable services that bind variables, and upper tiers reason over a clustered strategic graph rather than raw navigation data. Also the source of continuation conditions (see Replan policy) and build-time domain compilation.

**"Exploring HTN Planners through Example" (Humphreys, Game AI Pro ch. 12; Transformers: Fall of Cybertron).** The paper the inherited planner is derived from, and the canonical MTR description (both compare and in-search-culling modes; see Replan policy). Sensors are time-sliced systems that write world state; the planner reads only the snapshot. On partial plans: author them into the domain rather than automating plan splitting, which skips validating later preconditions.

**Decima / Horizon Zero Dawn (Guerrilla first-party writeups).** HTN is not used standalone: method selection combines HTN with utility scoring, squad coordination is a dedicated system on top, and the planner does Prolog-style backtracking over preconditions with a purpose-built flow-visualization debugger. Treat debug tooling as part of the planner, not an accessory.

**Fluid HTN (ptrefall, C#).** The cleanest open C# reference: total-order forward decomposition to a flat primitive-task queue, plan-time effects applied during search and rolled back before execution, and the predictive-WorldState-vs-auxiliary-blackboard split adopted in the module contract above.

**GTPyhop (Nau).** Academic confirmation that total-order-only decomposition is a legitimate, well-studied simplification, and the reference for task+goal unification if the Director tier ever wants goal-directed reasoning ("control this sector") on top of task trees.

**Ubisoft Quebec GOAP postmortem (AC Odyssey / Immortals).** The cautionary tales: unconstrained planners produce technically-valid, designer-unintended sequences, and optimal-plan selection reads as robotic in a live game (hence the variety knob in Replan policy).

## Migration and coexistence

The new core registers beside upstream HTN at the `NPCSystem.Update` seam. Adoption is **per entity**: an archetype migrates by swapping its brain component. Everything else keeps running on upstream HTN.

This is not temporary scaffolding. Upstream merges will keep importing mobs wired to Wizden compounds, and those keep working untouched, forever if need be. Nothing is big-banged, and any migrated archetype can fall back by reverting its brain component.

Ship archetypes were chosen to migrate first, because they are the simplest brains in the tree (three operators, no pathfinding, no interaction ladder) and they are where the pain reports came from. That ordering is reopened as of 2026-08-09 now that mobs are in scope: the ship ladder proves the plumbing but exercises no sensors, while the mob instinct floor stresses the gather-phase line of sight the Phase 1 spike exists to test. See Open questions.

## Phasing

### Phase 0: no-regrets fixes (shippable now, independent PRs)

Each of these stands alone and none is wasted if the rewrite stalls. Three of the six shipped on their own merit while the rewrite sat parked.

**Shipped 2026-07-11, all on `origin/main`:**

1. **Contain the planning-job rethrow** so one bad NPC cannot take the frame down. PR #330 (`c816e2a8a8`).
2. **Wire factions into ship targeting.** `NearbyNpcTargetsQuery` now routes through `NpcFactionSystem.GetNearbyHostiles`. PR #332 (`a2156632d4`).
3. **Land the blackboard `Owner` startup fix** (Wizden #40244 port). PR #331 (`40a7241884`).

**Remaining:**

4. **Fix the avoidance park.** When every evasion sector is blocked, pick the least-bad sector and keep moving instead of brake-to-anchor, and don't cache the all-blocked verdict.
5. **Hoist the player enumeration** out of the per-NPC sleep-check loop.
6. **Upstream the `Inventory`/`FreeHands` copy-paste fix** in `NPCBlackboard`.

### Phase 1: core, gated by a spike

Spike first: prove snapshot gather (especially LOS) scales. If it does, build Core/ + Sensors/ and migrate the ship archetypes. Verification is the plan benchmark (main-thread time and allocations), a deliberate parallel stress test (integration tests force single-threaded execution and will never catch races), and two-client in-game checks.

**Migration ladder.** Three rungs, each adding exactly one module:

1. **Player autopilot.** The degenerate case: one blackboard key, no sensors, no guns, one behavior. Proves the pipeline end-to-end (typed key → planner → behavior → steering actuator) with a built-in QA harness: a human clicks the destination and watches. Proves the plumbing, not the planner. Player-facing, so rung one ships behind observation with the per-entity fallback ready.
2. **Rammer.** Adds the first sensor (target acquisition) and continuation conditions. Still no guns.
3. **MPulsar / Medusa.** Adds gunnery and the full combat loop: replan policy, MTR, IFF, the works.

> **Important:** the autopilot port must preserve the console-vs-core `ManageDampening` gate (regression #4064): only NPC cores auto-manage inertia dampening, never player consoles, or autopilot stomps the pilot's Drive/Cruise/Park selection every tick. This constraint becomes a golden test in rung one.

### Phase 2: orchestration tiers

Director/Commander/Squad/Agent on top of a proven core, plus the first coordinated encounter built on it.

## Verification status

**Verified.** The three shipped Phase 0 fixes are on `origin/main` as PR #330, #331 and #332, re-confirmed 2026-08-07. The prior-art sources listed above were read directly, not cited from notes.

**Audited, not measured.** The 12-of-~20 preconditions and 11 operators touching the live world during planning came from a read of the tree at the time this page was written. It has not been re-checked since, and upstream merges land new compounds regularly.

**Unmeasured.** Everything about the new core's cost. No benchmark exists, no spike has been run, and the parallel-safety claim rests on the type system rather than on a race test. That is exactly what Phase 1 is gated on.

## Open questions

- Director shape: encounter/wave pacer vs fleet tactical coordinator.
- The concrete agent-count scaling target.
- Whether the mob instinct floor is a better Phase 1 spike subject than the ship archetypes. Patrolling and searching mobs stress gather-phase LOS continuously; autopilot is described below as the degenerate case with one key and no sensors, so it proves the plumbing without testing the constraint the spike exists to test. Deciding this also decides whether the migration ladder still starts with ships.
- Whether the base-instinct floor (patrol, investigate, alert, search) is a Phase 1 deliverable or waits for Phase 2. It is the foundation the tiers collapse back to and the only sensory input a squad will ever have, so it cannot come after the tiers.

## How to contribute a behavior (once Phase 1 lands)

To add a new ship behavior:

1. Create `Behaviors/Ship/YourBehaviorOperator.cs` implementing the operator interface.
2. Declare any new blackboard keys next to the module that writes them.
3. Add your compound under `Resources/Prototypes/_Triad/AI/<archetype>/`.
4. Add a golden plan test with a recorded snapshot.

If step 2 tempts you to write to a key another module owns, stop and add a sensor instead. That rule is what keeps this system safe to touch.
