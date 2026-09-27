**Status:** committed
**Verified:** 2026-09-11 against `feat/triad-drydock-system` @ `b9e9ed11be`, schema re-read from `Content.Server.Database/Model.Drydock.cs`; earlier claims keep their 2026-08-25 stamp @ `0ce709055a` and the per-claim stamps in Verification status
**Scope:** the replacement store and retrieve system for deeded ships: where a stored ship lives, what identifies it, the berths it is stored in, and the gates a store must pass. The state fidelity layer and the retirement of the system that runs today are separate pages, linked below. Ship purchase, ship sale, and the shipyard economy are out of scope; berth purchase and sale are in scope because they are the drydock's capacity.

The drydock replaces ship saving outright. A player stores a deeded ship at a console and the server files it in its own database under a stable identity; retrieving it rebuilds the ship at the requesting station. Nothing about the stored ship passes through the player's machine.

> **Important:** this is built and running. It has been live on the test server since 2026-09-06 and describes `feat/triad-drydock-system`, not `main`, which still carries the old system. [Ship Save System](Ship-Save-System) therefore still describes what runs in production, until the branch merges.

This page is the hub for the design. [Drydock Durability Design](Drydock-Durability-Design) states what a stored ship is guaranteed and where that guarantee currently stops, and is the page to read first if you care whether this is safe to promise players. [Drydock Store and Retrieve Design](Drydock-Store-and-Retrieve-Design) walks both paths in the order the code runs them, and carries the dependency inventory and the engine drift assessment. [Drydock State Fidelity Design](Drydock-State-Fidelity-Design) covers how state the engine serializer cannot write is preserved anyway. [Ship Save Retirement Design](Ship-Save-Retirement-Design) covers the order the old system comes out in.

## The whole idea

Keep the engine's grid serializer, which is good at structure, and stop trusting it with everything else. Move the resulting document off the player's disk and into the server database under a stable ship identity with revisioned images, so the artifact is never client-reachable and never hand-editable. Add a fidelity layer for the state the serializer drops, and a validation backstop that refuses to file a bad blob rather than filing one and discovering it at retrieve.

## Why the current system has to go

The system that runs today is not badly built, it is built on a premise that stopped holding. Three of its properties are load-bearing and all three are wrong for what the fork now does.

**The artifact lives on the player's disk.** The server hands the envelope down and keeps no copy. That was a deliberate feature, durable player ownership across wipes, and it is the direct cause of everything else: the RSA signing envelope, the key store, the migration permits, and the audit feed all exist only because a file a player holds is a file a player can edit.

**What persists is decided by two hand-curated tables.** A deny-by-default purge over live entities, then a strip-and-refill sanitizer over the serialized document. Neither derives its rules from anything; both are lists someone maintains. A loose item type that nobody remembered to mark is silently deleted on save, and a component that needed stripping and is not in the table silently survives. [Ship Save System Filtering](Ship-Save-System-Filtering) enumerates both tables, and their size is the point.

**Machine contents are reverted, not stored.** Vending and dispenser inventories regenerate from the prototype at load. A player who restocks a booze dispenser or buys a vending machine down gets it back at prototype defaults, which reads as silent loss to them and as a free restock to anyone who notices.

The common root is that a baseline-plus-delta model over prototypes cannot survive players modifying their ships heavily, which is exactly what this fork's players do. Patching the tables makes each individual symptom go away and leaves the shape intact.

## The storage model

A stored ship is a hull row, a history of revisions, a prunable set of images, and a timeline. Not a file.

The schema was re-litigated and locked 2026-08-25, because a persisted schema is the one artifact that cannot be cheaply changed after ships exist. The reference implementation's two tables had three structural problems that compounded with every decision since: per-revision facts (fingerprint, format, checksum, size) lived on the ship row where only the current one survived, a revision could not exist without its image so nothing could outlive pruning, and the fingerprint index answered no query anyone asks. The locked shape below fixes all three and gives every decision on this page a column.

**`drydock_ship`**, one row per hull, never pruned: identity, ownership, authority.

| Column | Notes |
|---|---|
| `ship_guid` PK | the ship id, also stamped on the grid-side deed |
| `owner_user_id` FK → `player` | authoritative owner; a transfer is one update here plus an audit row |
| `ship_name`, `vessel_proto`, `size_class` | display cache for the stored-ship list, refreshed at store; `vessel_proto` is informational and not load-bearing under drift |
| `state` | `Stored` / `CheckedOut` / `Impounded` / `InEscrow` / `Sold` / `Destroyed` / `Abandoned`. `Impounded` replaced `Held` on 2026-09-10 and holds no berth; it and the two verdict states are on [Drydock Impound Design](Drydock-Impound-Design). `InEscrow` is an offer awaiting its recipient, and the hull keeps its berth and refuses retrieve, sale, rename and move until it resolves. `Sold` is scrapped for credits, which frees the berth and keeps the images under normal retention, so an admin can undo a sale made in anger and nothing else can; a live sale at the shipyard of a hull the drydock has filed lands here too, with the price on the timeline, so a scrapped ship never reads as out. Verified against `DrydockShipState` 2026-09-11 |
| `state_changed_at`, `checked_out_round_id` FK → `round`, nullable | "checked out in round N and never came back" is the adjudication question, answerable from one row |
| `admin_notes` | free text for the admin tooling, independent of state |
| `current_revision` | pointer into the revision table |
| `created_at`, `updated_at` | |
| `berth_id` FK → `drydock_berth`, nullable, **unique where set** | the berth the hull sits in while stored; null while it is out in the world. Unique is what makes "one hull per berth" a database fact rather than a code path |
| `last_berth_id` FK → `drydock_berth`, nullable, set-null on delete | a hint, never a claim: the store prefers the ship's own old slot when it is free, and admin restore defaults to it |
| composite FK (`berth_id`, `owner_user_id`) → `drydock_berth` (`berth_id`, `owner_user_id`) | a ship can never sit in a berth its owner does not own. A transfer that moves the owner without moving the berth, or an admin move across owners, fails at the database rather than surfacing a round trip later |

