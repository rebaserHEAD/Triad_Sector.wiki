**Status:** committed
**Verified:** 2026-09-13 against `feat/triad-drydock-system` @ `77ecbf0050a` for the drift gate, pins, prune floor, tier 1 re-bake and golden corpus; 2026-09-09 @ `4d9fdcea07` for the guarantees table, engine pin 289.0.2. Earlier claims keep their 2026-08-26 stamp @ `3ba069f90f`
**Scope:** what a stored ship is guaranteed, how the system behaves when something goes wrong, and the gaps that need closing before release. The ordered phases are on [Drydock Store and Retrieve Design](Drydock-Store-and-Retrieve-Design). Server backups, database administration and hosting are out of scope.

A ship is somebody's creation and they take it personally. Once this ships we are making a promise we cannot walk back, so this page states exactly what the promise is, what backs it, and where it currently stops short.

> **Read this page for direction.** Nothing here is live: the pipeline, its storage and the console tab exist on `feat/triad-drydock-system` and have not merged. The page describes the guarantees the design provides and the ones it does not yet provide.

## The promise, in one line

A ship you store comes back as you left it, or it stays stored and you are told why. What must never happen is a ship that goes in and cannot come out, and never silently.

## What already backs that promise

Seven mechanisms, all present in the implementation being ported.

| Guarantee | Mechanism |
|---|---|
| A bad blob is never filed | before anything is written, the fresh blob is reloaded onto an inert scratch map and diffed against the live grid. A mismatch aborts the store |
| A refused store leaves the ship usable | reversible preparation is undone from an in-memory snapshot; irreversible steps are deliberately ordered after it |
| A failed retrieve never destroys the ship | the retrieve path holds no delete of any kind. Every failure exit leaves the record and its blobs intact |
| Corruption is survivable | retrieve walks revisions newest to oldest; a missing, undecompressable or checksum-failing blob falls through to the previous one, and the fallback is logged |
| Revision pruning cannot tear | keep-last-N pruning shares a single transaction with the index upsert and the blob insert |
| A crash mid-retrieve cannot duplicate a ship | a throw scraps the half-loaded grid and rethrows, closing the window the active-ship registry exists to guard |
| Total verification failure is safe | when no revision passes, retrieve logs, refuses, and the ship stays stored |

This table states the guarantees as first decided (2026-08-25 through 2026-09-13, dated above), against the back end that wrote a single grid document. That back end is gone (`a9a7b138fe`), and the current guarantees are [Drydock Grid Image Design](Drydock-Grid-Image-Design)'s, "What the loader keeps of the retrieve's guarantees": "A bad blob is never filed" there is "A bad image is never filed," backed by the image store's read-back gate rather than a scratch-map reload, and "Corruption is survivable" no longer names a checksum or a decompress step. The rest of this table is kept for the reasoning, dated as written.

The scratch map used by the validation diff never map-initializes and never ticks, so it cannot interact with the live simulation. The diff is two-tier: a whole-grid entity count guard for drops and duplicates, then a per-prototype multiset comparison of direct grid children, which also catches a serializer bug that swaps one kind of entity for another while preserving the total. It is deliberately not a field-level diff.

Both tiers count only what the serializer will actually write. The engine refuses to serialize any entity whose prototype declares `save: false`, a class that includes every live sound effect, and a sound played at grid coordinates is a real grid child until its despawn timer fires. Before the diff learned that exclusion it counted such a child on the live side, never saw it on the scratch side, and refused the store, so which ship got refused depended on whether a sound happened to be in the air at that instant. The roster sweep caught it refusing different vessels on identical back-to-back runs, and an integration test now plants a sound deliberately to hold the exclusion down.

> **Note:** the validation backstop and the revision ladder are load-bearing for each other. The ladder's depth is finite, so the backstop is what stops bad revisions being written often enough to push a good one out.

## Where the promise currently stops

Four gaps. None is a design flaw; each is a half that was designed and left unbuilt, which is a far better position than one nobody considered.

### There are two drift classes, and the fingerprint only sees one

Prototype drift is what the stored fingerprint describes: the set of prototype ids an image references, against the content that exists at retrieve. The second class is **captured-state drift**: the sidecar state the fidelity layer carries is keyed by C# component and field names, matched by string at restore, and silently skipped on a miss. A refactor that renames a component touches no prototype, moves the fingerprint not at all, and erases that state from every stored ship that carries it. Details and the port-time fixes are on [Drydock State Fidelity Design](Drydock-State-Fidelity-Design); the policy consequence here is that the drift verdict must eventually take both classes as input, not just the prototype set.

### Drift was detected and never acted on

> **Note:** closed on the branch 2026-09-13, not yet exercised in play. Retrieve now runs every revision it reaches through the drift detector after the checksum and before the load, refuses a drifted current revision with `ContentDrift` and a `DriftRefused` timeline row naming the ids, and the tier 1 sweep heals renames in the background. The analysis below is kept because it is why the gate refuses rather than falls back.

Every stored ship carries two columns describing the world it was written in: a fingerprint hashing the sorted set of prototype ids the blob references, and the map format version. Until 2026-09-13 both were computed at store, persisted, indexed, and read back into the record at fetch, and **nothing compared them to anything.**

That mattered more than it looks, because of how it interacts with the ladder. Fallback triggers on a missing blob, a failed decompress, or a checksum mismatch. A blob that **passes checksum and then fails to load** refuses immediately without trying an older revision. That is the right call in isolation: a checksum-valid blob that will not load means the world changed rather than the bytes rotting, and older revisions would fail identically.

