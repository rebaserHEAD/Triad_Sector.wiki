**Status:** discussion
**Verified:** 2026-08-10 against `origin/main` @ `26b590699d`, plus a prior-art pass on 2026-08-10 over Bungie's first-party Halo 2 AI documentation and the GDC 2005 proceeding behind it
**Scope:** how behaviors are structured, selected, parameterized and authored, independent of what any individual behavior does. The behavior roster lives on [NPC Agent Behaviors Design](NPC-Agent-Behaviors-Design), sensing on [NPC Perception Design](NPC-Perception-Design), and the planner and tiers on [NPC and Drone AI Rewrite Design](NPC-and-Drone-AI-Rewrite-Design).

Bungie published both the Halo 2 behavior list and the GDC proceeding explaining the architecture behind it. Read together they answer several questions this project already had open, and this page records which of their structural ideas we are adopting, which we are not, and why.

> **This is adoption from one source and that is a risk.** The "What does not transfer" section exists to keep it honest. Halo is a single-player game with designer-authored encounters and hand-placed spatial annotation; we are persistent multiplayer on player-built and procedurally generated grids.

## Ideas we are adopting

### Prioritized lists with interruption

Halo's most common decision scheme: "march down a prioritized list of the children. The first one that can run, does, but higher-priority siblings can always interrupt the winner on subsequent ticks."

The first half is already our compound shape, which lists fallback branches in priority order with idle last. The second half is what we lack. Upstream HTN cannot continuously evaluate a condition during execution, which is why `RequireAnchored` and `RequirePowered` were smuggled into ship operators' `Update`. Re-testing higher-priority siblings each tick is the general fix for that whole class of workaround.

### Impulses are not behaviors

An impulse is "a free-floating trigger which provides a binary relevancy, but is itself merely a reference to a full behavior." It has no duration and never appears in the behavior stack.

Much of Halo's roster is impulses rather than behaviors: `Danger cover impulse`, `Evasion impulse`, `Dive impulse`, `Proximity retreat`, `Grenade impulse`. In HTN terms those are branch preconditions, not tasks. Recognizing the split means a large fraction of the roster on [NPC Agent Behaviors Design](NPC-Agent-Behaviors-Design) costs a guard rather than an operator.

### Relevancy tagging as bitvectors

Rather than each behavior re-testing the same conditions, Halo encodes common relevancy requirements as bitvectors covering things like alertness level and vehicle status, then uses them both to skip checks and to make whole branches unavailable.

This matters to us for a reason beyond performance. The rewrite's purity gate is blocked by preconditions touching the live world during planning, and an audit found 12 of roughly 20 doing exactly that. If a sensor computes a relevancy bitvector once per agent per tick and preconditions read only the bitvector, most of those preconditions become snapshot-pure by construction. This is the most direct answer found so far to the constraint the Phase 1 spike is gated on.

### A per-target knowledge record

Halo keeps a "prop" per perceivable target holding perception data, per-target behavior state, and search failure history, and is explicit that it diverges from truth: "the actor can believe things that are not true, and we now enter the realm of AI that can be tricked, confused, surprised, disappointed."

This is Thief's sense links arrived at independently by a second shipped game. Two convergent sources is the strongest signal available for the record-not-a-flag decision on [NPC Perception Design](NPC-Perception-Design).

### A memory taxonomy with stack-scoped allocation

Halo splits agent memory four ways: per-behavior persistent, per-behavior short-term, per-object, and per-object-per-behavior. Persistent state is allocated only for behaviors currently in the stack rather than for the whole tree, which they cost at roughly 25 KB against 192 KB for 100 actors.

This is a concrete answer to a known bug factory in our stack. Our operators are prototype-owned singletons, so per-NPC state has nowhere to live except smeared onto the shared blackboard, and `ShipMoveToOperator._raisedEvent` and `ShipFireGunsOperator.wasTarget` are the live casualties. A typed memory taxonomy belongs in the new `Core/`.

### Styles as allowlists and blocklists

A style is a set of permitted or forbidden behaviors: defensive disallows charge and search, aggressive disallows self-preservation, noncombatant permits only idle and retreat.

This is a filter over the branch set rather than a parameter sweep, and it is the cheapest authoring surface on this page. One behavior set plus a handful of styles replaces writing a compound per archetype.

### Hints attached to prototypes, not maps

Halo's hints carry information "too expensive (or impossible) to derive at run-time": firing position, cover, concealment, search position, sniping position, climbable, vaulting, interesting-to-look-at, interesting-to-touch, interesting-to-destroy, no-stopping and no-travel zones. Crucially they can attach to **object types**, "so that the designer need not place a copy of the same hint on every tree."

That last property is the one that transfers best, because SS14 is built from prototypes with inheritance. A hint component on a prototype makes every table climbable, every locker searchable and every window a sniping position with no map annotation at all. Halo had to build this; we get it from the prototype system we already have. This resolves the hand-placed-versus-generated question left open on [NPC Agent Behaviors Design](NPC-Agent-Behaviors-Design) in favor of neither: hints ride on prototypes.

The second half of Halo's spatial model matters to us more than the first. Static firing positions are hand-placed because designers can do that once per level, but positions around **dynamic** obstacles are generated at runtime: "if an actor is looking for cover, it will generate firing points around nearby obstacles", specifically vehicles, destructible blocks, and other actors. Bungie even sketches an object that offers cover "only if you melee me first".

Our world is entirely the dynamic case. Every wall is a destructible anchored entity on a player-built or procedurally generated grid, so the runtime-generation path is the only one that applies and the hand-placed path never does. That is a useful inversion to hold: the part Halo treated as the fallback is our default.

### Archetype variation by capability, not by allowlist