**`drydock_berth`** (locked 2026-09-03), one row per slot. A player's drydock is the set of berths they own; there is no garage row because it would only ever be a count.

| Column | Notes |
|---|---|
| `berth_id` PK, identity | an integer, because nothing outside the database ever names a berth. The ship has a `Guid` only because it is stamped on a grid |
| `owner_user_id` FK → `player`, restrict | indexed; every player-facing query starts here. Paired with `berth_id` in a unique index so the composite FK above has a principal |
| `max_size_class` | text, for the same reason the ship's is: a taxonomy change cannot invalidate rows. Fit is compared in code after parsing, which is fine because an owner has a handful of berths, and never in SQL |
| `kind` | `Purchased` / `Granted`. Granted berths come from the import bridge, a starter grant, or an admin, and refund nothing |
| `price_paid` | what makes sell-back computable; zero for a grant |
| `purchased_at`, `purchased_round_id` FK → `round`, nullable | same nullable-round guard as everywhere else |

A berth is a **parking spot, not a home**. Retrieve vacates it, as the last step after the ship is docked and confirmed, never inside the conditional claim that flips the state to `CheckedOut`. The claim is what blocks a second retrieve; the berth stays occupied until the ship is physically out, so a failure after the claim releases the state and never has to re-seat a berth somebody else may have taken. The one gap that leaves, a crash between confirm and vacate, shows a flying ship still in its slot and heals on that ship's next store, since a row that already holds a berth skips assignment. The alternative, vacating inside the claim, would create a state the model must then tolerate everywhere: a stored ship with no berth.

Store assigns a berth inside the same transaction as the revision and image: keep the row's berth if it has one, else the last berth if free and fitting, else the smallest free fitting berth. No candidate refuses with `NoBerth`, naming the class so the terminal can offer the purchase on the spot. Two stores racing for the last free berth are arbitrated by the unique index, the same convention the revision key already uses: pick, write, and a violation means try the next candidate or refuse. No row locks, identical on both providers. The free-berth lookup is an index scan on the owner plus an anti-join on the ship's berth column, which the unique index covers.

Fit is recomputed from the live grid at store and at transfer, never from the cached text. A hull that grew past its berth while out is seated in another free berth of the owner's that fits, if there is one, and refuses with `BerthTooSmall` only when none does; the terminal then offers an in-place upgrade: pay the class price difference, bump the berth's class, ship stays assigned. This is a blocking store, deliberately: unlike drift, the player caused it and can fix it at the same terminal in the same moment, the standard the organics refusal already meets.

**Every move of the row's state is one conditional update** (2026-09-11), the shape the retrieve claim always had. Sell, offer, accept, decline, cancel, expire, move, rename, restore, release, impound, reclaim, abandon and the sweep's write-off each read the row, decide, and then write only where the state is still the one they read, so two verbs racing on one hull (a sale and a retrieve sent together from two consoles, or from a modified client) resolve to exactly one winner rather than a paid-for hull that is also out. Read-then-write on a tracked row was the previous shape, and it lost that race.

**A stored ship lives in its berth, and an escrow ship keeps it.** The admin move can empty the berth a hull that is out is still shown in, which is the repair for a crash between a retrieve's confirm and its vacate; it refuses to empty a stored ship's berth, because a stored ship with nowhere to be is one the console cannot draw and the free-berth anti-join counts as room, and it refuses an escrow ship's for the same reason, since every resolution but an accept sets the row Stored without touching the berth. A restore refuses an escrow ship too (both 2026-09-11): seating it under a standing offer would leave the offer resolving against a row that already moved.

**`drydock_revision`**, one row per revision, kept indefinitely. This *is* the hull's history.

| Column | Notes |
|---|---|
| (`ship_guid`, `revision`) PK, cascade from ship | manifests die with the ship record, per decision |
| `kind` | `PlayerStore` / `SystemRebake` / `LegacyImport` / `AdminRestore`; the import value exists from day one because enum values persist. `AdminRestore` (2026-09-03) is an admin promoting an older revision as a new one derived from it, so history stays append-only and nothing ever rewinds the pointer |
| `derived_from_revision` nullable, `rebake_version` | provenance for the re-bake ladder |
| `actor_user_id` FK → `player`, nullable | who stored it; null for the system. Owners change, so this is what makes a year-old history read correctly |
| `created_round_id` FK → `round` **nullable**, `created_at` | nullable because the re-bake ladder runs between rounds, when there is no round to point at. Corrected 2026-08-26 when the model was written; the locked shape had it non-null, which tier 2 would have failed on |
| `engine_format_ver`, `drydock_format_ver` | the engine's document format and ours, so the ladder can migrate both |
| `proto_fingerprint`, `captured_key_hash` | both drift classes, per revision |
| `checksum`, `size_bytes` | over the uncompressed document |
| `appraised_value` nullable | what the shipyard appraised the hull at when this revision was filed, taken while the ship was still live. It is what makes a sale price computable from history rather than from a re-appraisal of a hull nobody can see any more |
| `manifest` | JSONB on Postgres with a GIN index, TEXT on SQLite. What the drift sweep and the admin diff query. Both the column type and the index are declared on the model rather than as migration SQL, so the snapshot carries them and a later migration cannot silently drop them |

**`drydock_blob`**: (`ship_guid`, `revision`) PK, FK → revision with cascade, `blob` as bytea with `STORAGE EXTERNAL`. That storage setting is the one part of this schema with no EF expression behind it, so it is raw SQL in the phase 2 migration and nowhere else. Pruned keep-last-N under the floor rule. Nothing else lives here.