The last rule is superseded: on the image back end a load-side failure does fall back, up to twice, and pins nothing ([Drydock Grid Image Design](Drydock-Grid-Image-Design), Decisions, "A load that fails steps the ladder past its revision"). There is no checksum or decompress step on an image, so the fetch-side triggers above are dated too; the pre-flight gate and content drift are their successors (Drydock Grid Image Design, "The load's pre-flight"). The paragraph is kept for why the gate exists at all.

The consequence is that **content drift is the one failure the ladder cannot absorb, and it is the failure nothing warns about**. Remove a prototype, or bump the map format, and a stored ship becomes unretrievable with a log line and no prior signal to its owner. A fork that renames and removes prototypes as a matter of course will hit this, and the removal of a prototype orphaning saved ships is already a known hazard here.

This gap is no longer aspirational to close. The re-bake ladder below is the design that closes it.

### There is no way to remove a stored ship

A delete exists in the database layer and **has no caller anywhere in the repository**. No admin command, no player action, nothing.

That means no way to clear a record that is corrupt past the ladder's reach, no way to act on a request to remove someone's data, and no bound on how many rows an owner accumulates. For a system holding things people care about, "an administrator cannot help you" turns a recoverable incident into a support problem.

### The safety net was three deep and nothing could be pinned

Retention defaults to keeping the last three documents (`triad.drydock.keep_images`), pruned at store, so three consecutive stores reclaimed the last known-good image and nothing could mark a revision protected.

Built 2026-09-13: pruning keeps the newest `max(keep_images, 2)` documents that exist plus every pinned one, so a ship's only document is never pruned, and a revision row carries `pinned`. Pin and unpin are conditional updates with `RevisionPinned` and `RevisionUnpinned` timeline rows. There is still no record of which revisions have been proven to load, which is deliberate per the floor-rather-than-pin reasoning below.

### A fallback retrieve followed by ordinary stores prunes the newer document

Found by red-teaming the retrieve path, 2026-09-03. The ladder walks newest to oldest and, since the port, also steps past a revision that passes its checksum but will not load, which is the drift case. That is the right call at the moment of retrieve: the player gets a ship rather than a refusal. The consequence arrives later. The ship comes back as revision N minus one, the player stores it as N plus one, and every store after that moves the keep-N prune floor up until it reaches N, the newest state the player ever filed, and deletes the only document of it. Nothing in that sequence is an error; three ordinary stores after one fallback is a lost latest state.

Decided and built 2026-09-13: every checksum-valid revision the ladder steps past, because it would not load or because the drift gate refused it, is pinned with a null actor and the reason, whatever the retrieve's outcome. Corrupt bytes are not pinned. The `Fallback` row is written once the older revision has actually loaded, and the ladder walks the revisions that still hold a document rather than counting back from the pointer, so a pinned older document stays reachable. An admin clears the pin once the document has been re-baked or judged unrecoverable; the panel has no pin control yet, so today that is a store call.

## What to add before release

Ranked by how much regret each one prevents.

1. **Compare the drift key at store, and warn the owner then**, while the ship is still in front of them and re-storing costs nothing. Advisory, never blocking. Checking only at retrieve tells somebody their ship is gone at precisely the moment they wanted it back.
2. **Refuse at retrieve on detected drift**, with a reason that distinguishes "this references content that no longer exists" from a generic load failure, in the log and in what the player is told. The comparison runs **after the migration mappings are applied**, per the re-bake ladder below; refusing clearly is the launch behaviour and the ladder is what keeps refusal rare.
3. **Persist a per-revision manifest** from a recursive walk, retained longer than images, as the substrate for the administrative diff. It doubles as the re-bake sweep's work list.
4. **Add a floor rather than a pin**: never prune a ship's only remaining revision, and never prune below two. A pin on "proven to load" promises less than it sounds, because proven-then only implies loadable-now if content has not moved since.
5. **Land the re-bake schema even though the worker comes later**: a revision kind separating a player's store from a system rewrite, and provenance naming the revision a re-bake was derived from. Columns are cheap now and expensive to retrofit under live data.
6. **Establish a database backup cadence on the production box.** There is none today (2026-08-25). Revisions and the ladder protect against bad writes, not against the disk; the promise on this page is exactly as strong as the backup schedule behind it, so this is a launch prerequisite, not an ops nicety.
7. **Build the golden corpus.** Real ships as frozen fixtures, per the section below. It is the only thing that turns the engine-bump rule into a measurement.

| Addition | Trust level, 2026-09-13 |
|---|---|
| 1. Store-time drift warning | designed, not built |
| 2. Refuse at retrieve on drift | built on the branch, integration-tested, not exercised in play |
| 3. Per-revision manifest | written on every store; read by the golden corpus gate and the re-bake sweep, not yet by an admin diff |
| 4. Floor, and the fallback pin | built on the branch, integration-tested on SQLite only |
| 5. Re-bake schema | landed; tier 1 now writes it |
| 6. Production backups | outside this repository |
| 7. Golden corpus | built on the branch: three mutated roster hulls, no donated or test-server ships yet |

## Keeping it viable

Everything above makes the system good at refusing and recording. This section is the loop that makes a refusal visible, reversible, and provable against real data over years, which is what "viable" means for a fork that merges thirteen upstreams and rolls its engine forward.

**The golden corpus.** Every promise here reduces to "old images still load on new code", and the only oracles otherwise are fresh roster ships and structural audits. The corpus is real ships as frozen fixtures in the test project, and one integration test: every fixture materializes, passes the validation diff, and its manifest matches. That test is the CI gate for upstream merges and engine bumps. Live and current: `DrydockGoldenCorpusTest` and `DrydockGoldenCorpusRefreshLocalTest` still run this way against the image back end, most recently touched at `6c17d20f6d`.

