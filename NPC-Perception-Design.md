**Status:** discussion
**Verified:** 2026-08-09 against `origin/main` @ `26b590699d`, plus a prior-art pass on 2026-08-09
**Scope:** how an NPC comes to know something: sight, sound, discovered evidence, awareness state, memory, and how that knowledge reaches the orchestration tiers. The planner and blackboard live on [NPC and Drone AI Rewrite Design](NPC-and-Drone-AI-Rewrite-Design); steering and pathfinding live on [NPC Mob Body Design](NPC-Mob-Body-Design).

Build a sensory system, not an alert flag. An NPC accumulates **stimulus records** carrying position, kind, strength and time, resolves them into a **discrete awareness state** that rises and falls on different curves, and that state is both what drives its own behavior and the only thing an orchestration tier will ever know about the world. Nothing of this exists today.

> **This is a Phase 1 deliverable, not a later nicety.** The tiered design puts a base-instinct floor under every agent and, following its Killzone 3 precedent, gives squads no direct perception at all: their world state is built entirely from member reports. Perception is therefore the foundation the tiers stand on, and it cannot be built after them.

## What exists today

Nothing that qualifies. Verified against `origin/main`:

- **No memory.** `NPCBlackboard` declares no last-known-position, no alert level, and no time-since-contact key. Every perception is a fresh radius query with nowhere for state to persist between plans, so a mob cannot become alerted because there is nothing for alertness to live in.
- **No hearing.** `ListeningSystem.PingListeners` fires only on in-character speech, and its consumers are bombs, radios, surveillance cameras, and telephones. No NPC subscribes to it, and nothing raises it for gunfire, explosions, prying, or breaking glass.
- **Sight is a radius, not a sense.** `NearbyHostilesQuery` routes to `NpcFactionSystem.GetNearbyHostiles`, a plain distance query with `VisionRadius` and `AggroVisionRadius` both defaulting to 10. Line of sight is applied afterward as a scoring consideration (`TargetInLOSCon`) and a precondition, so acquisition itself is neither facing-aware nor occlusion-aware.
- **No evidence.** There is no concept of noticing a body, an open door that should be closed, or a missing colleague.

## What the prior art settles

Two shipped systems answer questions this design had open. Both are stealth-genre, which is the genre that had to solve perception properly.

**Awareness is a discrete ladder, not a scalar.** Thief models it as "a range of discrete states that represent an AI's certainty about the presence, location, and identity of an object of interest." This resolves the scalar-versus-ladder question directly, and it pairs with the authoring rule below.

**A stimulus is a record, and the record is the memory.** Thief's **sense links** are relationships between an AI and an entity or position, storing time, location, line-of-sight status, and cached values to avoid recomputation. The write-up calls them the AI's primary memory. This is the same structure this project had already argued for on tier-telemetry grounds, reached independently and shipped in 1998.

**Rise and fall are different curves.** Increases pass through time-based filters that implement reaction delay and player forgiveness. Decreases use "capacitor" behavior, degrading through intermediate states rather than dropping instantly. A single decay rate is the wrong model.

**Peer propagation needs a brake.** Sense links propagate among peer AIs "with controls in place to constrain knowledge cascades across a level." This is exactly the telemetry-up path the tiers need, and the warning is that without a limiter one sighting informs the whole map.

**Perception has four channels, and the fourth is the interesting one.** Splinter Cell: Blacklist models visual, auditory, environmental, and **social or contextual** awareness, where the last tracks missing guards and dead bodies to sustain elevated alertness. Its concrete behavioral rule: guards do not return to idle while a body remains visible.

**Sound travels through the map, not through the air.** Blacklist computes effective auditory distance by summing straight-line segments through environmental chokepoints rather than measuring directly. This suits us unusually well, because doors are already first-class entities with open and closed states.

> **Note:** the design principle underneath all of it, from Blacklist's Martin Walsh: "not being dumb doesn't necessarily mean being smart, and what it actually means is always being plausible." Plausibility is the acceptance test for this system, not optimality.

## Decisions

### Proposed