**Retired.** `drydock_blob` is dropped (`a9a7b138fe`); the payload is `drydock_image` and `drydock_entity`, one row per stored image and one per entity of it, described on [Drydock Grid Image Design](Drydock-Grid-Image-Design), "The schema". `drydock_revision` keeps its name, key and most columns; the two hash columns went with this table, and `rebake_version` went with the re-bake runner (`c8d48272ba`).

**`drydock_transfer`** (added with the escrow work, verified 2026-09-09), one row per offer: `id`, `ship_guid` FK → ship, `from_user_id` and `to_user_id` as plain `Guid`s with no foreign key for the same reason the audit's actor has none, `created_at`, `expires_at`, `resolution`, `resolved_at` nullable, `round_id` nullable. `resolution` is `Pending` / `Accepted` / `Declined` / `Cancelled` / `Expired`, and **`Pending` is zero on purpose** so a filtered unique index can name it and make "one standing offer per hull" a database fact. A transfer is an addressed offer with a deadline rather than an immediate handover, which is why the ship needs the `InEscrow` state above: the clock runs whether or not the recipient is online.

**`drydock_audit`**, the timeline: `id`, `ship_guid` **nullable** with no foreign key because audit outlives deletion, `berth_id` nullable with no foreign key (2026-09-03), `ship_name` snapshot, `action` (31 values as built, verified 2026-09-11 against `DrydockAuditAction`: the ship actions `Store` / `Retrieve` / `Restore` / `Transfer` / `Delete` / `Rebake` / `ShipSold` / `Renamed` / `SaleReversed` / `Imported` / `RevisionPromoted`, the impound and verdict actions `Impound` / `ImpoundReleased` / `ImpoundRedeemed` / `ShipAbandoned` / `AbandonReversed` / `ShipDestroyed` / `ShipStranded` / `ClaimReleased` on [Drydock Impound Design](Drydock-Impound-Design), the berth actions `BerthPurchase` / `BerthSale` / `BerthGrant` / `BerthUpgrade` / `BerthMove` / `BerthDelete`, the escrow actions `TransferOffered` / `TransferDeclined` / `TransferCancelled` / `TransferExpired`, and the adjudication actions `Fallback` / `AccessRefused`; `Transfer` names the giver as actor and the recipient as subject whichever of them pressed the button), `actor_user_id`, `subject_user_id` (transfer recipient, restore beneficiary), `revision` nullable, `round_id`, `reason`, `created_at`. Indexed on (`ship_guid`, `created_at`), on actor, and on subject so "every ship this player has ever owned" is an index scan. Store and retrieve rows record the berth taken or vacated, so the timeline answers "where was it" as well as "when". Berth money events have no ship, which is why `ship_guid` went nullable rather than a second timeline appearing; the credits themselves move through the bank withdraw and its market capture, so the economy ledger sees the sink without new plumbing. Store and retrieve are logged here too, which is what makes it a timeline rather than an exceptions log, and a transfer row in the same series is what lets a diff crossing a change of hands say so.

> **Note:** two costs stated up front. Indefinite manifests are not free: a large ship stored twice a round produces tens of kilobytes of manifest per round, which is gigabytes across a fleet over a year. The decision stands, and the roster sweep measures real manifest sizes before launch so the slope is known. And JSONB is a provider split: SQLite dev servers get a text column and full scans for the sweep, fine for dev and wrong to forget.

Four properties of that shape carry most of the design.

**Identity is a `Guid` that outlives the grid.** The ship keeps one id across store and retrieve cycles, so the deed, the shuttle record, and the station can all be rebound to the same ship rather than to a fresh one that merely looks similar.

**Images are revisioned rather than overwritten.** Each store files a new revision against the same ship. That turns a corrupt or mis-serialized store from a data-loss event into a bad revision sitting next to good ones. That much still holds; the three properties below it describe the retired blob and are kept dated.

**The checksum covers the uncompressed document, per revision.** Retrieve verifies integrity before it tries to rebuild anything, which distinguishes a storage fault from a serializer fault. **Retired**, with the checksum column; the image store's read-back gate is the current integrity check, inside the write transaction rather than before the next read ([Drydock Grid Image Design](Drydock-Grid-Image-Design), "Save").

**Blobs are compressed by the game server, not by the database.** The Postgres column is set to `STORAGE EXTERNAL` so that TOAST stores the value out of line without attempting to recompress data that arrives already compressed. **Retired** with `drydock_blob`; an image is rows, not a compressed document, so there is no compression step to place.

> **Note:** the blob is still engine grid YAML. The replacement is not a new serialization format, it is a new custodian for the same document plus a layer that fixes what the document cannot say. **Retired.** It now is a new serialization format: the codec, under its own entity-id context, not the engine's grid YAML ([Drydock Grid Image Design](Drydock-Grid-Image-Design), "The codec").

## The store gates