Three sources, decided 2026-08-25. **Donated legacy saves**, starting with the maintainer's own: they are the old system's purged, sanitized, signed artifacts, so they enter through the import bridge, get loaded, stored by the drydock, and frozen. They carry what roster ships never will, which is what players actually build. **A test server** where players save and load freely, so drydock-native images accumulate from real modification patterns and the abort path, the entity-scan cost and the stored-size distribution all get measured on real ships before launch. **Mutated roster ships** for breadth: every vessel prototype run through a few named recipes (restock a vendor, queue a lathe, damage a wall, move cargo into a locker, fire a gun) so the capture manifest, the damage sidecar and the recursive manifest walk are all exercised deterministically.

> **Important:** fixtures are frozen, never regenerated. An image rebuilt every run tests today's code against today's code. A committed image tests last season's ships against today's code, which is the actual promise. A deliberate refresh command re-bakes them with a reviewable diff when we mean to.

Built 2026-09-13 as `DrydockGoldenCorpusTest`: three hulls (Piva, Medicus, Hammerhead, 285 KB committed) mutated by the damage-wall, cargo-into-locker, restock-vendor, queue-lathe and fire-gun recipes. Each fixture is filed for a fresh owner, retrieved through the real pipeline, checked against its manifest (whole-tree count, per-prototype multiset, damage and stacks by tree position, per-recipe probes), and stored again, where its manifest, fingerprint and captured-key hash must match. `TheGateGoesRedOnACorruptedFixture` is the permanent control. The refresh path is `DrydockGoldenCorpusRefreshLocalTest`, explicit only; random spawners aboard make every refresh diff show bedding and toolbox contents. Building it found the captured-key cache leak recorded on [Drydock State Fidelity Design](Drydock-State-Fidelity-Design).

**A kill switch.** Two configuration variables, `drydock.enabled` and `drydock.read_only` (retrieve allowed, store refused, ladder paused). The deploy pipeline is daily cron with no rollback path, so a merge that breaks store must refuse loudly rather than file bad revisions for a day, and read-only is the switch that gets reached for.

**Counters that get seen.** The design records every loss class: revision fallbacks taken, drift refusals, skipped captured-state keys, ladder throughput, validation mismatches. Those become metrics on the dashboard the existing log triage already uses, with two alerts: any fallback to an older revision is an incident, and a skip count above zero after a merge means the rename eraser fired.

**Audits as gates.** The serializability audit became one on 2026-08-26: its sixteen confirmed types are asserted against a locked list carrying each verdict, with two controls proving the probe still detects a gap it cannot miss, so a new unserializable type from upstream fails CI by name instead of silently stripping a field. The map-init audit is still an enumeration pass and gets the same treatment, so a new subscriber fails CI instead of leaving a retrieved machine inert. The migration-integrity check in the structural index joins the merge-review checklist for "every removed prototype id has a mapping."

**Our own formats are versioned.** `drydock_format_ver` on every revision, already in the schema, so the ladder can migrate sidecar and manifest encodings the way it migrates prototype ids.

## Content moves, and the ladder that keeps stored ships current

**Retired.** The re-bake ladder this section designs, tiers 1 and 2 healing content drift by rewriting a stored blob document off the game thread, was not built this way. The load's migration mapping heals renames and deletions at load time instead (`8fa17ad615`), and the YAML back end this ladder would have re-baked is deleted (`082f93d222`); there is no background sweep. The section below, its Decisions rows and its measurements are kept for the reasoning, dated as written.

Written after reading the migration prior art this fork already ships. The finding that anchors everything: **the engine-side half of a migration layer already exists and already applies to our blobs.** `MapMigrationSystem` subscribes to `BeforeEntityReadEvent` and rewrites or deletes prototype ids at every entity deserialization, driven by four mapping files with `triad_migration.yml` among them, and retrieve materializes through the standard loader. The rename discipline this fork already follows for maps covers stored ships for free.

### Four channels of change, four different reactions

| Change | Fingerprint sees it? | What happens at retrieve |
|---|---|---|
| Prototype changed in place, same id | No; the fingerprint hashes ids, not content | Loads. Delta-versus-prototype serialization self-heals every field the player never overrode, which makes most content updates apply themselves. Overridden fields stay stored, layered onto the new definition: best case a free upgrade, worst case an incoherent hybrid, and nothing refuses either way |
| Prototype renamed or removed, with a migration mapping | Yes | The loader rewrites or deletes the id before the entity is read. Already handled, at no cost to this design |
| Prototype removed, no mapping | Yes | Unretrievable today, with a log line. This is the class refusal and the ladder exist for |
| C# component or field renamed | No | The captured-state eraser, covered above; the key-set hash is its detection fix |
| Engine map format moved | The format version column sees it | The loader reads a window of older formats; outside the window, nothing helps. See the engine roll section below |

> **Important:** the second row exposes a bug in the refusal decision as first written. A drifted blob still holds the old id, so a raw comparison refuses exactly the ships the loader would fix on its own. **The drift comparison must run the blob's id set through the migration mappings before comparing.** Refusal is for drift nothing can heal, not for renames we handled correctly.

With the per-ship fingerprint scope and the post-mapping rule together, drift finally has a precise definition: **a blob id that no longer resolves to a prototype after the migration mappings are applied, or a format version outside the loader's window.** An added prototype moves nothing, because the fingerprint is the ship's own id set, not the registry's.

### The re-bake ladder

