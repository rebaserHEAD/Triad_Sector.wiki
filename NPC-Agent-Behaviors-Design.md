**Status:** discussion
**Verified:** 2026-08-10 against `origin/main` @ `26b590699d`, plus a prior-art pass on 2026-08-10 covering Halo 2's published behavior list and theHunter: Call of the Wild
**Scope:** what a single NPC does on its own, absent any order from above: the behavior roster for ranged, melee, and creature archetypes, and what each one costs to build. Squad and higher coordination is deliberately out of scope. Sensing lives on [NPC Perception Design](NPC-Perception-Design); the planner lives on [NPC and Drone AI Rewrite Design](NPC-and-Drone-AI-Rewrite-Design).

The agent tier is where the behavior lives. This page is the roster of individual behaviors we want, sorted by what it costs to get each one, so that an initial set can be chosen on evidence rather than appetite.

> **Coordination is not on this page and that is deliberate.** The tiered design gates coordinated branches above the instinct floor as soft orders, never as a hard override, so anything built into an individual brain that assumes a squad is work to unpick later.

## Why the individual tier first

Three reasons, and they compound.

**It is the common case.** The tiered design's graceful-collapse rule puts a base-instinct floor under every agent and treats the lone carp and the lone medibot as the normal situation, not the degraded one. Individual behavior runs whether or not the tiers ever ship.

**It is where the prior art puts the richness.** Thief and Splinter Cell: Blacklist are both individual AI with light peer propagation. What players read as intelligence comes from one agent's sensory model and awareness ladder, not from coordination. Blacklist's social pillar is an individual's awareness of others, not coordinated action.

**It is the cheaper half.** Almost everything below is a compound or a small operator. Coordination needs the Director, Commander, and Squad tiers to exist first.

**And some coordination is free.** F.E.A.R.'s squad layer is deliberately ad-hoc rather than a second planner, and Orkin reports that flanking and coordinated attacks "often emerge unintentionally when individuals move to the nearest valid cover positions". Coordinated-looking behavior can fall out of individual behavior plus a shared spatial constraint, with no coordination logic at all. That is another reason to spend here first: some of what looks like squad behavior is a side effect of getting the individual layer right.

## What the prior art settles

Halo 2's full AI behavior list is published, and it is the most useful artifact found for this page because it is an enumeration rather than a description. Four things in it change the roster below.

**Losing sight of a target is two phases, not one.** Halo separates `PRESEARCH`, entered the moment contact is lost, from `SEARCH`, entered once the target has been gone a while. Presearch holds suppressing fire at the last known position, destroying cover, and flushing with grenades; search holds investigate, pursue, and finally postsearch, which picks a point in the open near where contact was lost and gives up there. We had a single investigate-then-search step, which collapses a distinction that is doing real work.

**Disengaging is two behaviors, not one.** Halo's own note: "Self-preservation is a set of controlled cover-seeking/defensive behaviors. This is opposed to RETREAT, which is a full-on panic." One is tactical and stays in the fight, the other abandons it. Calling both "flee" loses the difference players actually read.

**Fleeing is not terminal.** `AMBUSH` is the subtree a retreating agent enters after cowering long enough: re-engage when the target comes close, when the target is vulnerable, or when there is nowhere left to run. Without a return path, a fleeing mob just leaves, which reads as a bug rather than as fear.

**Cheap triggers carry most of the weight.** Halo's retreat conditions are nearly all single-condition checks: low shields, a scary target, a peer dying (probabilistic), danger level, target proximity, being surprised, an overheated weapon, and for grunts specifically, the last nearby elite dying. `Charge when cornered` catches the pathological case where a cornered agent would otherwise jitter against a wall.

Two smaller lessons worth carrying. Halo's parameters live per-archetype in the character tag, which is the same shape as our per-prototype blackboard. And its `POSTCOMBAT` subtree contains `Check friend`, kneeling beside a dead ally to say something, and `Shoot corpse`. Both are pure flavor with no mechanical effect, and both shipped.

For creatures, theHunter: Call of the Wild contributes a different model. Animals are driven by needs (eating, drinking, sleeping, roaming between need zones) rather than by combat states, herds move when a leader decides and others follow after finishing what they were doing rather than departing in sync, and species carry distinct sensory profiles. Its load-bearing design lesson is about legibility: animals produce an audible alert before fleeing, because "if responses seemed random, players would perceive poor AI." A creature that flees silently reads as broken; one that calls first reads as alive.