A store either succeeds or refuses with a reason, and a refusal leaves the live grid untouched. That distinction matters more than it looks: the failure mode worth engineering against is a half-committed store, where the grid is gone and the blob is bad. (The image store's read-back gate is the current answer to that failure mode, inside the write transaction; [Drydock Grid Image Design](Drydock-Grid-Image-Design), "Save".)

| Outcome | Meaning |
|---|---|
| `Success` | serialized, filed, and the grid despawned |
| `SerializeFailed` | the engine map serializer could not write the grid |
| `OrganicsAboard` | a living, sapient occupant is aboard, by player session or live mind |
| `HazardAboard` | an armed nuke, an active countdown, or a singularity is aboard |
| `ValidationFailed` | the round-trip backstop found the fresh blob disagrees with the live grid |
| `NoBerth` | the owner has no free berth; checked before any mutation and again inside the filing transaction (2026-09-03) |
| `BerthTooSmall` | free berths exist and none accepts a hull of this class (2026-09-03) |
| `InProgress` | a store of this grid is already in flight; the second request does nothing (2026-09-03) |
| `Disabled` | the drydock is switched off by cvar; the console refuses before touching anything |
| `BerthOccupied` | the chosen berth already holds a hull. The unique index is what decides this, so it is the arbitration result rather than a pre-check |

**Filing and marking are two steps** (2026-09-03, found by red-teaming the store). The filing write yields, and the in-progress marker blocks container insertion but not walking aboard, so the organics gate runs again after the write. The first draft had the filing transaction mark the row stored, which meant that refusal left a retrievable row behind a ship still flying: one retrieve later there were two of it. Now the row stays checked out until the grid is queued for deletion and a second write marks it stored. A crash between the two leaves a filed revision and a checked-out row, which is the "wait for a human" state an admin restore exists for, and never a duplicate.

`ValidationFailed` is the one worth stating plainly, because it is the design's answer to the class of bug that has hurt this system before. Before any revision is filed, the freshly serialized blob is compared back against the live grid on persistent state. A disagreement aborts the store, files nothing, and leaves the ship where it is, so a serializer regression cannot silently drop or half-commit a ship. It converts a silent data-loss bug into a loud refusal.

**Retired.** The scratch-map round trip this row and this paragraph describe is replaced by the image store's read-back gate, inside the write transaction rather than as a separate comparison ([Drydock Grid Image Design](Drydock-Grid-Image-Design), "Save"); the answer to the same class of bug is `SerializeFailed`.

### When the ship is in pieces

Ships here get shot apart, and a grid split hands the engine two or more grids where there was one. **The fragment carrying the shuttle console that controls the ship is the ship** (decided 2026-08-25). The console is the part that matters most to the ship being a ship, so identity follows it; every other fragment is debris and cannot be stored under the ship's id.

Nothing does this today, and that is still true with the rest of the system built and running (re-checked 2026-09-09: exactly thirteen systems subscribe to the split event, IFF, fire control, nav map, salvage magnet, the atmos and power consoles among them, and none is the shipyard or deed code). The grid-side deed simply stays on whichever fragment the engine keeps as the original grid entity, console or not. Engine 289 re-centres split fragments, so the subscriber has to be written against that behaviour rather than the 287 behaviour this section was designed under. The drydock adds a split subscriber that re-homes the ship id, the grid-side deed, the shuttle record and station membership onto the console fragment, and strips them from the rest. A store request against a debris fragment then refuses with its own reason rather than filing a hull fragment as the ship.

Two edges, decided the same day: with **several consoles split across fragments**, the fragment that kept the original grid entity wins if it holds a console, else the largest console-bearing fragment; with **no console surviving**, identity stays on the original grid entity and a store is still allowed, since a hull that lost its console is still somebody's ship.

## Decisions

**Retired, two rows below.** The re-bake ladder these decisions design (background, append-only, healing content drift by rewriting a stored blob off the game thread) was not built this way: the load's migration mapping heals renames and deletions at load time instead (`8fa17ad615`), and the YAML back end it would have re-baked is deleted (`082f93d222`). Kept for the reasoning, dated as written.

**Locked.**

| Decision | Why |
|---|---|
| Ship state lives in the server database, never on the client | Removes the entire tamper surface rather than mitigating it |
| The engine grid serializer keeps ownership of structure | It is correct about which prototypes exist and where; the problem was never structure |
| Images are revisioned, never overwritten in place | A bad store becomes a bad revision instead of a lost ship |
| A store that cannot be validated is refused, not filed | Half-committed stores are the expensive failure, not refused ones |
| The system lands under `_Triad` as new work | It is our own previously unpublished code, not a port of somebody else's content, so the keep-origin-namespace convention does not apply |
| The reserved sidecar type key is renamed before anything is stored | The key is written into stored data; changing it after ships exist in the database breaks restore for every one of them. It is free to change now and expensive later |
| Tamper protection retires with the old system | Its threat model is a client-held file, which stops existing |
| Old revisions are pruned keep-last-N, in the same transaction as the write | Settled by the implementation: unbounded growth was never the design, and a torn prune could delete the old image without landing the new one. Only the depth is open |
| The console tier serves a stored-ship list, filtered to hide ships already live this round | Settled by the implementation. What that list *shows* per ship is still a UI decision |
| Retrieve refuses on detected content drift; the re-bake ladder keeps refusal rare | Refusing with a clear reason beats loading a blob we know names content that is gone |
| Content drift is healed by a background, append-only re-bake ladder | Tier 1 rewrites blob documents through the map migration mappings off the game thread; tier 2 round-trips the remainder through the real pipelines between rounds, on refusals only. Re-bakes append revisions with a system kind and provenance, never rewriting in place. See [Drydock Durability Design](Drydock-Durability-Design) |
| The drift comparison runs after the migration mappings are applied | `MapMigrationSystem` already fixes renames and deletions at load from `triad_migration.yml` and its three siblings; a raw id comparison would refuse exactly the ships the loader would fix |
| The store-time drift warning is advisory, never blocking | A blocking store leaves a player unable to put their ship away through no fault of their own |
| Ship deletion lands inside an admin tooling surface, anchored on a revision diff | "My stuff is gone" becomes a question with an answer instead of an argument |
| Whether a ship is lost is adjudicated by a person, never derived programmatically | Same workflow shape as tamper protection today. A row is never returned to retrievable on its own, so the safe failure is "wait for a human" rather than "hand out a second copy" |
| The row is authoritative for ownership; the grid's ownership component is re-stamped from it at retrieve | It is the only record that exists while a ship is stored, which is exactly when a transfer happens. See below |
| Ships must be transferable between players without command authorization | A player moving a ship they own is not a command decision |
| Revision history follows the hull, not the deed | The hull holds its history; the deed says who owns it. One continuous record per ship makes a year-old question answerable |
| **Legacy saves survive the cutover** (2026-08-25) | The import bridge is a real feature: read each legacy save, verify it while the tamper key store still exists, file it as a drydock record. The durability promise starts before the drydock does |
| **One-ship-per-card is inherited at launch** (2026-08-25) | With the row state doing duplication prevention it is purely a capacity and UX rule, so the smallest surface wins; revisit when the transfer terminal ships |
| **Restore from history is admin-only at launch** (2026-08-25) | Player rollback can be added later without schema change, since revisions already exist; retention stays sized for the ladder and forensics |
| **On a grid split, the fragment with the controlling shuttle console is the ship** (2026-08-25) | The console is the part that most makes a ship a ship. Identity, deed, record and station membership re-home onto it; other fragments are debris and refuse a store. Both edges decided too; see the store gates |
| **Forensic manifests are kept indefinitely, scoped to the hull** (2026-08-25) | Deleted when the ship record is deleted through admin tooling, which already exists as a home for deletion. Maximum forensic reach under the simplest rule |
| **No player-facing history view at launch** (2026-08-25) | Players see their stored-ship list only. Tenure scoping is already designed if a view is added later, so nothing is foreclosed |
| **The drydock audit trail starts clean** (2026-08-25) | A new table shaped around drydock events. The tamper tables model a signature verdict and retire in phase 5; reusing them would tie the new system to the schema being removed |
| **The schema is the `drydock_*` tables in the storage model, locked** (2026-08-25; **six as built**, verified 2026-09-09) | Revision metadata is split from the prunable image so history outlives pruning; per-revision facts live per revision; `Held` exists as a third state; store and retrieve are logged to the timeline. A persisted schema is the one artifact that cannot be changed cheaply once ships exist. Locked at four, it grew by two additively and as designed: `drydock_berth` with the berth decision, then `drydock_transfer` with escrow |
| **Berths are the drydock's capacity: one hull per berth, bought and sold per size class** (2026-09-03) | Gives the size classes a job and the economy a sink. A fifth table, `drydock_berth`, plus a berth column on the ship row; see the storage model |
| **A berth is a parking spot, vacated on retrieve, as the last step** (2026-09-03) | The ship is a physical thing to the player: when it is out, its slot is empty and another hull may take it. Vacating after confirm rather than inside the claim means a failed retrieve never has to re-seat a berth, and no "stored but unberthed" state exists |
| **Fit is enforced at store and transfer from the live grid; oversize refuses with an upgrade offered** (2026-09-03) | The player caused it and can fix it at the same terminal in the same moment, which is the organics-refusal standard. Cached class text is never load-bearing |
| **Admins grant, delete empty, move within an owner, and restore to a chosen berth; fit is enforced for admins too** (2026-09-03) | Granting a fitting berth is one extra click and avoids an oversize-by-admin state the store path would then have to understand. Deleting an occupied berth is refused; move first. A cross-owner move is a transfer and goes through that path |
| **Transfer needs a free fitting berth on the recipient; the sender's berth empties** (2026-09-03) | The berth is the buyer's purchased asset; ships move between garages. The composite FK makes forgetting either half of the update impossible |
| **Accepting a transfer or storing a hull warns when it leaves fewer free berths than ships out** (2026-09-03) | Advisory, computed client-side from free berths and checked-out rows, shown on the recipient's accept step. The terminal state therefore carries checked-out ships as well as stored ones, greyed as "out" |
| **The import bridge grants one berth per imported hull, class equal to the hull, price zero** (2026-09-03) | Import never blocks on capacity and never mints refund value |
| **The berth lands as its own additive migration, `AddTriadDrydockBerths`** (2026-09-03, revised the same day) | The fold was proposed to avoid a backfill, and there is none: the berth column is nullable by design. Meanwhile `AddTriadMarketData` shipped to production after `AddTriadDrydock`, so the drydock migration is no longer newest and removing it would mean surgery next to a live one. Additive is the reliable path. Both providers in one commit; the original migration keeps its hand-written `STORAGE EXTERNAL` |

| **The drydock is a tab on the shipyard console, sized to its content** (2026-09-03) | No separate terminal for now. The bottom of the shipyard window (save and load) is sliced off once legacy imports are done, so the tab is where the whole player surface lives until then. Cost accepted: every field it adds to the Frontier console state is merge surface |
| **A berth is bundled into every ship purchase** (2026-09-03) | Buying a vessel at the shipyard charges the berth price for that vessel's class on top and creates the berth, kind `Purchased`, so a new owner always has somewhere to put the ship. No free starter grant. Berth fees go to the TFA account under the new economy model, not into the void; until then every drydock withdrawal and refund passes through the empty `RouteDrydockFeeToTfa` stub (2026-09-13). **The class is quoted before the hull exists** (2026-09-13): `Resources/Prototypes/_Triad/Drydock/vessel_berth_classes.yml` (`drydockVesselClass`, vessel id to class, generated from each grid file's filled tiles) prices both the listing and the charge, so the listed total is what the purchase takes; `DrydockVesselClassTableTest` loads every hull and fails on a stale row. Voucher hulls and `ShipSavingBlacklist` hulls are quoted and charged no berth |
| **Berth prices, refund, retention** (2026-09-03) | Prices per class in a `drydockBerthClass` prototype: 2,500 / 5,000 / 10,000 / 20,000 / 40,000 / 80,000 Cutter through SuperCapital, doubling with the ladder. Sell-back 0.5 (`triad.drydock.berth_refund`). Image retention stays 3 (`triad.drydock.keep_images`), safe once the pinned flag lands |
| **Transfer is an addressed offer with the ship in escrow** (2026-09-03, revised the same evening; replaces the console handshake) | The owner picks a recipient captain from the players online, shown with their free berths and greyed where none fits; an offer can only be addressed to an account with a live session, and the server refuses otherwise. The ship enters a new `InEscrow` state: it keeps its berth and retrieve, sell, rename and move all refuse it. The offer is persisted in its own table (ship, both accounts, created, expires) so a restart cannot strand a ship in escrow, and it appears as an alert on the recipient's Drydock tab at any shipyard console. It expires after 30 minutes (`triad.drydock.transfer_offer_seconds`, default 1800), both sides see the time left, and the clock keeps running if the recipient logs off. The recipient accepts or declines, the owner cancels. Expiry or a boot sweep returns the ship to `Stored` |
| **Every drydock verb is checked against the account, never the mind** (2026-09-03) | The session behind the click is compared with the row's `owner_user_id`. A character's mind is exactly what goes missing when a dead player is reprinted into a body without its components, which has bitten before; an account survives every body. The lockout for someone else's card is the same comparison drawn on the client: the state carries the owner of the ship on the inserted card's deed, and a mismatch covers the tab with diagonal half-opacity red stripes, ACCESS DENIED and a biometric line. The server refuses the messages either way |
| **A stored ship can be sold from its row, confirmed by typing its name** (2026-09-03) | Price is the shipyard's sell fraction of an appraisal captured at store time, an additive nullable column on the revision, because a stored ship has no live grid to price. The row moves to `Sold` with its blobs kept under the normal retention so an admin can restore a sale made in anger; audit action `ShipSold`. The client keeps Sell locked until the typed name matches and the server re-checks the name from the message |
| **Rename and move from the row menu** (2026-09-03) | Rename updates the row and is stamped onto hull and deed at the next retrieve, alongside the ownership re-stamp. Move is the existing admin move behind a player menu item, limited to the player's own berths that fit |
| **The admin panel follows the player's vocabulary** (2026-09-03) | One search box matching player, any past ship name through the audit snapshots, ship id or account; state chips including Escrow and Sold; results as the rows the player sees; one fixed verb row beside a reason box, every verb always present and greyed with its reason as the tooltip when the state refuses it (2026-09-12, for discoverability; it was state-scoped before); an escrow card with Cancel offer; the owner's berths drawn as the player's tab draws them; a timeline reading actor then subject that carries the offer lifecycle, sales, renames, moves and refused access. Restore from sale reverses the payment by default and requires a reason when the balance cannot cover it. Tooltips on the admin panel only |
| **The tab is one list** (2026-09-03, tightened 2026-09-05, the lot added 2026-09-11) | The deployed ship is a one-line card with a single `Store in #N` dropdown: it names the berth the server would pick and lists every free berth, the ones too small greyed with the reason; picking a berth is what stores, so the drop-down doubles as the confirmation. Each ship of the account's in the impound lot is a card under it, with its terms, a berth picker, Reclaim and Abandon, or a locked notice; see [Drydock Impound Design](Drydock-Impound-Design). Each berth is one row: number and class, the ship and its class or "empty", Retrieve when nothing is out, and a three-dot menu holding rename, move, transfer, sell, upgrade berth and sell berth (empty only), the berth verbs under a rule. A row in escrow is drawn amber with Cancel in place of its menu; the berth an incoming offer would land in is drawn blue and says what is coming. An incoming offer is one amber line (who offers what into which berth, the time left, Accept, Decline) with the last-berth warning shown whenever it applies rather than armed by a first press. Buy berth is a dropdown of the class ladder. No radar view, no detail pane, no location, tiles or revision counts on the console |
| **A ship still out at round end is judged by the sweep, and its owner buys it back or gives it up from the card** (2026-09-11) | Four verdicts, a fee frozen at impound, the restart held while the sweep files, and every player decision reversible by an admin. All of it, with its locked decisions, is on [Drydock Impound Design](Drydock-Impound-Design) |
| **Legacy Load becomes Import; Save retires the day the drydock goes live** (2026-09-03) | The server never held a legacy file, so ingest happens only when a player presents one. Import verifies the signature through the tamper key store, materializes through the old load code, stores through the new pipeline, and grants a berth. The envelope hash is burned in the consume ledger the tamper system already keeps, whatever the tamper mode, so the same file cannot be imported twice. Import refuses a file carrying a drydock identity (built 2026-09-11), because importing a copy of a ship that is out would mark it stored while it flies |
| **A refused press tells the player why, in their chat only; a success writes nothing** (2026-09-13) | The console buttons already show success, and a deny sound alone cannot be acted on. Every shipyard and drydock refusal goes through `DenyWithReason` or `ReportConsoleError` (`Content.Server/_Triad/Shipyard/ShipyardSystem.Triad.Feedback.cs`), which write `<Verb> failed: <reason>.` to the pressing player and the admin log. Store, retrieve and berth results map to one message per value with no silent default (`DrydockConsoleErrorLocaleTest`). The shipyard radio's purchase and sale broadcasts are gone for the same reason |
| **A sold hull comes back only through the sale reversal** (2026-09-11) | The reversal decides about the money before anything else. A plain restore refuses a sold row, on the panel and in the store, so an admin picking the wrong verb cannot hand a hull back on top of the credits its owner was paid |
| **A live shipyard sale reports into the row** (2026-09-11) | The shipyard's own sell handler reads the drydock identity off the grid before deleting it and moves the row to `Sold` with the price on the timeline, in the same form the stored sale writes. Without it the row read as checked out forever: listed as stranded, restorable for free, and with no sale on file for the reversal |
| **Two weeks of open import, then admin permission** (2026-09-03) | After the window, importing needs an admin, through a tool that opens a screen on the player's client listing their local save files for selection. Designed, not built; lands with phase 4 |
| **Pinned revisions, preinstalled PDA cartridge** (2026-09-03) | Confirmed as recommended on [Drydock Durability Design](Drydock-Durability-Design) and in the surfaces plan. The PDA program's design is parked as of the same evening; the cartridge decision stands |

