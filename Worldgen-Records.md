The records system is Triad's worldgen presence model: debris **exists as data before it exists as entities**. A rock is decided (shape, seed, position, contents) the moment anything comes within sensor range of its cell, painted on radar as a true silhouette from that data, and only built into a real grid when something gets close enough to touch it. Everything that interacts with debris at range asks the data: shots and ship beams stop on it, FTL arrivals slide off it, and NPC steering flies around it.

This page is the map of the machine. Each subsystem has its own page with the full mechanism; the design rationale and locked decisions live in [Worldgen Revamp Design](Worldgen-Revamp-Design).

> **This page describes what runs today.** The next iteration reframes records as the authoritative object with grids as a level of detail, and reworks persistence, streaming and identity around that. See [Worldgen LOD Substrate Design](Worldgen-LOD-Substrate-Design).

## The three phases

Space around anything present becomes real in three concentric stages. Each phase has one job and one range.

| Phase | Range (default) | What exists afterwards | Owner |
|---|---|---|---|
| **Describe** | 3072 m (`describe_range`) | A `DebrisRecord` per rock: data only, no entity | [Describe](Worldgen-Records-Describe) |
| **Materialize** | chunk-load radius (~256-640 m) | A real grid with tiles and physics | [Materialize](Worldgen-Records-Materialize) |
| **Populate** | 32 m | Interior entities (ore, loot, mobs), spawned by upstream markers | upstream worldgen |

The gap between describe and materialize is the whole point: radar paints rocks kilometres before any entity exists, and the server pays entity costs only for the space someone is actually in.

**The governing law:** presence decides what exists; a sensor only ever decides what a screen is told about. Ships, people, and stations describe the space around them. Radar consoles never do.

## How the pieces hook together

```mermaid
flowchart LR
    subgraph Sources
        SHIP[Ships with WorldLoader]
        PERSON[People with minds]
        ANCHOR[DescribeAnchor POIs]
    end

    SHIP --> DESC
    PERSON --> DESC
    ANCHOR --> DESC

    DESC[CellDescribeSystem<br/>describe sweep] -->|mints| REC[(DebrisRecords<br/>per cell + flat index)]

    REC -->|diffed per console| CONTACT[RecordContactsSystem<br/>server contact channel]
    CONTACT -->|recipe deltas| CLIENT[Client RecordContactsSystem<br/>chart store + live sets]
    CLIENT --> RADAR[ShuttleNavControl<br/>outline draw passes]

    REC -->|on cell load| QUEUE[DebrisMaterializeQueueSystem]
    QUEUE -->|seed roll or blob restore| GRID[Debris grid entity]
    GRID -->|unload: untouched = rollback| REC
    GRID -->|unload: touched| CAPTURE[DebrisCaptureSystem<br/>blob store]
    CAPTURE -->|restores on next visit| QUEUE

    REC -->|segment queries| BLOCK[RecordProjectileBlockSystem +<br/>RecordHitscanBlockSystem]
    BLOCK -->|confirmed hit| QUEUE

    REC -->|box queries| CONSUME[FTL clear-spot search<br/>NPC steering avoidance]
```

Records are the hub of the machine. Everything else is either a producer (describe), a consumer (contacts, collision), or a converter between data and entities (materialize).

## The knobs

All server-side, under `triad.worldgen.*`:

| CVar | Default | What the dial does |
|---|---|---|
| `records_enabled` | `true` | Master switch. Off is a **rollback**, not a pause: every described cell retires and the stock burst-spawn placer takes over. Asteroid geometry stays on the shared generator either way. |
| `describe_range` | `3072` | How far from any source cells get described. Matches stock radar range so the picture never has a hard ring inside the screen. |
| `describe_budget_ms` | `1.5` | Describe work allowed per tick, one pool shared by the sweep and demand describes. Sets how fast the picture fills, never whether it fills. |
| `describe_lead_s` | `3` | Seconds of source velocity applied ahead of the sweep centre, so fast ships describe the space they are about to be in. |
| `materialize_budget_ms` | `2` | Grid-building time per tick. A smoothing device, not a correctness one; see panic range. |
| `materialize_panic_range` | `96` | Dormant debris this close to a loader (hull edge, not centre) builds immediately, budget be damned. |
| `unload_grace_s` | `3` | How long a cell must go unwanted before it unloads. Kills load/unload thrash for ships parked on a cell boundary. `0` restores stock knife-edge unload. Applies on both arms of the master switch. |
| `contact_adds_per_poll` | `256` | Cap on contacts added per radar poll reply. The rest arrive on later polls; the picture fills over a few frames instead of hitching one. |
| `capture_budget_mb` | `64` | Memory ceiling for captured debris blobs (a touched rock is a few compressed KB, so this holds thousands). Over budget evicts oldest-first, loudly; a dormant evictee reverts to its seed roll, a still-live one re-arms and recaptures at its next unload. |
| `capture_budget_ms` | `2` | Capture serialization time per tick. Captures queue at cell unload and drain against this, each grid held against GC until its capture resolves, so a fleet-departure burst spreads over ticks instead of hitching one. |

## Vocabulary

These terms are pinned. Using them consistently is what keeps the code, the wiki, and the session-to-session conversation aligned.