Halo varies archetypes with styles, meaning explicit allowlists and blocklists over behaviors. F.E.A.R. reaches the same end differently: an agent simply cannot plan a branch whose actions it does not possess. Orkin's example is a rat carrying the same goal set as a soldier, `Patrol` and `KillEnemy`, that never attacks anything because it has no offensive actions.

We should prefer F.E.A.R.'s version, because it is what SS14's component model already expresses. A creature with no ranged weapon component cannot plan a ranged branch, with no list to maintain and no way for the list to drift from the entity's actual capabilities. Styles stay available as an override for the cases capability cannot express, such as a fully armed guard told to hold fire.

### Two primitives, with variation in data

F.E.A.R.'s finite state machine has two meaningful states, `Goto` and `Animate`, on the observation that "all A.I. ever do is move around and play animations." A third, `UseSmartObject`, is a data-driven variant of `Animate`. Everything else lives in the planning layer, which decides when to transition and with what parameters.

Our operator set is much larger and a good part of it is interaction and animation variants. This is worth holding as a target rather than a refactor: the fewer operator classes a new behavior needs, the closer we get to the rewrite's stated goal of adding a behavior without touching existing files. Orkin's payoff was exactly that, adding "turn on the lights" became one action with preconditions and effects rather than revisiting the state machine inside every goal.

### Anti-dithering knobs

Halo 3 ships two per-task fields, an **exhaustion delay** preventing a unit from entering a new task for a set time, and a **max duration** preventing it from staying in one beyond a set time. Two small numbers that directly address the coherence cost below. We have neither, and behavior thrash is the most likely first complaint about any of this.

### Two design principles

"Value explicitness above all other things", and "take something that works and then vary from it". The second is already how SS14 prototypes compose.

## What does not transfer

**Hand-placed firing positions and zones.** Halo's spatial annotation assumes a designer laying out an authored encounter. Our grids are player-built ships and procedurally generated POIs, so nothing hand-placed survives contact. This is why the hint idea only transfers in its prototype-attached form.

**The parameter-explosion framing.** Halo needed a hierarchical `.character` file system to avoid roughly 10,350 numbers across 115 behaviors and 30 character types. SS14 prototype inheritance already solves that, so we adopt the conclusion without needing the mechanism.

**Vehicle and formation subtrees.** No current equivalent, and formations are explicitly scripted in Halo rather than autonomous.

**Designer-scripted orders.** Halo's orders come from a level designer writing an encounter. Our Director tier is procedural, so the order mechanism transfers but its authoring model does not.

## Complexity costs, which we should adopt as a checklist

Bungie names four, and all four apply to us:

| Cost | What it means here |
|---|---|
| Coherence | Behavior dithering. Rapid switching reads as broken |
| Transparency | Players must be able to perceive the reasoning, which is the same point as the legibility rule on [NPC Agent Behaviors Design](NPC-Agent-Behaviors-Design) |
| Runtime | Halo's budget was 30 Hz. Ours is the tick, against a subsystem where graph maintenance already dominates |
| Mental bandwidth | Contributors lose control when the system becomes inscrutable, which is the stated motivation for the whole rewrite |

> **Note:** Bungie shipped an in-game emotion visualizer (`ai_render_emotions 1`) showing how much danger a selected character believes it is in, alongside toggles for rendering all actors, objectives, paths, command scripts, and sector BSPs. Five or six console switches covering knowledge, intent, and movement. That is the strongest external support found for the rewrite's decision to ship `Debug/` in the first phase rather than last, and it is a usable target list for what ours should show.

## Open questions

- Whether to model danger as a first-class derived scalar, as Halo does, feeding self-preservation, retreat, and crouch decisions from one input rather than from separate conditions.
- Which relevancy bits are worth putting in the bitvector, and whether the set is fixed or per-archetype.
- Whether styles are a prototype field, a separate prototype type, or a component.
- Which hint types earn their keep. Climbable and search-position are clearly useful; the interesting-to-look-at family is flavor and may not.

## Verification status

**Verified against `origin/main` @ `26b590699d`.** The claims about our own stack: singleton operators and the two named leaked fields, the smuggled `RequireAnchored` and `RequirePowered` checks, compound branch ordering with idle last, and prototype inheritance being field-merge.

**Prior art, read 2026-08-10.** The Halo material is first-party documentation for a shipped game plus the GDC proceeding by its authors, which makes it unusually reliable as a description of what existed. It is not a controlled study, it reports one memory figure and no performance measurements, and none of its numbers are transferred here.

**Not measured at all.** Whether a relevancy bitvector actually makes our preconditions snapshot-pure in practice, which is the claim on this page with the most riding on it and the least evidence.

## Sources

- [Halo 2 AI Behavior List](https://learn.microsoft.com/en-us/halo-master-chief-collection/h2/ai/aibehaviorlist)
- [Halo 2 AI Engineering Outline](https://learn.microsoft.com/halo-master-chief-collection/h2/ai/aiengineeringoutline), for the hint taxonomy
- [Halo 2 AI Overview](https://learn.microsoft.com/halo-master-chief-collection/h2/ai/aioverview)
- [Handling Complexity in the Halo 2 AI](https://www.gamedeveloper.com/programming/gdc-2005-proceeding-handling-complexity-in-the-i-halo-2-i-ai), GDC 2005
- [Halo 3 AI Combat Status](https://learn.microsoft.com/halo-master-chief-collection/h3/ai/combatstatus) and [Exhaustion and Max Duration](https://learn.microsoft.com/halo-master-chief-collection/h3/ai/exhaustionandmaxduration)
- [Three States and a Plan: The A.I. of F.E.A.R.](https://www.gamedevs.org/uploads/three-states-plan-ai-of-fear.pdf), Jeff Orkin, GDC 2006