**Open.**

| Decision | What it blocks |
|---|---|
| Production database backups | Cleared with the server owner first; the plan is a sync to the home infrastructure used for the previous project. The durability promise is exactly as strong as this, so it stays a launch prerequisite |

## Ownership, and designing for transfer

Ships change hands. The interface for that is not designed yet, but the shape it needs from the storage layer is, and getting it wrong is cheap to avoid now and expensive to unpick later.

The interface was originally designed as a player-operated terminal taking two identification cards, the current owner's first and the recipient's second. **That was superseded in 2026-09-03 by the addressed escrow offer** in the locked decisions above, and the escrow version is what shipped. What survives from the two-card design is the reason for it: this is deliberately not the records console's command-gated transfer, because a player moving a ship they already own should not need command authorization.

> **Important:** ownership is recorded in **two** places that are written at different times. The grid carries an ownership component that rides the image; the row carries an owner column. Store authorization reads the component and files the row from it, while retrieve authorization and the stored-ship list read the row.

Those two agree today only because every store re-derives the row from the component. A transfer that updates the row alone silently reverts: the recipient retrieves, the grid still carries the original owner's stamp, they store it, and the row is filed back under the original owner. The failure only appears after a full round trip, which is the worst possible time to find it.

**The row is the one that should be authoritative**, because it is the only one that exists while the ship is stored, which is precisely when a transfer happens. The retrieve path already refreshes that ownership component for unrelated reasons, re-deriving online state and a timestamp that would otherwise carry a previous round's clock. Re-stamping the owner from the row in the same place closes the loop and makes the duplicate harmless.

