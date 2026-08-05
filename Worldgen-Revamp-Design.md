# Worldgen Revamp — Design

> **Steering has moved.** [Worldgen LOD Substrate Design](Worldgen-LOD-Substrate-Design) is where the system is going: records become the authoritative object with grids as a level of detail, and persistence becomes record state rather than a cache with an eviction policy. Read that page for direction. This page stays canonical for **phase one** as built, and several decisions below have since been superseded there.

**Status (2026-08-01):** phase one (records, data-space collision, capture) is built on `feat/worldgen-records`, verified live in-game, PR pending. This page is canonical for phase one's vocabulary, architecture, and locked decisions. Open work is tracked as GitHub issues on the repo, not here.

**This page is the why.** The how-it-works documentation lives in the [Worldgen Records](Worldgen-Records) page family, one page per subsystem. When they disagree, suspect this page has recorded a decision the code has since carried further, and check the commit history.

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
| **record** (`DebrisRecord`) | One row of data per rock: position, prototype, seed, plus the derived shape facts (shaped flag, collision bound). The whole describe phase exists to mint these. No geometry and no detection terms live on it anymore; the client rolls shapes from the seed, and painting is a flat draw gate. |
| **described cell** (`CellRecordsComponent`) | A cell that has been rolled. Holds its records. No component means never rolled. |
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
| **recipe** | The compact contact payload (prototype id + seed + version) from which the client re-derives the full shape itself. The wire carries the recipe, not the geometry. |
| **chart** | The client's per-map store of every contact it was ever sent. Drawn dimmed as "charted, not confirmed". The live view (what the server currently vouches for) stays per console. |
| **fade** | A view-scope removal: out of range, map change, or materialized handoff. Drops from the live view, stays on the chart. Distinct from a **remove**, which is existence-scope (destroyed, ghost rock) and drops from both. |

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
| `triad.worldgen.records_enabled` | `true` | Master switch. Off is a rollback, not a pause: every described cell is retired so the stock placer takes over clean. Does not restore pre-branch shapes (see decisions). |
| `triad.worldgen.describe_range` | `3072` | How far presence describes, in metres. Sensors never extend this. |
| `triad.worldgen.describe_budget_ms` | `1.5` | Milliseconds of describe work per tick, one pool shared by the sweep slice and demand describes. Governs how fast the picture fills, never whether it fills. |
| `triad.worldgen.materialize_budget_ms` | `2` | Same idea for grid building. |
| `triad.worldgen.materialize_panic_range` | `96` | Dormant debris this close to a loader spawns immediately. |
| `triad.worldgen.describe_lead_s` | `3` | Seconds of velocity lead on the sweep centre, so a fast ship describes ahead of itself. |
| `triad.worldgen.contact_adds_per_poll` | `256` | Contact channel batch size. |
| `triad.worldgen.unload_grace_s` | `3` | How long a loaded cell must go unwanted before it unloads. Zero restores the stock knife-edge boundary. |

## Locked decisions

- **Presence decides what exists; sensors decide only what a screen is told about.** A `RadarConsole` was originally a describe source, which meant ghosts, mechs, and hardsuit helmets were minting debris. Never again; guarded by a mutation-tested regression test.
- **No blips.** Radar paints the true silhouette of every rock. This is the requirement the whole system serves.
- **Describe mirrors the placer.** The parity is pinned by tests; if you change one side of the roll, the tests tell you to change the other.
- **Same seed, same rock, within a round.** Records live and die with the round; nothing persists across restarts. The moment anything near a belt does persist, `BlobShapeGen`'s walk becomes frozen API (see prior art).
- **Belts do not restock.** A rock destroyed while its cell is loaded is gone for the round. The stock placer re-rolled fresh fields after a GC sweep; we deliberately don't. This is a mining-economy change, documented at the call site in `DebrisMaterializeQueueSystem`.
- **Asteroid shapes differ from pre-branch on both arms of the cvar.** The tile walk moved into the seed-deterministic `BlobShapeGen`, and both the records system and the stock path route through it. The kill switch cannot restore old geometry.
- **Cells are 128 m.** The design doc wanted 256 m, but `WorldGen.ChunkSize` feeds the loader radius conversion, so raising it doubles the load radius and quadruples resident debris. Parked as an issue.
- **No sensor model for dormant contacts** (carved 2026-07-31). Whether a rock paints is a flat draw decision: shaped, dormant, not a ghost, same map, inside the console's radar range and the system's describe radius. The per-record detection terms (`DetectSignature`, `DetectBias`, the size formula mirrored from ship detection) were dominated the moment contacts were floored at `describe_range` and have been deleted; real grids keep their own detection untouched. If "small rocks only paint close" is ever wanted, it is one filter re-added in `CollectVisible`, and nothing else moves.
- **Cells unload on a grace window, not a knife edge** (the KSP hysteresis lesson, implemented). Load and unload otherwise share one boundary quantized to the loader's own cell and led by velocity, so a ship parked on a cell boundary line or wobbling on station-keeping thrusters flips rim cells every pass and pays teardown plus rebuild each flip. A loaded cell now survives until it has gone unwanted for the whole grace window. Applies on both arms of the kill switch: boundary thrash predates the records system.

