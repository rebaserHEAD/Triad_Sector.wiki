The contact channel is how dormant rocks reach a radar screen: the server tells each console *which* rocks it can vouch for, the client rolls the *shapes* itself from the shared generator, and a per-map chart remembers everything ever seen. The wire carries the recipe, not the geometry.

Part of the [records system](Worldgen-Records). Server half in `Content.Server/.../RecordContactsSystem.cs`, client half in `Content.Client/.../RecordContactsSystem.cs`, draw passes in `ShuttleNavControl.Records.cs`.

## One poll cycle

```mermaid
sequenceDiagram
    participant UI as Radar control (client)
    participant CS as Client contact system
    participant SS as Server contact system
    participant R as Records

    UI->>CS: RequestContacts(console), each draw
    Note over CS: throttled to 1 per 500 ms per console
    CS->>SS: RequestRecordContactsEvent
    Note over SS: authorize: sender must have<br/>an interface open on that console
    SS->>R: CollectVisible (flat draw gate)
    SS->>SS: diff vs this (session, console) known-set
    SS-->>CS: RecordContactsDeltaEvent<br/>(map, legend, adds, removes, fades)
    Note over SS: an EMPTY delta is still sent:<br/>the reply is the keepalive
    CS->>CS: apply to chart store + live id-set
    UI->>CS: GetContacts / GetChart at draw time
    CS-->>UI: outlines, derived under a per-tick budget
```

The client blanks a console's **live** layer after 5 s of silence (ten missed replies at the 500 ms throttle; the two constants are coupled, so do not raise one without the other). The chart layer has no staleness gate on purpose: a chart is exactly the thing that should keep painting when the link drops.

## The wire

`RecordContactsDeltaEvent` carries:

| Field | What it is |
|---|---|
| `Console` | Which console this reply is for; requests are authorized per console. |
| `Map` | Server-stamped map every id in the event lives on. Receipt never resolves the console entity, which closes the race where a console leaves the client's view between request and reply. |
| `RoundId` | The server's current round, for the reconnect chart file. Carried on the channel itself so persistence never depends on lobby-state plumbing a mid-round reconnect may not replay. |
| `FullReset` | Clear the live set before applying (new known-set server-side, e.g. first poll after a reconnect). Resets what the server vouches for, never what the chart remembers. |
| `Legend` | `DebrisProtoRecipe` per referenced prototype, indexed by the adds. Rebuilt per event; indices mean nothing outside it. |
| `Adds` | New or re-versioned contacts. Capped at `contact_adds_per_poll` (256); the rest arrive on later polls. |
| `Removes` | Existence-scope: the rock is gone (destroyed in play, retired cell, ghost rock). Drops from live **and** chart. |
| `Fades` | View-scope: the rock exists but left this console's picture (range, map change, materialized handoff). Drops from live only; the chart keeps the last known. |

A contact (`RecordContactData`) is about 20 bytes: id, version, arm, map position, legend index, seed, and a null outline on the common path. The legend exists because NetSerializer has no string dedup on the wire: a belt repeats the same handful of prototypes hundreds of times, and an index is one varint byte where a proto id string is ~20. Against the v1 format that shipped traced outlines (~350-850 bytes per contact), the recipe wire is a 17-40x cut on every contact sent.

### Arms

| Arm | Payload | When |
|---|---|---|
| `Pristine` | recipe index + seed | The common case. The client rolls the shape itself. Version 0 means "pristine roll from seed". |
| `Explicit` | outline verbatim, in grid-local tile units | A captured rock (touched, then unloaded to a blob): the silhouette is traced from the grid's real tiles at capture, so a mined-out rock paints its mined shape. Arrives with a bumped version; the recipe index still rides for color. |

