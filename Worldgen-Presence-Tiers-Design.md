# Worldgen Presence Tiers — Design

**Status (2026-07-31):** tier 1 (sensed) is built on `feat/worldgen-sensed-tier`, verified live in-game, PR pending. This page is canonical for the vocabulary, the architecture, and the locked decisions. Open work is tracked as GitHub issues on the repo, not here.

The problem this solves: the old worldgen decided what the belt contained and spawned the entities in the same breath, on the tick. So the belt could only ever be as big as the server could hold at once, and anything past the load radius simply did not exist, including on radar.

The fix is to split "decide what's out there" from "build it," and only pay for the expensive half when something gets close.

## Vocabulary

These terms are pinned. Session over session, code and conversation both use these words.

| Term | Meaning |
|---|---|
| **cell** | One 128 m square of the world. Our word, always. "Chunk" appears only when quoting an upstream symbol that spells it that way (`WorldChunkComponent`, `ChunkLoaderComponent`, `WorldGen.ChunkSize`). |
| **describe** | Roll what exists in a cell as pure data. No entity, no grid. Phase 1. |
| **materialize** | Build the real grid with tiles from a record. Phase 2. |
| **populate** | Spawn the entities on a materialized grid: wall rocks, ore, loot. Phase 3. |
| **record** (`DebrisRecord`) | One row of data per rock: position, prototype, seed, outline, radar signature. The whole describe phase exists to mint these. |
| **described cell** (`SensedCellComponent`) | A cell that has been rolled. Holds its records. No component means never rolled. |
| **seed** | The dice roll frozen into a record at describe time. Guarantees the rock that materializes later is the shape radar promised. |
| **outline** | The polygon around a rock's tiles, following every notch and bay. What radar draws. The code field is `record.Hull` for legacy reasons; in prose we say outline, never hull, because hull means a ship's body everywhere else in this game. |
| **trace** | The boundary walk that produces the outline (`TileOutline.Trace`). Convex hull is the fallback only; it measured 40-58% fatter than the rock, which reads as a blip. |
| **source** | Anything whose presence makes space real: a ship's world loader, a person, a `DescribeAnchor`. Sources drive describe. |
| **loader** | The upstream component that pulls cells into existence around a ship. Drives materialize. |
| **contact** | What a console is *told* about: the per-console view of the records. Sensors filter contacts; they never create records. |
| **dormant** | Described but not materialized. Data only. |
| **ghost rock** | A dormant record whose rock repeatedly failed to spawn (something parked on its site). Dropped from radar after `MaxBlockedAttempts`. |
| **budget / pool** | The per-tick time allowance (`describe_budget_ms`) that all describe work draws from, shared between the sweep's slice and on-demand calls. |
| **panic range** | Inside this range a dormant rock spawns immediately, budget be damned. |
| **data space** | Resolving an interaction against the records with plain math, instead of against physics fixtures that only exist for materialized grids. |

The original design doc called the three states Sensed / Present / Detailed. Those names map onto the phase verbs one to one: a rock is *sensed* once described, *present* once materialized, *detailed* once populated. The verbs won because they name the work, not just the state.

## The machine

```mermaid
flowchart LR
    subgraph presence [Presence]
        S1[Ship world loader]
        S2[Person]
        S3[DescribeAnchor]
    end
    S1 --> SW
    S2 --> SW
    S3 --> SW
    SW[Describe sweep<br/>collect at 1 Hz, drain per tick] --> REC[(DebrisRecords<br/>data only, to 3072 m)]
    REC --> CC[Contact channel<br/>delta sync] --> CON[Nav / radar / gunnery consoles]
    CL[Chunk loader] --> MQ[Materialize queue<br/>budgeted]
    REC --> MQ
    MQ --> GRID[Grid + tiles]
    GRID --> LL[LocalityLoader, 32 m] --> POP[Wall rocks, ore, loot]
```

Reading it left to right:

1. **Describe.** Everything present in space (ship, person, anchor) sweeps a 3072 m radius. Undescribed cells are collected nearest-first at 1 Hz and drained a budget slice per tick. Each describe mirrors the stock placer roll for roll (same density channel, same Poisson draw, same clip and cancel rolls, same selector events) minus the spawn, and freezes a seed per rock.
2. **Contacts.** Consoles are served a delta-synced view of the records. Shapes are traced outlines, not bounding polygons: the no-blips requirement is load-bearing.
3. **Materialize.** When a cell enters a ship's load radius, the queue builds each record's grid from its seed, budgeted per tick, with a panic range for anything about to be under someone's feet. A record whose site is blocked retries, then gives up and leaves radar.
4. **Populate.** Unchanged upstream behaviour: within 32 m the `LocalityLoader` fires and the grid fills with wall entities, ore, and loot.

## Knobs

All server-only, all live-subscribed (no restart needed).