| Term | Means | Never call it |
|---|---|---|
| **Cell** | One 128 m world chunk entity (`WorldGen.ChunkSize`), the unit of describe and load | chunk (in prose) |
| **Record** | A `DebrisRecord`: one pre-determined rock as data | |
| **Dormant** | A record with no entity behind it | unloaded |
| **Materialized** | A record whose grid currently exists | |
| **Ghost rock** | A record that burned its spawn attempts against something parked on its point; filtered from radar *and* shot blocking | |
| **Outline** | The traced silhouette polygon of a rolled tile set | hull |
| **Recipe** | The blob roll parameters mirrored from a prototype (`DebrisProtoRecipe`), minted only by `DebrisRecipe.TryFrom` | |
| **Chart** | The client's per-map memory of every contact ever legitimately sent | |
| **Seeded baseline** | What a record re-rolls from `(Proto, Seed)` alone: the untouched rock | |
| **Touched** | A materialized grid something changed: a tile, an anchor, anything moved under it (containers included), anything aboard clicked | dirty |
| **Captured** | A record whose touched grid was serialized to a blob at unload; restores as left | persisted |

## The kill switch

`triad.worldgen.records_enabled` is wired as a true rollback. Switching off retires every `CellRecordsComponent` (which drains the record indexes with it), drops the materialize queue, and clears the contact known-sets, so the stock placer inherits clean cells. Switching back on re-describes from scratch.

**Important:** the switch cannot restore pre-branch asteroid shapes. The tile walk lives in the shared, seed-deterministic `BlobShapeGen` on both arms.

## Observability

The system exports Prometheus metrics under `RecordMetrics`: `Records` and `ResidentDebris` gauges (the second reports on both arms of the switch, deliberately, so the records arm can be compared against stock), `CellsDescribed` and `ContactsSent` counters, `DescribePass`, `MaterializeBatch`, and `ContactScan` histograms, plus `MaterializeQueueDepth` and `ContactScanRecords`. The contact scan is timed because it is the one deliberately unindexed walk in the system; if perception cost ever grows teeth, it shows there first. The capture store reports `CaptureBlobs` and `CaptureBytes` gauges plus `Captures`, `CaptureEvictions`, `CaptureRestoreFailures`, and `CaptureGiveUps` counters; the last three are alarm bells, not telemetry, and should read zero in production (evictions mean the memory budget is undersized, restore failures and give-ups mean a serializer bug).

## Where the code lives

| Piece | Path |
|---|---|
| Describe service + records query | `Content.Server/_Triad/Worldgen/Cells/CellDescribeSystem.cs` |
| Record + state + ghost rule | `Content.Server/_Triad/Worldgen/Cells/DebrisRecord.cs` |
| Recipe mint (single site) | `Content.Server/_Triad/Worldgen/Cells/DebrisRecipe.cs` |
| Seed stages + salting | `Content.Server/_Triad/Worldgen/Cells/SeededRandom.cs` |
| Materialize queue | `Content.Server/_Triad/Worldgen/Cells/DebrisMaterializeQueueSystem.cs` |
| Capture ladder (blob rung) | `Content.Server/_Triad/Worldgen/Cells/DebrisCaptureSystem.cs` |
| Projectile block | `Content.Server/_Triad/Worldgen/Cells/RecordProjectileBlockSystem.cs` |
| Hitscan block | `Content.Server/_Triad/Worldgen/Cells/RecordHitscanBlockSystem.cs` |
| Ship-beam marker | `Content.Shared/_Triad/Worldgen/ShipWeaponHitscanComponent.cs` |
| FTL arrival consult | `Content.Server/Shuttles/Systems/ShuttleSystem.FasterThanLight.cs` (Triad-marked) |
| Steering avoidance consult | `Content.Server/_Mono/NPC/HTN/ShipSteeringSystem.cs` (Triad-marked) |
| Contact channel, server | `Content.Server/_Triad/Worldgen/Cells/RecordContactsSystem.cs` |
| Contact store + chart, client | `Content.Client/_Triad/Worldgen/RecordContactsSystem.cs` |
| Reconnect file format | `Content.Client/_Triad/Worldgen/ChartFile.cs` |
| Radar draw passes | `Content.Client/_Triad/Shuttles/UI/ShuttleNavControl.Records.cs` |
| Shape generator | `Content.Shared/_Triad/Worldgen/BlobShapeGen.cs` |
| Outline trace | `Content.Shared/_Triad/Worldgen/TileOutline.cs` |
| Segment walk | `Content.Shared/_Triad/Worldgen/TileWalk.cs` |
| Wire types | `Content.Shared/_Triad/Worldgen/RecordContactsEvents.cs` |
| CVars | `Content.Shared/_Triad/CCVar/CCVars.Triad.cs` |
| Tests | `Content.IntegrationTests/Tests/_Triad/Worldgen/` |

## The page family

- [Describe](Worldgen-Records-Describe): sources, the sweep, records, seeds, and recipes
- [Materialize](Worldgen-Records-Materialize): the queue, ghost rocks, teardown, unload grace, interior determinism
- [Radar Contacts](Worldgen-Records-Radar-Contacts): the wire protocol, the server diff, the client chart
- [Data-Space Collision](Worldgen-Records-Collision): the segment walk and shots that stop on dormant rocks
- [Design decisions](Worldgen-Revamp-Design): the why behind all of the above, including everything we tried and rejected