Content drift is healed in the background by an append-only ladder, and refusal at retrieve is the backstop rather than the player experience. The ladder is built almost entirely from pieces that already exist, because **the revision model is the migration substrate**: a re-bake is nothing more than a revision written by the system instead of by a player.

A maintenance system owns a sweep and a queue. At server start, the only moment content can have changed, it checks every `Stored` row's current revision for drift; the manifest makes "which ships reference a changed prototype" a database query with no blob parsing. Clean ships are untouched. Drifted ships enter tier 1.

**Tier 1: document re-bake, off the game thread.** A pure transform: blob YAML in, the same four migration mapping files applied, fingerprint and manifest recomputed, new bytes out. It is text plus a database write with no ECS contact, so it runs on a worker thread during the round, throttled. The result commits as a new revision with a system kind and provenance pointing at the revision it came from, and the old revision stays on the ladder, so a wrong migration mapping is recoverable by definition. Being a pure function, it gets a unit test of the obvious shape: blob in, migrated blob out.

Built 2026-09-13, and narrower than first written in two ways. **It applies renames only.** An id the mappings delete stays in the document and the loader drops it at every load, because cutting the entity out of the text would leave its children and every uid reference to it dangling. **It cannot un-trip the refusal gate**, because the gate already runs after the mappings: a rename never refuses in the first place, and the class that does refuse (an id no mapping resolves) is one no document rewrite can heal. What tier 1 buys is independence from the mapping files, the repair class, and format steps. Its shape:

| Piece | What it does |
|---|---|
| `DrydockDocumentRebake.Transform` | renames proto groups, merging a rename onto an existing group; runs repairs and format steps; returns the input string untouched when nothing applies, and the engine's own emitter reproduces an untouched document byte for byte on real ships |
| Repairs | keyed on a value, idempotent. The first is the `TriggerOnProximity` `nextVisualUpdate` sentinel: revisions stored before the field became nullable read back `TimeSpan.MaxValue` and overflow the unpause handler on retrieve. Keyed on the value rather than a format step because format 2 predates the field fix |
| `FormatSteps` | ordered by `drydock_format_ver`; empty, so raising `DrydockFormat.MinimumSupported` needs a step first |
| The sweep | `DrydockSystem.Rebake.cs`: 60 s after boot and on `drydockrebake`, Stored ships only, `triad.drydock.rebake_ships_per_minute` (30), filed as `SystemRebake` with `rebake_version` 1 through a conditional update on the source revision, so a store landing mid-sweep wins. Files with no pruning. Off under `triad.drydock.enabled`, `triad.drydock.read_only` or `triad.drydock.rebake_enabled`, rechecked after every await |

Two mapping-table facts the tier depends on, measured 2026-09-13 against the real files (574 renames, 274 deletions): the loader applies one rename per load and never follows a chain, and the same key renamed in two files throws on every map load. The sweep would follow a chain one hop per boot and re-file each time, so `DrydockDriftRealTableTest` asserts the table holds none. Holiday renames from `HolidaySystem` are left out of the table on purpose, since baking them would make a seasonal swap permanent.

**Tier 2: semantic re-bake, on the game thread, between rounds.** A full round trip through the existing pipelines: fetch, materialize and restore on the staging map where materialize already lands, then straight back through prepare, freeze, serialize, seal and commit. It runs at round end or on an idle server under a small per-boundary budget, and the queue drains over days. The exact phase subset is on [Drydock Store and Retrieve Design](Drydock-Store-and-Retrieve-Design); the short version is that it skips every player-facing phase and keeps the sentinel claim, because concurrency does not care who the caller is.