| Decision | Source |
|---|---|
| Awareness is a small enumerated ladder | Thief, discrete states |
| A stimulus is a record with position, kind, strength, time | Thief sense links; also required by tier telemetry |
| Decay is asymmetric: filtered rise, capacitor fall | Thief |
| Peer propagation exists and is rate-limited from day one | Thief cascade warning |
| Four channels: sight, sound, environment, social | Blacklist |
| Discovered bodies sustain alertness while visible | Blacklist |
| Auditory attenuation sums through chokepoints, using door state | Blacklist, adapted to our doors |
| Designers see discrete states; heuristics stay internal | Thief authoring rule |
| Sensing is level-of-detail by relevance, cheapest checks first | Thief performance rule |
| Noise is raised from a curated list of sites, not from every sound played | Ours, to avoid a firehose |

### Open

- How many awareness states, and whether the count differs per archetype. Halo 3 ships ten and publishes them: `_asleep`, `_idle`, `_alert`, `_active`, `_uninspected`, `_definite`, `_certain`, `_visible`, `_clear_los`, `_dangerous`, queryable from script as `ai_combat_status`. Note the structure: the first four are agent posture and the rest are certainty about a target, merged into one scalar. Whether to keep those two axes merged is the real question, not the count.
- Whether decay rates are per-channel or global.
- Where the propagation brake sits: per-NPC rate limit, per-stimulus hop count, or per-grid budget.
- Whether visual acquisition gains a facing cone and an occlusion gate at query time, or whether keeping line of sight as a post-filter is good enough.
- The CPU budget, given the explicit warning below.

## Risks

**Perception can starve pathfinding.** Thief's write-up states the sensory system "demands significant CPU resources, potentially starving pathfinding and tactical analysis," and that it consumed a non-trivial share of the AI budget. We are proposing to add this on top of a subsystem where graph maintenance is already the dominant cost by the code's own account. The level-of-detail rule and the cheapest-checks-first ordering are not optimizations to add later; they are load-bearing from the first version.

**Lighting is a server-authority problem.** Thief warns that client/server architectures "may struggle accessing authoritative lighting information." We are server-authoritative. Any future light-based visibility model needs that question answered before it is designed, not after.

## Rejected

**A boolean or scalar alert flag.** Produces the same visible behavior for the same effort and produces none of the substrate. It cannot carry a position, so it cannot be a tier report, and squads have no other source of world state. Thief's discrete-state model is also the shipped counter-example.

**Raising a stimulus from every sound the game plays.** A firehose, and most audio is cosmetic. A curated set of raise sites (gunfire, explosions, prying, breaking glass) is both cheaper and more designable.

## Verification status

**Verified against `origin/main` @ `26b590699d`.** Every claim under What exists today: the absent blackboard keys, the speech-only listener and its non-NPC consumer set, the radius-based acquisition path and the 10 m defaults, and line of sight being applied as a consideration rather than at acquisition.

**Prior art, read 2026-08-09.** The Thief and Blacklist material. Both are descriptions of shipped systems rather than controlled measurements, so they carry design authority rather than numeric authority. No figure from either is transferred here, only structure. Neither was a peer-reviewed source; the Thief write-up is its lead programmer's own retrospective and the Blacklist material is a conference talk and its trade-press coverage.

**Not measured at all.** Everything about cost. No estimate exists for stimulus volume per round, propagation fan-out, or what sensing would add to the AI tick.

## Open reading

The Game AI Pro 2 chapter on Blacklist perception is behind a paywall and was read only through its summary and the trade-press coverage of the same talk. Worth acquiring properly before implementation, since the chapter carries the tuning detail the coverage does not.

## Upstream surface

| File | Change |
|---|---|
| Gunfire, explosion, prying, and glass-break sites | raise the stimulus event |

Everything else lands in our own tree under `Content.Server/_Triad/AI/Sensors/` and `Content.Shared/_Triad/AI/`, per the layout on [NPC and Drone AI Rewrite Design](NPC-and-Drone-AI-Rewrite-Design). Each upstream edit carries a `// Triad:` marker.

## Sources

- [Building an AI Sensory System: Examining the Design of Thief: The Dark Project](https://www.gamedeveloper.com/programming/building-an-ai-sensory-system-examining-the-design-of-i-thief-the-dark-project-i-), Tom Leonard
- [Bringing Balance to Stealth AI in Splinter Cell: Blacklist](https://www.gamedeveloper.com/design/bringing-balance-to-stealth-ai-in-splinter-cell-blacklist)
- [Modeling Perception and Awareness in Tom Clancy's Splinter Cell Blacklist, Game AI Pro 2 chapter 28](https://www.oreilly.com/library/view/game-ai-pro/9781482254792/K23980_C028.xhtml)
