**Status:** discussion
**Verified:** 2026-08-10 against `origin/main` @ `26b590699d`
**Scope:** what a single NPC does on its own, absent any order from above: the behavior roster for ranged, melee, and creature archetypes, and what each one costs to build. Squad and higher coordination is deliberately out of scope. Sensing lives on [NPC Perception Design](NPC-Perception-Design); the planner lives on [NPC and Drone AI Rewrite Design](NPC-and-Drone-AI-Rewrite-Design).

The agent tier is where the behavior lives. This page is the roster of individual behaviors we want, sorted by what it costs to get each one, so that an initial set can be chosen on evidence rather than appetite.

> **Coordination is not on this page and that is deliberate.** The tiered design gates coordinated branches above the instinct floor as soft orders, never as a hard override, so anything built into an individual brain that assumes a squad is work to unpick later.

## Why the individual tier first

Three reasons, and they compound.

**It is the common case.** The tiered design's graceful-collapse rule puts a base-instinct floor under every agent and treats the lone carp and the lone medibot as the normal situation, not the degraded one. Individual behavior runs whether or not the tiers ever ship.

**It is where the prior art puts the richness.** Thief and Splinter Cell: Blacklist are both individual AI with light peer propagation. What players read as intelligence comes from one agent's sensory model and awareness ladder, not from coordination. Blacklist's social pillar is an individual's awareness of others, not coordinated action.

**It is the cheaper half.** Almost everything below is a compound or a small operator. Coordination needs the Director, Commander, and Squad tiers to exist first.

## The roster

Sorted by cost. "Authorable" means a YAML compound over operators that already exist, with no C# at all.

| Behavior | Archetype | Cost | Basis |
|---|---|---|---|
| Retaliate when damaged | All | Exists | `NPCRetaliationSystem`, via faction exception |
| Weapon pickup and ammo seeking | Ranged | Exists | `SimpleHumanoidHostileCompound`, `TargetAmmoCon` |
| Grazing and feeding | Creature | Exists | `RuminantCompound`, `MouseCompound` |
| Sidestep under fire | All | Authorable | `JukeType.AdjacentTile` |
| Kite, hold range against a closing target | Ranged | Authorable | `JukeType.Away` plus `TargetDistanceCon` |
| Bark on awareness change | All | Authorable | `SpeakOperator`, `SayKeyOperator` |
| Investigate a stimulus | All | Needs perception | move to last known position, look around |
| Search an area, then give up | All | Needs perception | sweep accessible points, decay out |
| Fire at a last known position | Ranged | Needs perception | rather than dropping the target instantly |
| Stay alert while evidence is present | All | Needs perception | Blacklist's body-visible rule |
| Wake on noise | Creature | Needs perception | trivial once stimuli exist |
| Patrol a route | All | New code | operator plus route markers |
| Flee at low health | Creature, Melee | New code | nothing of the kind exists |
| Return to a home position | Creature | New code | nothing of the kind exists |
| Break line of sight when hurt | Ranged | New code | reuses existing sight checks, no cover nodes |
| Telegraph a charge or wind-up | Melee | New code | plausibility, not capability |

> **Note:** barks are the highest perceived intelligence per line of code on this page and they need no new systems. Blacklist's tiered dialogue, from "I saw something" up to "I saw the light go out over there", is most of what makes their guards read as thinking.

## The three genuine gaps

Three entries above are absent from the codebase entirely rather than merely unauthored, and they are the ones worth arguing about.

**There is no flee.** `EscapeOperator` sounds like retreat and is not: it opens entity storage that the NPC is locked inside, and it is namespaced under `Operators.Combat.Melee`. No brain in the tree disengages from a threat for any reason. On a fork where players hunt mobs through expeditions and POIs, a creature that breaks off at low health changes encounter feel more than most combat tuning would.

**There is no leash.** Nothing bounds how far a mob can be pulled from where it spawned, so a player can walk any encounter anywhere. A home position and a radius is small and it closes a whole class of encounter degradation.

**There is no positional retreat for ranged.** Breaking line of sight when hurt reuses sight checks we already run. Real cover, meaning Blacklist's TEAS-style annotated cover nodes, is a much larger system and is not proposed here.

## Decisions

### Proposed

- Start with the authorable set plus barks, because it proves the authoring loop with no C# and gives an immediate readability win.
- Build flee and leash as the first new operators, because they are absent, small, and change encounter feel.
- Keep every behavior individually valid with no reference to peers, so soft orders can gate branches above them later without rework.
- Treat plausibility as the acceptance test, per Blacklist: an agent that is never obviously stupid beats one that is occasionally clever.

### Open

- Whether flee is universal or per-archetype, and what health fraction triggers it.
- The default leash radius, and whether it is per-prototype or global.
- Whether telegraphs need animation or sprite support to read, which would change their cost from small to medium.
- Whether patrol routes are hand-placed markers or generated from map annotations. Blacklist auto-generates its positional nodes from designer annotations rather than hand placement.

## Rejected

**Flanking and coordinated positioning.** Squad-tier behavior. Building it into individual brains now means unpicking it when the tiers land, and the tier design is explicit that coordination gates above instinct rather than replacing it.

**Cover-node systems.** Blacklist's TEAS auto-generates cover, traversal, and chokepoint nodes from designer annotations. That is a system of its own and far past an initial set. Break-line-of-sight covers most of the value for a fraction of the work.

## Verification status

**Verified against `origin/main` @ `26b590699d`.** That `EscapeOperator` opens entity storage rather than fleeing. That `JukeType` offers only `Away` and `AdjacentTile`. That no flee, retreat, or leash behavior exists on any brain or in any mob compound. That `SpeakOperator`, `SayKeyOperator`, `NPCRetaliationSystem`, `RuminantCompound`, and `MouseCompound` exist as described.

**Design authority, not measurement.** The Thief and Blacklist material, per the note on [NPC Perception Design](NPC-Perception-Design). Both are retrospectives on shipped systems.

**Not measured at all.** What any of this costs at POI population. The perception page carries an explicit warning that a sensory system can starve pathfinding, and every entry in the "needs perception" band inherits that risk.

## Upstream surface

Nothing, if the authorable set is built as compounds in our own tree and attached to archetype roots we own. Attaching a behavior to an unmigrated upstream brain is a one-line `rootTask` repoint carrying a `# Triad:` marker, per the migration note on [NPC and Drone AI Rewrite Design](NPC-and-Drone-AI-Rewrite-Design).