**Tier 2 runs on ships that still load, not on refusals.** Corrected 2026-09-14; an earlier draft of this section had it draining the refusal queue, which it cannot do. Its first step is a load, and `EntityDeserializer.ValidatePrototypes` fails the *whole document* on exactly the condition the drift gate refuses for: an id that is neither renamed nor in the deleted set nor a prototype that exists now. A document the gate refuses is a document tier 2 cannot open. The same holds for an engine format below the reader's window. So tier 2's input set is the ships whose documents still load but have gone stale in ways only a round trip can fix: an engine or drydock format behind current while still inside its window, and captured-state or appearance keys the current code would write differently. Read with [the engine roll section](#the-engine-roll-is-the-hard-case): re-baking a ship *before* the reader's window closes on it is the whole job, and the day it becomes urgent is an engine pin bump, not a content change.

**What does heal a refusal is a mapping line.** `ValidatePrototypes` treats a deleted id and a missing id completely differently: an id in the deleted set logs a warning and the load continues without that entity, while an id in neither set logs an error and returns false for the entire file. So mapping the dead id to `null` in `triad_migration.yml` converts a refusal into the drop-and-record outcome under [open question 4](#open-questions), using a mechanism the engine already honours at every load. That makes the repair path an admin reading the `DriftRefused` audit row, which names the unresolved ids, then a content change and a deploy. It is deliberately not a runtime action: the migration files are versioned content, and a server that wrote to them would fix one box until the next deploy erased it. The CI check in `Tools/check_prototype_migrations.py` is what keeps this rare, by failing any pull request that removes a prototype without a line.

> **Important:** tier 2 can launder a loss if it runs blind. A re-bake of a ship carrying captured-state drift materializes with the renamed keys silently skipped, re-stores what remains, and files the shortfall as the new current revision: the loss becomes permanent and the evidence disappears in the same pass. So tier 2 must not run until the skip log from [Drydock State Fidelity Design](Drydock-State-Fidelity-Design) records exactly what was dropped, and the manifest keeps the pre-re-bake captured-key set. Converting a silent loss into a recorded one is acceptable; converting it into no record at all is not.

**Retrieve time is the last line, not the mechanism.** The migration mappings apply at every load regardless, and post-mapping refusal stays as the guard for a ship the ladder has not reached yet.

### What the ladder deliberately does not do

The fingerprint stays a hash of prototype ids. Extending it to hash prototype *content* would catch the in-place mutation channel, and would also trip on every balance tweak to anything any stored ship carries, making refusal the common case for a class of change that delta serialization mostly heals on its own. In-place mutation is deliberately not gated: the manifest diff is the forensic tool for the rare case where self-healing was not enough, and tier 2 runs on a queue the drift verdict picks rather than on every ship. A machine that rewrote every stored ship on every balance pass would turn the revision ladder into noise and bury a player's own saves under system revisions.

### The engine roll is the hard case

Everything above heals *content* drift. The channel that will actually hurt is **the serializer itself moving** when the engine rolls forward: a map format bump, a change to how deltas are written, a changed component serialization shape. The format version is already stored per revision and the loader reads a window of older formats, so the plan of record is: tier 1 carries document-level format shims where a rewrite can bridge a bump, tier 2 re-bakes the rest, and **an engine roll-forward is not complete until every stored ship has been re-baked into the new format while the old one still loads**. The loader's tolerance window is the resource being spent; after it closes, an un-re-baked blob is unreadable by any code we still ship. That makes the stored-ship sweep a line on the engine-bump checklist rather than a thing discovered broken a month later.

### Drift is exercised locally, never by merging

Testing this ladder does not need an upstream pull, and deliberately avoids one. The drift corpus is already in the repository: four entity migration mapping files carrying roughly a thousand rename and delete entries the fork chain actually performed, with 216 commits of dated history behind them (`migration.yml` at 497 lines, `triad_migration.yml` at 285, `nf_migration.yml` at 226, `mono_migration.yml` at 15, measured 2026-08-26). Every entry is a real drift event, replayable against a stored fixture with nothing fetched.

That imposes one design constraint worth stating before any of it is written. **Drift inputs are parameters, not ambient state.** The tier 1 transform takes a blob and a mapping table and returns a blob. The detector takes a blob, a format window and a known-id set. Neither reaches for the prototype manager or the loaded migration files on its own. Production calls them with the real values, tests call them with synthetic ones, and the whole matrix becomes ordinary unit testing: a rename, a delete, an id that never existed, and a format version sitting on each edge of the loader window. Written the other way, with the transform reading ambient state, the only way to test a rename is to perform one, which means merging upstream to get test coverage.

The one channel this cannot simulate is a real engine format change, and it does not have to: that arrives with the engine pin bump, which carries its own audit. Drydock work stayed on 287 while this was written; **the pin moved to 289.0.2 on 2026-09-05 and the branch crossed it.** The audit found the map format is 7 on both pins, so no stored blob was touched and the re-bake rule was not triggered, which is the first real exercise of this section's reasoning and it held. (Predates the image migration; there is no re-bake rule to trigger now.)

### What this costs up front

Only the persisted shape lands early, because schema is the expensive part to retrofit. The schema itself is now locked in full on [Drydock System Design](Drydock-System-Design): the revision kind and provenance columns, both format versions, both drift hashes, and the manifest all live on the persistent revision row, in the phase 1 model classes and carried into the phase 2 migration on [Ship Save Retirement Design](Ship-Save-Retirement-Design). The post-mapping comparison rule lands wherever the compare does. The maintenance system itself comes later without schema pain: tier 1 mid-branch once store exists, tier 2 after retrieve is solid, since it is orchestration over both pipelines and nothing more.

## Decisions

**Locked.**

| Decision | Why |
|---|---|
| Retrieve never deletes | a failed retrieve must never be able to cost somebody their ship |
| Validation runs before anything is filed | a refusal is cheap, a bad revision is not |
| Image integrity is checked per revision, inside the write transaction (the image store's read-back gate, superseding the uncompressed-document check this row first named) | distinguishes a storage fault from a serializer fault |
| Pruning shares a transaction with the write | a torn prune could otherwise delete the old image without landing the new one |
| **Retrieve refuses on detected drift** | a refusal with a clear reason beats loading something we know references content that no longer exists. The re-bake ladder is what keeps refusal rare rather than common |
| **The drift comparison runs after the migration mappings are applied** | a raw id comparison refuses exactly the ships `MapMigrationSystem` would fix at load. Refusal is for drift nothing can heal |
| **Content drift is healed by a background, append-only re-bake ladder; refusal is the backstop, not the experience** | tier 1 rewrites blob documents through the migration mappings off the game thread; tier 2 round-trips still-loadable ships through the real pipelines between rounds. A refusal is healed by a mapping line, not by either tier |
| **A re-bake appends a revision carrying a system kind and provenance, never rewrites in place** | a wrong migration mapping stays recoverable, and a player's own saves stay distinguishable from the machine's rewrites of them |
| **The fingerprint stays an id-set hash; in-place prototype mutation is deliberately not gated** | delta serialization self-heals most of it, and gating it would make refusal the common case on every balance pass |
| **An engine roll-forward is not complete until every stored ship is re-baked into the new format** | the loader's old-format window is the only bridge, and it closes |
| **The store-time drift warning is advisory, never blocking** | a blocking store leaves a player unable to put their ship away through no fault of their own. Warn while the ship is still in front of them; refuse later only if it actually cannot be rebuilt |
| **Deletion lands as part of an admin tooling surface**, not a bare command | see below |
| **Whether a ship is lost is a human call, never a programmatic one** | the same shape as the tamper-protection workflow this fork already runs: the system records, an administrator adjudicates, the decision is audited |
| **A row is never returned to retrievable automatically**, including on the death of its grid | when the system cannot tell what happened, the safe answer is to wait for a person rather than hand out a second copy |
| **A restore abandons the previous deed and mints a fresh one against the ship id** | the old deed was abandoned when its grid died; the restore should not have to find it, and losing a card must never cost somebody their ship |
| **Drift inputs are parameters, never ambient state** (2026-08-26) | the transform takes its mapping table and the detector takes its format window, so every drift case is a unit test against the thousand real rename and delete entries already in the repository. The alternative is causing drift to test drift, which means merging upstream for coverage |
| **Stored ships are never reaped automatically** (2026-08-25) | deletion is an administrator's action through the tooling, never a rule; database cleanup, if ever needed, is a deliberate later operation. Same failure direction as the rest of the page |

**Open.**

| Decision | What it blocks |
|---|---|
| Image retention depth | see the retention section below; the manifest split is settled, the image count is not |
| The tier 1 throttle and the tier 2 per-boundary budget | numbers, not shape; measure once the roster sweep produces real blob sizes and re-bake timings |

Two more closed 2026-08-25: **manifests are kept indefinitely, scoped to the hull**, deleted only when the ship record is deleted through admin tooling; and **there is no player-facing history view at launch**, so the privacy question the horizon raised has no player-side surface yet.

One earlier open decision closed 2026-08-25: **restore from history is admin-only at launch**. Player rollback stays possible later without schema change, since revisions already exist, and until then retention is sized for the corruption ladder and forensics alone.

## Admin tooling

Deletion is not a standalone command, it is one action inside an administrative surface over ship storage. That surface reads state straight from the database and shows what an administrator needs when a player says something is missing.

**Built 2026-09-03 as the `drydockadmin` panel**, in the shape of the tamper audit panel beside it: a command opens a server EUI, the EUI owns the filter and the selection, and every action goes through the store with the acting admin and the current round on the audit row. What it does today (re-read 2026-09-11): filter hulls by owner, name, state, and the stranded set (checked out in a round that is over, which is the adjudication list); show a hull's revisions with whether each still has a document, its timeline, and its owner's berths; impound and release, on [Drydock Impound Design](Drydock-Impound-Design), which replaced hold and the investigation flag; scratch notes; restore into a berth, except a sold hull, which comes back only through the sale reversal; move between berths, or vacate the berth a hull that is out is still shown in; grant and delete berths; promote an older revision, which files a copy forward as `AdminRestore` with its own `RevisionPromoted` row and never rewinds the pointer; delete a record, which keeps the timeline and empties the berth. Restore and delete are refused while a grid in the current round carries the hull's id, because that hull is not lost and the result would be a copy.

The anchor feature is a **diff between two stored revisions**: what was added, removed or changed. That is what turns "my stuff is gone" from an argument into a question with an answer, and it is worth designing the storage around rather than bolting on later. Not built yet; it waits on the recursive manifest.

> **Important:** the diff is what should drive the retention design, not the other way round. See below.

## Restoring a lost ship is a human decision

Whether a ship counts as lost is **not** determined programmatically. A person looks at the situation and makes the call, in the same shape as the tamper-protection workflow this fork already runs: the system records state and evidence, an administrator adjudicates, and the decision is written down.

That choice is what lets the state model stay small.

| State | Meaning | Retrieve? |
|---|---|---|
| `Stored` | sitting in the drydock | yes |
| `CheckedOut` | handed to the world at some point and not stored since | no |

Retrieve moves a row to `CheckedOut`. A successful store moves it back to `Stored` with a new revision. **Nothing moves it back automatically**, including the death of its grid. An administrator moves it back by approving a restore against a chosen revision, and that approval is audited.

The important property is the failure direction. When the system cannot tell what happened, the row stays `CheckedOut`, the ship stays unretrievable, and a human decides. Nothing silently hands a second copy to anybody, and nothing silently writes a ship off.

That has a real cost worth stating: **every legitimate loss becomes an administrative decision.** In a fork where ships are shot at, the volume of those decisions is a live question, and it is a staffing question rather than a technical one.

### Stored ships are never reaped

**No stored ship is ever deleted automatically** (decided 2026-08-25). A player who stops playing leaves a hull row, its keep-N images and its indefinite manifests in the drydock for as long as the database exists. The only path out is an administrator deleting the record through the tooling, and the storage cost of "forever" is bounded by keep-N on the images and measured on the manifests. If the database ever needs cleaning up, that is a deliberate later operation with a human behind it, not a rule the system enforces on its own. This is the same failure direction as everything else on this page: when in doubt, keep.

Two consequences follow. The offline-owner reaper that collects abandoned *live* grids during a round never interacts with the drydock at all, which also closes the question of how a transfer interacts with it: a transfer happens only while a ship is stored, and a row is invisible to anything that reaps grids. And **a ban changes nothing in the drydock** (decided 2026-08-25): the ship, its revisions, its manifests and every audit row stay exactly as they are, unretrievable only because the owner cannot connect. A banned player's records are the ones most likely to matter in an investigation, so they are the last thing to remove.

**Deferred: account erasure.** The audit timeline outlives ship deletion by design and carries user ids, so an erasure request needs a rule for those rows eventually. Deliberately not designed now. When it is, the shape that fits the schema without change is scrubbing the id columns to a tombstone rather than deleting rows, so the hull's timeline survives while the person leaves it.

> **Important:** this state model is also the only thing standing between the design and an item duplication loop. See the landmine below.

## Three things that are not the same thing

Most of the confusion in this area comes from one component being asked to do three jobs. Separating them is what makes a restore simple.

| Concept | Lives on | Job |
|---|---|---|
| **Authority** | the row's state | decides whether a retrieve or a restore may happen at all |
| **Identity** | the ship id, stamped on the grid-side deed before serialization | says which ship this is, and rides inside the image |
| **Holder claim** | the deed minted onto a card | says who is currently carrying it, and is disposable |

A restore therefore **abandons the previous deed and mints a fresh one against the ship id**, onto whichever card the owner presents. It does not need to find the old card, and it does not need the old card to still exist. The previous deed was abandoned the moment its grid died.

The grid-side deed is not stripped at store, so the ship id rides the image and comes back with the ship. Its holder reference points at a card outside the grid, which the store deliberately ignores as an external reference, so it returns blank and the rebind phase re-establishes it. That is the same rebind an ordinary retrieve performs; a restore is that phase with a different card presented and an approval in front of it.

Two consequences worth stating outright.

**Losing a card must never lose somebody their ship.** The row is the truth and the card is a convenience. Any design that makes the card authoritative gets this backwards.

**The one-ship-per-card rule is about card capacity, not about preventing duplication.** Once the row state exists, duplication prevention lives there entirely. Today the rule is accidentally doing both jobs, which is the landmine below.

## The stale deed landmine

Today the block on re-retrieving a destroyed ship exists **entirely by accident**, and the accident is load-bearing.

When a grid dies, the pipeline deliberately releases its entry from the in-memory active-ship registry, with the stated intent that "its owner could retrieve it again this round". Meanwhile the console tier mints a deed onto the player's card at retrieve and enforces one ship per card. **Nothing clears a card deed when its grid dies**: there is no termination handler in the shipyard or shuttle-records code, and deeds are only removed through explicit console paths such as selling or storing.

So the pipeline frees the ship and the console refuses anyway, because the card still carries a deed to a grid that no longer exists. The player is stuck, with no administrative path to unstick them.

That stale deed is the only thing preventing this: retrieve a ship, unload its cargo onto a station, let the ship die, retrieve again from the same stored revision, and the cargo exists twice. The active-ship registry prevents two grids existing at once; it does nothing about one after another.

> **Important:** clearing the dangling deed on grid death looks like an obvious one-line fix and would open an item duplication exploit. The block has to be **replaced** by the row state above, not removed. Clearing the stale deed is safe only once `CheckedOut` is what refuses the retrieve.

## Restore, and what it does to retention

Once an administrator can restore a destroyed ship from a previous revision, retention stops being only the corruption ladder's tolerance and becomes **how far back that mercy reaches**. Three stores is very little history for somebody who has flown the same ship for weeks.

This is where the manifest split earns its place twice over. Images are what a restore actually needs, and they are expensive. Manifests are what an administrator needs to *see* what a ship held at a given point, they are cheap, and they can be kept long after the image they describe is gone. An administrator can then say "your ship held these things a month ago" even where the only restorable images are recent.

**History belongs to the hull, not to whoever currently owns it**, so a manifest series spans every owner a ship has had. That is deliberate: it is what lets an administrator answer a question about a ship a year and three owners later. It also means a transfer has to appear inside that series as an event, or a diff spanning a change of hands reads as though the cargo was stolen when the ship simply changed owner. See [Drydock System Design](Drydock-System-Design).

## Retention, and why depth is the wrong knob

Retention serves three consumers and only one of them is measured in revisions.

| Consumer | Actually wants | Depth needed |
|---|---|---|
| The corruption ladder | any structurally sound image | 2 to 3; corruption hits the newest write, so depth buys little |
| Administrative forensics | two comparable points, possibly weeks apart | depth in **time**, not count |
| Player rollback, if it is ever offered | the state before the last store | 2 |

Keep-last-N gives count-depth. Forensics needs time-depth. A player storing twice a round burns three revisions in a round and a half, so an administrator investigating a week-old claim has nothing left to compare. Raising the count moves that wall slightly and multiplies storage.

**Deeper retention does not help drift.** An older image references older content, so it is more likely to name a removed prototype, not less. Drift protection comes from the load's migration mapping and the pre-flight refusal, not from keeping more revisions.

The proposal is therefore to **separate the forensic record from the retrievable image**. Images stay at a small count, sized for the ladder. A small per-revision **manifest** is persisted alongside them and kept on a much longer horizon, and administrative diffs run on manifests rather than images. That buys arbitrary time-depth without hoarding multi-megabyte payloads.

Two facts make this cheap and one makes it not quite free.

The manifest is **already computed and discarded**: the validation backstop tallies grid children by prototype id at every store to run its tier-2 diff. Persisting that tally costs almost nothing.

That tally is **one level deep**. It walks the grid's direct children only, so a locker's contents, a bag's contents and anything inside a machine are invisible to it, which is exactly where lost-item claims live. The manifest needs a recursive walk to answer the question an administrator will actually ask. Same shape, deeper walk, still far cheaper than another image.

**Image size is unmeasured and should not be guessed.** The index row already records a size in bytes, and a roster sweep test stores every vessel prototype in turn, so instrumenting that run yields the real distribution across actual ships before any number is fixed.

### What the manifest records, first version

The full read of the fidelity layer settles what a manifest can record for almost nothing, because every ingredient is already in hand at store time on the store's own thread.

| Field | Source, already computed at store |
|---|---|
| prototype id | entity metadata, during the recursive walk the fidelity layer already performs |
| container parent | the transform tree the same walk descends |
| damage total | the damage sidecar injection reads the full damage dictionary per entity |
| captured-state keys | the sidecar keys the fidelity capture just wrote |
| stack count | the one round-trip invariant the tests care about that none of the above covers |

That answers **added** and **removed** exactly, per container, which is where lost-item claims live. It answers **changed** for the two kinds of change players actually dispute, damage and machine contents, without attempting a general field diff, which would be a second serializer and is the road this design explicitly refused. A transfer event row in the same series carries the ownership boundary, per the decision on [Drydock System Design](Drydock-System-Design).

## Verification status

**Measured, on this fork, 2026-08-19 against `feat/triad-drydock-system` @ `0ce709055a`.** That the delete path has no caller anywhere in the reference implementation's repository, and that the drift columns are written and read back but never compared, both established by full-repository search rather than by reading a single file.

**Measured, on this fork, 2026-08-25 against the same commit.** The migration prior art behind the ladder: `MapMigrationSystem` subscribes to `BeforeEntityReadEvent` and applies four mapping files, `migration.yml`, `nf_migration.yml`, `mono_migration.yml` and `triad_migration.yml`, rewriting or deleting prototype ids before each entity is read, so any blob loaded through the standard loader gets renames and deletions applied without this design lifting a finger. (The image loader does not go through this hook: it hands the migration table to the deserializer directly, `DrydockLoadOptions.Migrations`. [Drydock Grid Image Design](Drydock-Grid-Image-Design), "The load applies the migration mappings.") Also read the same day, from the reference implementation: the fingerprint hashes the sorted prototype ids **the blob itself references**, per ship, not the global registry, which is what makes the post-mapping comparison and the "additions are invisible" property possible. (The image system does not carry this fingerprint column; the pre-flight reads the image's prototype ids directly. [Drydock Grid Image Design](Drydock-Grid-Image-Design), "The load's pre-flight.")

**Built here, verified 2026-09-09 against `feat/triad-drydock-system` @ `4d9fdcea07`,** superseding the block that said these were read from the reference implementation and not present in this fork. The guarantees table's mechanisms, the two-tier validation diff and the transaction boundary around pruning are implemented in `Content.Server/_Triad/Drydock/`. At that stamp the re-bake ladder was provisioned and not built: the schema carried `rebake_version`, `SystemRebake` and `Rebake`, and nothing ran a ladder. Tier 1 landed 2026-09-13 (below); tier 2 has not. The 289 pin bump did not need either.

**Measured since, and worth recording as durability evidence.** The validation backstop earned itself twice over. It caught a store that would have been refused non-deterministically per ship because the live-side count included entities the serializer never writes, and separately the fidelity layer was found dirtying non-networked components, which tripped a debug assert inside the capture and aborted the store outright on a development server. Both were found by this fork's own tests rather than in play, which is the direction this page argues for.

**Built here, verified 2026-09-13 against `feat/triad-drydock-system` @ `77ecbf0050a`, integration-tested on SQLite, not exercised in play, and never run against Postgres.** The retrieve drift gate and its `ContentDrift` refusal, the fallback pin, the prune floor, `StateSkipped` timeline rows for captured-state and appearance keys a retrieve could not restore, the tier 1 transform and sweep, the golden corpus, and the durability counters (`drydock_retrieve_fallbacks`, `drydock_drift_refusals`, `drydock_skipped_state_keys`, `drydock_validation_mismatches`, `drydock_rebakes`, `drydock_unresolvable_ships`). Tier 2 is still design. Two measurements from the build: the transform costs 110 to 140 ms on a clean 1 MB document and 350 to 425 ms on a changed one (Release, median of five, worker thread), and the engine reads map formats 3 to 7 (`EntityDeserializer.OldestSupportedVersion` to `NewestSupportedVersion`). Captured-key hashes on revisions filed before 2026-09-13 are not a function of the ship alone (see [Drydock State Fidelity Design](Drydock-State-Fidelity-Design)), so a captured-key drift comparison must not trust them.

**Reasoned, not measured.** That three revisions is a thin net. Nobody has measured how often a store produces a revision that later fails to load, and the validation backstop exists specifically to make that rare. The concern is the interaction, not an observed failure rate.

**Open, not examined.** Database growth under revisioning at real player counts, and whether image size makes retention depth a storage question rather than a safety one.

## Open questions

1. Answered 2026-08-25: indefinitely, hull-scoped, deleted with the ship record.
2. What does the recursive manifest walk actually record per entity: prototype id alone, or enough to answer "changed" as well as "added" and "removed"?
3. Answered 2026-09-13: a refusal in the pressing player's chat, "no saved copy of that ship would load" or, when drift is the cause, "that ship references content that no longer exists", with a timeline row an admin reads.
4. Answered 2026-09-14: drop it and record the loss. An entity whose prototype is gone and has no migration mapping is never substituted, because a substitute is a guess the owner cannot audit and it would put an entity on the hull that was never there. The mechanism is the deleted set, not a re-bake: mapping the id to `null` makes the engine drop that entity at every load with a warning instead of failing the document, and the drop is recorded in the manifest and a timeline row, the same shape a `StateSkipped` row already takes, so the owner can be told what was lost and an admin can read it back.

Two earlier questions are answered by the ladder: the drift verdict no longer distinguishes an added prototype because the per-ship fingerprint never saw additions in the first place, and re-baking is now the design rather than an aspiration.

## Related pages

- [Drydock System Design](Drydock-System-Design), the hub
- [Drydock Store and Retrieve Design](Drydock-Store-and-Retrieve-Design), the ordered phases these guarantees sit inside
- [Drydock State Fidelity Design](Drydock-State-Fidelity-Design), what is preserved and what is deliberately dropped