## Behaviour you will notice testing

- **Dormant debris paints farther than materialized debris.** Contacts paint flat out to `describe_range`, so a data-only rock shows at 3 km while a real grid resolves by the ship detection formula (~1250-1900 m). Accepted asymmetry.
- **The picture fills nearest-first.** Radar range paints within seconds; the full 3 km disc settles over the next minute at the default budget.
- **Shots pass through dormant rocks.** A described-but-unmaterialized asteroid has no physics. Solved by data-space collision below.

## Data-space collision: shots vs dormant rocks (SHIPPED 2026-07-31)

Built as designed below: `TileWalk` (shared, Amanatides-Woo) resolves segments against rolled
tile sets, `CellDescribeSystem.TryQuerySegment` is the records query with cells as its spatial
index (flat map-filtered fallback off worldgen maps), and `RecordProjectileBlockSystem` sweeps
every `ShipWeaponProjectile`-marked round per tick, killing hits through the standard impact
exit (spend, networked impact effect at the data-space hit point, delete) and expediting the
rock's build only when its cell is loaded. Ghost rocks never block: what radar will not paint
must not be an invisible wall. Open edge: hitscan ship lasers resolve in one frame with no
entity to sweep and still pass through; separate integration point.

The materializing-on-demand instinct (cast a ray, spawn whatever it crosses) is the expensive shape of the idea. The cheap shape, with shipped precedent behind it: **resolve the shot in data space.** Server-side, the collision surface is the record's rolled *tile set*, not its outline polygon: a supercover line walk (DDA) over the tiles is exact, allocation-free, and never needs a polygon at all. Stop the shot at the intersected tile, and let materialization be a *consequence* of a confirmed hit rather than a prerequisite for the block. The outline polygon is thereby 100% client-side display data.

Three follow-on consumers of the same idea, which together argued for one shared "query the records like a spatial index" helper. **All three shipped 2026-07-31** (`CollectIntersecting` is the shared box query; the hitscan gap closed the same day via raycast-event interception):

- **AI pathing.** SHIPPED: `ShipSteeringSystem` pools dormant rocks into its existing sector-evasion obstacle scan.
- **FTL arrival.** SHIPPED: `TryGetFTLProximity` slides its landing box away from record bounds exactly as it slides away from grid AABBs.
- **Ship hitscan.** SHIPPED: ship laser rounds carry a marker; the block system intercepts the raycast result event before damage and visuals consume it.
- **Anything else that ray-casts at range** should ask the records first and physics second; the two query shapes (segment, box) are the API.