| CVar | Default | What it turns |
|---|---|---|
| `triad.worldgen.sensed_enabled` | `true` | Master switch. Off is a rollback, not a pause: every described cell is retired so the stock placer takes over clean. Does not restore pre-branch shapes (see decisions). |
| `triad.worldgen.describe_range` | `3072` | How far presence describes, in metres. Sensors never extend this. |
| `triad.worldgen.describe_budget_ms` | `1.5` | Milliseconds of describe work per tick, one pool shared by the sweep slice and demand describes. Governs how fast the picture fills, never whether it fills. |
| `triad.worldgen.materialize_budget_ms` | `2` | Same idea for grid building. |
| `triad.worldgen.materialize_panic_range` | `96` | Dormant debris this close to a loader spawns immediately. |
| `triad.worldgen.describe_lead_s` | `3` | Seconds of velocity lead on the sweep centre, so a fast ship describes ahead of itself. |
| `triad.worldgen.contact_adds_per_poll` | `256` | Contact channel batch size. |

## Locked decisions

- **Presence decides what exists; sensors decide only what a screen is told about.** A `RadarConsole` was originally a describe source, which meant ghosts, mechs, and hardsuit helmets were minting debris. Never again; guarded by a mutation-tested regression test.
- **No blips.** Radar paints the true silhouette of every rock. This is the requirement the whole tier serves.
- **Describe mirrors the placer.** The parity is pinned by tests; if you change one side of the roll, the tests tell you to change the other.
- **Same seed, same rock, within a round.** Records live and die with the round; nothing persists across restarts. The moment anything near a belt does persist, `BlobShapeGen`'s walk becomes frozen API (see prior art).
- **Belts do not restock.** A rock destroyed while its cell is loaded is gone for the round. The stock placer re-rolled fresh fields after a GC sweep; we deliberately don't. This is a mining-economy change, documented at the call site in `DebrisMaterializeQueueSystem`.
- **Asteroid shapes differ from pre-branch on both arms of the cvar.** The tile walk moved into the seed-deterministic `BlobShapeGen`, and both the sensed tier and the stock path route through it. The kill switch cannot restore old geometry.
- **Cells are 128 m.** The design doc wanted 256 m, but `WorldGen.ChunkSize` feeds the loader radius conversion, so raising it doubles the load radius and quadruples resident debris. Parked as an issue.

## Behaviour you will notice testing

- **Dormant debris paints farther than materialized debris.** Contacts are floored at `describe_range`, so a data-only rock shows at 3 km while a real grid resolves by the detection formula (~1250-1900 m). Accepted asymmetry.
- **The picture fills nearest-first.** Radar range paints within seconds; the full 3 km disc settles over the next minute at the default budget.
- **Shots pass through dormant rocks.** A described-but-unmaterialized asteroid has no physics. This is the tier 2 problem, not a bug in tier 1.

## Tier 2 direction: shots vs dormant rocks

The materializing-on-demand instinct (cast a ray, spawn whatever it crosses) is the expensive shape of the idea. The cheap shape, with shipped precedent behind it: **resolve the shot in data space.** Test the projectile's line against record outlines (2D segment-vs-polygon over a handful of records is near free), stop the shot at the intersection, and let materialization be a *consequence* of a confirmed hit rather than a prerequisite for the block.

Two follow-on consumers of the same idea:

- **AI pathing.** Drones and autopilot must consult the records, or NPC ships will plot through belts that materialize onto them.
- **Anything else that ray-casts at range** should ask the records first and physics second.

## Prior art

What we built is **simulation LOD** (level-of-detail applied to simulation, not rendering). The cousins, and what each one pre-solves for us:

| System | Their split | Their lesson for us |
|---|---|---|
| Kerbal Space Program | packed ("on rails") vs unpacked vessels | Unpack-into-occupied-space (our ghost rocks) and load-radius-vs-closing-speed (our velocity lead + panic range) are the two canonical failure modes. Also: pack and unpack distances should differ, or objects on the boundary thrash. |
| X4: Foundations | low attention vs high attention sectors | Resolve cross-tier interactions against the abstract data; never force the concrete tier to exist just to answer a question. Their bugs all come from the abstract math disagreeing with the concrete sim, so keep the parity pinned by tests. |
| Space Engineers | voxel data vs voxel physics | Collision against streamed-out asteroids is answered from data, not by spawning the object. Direct precedent for tier 2. |
| Minecraft | render / simulation / spawn-chunk distances | Machines straddling a tier boundary misbehave; our version is AI pathing across the describe boundary. Also the origin of "chunk loader" as a concept we literally inherited. |
| No Man's Sky | seed-deterministic generation | The generation algorithm is a compatibility surface. Changing the walk moves worlds under players the moment anything persists. |

## Where the code lives

| Piece | Path |
|---|---|
| Describe service | `Content.Server/_Triad/Worldgen/Cells/CellDescribeSystem.cs` |
| Shape generator | `Content.Server/_Triad/Worldgen/Cells/BlobShapeGen.cs` |
| Outline trace | `Content.Server/_Triad/Worldgen/Cells/TileOutline.cs` |
| Materialize queue | `Content.Server/_Triad/Worldgen/Cells/DebrisMaterializeQueueSystem.cs` |
| Contact channel | `Content.Server/_Triad/Worldgen/Cells/SensedContactsSystem.cs` |
| CVars | `Content.Shared/_Triad/CCVar/CCVars.Triad.cs` |
| Tests | `Content.IntegrationTests/Tests/_Triad/Worldgen/` |

## Open questions

Tracked as GitHub issues on the repo; the standing ones worth naming here: cell size (128 m vs the 256 m goal), the measurement-gated record index, and everything under tier 2 and tier 3. When an issue closes, this page gets the decision, not the play-by-play.