Clients skip arm values they do not understand, so adding an arm later is a server-side feature. (A `Modified` arm was specced for tombstone deltas and died with them; see the design page's capture ladder.)

A captured rock whose outline trace failed is filtered out of the visible set server-side, which reaches clients as a fade: it blocks nothing in data space (the capture installed no tiles), so it must not paint either. The rock itself still exists and materializes from its blob on approach.

## Server: the diff

The server keeps one known-set per `(session, console)` pair, mapping record id to the version that client holds. Each poll:

1. **Collect** the visible records for the console: shaped, dormant, not a ghost, same map, inside both the console's radar `MaxRange` and the system's `describe_range`. Deliberately flat gates and no sensor model; whether a rock paints is a draw decision (design page has the carve rationale). Materialized records are excluded on purpose: their grid draws its own blip, so the contact hands off rather than doubling.
2. **Diff**: visible-but-unknown (or version-mismatched) ids become adds; known-but-not-visible ids become removes or fades depending on *why* they left (gone from the record index or ghosted: remove; merely filtered from this console's picture: fade).
3. **Reflect** exactly what is sent back into the known-set: capped adds included, uncapped removes and fades included. Fades leave the known-set like removes do, so a rock re-entering view re-sends as an add and the client upserts by id.

Authorization is checked against the **sender**, not just the target: a NetEntity is a small sequential integer, so without the open-interface check a modified client could walk the id space and read the contact picture off any console on any map. Serving only consoles the sender has open reuses the range and access rules the UI system already enforced. Dead console known-sets are swept opportunistically every 64 requests.

**Note:** the visible-collection walk is the one deliberately unindexed scan in the system (cost: consoles times live records, twice a second per viewer). It is telemetered (`ContactScan`, `ContactScanRecords`) and a spatial index is parked as a measurement-gated issue; do not index it on vibes.

## Client: one store, two layers

The client keeps contact data **exactly once**, in the chart: a per-`MapId` dictionary of everything any console was ever legitimately sent. The live layer is nothing but an id-set per console. That single-store shape makes live-vs-chart disagreement unrepresentable, turns the wire's three verbs into set operations, and gives map changes a structural guarantee: live ids from before an FTL jump belong to the old map's store, miss the new map's lookups, and draw nothing, rather than painting old-map rocks through the new view until the next poll.

| Event | Chart (per map) | Live (per console) |
|---|---|---|
| Add | upsert | add id |
| Fade | untouched | drop id |
| Remove | evict | drop id |
| FullReset | untouched | clear |
| Round restart | cleared | cleared |
| Map deleted | that map's store dropped | ids miss lookups, harmless |

**The chart is presentation memory, never authority.** It only ever holds what the server sent (remembering, not revealing), server truth supersedes it on every poll, and chart-only entries draw visually distinct.

### The reconnect file

The chart also survives the client itself. A debounced write-behind flushes it to user data every 15 seconds while dirty (`triad_chart_{server_id}.chart`, keyed by the same `server_id` cvar the changelog marker uses), and the first delta of a round merges the file back, **fill-only**: the server's known-set was reset by the reconnect, so everything currently visible re-sends and supersedes the file entry by entry, and what the file contributes is exactly the rocks the reconnected client is no longer near, which is the chart's whole job. Deltas carrying existence-removes flush immediately rather than riding the debounce, because a stale file outliving a crash would resurrect a destroyed rock the server can never re-remove for that session; the sub-second residual window is accepted paper-chart staleness.

The format (`ChartFile`) is a line-based, culture-invariant text file rather than a serializer dependency, because the payload is a private cache whose only acceptable failure mode is "discard and move on": a bad line is skipped, a bad header or a round mismatch discards the whole file, and only Pristine-arm contacts are persisted (everything they need re-derives from recipe and seed, including color and outline). Explicit-arm contacts (captured rocks) deliberately do not ride the file: their geometry is server truth, not re-derivable, and a reconnected client gets them back on its first poll in range like any other add. The gap is one dim underlay entry for an out-of-range captured rock until it is next visited, which is paper-chart staleness of the accepted kind. Round scoping is absolute; a chart never crosses rounds.

### Shape derivation

Outlines are derived lazily at draw time, cached by `(protoId, seed, version)`, under a budget of 16 derives per tick. A cold picture fills over a few frames instead of lumping tens of milliseconds into one. Two implementation laws with scars behind them:

- The budget resets in `Update`, **not** `FrameUpdate`: a headless client (integration tests, replays) never renders a frame, and a render-refilled budget wedges shut after the first sixteen derives.
- Colors resolve from the prototype's IFF component **at receipt**, on the game thread. Prototype component lookups touch thread-local IoC (the debug assert fires even on the factory overload), and `GetContacts`/`GetChart` are public read APIs with off-thread callers, so everything they touch must be plain data or pure math. That is also why both take the map as a parameter instead of resolving it.

A trace that exceeds the 512-vertex valve (measured shipping worst case: 252) logs once and draws nothing; the empty result is cached so it does not re-roll every frame.

## Drawing

`ShuttleNavControl` runs two passes through one shared vertex buffer: the chart underlay first, dimmed (alpha 0.3), then the live pass (alpha 0.8), so stale reads as *charted* rather than *confirmed*. Both cull to the view with a 64-unit margin and draw each outline as a closed line strip. Four separate controls request contacts (nav, radar, the drone console, and fire control), which is why request throttling is per console rather than system-wide: a single gate let whichever control ticked first starve the rest.