**Built as designed** (verified 2026-09-09): `RefreshShipOwnership` in the retrieve path sets the component's owner from the row's `owner_user_id`, re-derives the online flag and stamps the current time, then dirties the component. The revert-after-a-round-trip failure this section was written to prevent cannot happen.

What that buys, if the transfer is required to happen while the ship is **stored**: the operation becomes one transaction that updates the owner and moves the ship into a free fitting berth on the recipient's side, with an audit row naming the recipient as subject. No deed changes hands, because a stored ship has no live deed on anybody's card; the recipient mints their own when they retrieve. That is a much smaller and safer feature than transferring a ship somebody is currently flying. Preconditions: `Stored`, not `Impounded`, and a berth the hull fits on the recipient's side; without one the transfer refuses with the same `NoBerth` reason a store would give.

### History belongs to the hull

**A ship's revision history follows the ship, not its owner.** The hull holds its history; the deed says who owns it and carries what comes with that. A ship that changes hands three times has one continuous history, and an administrator investigating it a year later can read the whole thing.

That is already the shape of the schema, since revisions are keyed by ship id rather than by owner, so the decision costs nothing to honour and only needs stating so nobody later "fixes" it by scoping history to ownership.

It does create one requirement. For a long history spanning several owners to be readable, **transfers have to appear inside it as events**. Without that, a diff spanning a change of hands reads as though most of the cargo vanished, when what actually happened is that the ship changed owner and the new one emptied it. A transfer needs a timestamp in the same record the diffs are drawn from, so a comparison crossing one can say so.