### Scariness is one number, and it drives a lot

Halo 3 publishes two independent per-character values: a **leadership rank** and a **scariness**. They are genuinely independent, and the interesting cases are the asymmetric ones. A Hunter has rank 0 and scariness 16; a Brute Chieftain has rank 100 and scariness 6; a Grunt is 0 and 0.

Scariness is the input to Halo 2's `Scary target retreat` and `Scary-target-cover`, meaning "my target is facing me, is aware of me, and is very scary". So a single float per prototype, compared against the observer's own, drives an entire family of fear responses without any new system. It is the cheapest good idea on this page.

### Morale breaks are per-archetype, and they resolve

Halo 3's leadership system adds a **break**: kill the leader and the followers break, expressed differently per character type.

| Archetype | Break | Resolution |
|---|---|---|
| Brutes | Scatter to cover, or charge if the target is close | Re-emerge after a few seconds and resume |
| Grunts | Flee outright, seeking cover or just bumbling | Calm down once unthreatened and resume |
| Jackals | Huddle around a central point, crouched behind shields, still firing | Break the huddle once unthreatened and resume |

Three things to take from this. Break behavior is **per archetype**, so the same trigger produces visibly different creatures. Every break is **temporary and resolves back to normal**, which is the same rule as retreat needing an ambush path. And the huddle is not simply worse for the enemy: concentrated fire is dangerous but grenade-vulnerable, so breaking changes the tactical problem rather than ending it.

The stated design intent is worth quoting because it is the same lever as styles: this increases "the variety of encounter mechanics without requiring increased variations in character types". Variety from a mechanic, not from more prototypes.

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
| Alert call before fleeing | Creature | Authorable | `SpeakOperator`; makes detection legible |
| Suppressing fire at a last known position | Ranged | Needs perception | Halo presearch; reads as pinning the target |
| Investigate a stimulus | All | Needs perception | Halo search; go where you think it is |
| Pursue to a second guess | All | Needs perception | Halo pursuit; not finding it, pick another point |
| Give up in the open, then stand down | All | Needs perception | Halo postsearch; a visible end to searching |
| Stay alert while evidence is present | All | Needs perception | Blacklist's body-visible rule |
| Wake on noise | Creature | Needs perception | trivial once stimuli exist |
| Patrol a route | All | New code | operator plus route markers |
| Self-preserve: break line of sight when hurt | Ranged, Melee | New code | controlled, stays in the fight |
| Retreat: panic flight to a hiding point | All | New code | distinct from the above |
| Re-engage after retreating | All | New code | the return path that stops flight reading as a bug |
| Charge when cornered | Melee | New code | prevents jittering against a wall |
| Peer-death morale check | All | New code | probabilistic retreat when an ally dies |
| Fear a scary target | All | New code | one float per prototype, compared against your own |
| Break when the leader dies | All | New code | per-archetype expression, resolves back to normal |
| Return to a home position | Creature | New code | nothing of the kind exists |
| Need-driven idle: feed, drink, rest | Creature | New code | theHunter's model; partly exists as grazing |
| Herd follow with a leader | Creature | New code | followers finish their action first, no sync departure |
| Telegraph a charge or wind-up | Melee | New code | plausibility, not capability |
| Acknowledge a dead ally | All | New code | pure flavor, and it shipped in Halo |

> **Note:** barks are the highest perceived intelligence per line of code on this page and they need no new systems. Blacklist's tiered dialogue, from "I saw something" up to "I saw the light go out over there", is most of what makes their guards read as thinking. F.E.A.R. adds the ordering rule that makes it work: decide the action first, then pick dialogue to match, never the reverse. Orkin calls it smoke and mirrors, and notes players still came away believing the agents were taking verbal orders from each other.

## The three genuine gaps

Three entries above are absent from the codebase entirely rather than merely unauthored, and they are the ones worth arguing about.

**There is no disengagement of any kind.** `EscapeOperator` sounds like retreat and is not: it opens entity storage that the NPC is locked inside, and it is namespaced under `Operators.Combat.Melee`. No brain in the tree breaks off from a threat for any reason at any health. On a fork where players hunt mobs through expeditions and POIs, this is the single largest gap on the page. Per the prior art it is really three pieces: controlled self-preservation, panic retreat, and the ambush path back into the fight, and shipping retreat without the third makes mobs look broken rather than afraid.

**There is no leash.** Nothing bounds how far a mob can be pulled from where it spawned, so a player can walk any encounter anywhere. A home position and a radius is small and it closes a whole class of encounter degradation.