Carves are honored by construction: describe raises the same `PrePlaceDebrisFeatureEvent` per candidate point the placer did, and both carver systems (the noise-band carver and NF's POI/FTL point-distance carver) answer it identically, so carved zones mint no records. The one timing caveat: describe answers the carve question up to 3 km earlier than the placer used to. Static point sets have no gap; if a carve input ever mutates mid-round (late POI, added FTL point), the fix is to sweep records inside the new zone and retire them as existence-removes, which evicts them from client charts for free.

## Contact protocol v2 (locked 2026-07-31)

The wire carries the recipe, not the geometry. `BlobShapeGen` and `TileOutline` move to `Content.Shared`; the client rolls the walk and traces the outline itself from (prototype, seed). Color derives from the prototype's IFF component, which the client already has. First sync of a full picture drops from the order of 100 KB to about 10 KB per console.

The contact is a small union, and it ships with the `Version` field and the arm tag from day one, both inert, so persistence later is a server-side feature with zero protocol bumps:

| Arm | Payload | When |
|---|---|---|
| Pristine | id, version, point, proto, seed | The common case. Client rolls the shape. Version 0 means "pristine roll from seed". |
| Explicit | id, version, point, outline | Anything not seed-derivable. Ships since capture landed (2026-07-31): a captured rock re-sends on this arm with its as-captured silhouette and a bumped version. |

A third arm, Modified (pristine roll + removed-tiles delta), was specced alongside the capture
ladder's tombstone rung and died with it the same day. Clients skip arm values they do not
understand, so adding an arm later stays a server-side feature.

Rules that come with it:

- **Removes split by meaning.** `Removes` is existence-scope (destroyed, ghost rock): drop from live view *and* chart. `Fades` is view-scope (out of range, map change, materialized handoff): drop from live, keep on the chart. Materialize is a fade because the dormancy round-trip brings the same record id back.
- **The chart is presentation memory, never authority.** It only ever contains what the server legitimately sent (remembering, not revealing). Server truth always supersedes it; chart-only entries draw visually distinct. The 5-second staleness window blanks the live layer only, so a link hiccup no longer wipes the screen.
- **The chart is also the only client store** (2026-07-31). Contact data lives once, keyed by map; the live view is an id-set per console, so the wire's Adds/Removes/Fades are set operations and live-vs-chart drift is unrepresentable. The server stamps each delta with the console's map, which is why receipt never resolves the console entity and why a console that FTLs cannot paint old-map rocks through its new view.
- **Versioning is event-driven, never periodic.** The server's per-(session, console) known-set becomes id → version; the existing diff re-sends on mismatch. The only bump site is unload capture: a rock that came back different writes its blob and increments. Dormant rocks cannot change; materialized rocks are the real grid's problem. At most one bump per rock per visit cycle; a quiet belt versions never.
- **Interiors get the seeded-baseline treatment.** Interior stages (ore veins, loot rolls, decoration) salt the record seed, so a rock is one fixed thing per round: revisit it and the same veins sit in the same lobes. Variation survives because every record mints a fresh seed each round, so nothing about layouts is learnable across rounds, and rocks still differ from each other within one. Seeding is identity, not persistence: a seeded re-roll would regrow taken loot, so a touched rock is captured at unload instead of re-rolled. Rocks do not grow back rock. The baseline is what makes the common case free: an untouched rock stores nothing at all, and only touched rocks pay the blob (see the capture ladder below).
- **Reconnect persistence SHIPPED 2026-07-31.** The chart flushes to client user data on a 15 s write-behind, keyed by the `server_id` cvar with the round id inside the file; the first delta of a round merges it back fill-only, so server truth supersedes entry by entry. Round mismatch discards; charts never cross rounds. The round id rides the contact delta itself, so a mid-round reconnect needs no lobby-state plumbing.

Build order as executed: recipe protocol first (the collision tile walk wanted the shared shape code anyway), chart layer with the Removes/Fades split second, reconnect file third.

## Debris capture methodology (locked 2026-07-31, reframed same day, BUILT same day)

**Status: shipped.** `DebrisCaptureSystem` implements the ladder below; the mechanism lives on
the [Materialize page](Worldgen-Records-Materialize#capture-the-second-rung). This section
stays the decisions record. The forcing function for building it on the same branch: the seed
re-roll restores *consumed* state, which is an unload/reload duplication loop for anything
lootable (ammo, ore, wreck salvage), and shipping the system with a known infinite-ammo farm
undercuts its own law.

Capture is one escalation ladder every debris grid shares, chosen per record at unload, NOT a
per-class split: the capture hook is the record teardown, and a record does not care whether its
grid was born a wreck or an asteroid.

1. **Untouched** → store nothing; the seed rebuilds it. Free forever.
2. **Touched at all** → full engine-serializer blob. A mined-out lobe, a station built off an
   asteroid and a dead-drop crate all land here; "asteroid vs wreck" never enters the decision.

The ladder had a middle tombstone rung (removals-only, stored as a delta against the seeded
baseline) until 2026-07-31. Dropped: honestly classifying "removals only" means re-rolling the
baseline and diffing the live grid against it at unload, which is a harder machine than blob
capture itself, and it bought a second capture format, a second restore path and a second test
surface for the one case (plain mining) the blob already covers in a few compressed KB. One bit
decides everything now: was this grid ever touched.

Two policies come with the ladder. The **dirty classifier** as built is event-driven and
trigger-happy across four trigger families: tile changes; anchor state changes (which is what
pure wall-mining raises); re-parenting *under* the grid, checked at grid altitude rather than
direct-parent altitude because container looting reparents crate-to-hand and the grid never
appears as either parent (an adversarial review round proved the direct-parent check missed
every container transfer, i.e. the exact crate-refill dupe the ladder exists to close); and the
click-interaction funnel (activate / interact-using / interact-hand on anything aboard), which
catches in-place depletion like siphoned canisters and drained batteries that move no tile,
anchor or parent. Verb-only mutations with no click remain the known gap. A false positive
costs a blob, a false negative regenerates loot or loses somebody's base. Captures themselves
queue at unload and drain under `capture_budget_ms` (default 2), each queued grid holding
itself against the GC until its capture succeeds or exhausts three retries
(`ss14_records_capture_giveups_total` counts the losers, loudly). The **eviction budget**
(`capture_budget_mb`, default 64) evicts oldest-first (priority queue) with a loud log and a
metric; evicting a blob whose rock is currently materialized re-arms that grid's Touched flag
so the next unload recaptures from live state instead of silently reverting to pristine. The
designed player-built exemption (evict-last or never) is deliberately NOT built yet, because
the default budget holds thousands of blobs and any eviction at all is a misconfiguration
signal first. If `ss14_records_capture_evictions_total` ever moves in production, build the
exemption then. Records stay round-scoped: a base on a rock dies with the round exactly like a
base on a station, and cross-round homesteading would be ship-save territory and a separate
decision. Records also follow their grids: a rock rammed across a chunk boundary migrates its
record to the cell it actually occupies, or destroyed-in-play kills misfile as routine unloads
and resurrect from stale blobs.

The blob arm's methodology is inherited from Hyperion's ship storage (six cycles of live-fire
hardening), minus its database, custody, and cross-round concerns, which do not apply to
round-scoped records. Where the build deviated, the deviation and its reason are inline:

- **Engine serializer, never a hand-rolled diff.** As built: in-memory `SerializeEntitiesRecursive` (the same call the shipyard save path uses), Deflate instead of zstd (framework-native, no new dependency, and a rock is a few KB either way), and no SHA-256: the hash existed to detect tampering on blobs that crossed a trust boundary into a database and back, and these never leave server memory. The load-bearing rule (never diff by hand) transferred intact.
- **Self-contained blobs**: serialize with `MissingEntityBehaviour.Ignore` (the default drags referenced null-space entities into the blob). Debris has nothing to detach: rocks do not dock, and the one aboard-state hazard, a minded entity, skips capture entirely rather than riding a blob.
- **Strip our own round-scoped markers** or mark them `[UnsavedComponent]`: `RecordedDebrisComponent` (carries the record reference and the Touched flag) and `OwnedDebrisComponent` (placer bookkeeping) must never ride a blob. Both were marked in advance of the build.
- **Warm-grid seams** (the engine loader assumes cold saves): the one seam that decides the dupe question is audited and closed by the engine itself: the serializer stamps `mapInit` per entity, the deserializer restores lifestage without re-running init, and `RecursiveMapInit` skips an initialized root outright, so no fill or spawner re-rolls on restore. The **edge-triggered activation** seam from Hyperion's watch list then fired on the very first round-trip test run: `BlobFloorPlanBuilderSystem` builds on `ComponentStartup`, startup fires for deserialized entities too, and the component rides back in from the prototype, so restored grids got the seed shape re-rolled over their chunk data. Closed with an already-built guard (a grid with chunks is built, whoever built it). The remaining seams (MapInit-gated wiring rehydration, sealed-gas sidecars, NetEntity DataField rot) were ship-lifecycle findings that debris content barely exercises; they stay a watch list validated by the round-trip test rather than pre-built machinery.
- **Validate before trusting**: as built, the per-capture scratch-deserialize is replaced by a loud restore-failure valve (fall back to the pristine roll, revert the projections so paint matches spawn, count it in `ss14_records_capture_restore_failures_total`) plus a CI round-trip test. The scratch pass earned its cost on blobs a client could feed the server; a server-only store cannot be fed.
- **Round-scoped store**: blobs live in server memory keyed by record id, budget-capped, evicted oldest-first; an evicted rock collapses back to its pristine seeded roll. Bounded forgetting, per the No Man's Sky rule.
- **Wrong donor warning**: this fork's own `_NF`/`_HL` ship-save pipeline (deny-by-default purge, strip-and-refill sanitizer) is deliberately lossy to normalize ships for cold storage. Wreck capture wants warm fidelity with loose loot preserved, and the build took only the serializer profile from it, not the sanitizer.

## Prior art

What we built is **simulation LOD** (level-of-detail applied to simulation, not rendering). The cousins, and what each one pre-solves for us:

| System | Their split | Their lesson for us |
|---|---|---|
| Kerbal Space Program | packed ("on rails") vs unpacked vessels | Unpack-into-occupied-space (our ghost rocks) and load-radius-vs-closing-speed (our velocity lead + panic range) are the two canonical failure modes. Also: pack and unpack distances should differ, or objects on the boundary thrash. |
| X4: Foundations | low attention vs high attention sectors | Resolve cross-fidelity interactions against the abstract data; never force the concrete form to exist just to answer a question. Their bugs all come from the abstract math disagreeing with the concrete sim, so keep the parity pinned by tests. |
| Space Engineers | voxel data vs voxel physics | Collision against streamed-out asteroids is answered from data, not by spawning the object. Direct precedent for data-space collision. Their save format stores only voxel *changes* per touched asteroid; pristine rocks cost nothing on disk forever. That is the pristine/modified union. |
| Minecraft | render / simulation / spawn-chunk distances | Machines straddling a fidelity boundary misbehave; our version is AI pathing across the describe boundary. Also the origin of "chunk loader" as a concept we literally inherited. For persistence it is the anti-pattern: chunks persist wholesale once touched, pristine blocks included. |
| No Man's Sky | seed-deterministic generation | The generation algorithm is a compatibility surface. Changing the walk moves worlds under players the moment anything persists. Their terrain-edit budget evicts old edits when it blows, regenerating terrain under player bases: bound your delta up front. |
| Unreal (Sweeney 1999), Quake 3, Gaffer On Games | per-object dirty state diffed against a per-client acked baseline | The contact channel's known-set diff is this pattern in miniature, and record versioning is its standard extension. RobustToolbox itself ships it as `LastModifiedTick` + PVS, so the pattern is proven in this exact engine. |

## Where the code lives

| Piece | Path |
|---|---|
| Describe service + records query | `Content.Server/_Triad/Worldgen/Cells/CellDescribeSystem.cs` |
| Recipe mint (proto → recipe, single site) | `Content.Server/_Triad/Worldgen/Cells/DebrisRecipe.cs` |
| Shape generator | `Content.Shared/_Triad/Worldgen/BlobShapeGen.cs` |
| Outline trace | `Content.Shared/_Triad/Worldgen/TileOutline.cs` |
| Segment walk (data-space collision) | `Content.Shared/_Triad/Worldgen/TileWalk.cs` |
| Materialize queue | `Content.Server/_Triad/Worldgen/Cells/DebrisMaterializeQueueSystem.cs` |
| Projectile block (data-space collision) | `Content.Server/_Triad/Worldgen/Cells/RecordProjectileBlockSystem.cs` |
| Contact channel, server | `Content.Server/_Triad/Worldgen/Cells/RecordContactsSystem.cs` |
| Contact store + chart, client | `Content.Client/_Triad/Worldgen/RecordContactsSystem.cs` |
| Radar draw passes | `Content.Client/_Triad/Shuttles/UI/ShuttleNavControl.Records.cs` |
| Wire types | `Content.Shared/_Triad/Worldgen/RecordContactsEvents.cs` |
| CVars | `Content.Shared/_Triad/CCVar/CCVars.Triad.cs` |
| Tests | `Content.IntegrationTests/Tests/_Triad/Worldgen/` |

## Open questions

Tracked as GitHub issues on the repo; the standing ones worth naming here: cell size (128 m vs the 256 m goal), the measurement-gated record index, and everything filed under later phases. When an issue closes, this page gets the decision, not the play-by-play.