The privacy question does not disappear, it moves. The proposal is to split it by audience: **administrative tooling sees the hull's whole life**, which is the point of keeping it, while any player-facing view is scoped to the viewer's own tenure. That keeps the long-term traceability without handing somebody an itemized list of a previous owner's belongings.

### Still to settle

- ~~How does transfer interact with the offline-owner reaper?~~ Closed 2026-08-25: it does not. Transfer happens only while a ship is stored, and a database row is invisible to anything that reaps live grids. Stored ships are never reaped at all; see [Drydock Durability Design](Drydock-Durability-Design).
- ~~Is the player-facing history view scoped to tenure, or is there none?~~ Decided 2026-08-25: none at launch.
- ~~What is written down?~~ Decided 2026-08-25: transfers land in the drydock's own clean audit table, alongside restores, deletions and adjudications.

## Rejected

**Keeping the client-held file and hardening the signature.** This is what the current system already does, and the tamper apparatus is the result: RSA envelopes, a key store, per-player migration permits, an audit feed, and an admin panel to read it. That machinery is correct and it is all overhead against a threat that only exists because we hand the artifact to the player. Removing the premise removes the machinery.

**Extending the purge and sanitizer tables until they are complete.** The tables cannot be completed, because completeness is a moving target: every new loose item type is a new latent entry. The measurement that settles it is on the current system, where the keep-marker is carried by 544 prototypes and the contraband marker by 469, all of it hand-applied, and a single missing entry is a silent deletion rather than an error.

**Storing a structured state document instead of engine YAML.** Rejected because it means reimplementing the half of the problem the engine already solves correctly. Structure is not what the current system gets wrong.

## Verification status

**Measured, on this repo, 2026-08-19 against `feat/triad-drydock-system` @ `3c19023442`.** Marker carriage counts (544 and 469) came from the prototype index with inheritance folded in, re-run after a re-index on this branch; an earlier figure of 527 for the contraband marker was measured against a different checkout and was wrong. The current system's cvar surface was measured with two independent tools, each against a passing live control.

**Ported and measured on this repo, 2026-09-09 against `feat/triad-drydock-system` @ `4d9fdcea07`,** superseding the block that said this code existed only in the reference implementation. The schema, the store outcomes, the revision model and the checksum semantics were re-read here: six `drydock_*` tables in `Content.Server.Database/Model.Drydock.cs`, ten `DrydockStoreResult` values, twenty-six `DrydockAuditAction` values, five `DrydockShipState` values. The berth price ladder in `Resources/Prototypes/_Triad/Drydock/berth_classes.yml` matches the locked decision exactly at 2,500 through 80,000. The grid-split subscriber is still unwritten, and the thirteen-subscriber count in that section was re-measured rather than carried over.