**There is no positional retreat for ranged.** Breaking line of sight when hurt reuses sight checks we already run. Real cover, meaning Blacklist's TEAS-style annotated cover nodes, is a much larger system and is not proposed here.

## Decisions

### Proposed

- Start with the authorable set plus barks, because it proves the authoring loop with no C# and gives an immediate readability win.
- Build the disengagement trio (self-preserve, retreat, re-engage) and leash as the first new operators, because they are absent, small, and change encounter feel. Do not ship retreat without re-engage.
- Model loss of contact in two phases rather than one, per Halo's presearch and search split, with an explicit give-up step so searching visibly ends.
- Keep every behavior individually valid with no reference to peers, so soft orders can gate branches above them later without rework.
- Treat plausibility as the acceptance test, per Blacklist: an agent that is never obviously stupid beats one that is occasionally clever.

### Open

- Which retreat triggers we take from Halo's set. Low health and target proximity are obvious; peer-death morale and surprise are cheap and add a lot; the rest may not earn their keep.
- Whether disengagement is universal or per-archetype, and what health fraction triggers it.
- The default leash radius, and whether it is per-prototype or global.
- Whether an `ALERT` state distinct from both idle and combat is worth modeling, as Halo does, or whether the awareness ladder on [NPC Perception Design](NPC-Perception-Design) already covers it.
- Whether telegraphs need animation or sprite support to read, which would change their cost from small to medium.
- Whether patrol routes are hand-placed markers or generated. Resolved in favor of neither on [NPC Behavior Model Design](NPC-Behavior-Model-Design): Halo attaches hints to object types so a designer need not annotate every instance, and our prototype system gives that for free. Route points remain the one case that may still want map placement.

## Rejected

**Flanking and coordinated positioning.** Squad-tier behavior. Building it into individual brains now means unpicking it when the tiers land, and the tier design is explicit that coordination gates above instinct rather than replacing it.

**Cover-node systems.** Blacklist's TEAS auto-generates cover, traversal, and chokepoint nodes from designer annotations. That is a system of its own and far past an initial set. Break-line-of-sight covers most of the value for a fraction of the work.

**Halo's coordinated variants.** `Coverme_investigate`, `Pursuit-sync`, `Group-emerge`, and `Coordinated ambush` are all peer-aware versions of behaviors we do want. They are squad tier by our own taxonomy, and the individual version of each works standalone, which is the property that lets orders gate the coordinated version above it later.

## Sources

- [Halo 2 AI Behavior List](https://learn.microsoft.com/en-us/halo-master-chief-collection/h2/ai/aibehaviorlist), first-party modding documentation
- [theHunter: Call of the Wild, Designing Believable, Simulated Animal AI](https://www.gamedeveloper.com/design/thehunter-call-of-the-wild---designing-believable-simulated-animal-ai)
- [Handling Complexity in the Halo 2 AI](https://www.gamedeveloper.com/programming/gdc-2005-proceeding-handling-complexity-in-the-i-halo-2-i-ai), GDC 2005 proceeding, not yet read

## Verification status

**Verified against `origin/main` @ `26b590699d`.** That `EscapeOperator` opens entity storage rather than fleeing. That `JukeType` offers only `Away` and `AdjacentTile`. That no flee, retreat, or leash behavior exists on any brain or in any mob compound. That `SpeakOperator`, `SayKeyOperator`, `NPCRetaliationSystem`, `RuminantCompound`, and `MouseCompound` exist as described.

**Design authority, not measurement.** The Thief and Blacklist material, per the note on [NPC Perception Design](NPC-Perception-Design). The Halo 2 behavior list is first-party modding documentation for a shipped game, which makes it unusually trustworthy as an enumeration of what actually existed, but it carries no performance or tuning data beyond noting that parameters live per-archetype in the character tag. theHunter is a developer retrospective. None of the three is a controlled study and no figure is transferred from any of them.

**Not measured at all.** What any of this costs at POI population. The perception page carries an explicit warning that a sensory system can starve pathfinding, and every entry in the "needs perception" band inherits that risk.

## Upstream surface

Nothing, if the authorable set is built as compounds in our own tree and attached to archetype roots we own. Attaching a behavior to an unmigrated upstream brain is a one-line `rootTask` repoint carrying a `# Triad:` marker, per the migration note on [NPC and Drone AI Rewrite Design](NPC-and-Drone-AI-Rewrite-Design).