**Measured across the first engine hop, 2026-09-05 against `feat/triad-drydock-system` @ `d3c68252392`.** The branch moved from engine 287.0.0 to 289.0.2 when `upstream/main` merged in. `EntitySerializer.MapFormatVersion` is 7 on both pins, so no stored blob changed format and the re-bake rule was not triggered. (Predates the image migration; there is no re-bake rule to trigger now.) The drydock integration suite passed 51 of 51 at the new pin. The hop's own changes to the retrieve path are the 288.0.1 deserializer fix, which now marks an entity dirty when its blob dropped a prototype component, and delta states on `TransformComponent`. The engine's analyzer named the drydock's own code in two conventions that arrived with the bump, dependency fields that are not `readonly` and types with dependency fields marked `partial`, and both were applied.

**Tested here, not there.** The suite is **88 `[Test]` methods** across seventeen files under `Content.IntegrationTests/Tests/_Triad/Drydock/` (counted 2026-09-11; three of them are the parked store-timing scaffold), this fork's own, covering store, retrieve, gates, fidelity, berths, escrow, the impound lot from the store, the console and the drawn card, the round-end sweep, the admin panel and the console menu. One of those tests is the roster sweep, which round-trips the whole vessel roster in a single pooled pair, so the method count understates the content actually exercised. Known and unresolved: the suite fails a *different* single test on some runs, which means a single failure has to be re-run before it is believed, and a suite that does that cannot gate anything.

**Still reasoned, not measured.** That the fidelity layer plus the validation backstop closes the machine-contents loss described above for content nobody has exercised yet. The play tests have repeatedly found state in that class, and each one was a real gap.

**Open, not yet examined.** Retrieve performance on large grids, and database growth under revisioning. The behaviour of the fingerprint across a content update, previously listed here, was examined 2026-08-25 and is now designed: see the re-bake ladder on [Drydock Durability Design](Drydock-Durability-Design).

## Open questions

1. Answered 2026-08-25: legacy saves survive the cutover, locked in the decisions table above.
2. Answered by the implementation: a refusal names its reason at the console, and the two a player causes are actionable on the spot. `NoBerth` and `BerthTooSmall` offer the purchase or the upgrade at the same terminal.
3. Answered 2026-09-07: it replaced it. The save and load strip came off the console outright, and Load became Import. See [Ship Save Retirement Design](Ship-Save-Retirement-Design).
4. What is the retention policy for old image revisions? Still open as a policy, independent of the storage shape: the mechanism is keep-last-N with the floor rule, defaulting to 3 (`triad.drydock.keep_images`).

One earlier question is answered: a stored ship *does* remain retrievable across content change. Renames and deletions with a migration mapping are healed at load and by the tier 1 re-bake; in-place changes self-heal through delta serialization; only an unmapped removal refuses, and what tier 2 does with an entity nothing can map is the remaining piece, on [Drydock Durability Design](Drydock-Durability-Design).

## Upstream surface

The drydock touches three things this fork does not own, and each will fight a future merge.

**The shipyard console is Frontier's.** Store and retrieve messages have to join `ShipyardConsoleComponent`'s message set alongside the existing save and load messages, which means editing `Content.Server/_NF/Shipyard/Systems/ShipyardSystem.cs` and the Frontier bound user interface. Both already carry Triad edits.

**The shuttle deed is Frontier's, and the design avoided it.** Persisting ship identity was expected to mean adding fields to `ShuttleDeedComponent`, which upstream also modifies. It did not: identity lives on a Triad-owned grid component, `DrydockIdentityComponent`, and the deed carries nothing of ours (verified 2026-09-09). Two reasons, and the second is the load-bearing one: it avoids an upstream conflict on a file upstream keeps changing, and **a deed is a droppable card** while identity has to belong to the hull. Retrieve mints a fresh deed against the ship id rather than restoring an old one.

**The database schema is shared.** New tables and a new migration land in `Content.Server.Database`, which every fork in the chain also migrates. The migration must be generated for both providers in the same change, or the snapshot desyncs and the next migration anyone writes is malformed.

**The engine is eleven major versions ahead of what this was written against** (289 against 278, after the branch crossed its first engine bump on 2026-09-05), and one dependency does not exist in this fork at all. Both are assessed on [Drydock Store and Retrieve Design](Drydock-Store-and-Retrieve-Design); the short version is that the serialization surface the design rests on is present at our pin, and the missing dependency is 67 lines.

**The serializer itself is the long-term risk, and the biggest one this system carries.** The blob format belongs to the engine, and every engine roll-forward can move it: a format bump, a change to how deltas are written, a changed component shape. The stored format version, the loader's tolerance window for older formats, and the re-bake ladder are the whole defence, and the operational rule that follows is on [Drydock Durability Design](Drydock-Durability-Design): an engine bump is not complete until every stored ship has been re-baked into the new format while the old one still loads.

**Retired.** The risk stands, restated in the image system's own terms: `codec_version` tells a whole-row image from a delta image, and both load; the risk and the versioning are [Drydock Grid Image Design](Drydock-Grid-Image-Design)'s to carry now, and there is no re-bake ladder answering it.

## Related pages

- [Drydock Durability Design](Drydock-Durability-Design), what a stored ship is guaranteed, how failures behave, and the gaps to close before release
- [Drydock Store and Retrieve Design](Drydock-Store-and-Retrieve-Design), both paths in order, plus the port's dependency and engine drift surface
- [Drydock State Fidelity Design](Drydock-State-Fidelity-Design), the layer that preserves what the serializer drops
- [Ship Save Retirement Design](Ship-Save-Retirement-Design), the order the current system comes out in
- [Ship Save System](Ship-Save-System), the system that runs today
