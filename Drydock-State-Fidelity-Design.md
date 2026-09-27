**Status:** committed
**Verified:** 2026-09-14 against `feat/triad-drydock-system` @ `1fe17d36ff` for the map-init transaction; 2026-09-13 @ `77ecbf0050a` for the probe cache ordering; 2026-09-09 @ `4d9fdcea07` for the carrier set and the capture path; earlier claims keep their 2026-08-26 stamp @ `1e6a21a535` and the per-claim stamps in Verification status
**Scope:** how state that the engine grid serializer cannot write is preserved across a drydock store and retrieve, and how the runtime state map init builds is rebuilt on retrieve. The storage model, the console surface, and the retirement sequence are on their own pages. General engine serialization behaviour is out of scope except where it explains a gap.

The engine grid serializer is correct about a ship's structure, which prototypes exist and where they sit, and it silently loses a specific class of state on the way through. This page is the design for the layer that closes that gap, and for why the gap is closed by adapting to content rather than by editing content.

> **Read this page for direction.** [Ship Save System Filtering](Ship-Save-System-Filtering) describes how the system running today decides what survives, which is a different mechanism solving a different half of the problem.

## The whole idea

Before serializing, walk the grid and probe every populated data field to see whether the serializer can actually write it. For each field it cannot write, either capture the value into a sidecar riding on that same entity or strip it, then clear the live field so the serializer stops choking on it. After the grid is rebuilt at retrieve, re-apply what was captured and drop the sidecars.

## Why the gap exists at all

Three separate reasons a value survives in a live grid and not in a serialized one, and they need different answers.

**No serializer exists for the type.** Vending machine inventory entries, market data, lathe recipe batches. The serialization manager throws when asked to write them, so the map serializer logs and aborts the whole grid. This is the largest bucket and the one that explains the machine-contents loss players actually notice.

**The field is deliberately not written.** `DamageableComponent.Damage` is declared `[DataField(readOnly: true)]`, so the serializer never writes it by design. A damaged ship comes back pristine, which is a balance change nobody asked for. The obvious fix, storing a `DamageSpecifier`, does not work either: its own dictionary is `[IncludeDataField(readOnly: true)]`, so a field of that type serializes empty no matter what the containing component declares. The value has to be carried as a raw damage-type dictionary and rebuilt on the other side.

**The value does not live on the entity.** Pipe net gas lives on the node group object graph, which the map serializer never visits, so it is not a serialization failure at all. It is state hanging off a structure that is rebuilt from scratch at load.

## Probe, then capture or strip

The layer's decision for each populated data field is a probe, not a list lookup, and getting the probe honest is the load-bearing detail.

A naked serialization manager cannot write an `EntityUid` on its own, because no standalone serializer is registered for one. Probing without accounting for that reports every field that eventually touches an entity reference as unserializable: transform parents, container graphs, action entity lists, deed references. All of those round-trip perfectly well through the map serializer, so a naive probe produces a flood of false positives and the layer would capture or strip half the ship.

The probe therefore runs with a context that mirrors the map serializer's one extra capability, writing entity references, and nothing else about it: no logging, no uid-map side effects. What survives that probe is a genuine gap rather than an artifact of probing wrong.

The probe's verdict is deliberately narrow: only the specific "no data definition found" failure marks a type unserializable. Any **other** write failure is treated as serializable and left for the real serializer, where it surfaces as a refused store rather than a strip. So the fidelity layer handles exactly one failure class, the type with no serializer anywhere, and everything stranger fails loudly at serialize time instead of being silently dropped. That is the right direction for both.

> **Important:** at engine 287 that failure comes out of **two doors**, and matching only one silently reports everything serializable. The generated data-definition path throws `InvalidOperationException` "No data definition found"; a type with no serializer and no data definition lands in `WriteNoSerializer` and throws `ArgumentException` "No type serializer or data definition found". The audit test hit this on its first run, reporting zero gaps against a known-nonzero control, and the ported probe must match both wordings or it will strip nothing and every genuinely unserializable field will surface as a refused store instead. This is the first live instance of the serializer-drift class the durability page names as the system's biggest long-term risk, and it hit the tooling before it could hit a stored ship.

Results are cached by type, since serializability is structural. Successes are only cached when proven against a non-empty value, because an empty collection writes fine even when its element type cannot, and caching that success would poison every later probe of the same type. The reverse leak is closed too: an empty value checks emptiness before it reads the cache, so a failure cached against a populated value never marks a later empty one unserializable. Until 2026-09-13 it did, and one queued lathe anywhere on the server made every empty lathe queue stored afterwards count as captured state, so the captured-key set and its hash depended on server history rather than the ship. Revisions filed before that fix carry such keys, which matters to anything that compares captured-key hashes (the golden corpus found it; `DrydockCaptureVerdictOrderTest` holds it down). Two scoping details worth knowing: fields carrying a custom type serializer are skipped entirely, on the assumption the custom serializer handles them, and a type counts as capturable when it, an element of it, or any generic argument anywhere inside it is on the manifest, so a dictionary of vending entries is captured because its value type is.

## The capture manifest, and why it is small

Everything that fails the probe is stripped by default. A short reviewed manifest of types is captured instead.

| Captured type | Why it is worth keeping |
|---|---|
| `VendingMachineInventoryEntry` | player-modified stock; the direct fix for machines reverting to prototype defaults. **Dropped on this fork**: it now carries `[DataDefinition]` upstream, so it serializes natively at 287 and needs no capture, confirmed by the audit below |
| `MarketData` | player-modified market state. Confirmed still unserializable on this fork |
| `LatheRecipeBatch` | queued production a player set up. Confirmed still unserializable on this fork |

That manifest is the only fork-specific knob in the whole layer, and it is the piece Triad owns and will extend. Everything else adapts to whatever content exists.

It is also a single source, as of 2026-08-26: the manifest lives in `DrydockSerializationGap.CapturedTypes` and the audit gate derives its expected capture entries from it rather than restating them, so the store path and the gate cannot disagree about what is captured. The same file holds the two-door exception classification, for the same reason and a sharper one: the audit's control is what proves that classification still works, and that proof is worth nothing unless the runtime probe reads the same code. A second copy would fail exactly where the first one was proven safe.

### What the audit actually found on this fork

The serializability audit ran against this fork's content at engine 287 on 2026-08-25 (`Content.IntegrationTests/Tests/_Triad/Drydock/DrydockSerializabilityAuditTest.cs`): 65 static candidate leaves, **16 empirically confirmed unserializable** by the live serialization manager. Most are round-scoped or off-ship state that strips harmlessly: `EntityCoordinates` and `MapCoordinates` fields (FTL targets, NPC stuck positions, spawn rules), console UI filters, active instrument playback, spreader queues, an admin-smite table, mob-scoped alert and consent state, sector-level records that never sit on a ship grid.

**The audit is a gate, not a report** (2026-08-26). The confirmed set is asserted against a locked list in the test, one entry per type carrying its capture-or-strip verdict, so a change to any serializer path fails the build and forces a decision rather than quietly changing what a stored ship keeps. Types are keyed by an assembly-version-free name, because `Type.FullName` embeds the assembly version of every generic argument and would churn the list on each engine bump for reasons that have nothing to do with serializability. Field counts are deliberately not gated: the verdict is per type, so a new field of an already-judged type inherits its decision.

Two controls run alongside it, because a green enumeration proves nothing by itself. A private type with no serializer and no data definition has to trip both stages before anything is measured, which is precisely the failure that bit this audit once already, when the engine moved the gap to two exception doors and the run reported zero. And the empirical stage has to clear some of the static candidates, or it has stopped discriminating and a matching set is a coincidence. Both directions of the gate were verified by corrupting the expected list on purpose and confirming each fails with the offending field site named.

Three findings carried a decision when first written; all three were resolved 2026-08-25 by reading the mechanisms:

| Type | Field | Verdict |
|---|---|---|
| `ContrabandPermitConsoleEntry` | `ContrabandPermitConsoleComponent.Entries` | **Strip.** The field is a wholesale projection of the sector-level permit registry, rewritten by `UpdatePermitConsoles` from the sector service entity, and each entry carries round-scoped `NetEntity` references. The registry lives off-grid and never rides the image; the console repopulates from it on the next permit update. Persisting the projection would carry dead entity references and a stale roster for nothing |
| `StationRecordKey` | `AccessReaderComponent.AccessKeys` | **Strip, with one edge named.** Only two files touch the field and nothing in game writes it, so it is empty on ships in practice, and the key embeds a station entity id that is dead across rounds regardless, so capture could not save it either. The edge: a reader whose *only* rule was a personal key fails **open** after the strip, since an access reader with no rules admits everyone. The roster sweep will say whether any ship actually carries a populated key |
| `NewsArticle` | `StationNewsComponent.Articles` | **Not ship-relevant.** The component is carried by exactly one prototype, the abstract station entity, which lives off-grid and is never part of a ship's image. The ships-are-stations worry does not apply because the station *entity* is not the grid |

Notably absent: ship-combat damage state, the standing first suspect, appears nowhere, because damage is the *deliberately-not-written* class rather than the no-serializer class, and the typed damage sidecar already handles it. The audit answers exactly one of the three gap classes on this page, which is the class the manifest governs.

The other eleven stripped types were each read to their home on 2026-08-25, so "strips harmlessly" is a verdict per type rather than an impression from the names:

| Type | Fields | Where it lives | Why the strip costs nothing |
|---|---|---|---|
| `EntityCoordinates` | 8 | FTL target (already cut by the transient-FTL strip), NPC stuck position, scanner last ping, guided and predicted projectiles in flight, a runtime Mono force-parent no prototype carries | all round-scoped positions of things in motion |
| `StationRecordsFilter` | 2 | records console UI filter | UI state |
| `MapCoordinates` | 2 | player job spawn point (on the mob, evicted), a game-rule entity (off-grid) | never aboard |
| `MidiTrack` | 1 | an instrument mid-playback | playback stops; nothing owned is lost |
| `Entity<EdgeSpreader>` | 1 | the grid entity's own spread queue | per-tick queue; it sits on the grid entity itself, which the probe walk covers |
| dictionary enumerator | 1 | an admin smite in progress on a mob | evicted, and absurd to persist |
| `PlayerConsentSettings` | 1 | player mob | evicted |
| `BountyContract` | 1 | `sectorService/BountyContracts` only | off-grid sector service, never in an image |
| `ShuttleRecord` | 1 | `sectorService/ShuttleRecords` only | off-grid sector service, never in an image |
| `AlertKey` | 1 | mob alert auto-removal | evicted |
| `ValueTuple` | 1 | the map entity's sun-shadow cycle | map, not grid |

Alongside the probe there is a separate, explicit strip list of whole components cut before serialization. It holds **two entries**: the repair baseline, which is derived state regenerated on arrival, and station membership, which would otherwise reload as an invalid reference. Both are restored on abort.

Two entries and a two-type capture manifest is the entire hand-maintained surface. The system that runs today maintains several tables an order of magnitude larger, enumerated on [Ship Save System Filtering](Ship-Save-System-Filtering), plus a keep-marker carried by 544 prototypes. That difference is the point of the probe: what is hand-maintained shrinks to the cases a machine genuinely cannot decide.

The direction of the default is the important part, and it inverts the current system. Today an allow-list decides which **entities** survive, defaulting to deletion, which means every new loose item type in the game is a latent data-loss bug until someone marks it. Here the allow-list decides which unserializable **state fields** are worth preserving, defaulting to strip, and everything the serializer can write is kept with no list involved. The list shrinks from "every item type worth keeping in the game" to "the few unserializable types worth keeping", and the failure mode of forgetting an entry shrinks with it: a forgotten entry loses a field that regenerates, instead of deleting a player's belongings.

> **Important:** stripping is not free of consequence, it is just a smaller consequence. A stripped field comes back at its default. The manifest is what separates "regenerates harmlessly" from "the player will notice", and reviewing it is a content decision, not a mechanical one.

### What the port actually changed

The layer landed on 2026-08-26. Five things differ from the implementation it was taken from, and each is a correction rather than a preference.

The probe asks the shared classifier instead of matching a single exception. Under the old single-door check, engine 287's second door fell through to "some other failure", which means leave the field alone, which means the map serializer chokes on it and the store fails. That is the whole reason the audit's control exists.

**Restore degrades to a counted, named skip.** Not a silent `continue`, which is what the reference did and what makes rename drift invisible, and not a throw, which would lose the ship. A ship that comes back with one machine's stock missing beats a ship that will not come back, so every failure below the whole-grid level is recorded and the retrieve proceeds. The count is the alert.

Type resolution no longer trusts an assembly-qualified name alone. That name embeds an assembly version, and ours moves whenever the engine pin does, so a miss falls back to matching the bare full name across loaded assemblies. It also stopped dereferencing a null type, which was a crash on the restore path rather than a skip.

The capture ledger carries its sorted key set and hashes it, which is what fills `captured_key_hash` on the revision row. Without it the second drift class has a column and no value.

The reflective type tag is a **persisted format string**. It names the drydock now rather than the fork it came from, and changing it again invalidates every revision written before the change, so it moves only behind a format version bump with a ladder step to migrate the old spelling.

> **Note:** one piece is load-bearing and easy to mistake for scaffolding. The probe runs with a context supplying a no-op `EntityUid` writer, because the map serializer has one and the bare serialization manager does not. Without it every field that reaches an entity reference reads as unserializable, and the layer strips state the serializer round-trips perfectly well.

## Two shapes of sidecar

Both shapes ride on the entity itself, which is what makes them work: the serializer preserves a component alongside its own entity, so no separate identity correlation is needed. On load, each entity already carries its own state. In both shapes the component's presence is the marker, and it is consumed once and removed, so no lifestage guard is needed.

**Clearing sidecars** carry state the serializer would choke on, so the live field must be cleared before serialization. The generic one keys its dictionary by component type and field name and stores each value as base64 of YAML, sidestepping the escaping problem of YAML nested inside YAML.

**Copying sidecars** carry state the serializer merely ignores, so the live field is left alone. Damage is copied at store and applied by an explicit pass after the grid has fully materialized. Pipe gas is distributed across pipe entities by node volume at store, and applied on the first node-group rebuild each owner sees after load.

The distinction matters for the abort path. Because clearing sidecars mutate live components, a store that fails after that point would leave a ship on the map with its fields blanked. The layer therefore returns an in-memory snapshot holding the originals of both the captured and the stripped buckets, and the abort path puts them straight back with no serialization round trip involved.

## Restore triggers are not uniform, and that settles the module question

The carriers pair a store half with a restore half, but their restore halves run on different triggers, which is the fact that killed a clean shared interface.

| Carrier | Store half | Restore trigger |
|---|---|---|
| Captured fields | probe walk, clear, sidecar | explicit pass, first in the rehydration block |
| Damage | copy into sidecar | explicit pass, **after** the grid fully materializes, so destructible thresholds evaluate against final state |
| Pipe gas | distribute by pipe volume into sidecars | event-driven, on the first node-group rebuild the owner sees after load |
| **Appearance** (added 2026-09-06, verified 2026-09-09) | copy the live appearance dictionary into a sidecar | explicit pass, **early** in the rehydration block, before the machine-specific steps |

An interface saying `Extract` and `Restore` models what each carrier does and not when it runs, and when is exactly where they differ, for stated physical reasons. The resolution: **the phases are the module boundary, not the carriers.** Carriers stay as explicitly named steps in the store's reversible block and the retrieve's rehydration block, each with a required round-trip test, and the completeness oracle is the test list rather than a type system. A shared interface gets revisited only if the carrier count grows past what a person can hold in view, which four is not.

**Why appearance needed a fourth carrier, and why the probe could never have found it.** The probe asks whether the serializer can write a declared `[DataField]`. Appearance data is not a declared field at all: `AppearanceComponent` declares exactly one, `appearanceDataInit`, read-only and there only so a prototype can seed the dictionary. Everything the game writes afterwards through `SharedAppearanceSystem.SetData` lives in an internal dictionary no save has ever contained. So every visual a player changed came back at its prototype default while the entity's real state was fine underneath: a lathe frozen mid-animation, a tray showing no dead plant while holding one, a light reading off while powered. Each of those was a hand-written revive step per machine, and this carries the whole class instead.

It restores early, before the machine-specific steps, because a lathe's captured appearance says "mid-print" while the marker behind that does not ride the save, so the lathe step has to settle it afterwards. Most of what it captures is redundant, since systems that set visuals in `ComponentStartup` re-derive them on load anyway, and **that redundancy is deliberate**: nothing at store time can tell those apart from the map-init-only ones.

The floor under the carrier is a seed at the source, marked in each owning system: a visual derived from persisted state is re-derived on `ComponentStartup` as well, because the engine never raises `MapInitEvent` for an already map-initialized entity. Those 21 seeds predate the map-init transaction below, which now re-runs every map-init handler on retrieve; they stay as harmless doubles. Container-derived visuals are in the carrier's class by construction, since the engine raises the container-insert message from exactly one place and a restored container announces nothing, and map init does not raise it either.

## The map-init transaction

A restored entity arrives marked map-initialized, and the engine never raises `MapInitEvent` for it again (`EntityDeserializer.SetMapInitLifestage` stamps the lifestage and raises nothing). Content uses that one event for two jobs: go-live work that must happen every time an entity enters a world (device-network joins, wire layouts, research links, visuals, gun stats) and one-shot authoring that must happen once in its life (filling lockers, rolling randoms, resetting counts to capacity). Skipping the event lost the first job; re-raising it blindly repeats the second.

The retrieve raises it anyway, inside a transaction (`DrydockFidelitySystem.RefireMapInitSliced`, knob `triad.drydock.mapinit_refire`):

1. **Snapshot** every persisted field of every entity below the grid: each `[DataField]` the serializer writes, so `readOnly` fields are left to map init. Strings and value types are kept boxed, everything else is deep-copied by the serialization manager, and a type it hands back by reference is kept as that reference.
2. **Raise** `MapInitEvent` parent-first over the transform tree, on the frozen ship, right after the strip.
3. **Reconcile.** Every persisted field that changed is put back, every entity that appeared is deleted, and every entity or component that vanished is reported.

The rule behind it: **the document is the authority for exactly what the document contains.** Everything else (runtime fields, system registries, appearance, `readOnly` fields) belongs to map init to rebuild. Every handler runs unmodified, including handlers merged in later that nobody has read.

| Knob value | What a retrieve does |
|---|---|
| `revert` (default) | raises map init and undoes its persisted writes and spawns |
| `report` | raises map init and only reports; the damage lands on the ship, for a soak |
| `off` | leaves map init unraised; the seven named sweeps it gates run instead |

> **Important:** a "changed" verdict is never taken from one comparison. A type's own `Equals` can be wrong (`ReagentQuantity.Equals` compares quantities with `!=`, so an unchanged value is unequal to itself), and `DataFieldEquals` compares nested non-definition elements by reference. Every "differs" gets a second opinion: both values rendered to YAML with entity references written as live ids.

### What the transaction cannot undo

A deletion, and anything a handler logs or plays while it runs. Those are fixed in the handler, and the transaction's report names them, logged at Warning whenever anything leaked. The guard in every case so far is "re-raising and already holds something": `StorageFill`, `ContainerFill`, `EntityTableContainerFill`, `PoweredLight`'s starting bulb, `Bin`, and the fission reactor's prefab, which empties its part storage.

**A guard checks `MapInitRefireSystem.Refiring`**, which is true only inside the transaction's raise, and never keys on contents alone. The maps place 240 `StorageFill` containers, 32 `EntityTableContainerFill` containers and 4 bins with something already inside (57 of them on purchasable Mono shuttles), and upstream fills those on top at their first map init. A contents-only guard skipped those fills on every purchase and map load. `MapInitRefireGuardTest` holds both directions.

Two known leaks have no fix yet:

- **A visual drawn from a rolled value.** A handler that rolls a persisted value usually sets its visual in the same call, so the field goes back and the visual keeps the roll: six toilets on the roster show the seat up over a seat stored down. Cosmetic, and it corrects itself on the next change of that state.
- **Authoring the document never carried.** An entity whose document never held a component's authored state, such as a legacy import whose artifact prototype was renamed by the xenoarchaeology migration, has that authoring reverted on every retrieve. It shows up as the same Changed and Appeared lines each time.

### Legacy imports

The old ship save stripped the per-entity `mapInit` flag, so the loader map-initialized a whole import unguarded and read every offset-serialized time as zero. The import's load-side scrub now stamps `mapInit: true` on every format-7 entity that lacks it (`ShipSaveYamlSanitizer.StampMapInitialized`).

That stamp also stops the loader filling what the old writer never saved, so the import runs the transaction itself before it files the hull (`DrydockSystem.InitializeImportedShip`), in a third mode, `Import`: persisted fields are put back as in `revert`, and every entity map init spawned is **kept**, so the store files it as the document's own. The fill guards still hold, so a container the file already filled gets nothing on top. It runs on one tick, since the staged hull is live rather than frozen. The same knob gates it: `off` raises nothing, `report` only reports, `revert` selects `Import`.

> **Important:** without it an imported ship's airlocks lock everyone out. An airlock reads its access from the door electronics in its `board` container and refuses everyone when that is empty (`AccessReaderSystem.IsAllowed`); the old writer never carried the electronics, and the retrieve's `revert` deletes the ones its map init spawns. Found in a test run on 2026-09-14 (a Vagabond imported on `1fe17d36ff`: 34 doors, no `DoorElectronics` in its stored document, locked while the frozen ship's paused check let everything through). `DrydockImportMapInitTest` holds both directions. A row imported before the fix keeps the empty boards; re-import the file.

**A legacy document carries no device-network state either**, and that one needed the keep-live list rather than the mode. Map init connects every device: `DeviceNet.Add` files it under its address, generating one when the stored address is empty, and the handler resolves its receive and transmit frequencies from their ids. Reverting those three fields left every device registered under an address its component no longer named, so device-link signals (buttons, switches, the shuttle console's device buttons) were sent to an empty address and dropped. `DeviceNetworkComponent.Address`, `.ReceiveFrequency` and `.TransmitFrequency` are in `MapInitKeepLive`, in every mode: the network registry holds the live value, so the live value is the only one that agrees with it. A bought ship carries all three from its purchase, so nothing changes for it, which is how the play test told the two apart. This heals on the next retrieve, with no re-import needed.

**`Import` also keeps what map init fills into a field the document left unset**: a stored value of null or an empty collection. That is the shape of state the old writer never carried, so there is nothing of the player's to put back. Found 2026-09-14 by diffing the map-init report of an imported hull's stored document against a bought hull of the same vessel: a chem dispenser's `StorageSlotIds`/`StorageSlots`, every combat-mode and vending action (`ActionsComponent.Actions`, `ActionGrant.ActionEntities`, `CombatMode.CombatToggleActionEntity`, `InstantAction.AttachedEntity`, with the action entities themselves kept rather than orphaned), and a radio's `ActiveRadio.Channels`. A plain value (a bool, a number, a time) is never treated as unset, because a switch the player turned off stores the same thing, so an intercom speaker the file left off stays off. A vending machine the old file saved with no stock at all is stocked. Only an import gets this rule; the retrieve's `revert` keeps treating the document as complete, so a hull imported before it keeps the gaps until it is re-imported. `DrydockImportMapInitTest.AnImportKeepsWhatMapInitFillsIntoAnUnsetField` holds it, and fails with the rule disabled.

## The rename landmine

Captured state is keyed by strings of the form component name, separator, field name, and the restore matches those by name at retrieve. **On a miss it silently skips.** Rename a component or a field between store and retrieve and that entity's captured state is dropped with no log, no refusal, and no count. If the field survives but its type changes, the restore can throw instead, which scraps the grid and fails the retrieve loudly.

> **Important:** this is a drift class the prototype fingerprint does not cover. The fingerprint hashes prototype ids; these keys are C# component and field names, which move on refactors that touch no prototype at all. Two port-time fixes, both cheap: log and count every skipped key so silent loss becomes visible loss, and fold a hash of the captured-state key set into the drift metadata so the refusal policy on [Drydock Durability Design](Drydock-Durability-Design) can see this class too. Until then, every upstream merge that renames a vending, market or lathe type is a silent eraser for stored ships.

## Decisions

**Locked.**

| Decision | Why |
|---|---|
| Probe for serializability rather than maintain a list of known-bad fields | A list goes stale on every content change; a probe cannot |
| The probe runs with an entity-reference context | Without it the probe reports a large majority of false gaps and the layer would capture half the ship |
| Default is strip, capture is the exception | A wrong strip loses a regenerating field; a wrong keep persists garbage |
| Sidecars ride the entity, not a side table | Removes identity correlation entirely, which is the part that usually breaks |
| The abort snapshot is held in memory, not re-read from the image | The failure being guarded against is exactly a serialization failure |
| The reserved type key in the generic sidecar is renamed before anything is stored | It is written into persisted data; renaming after ships exist breaks restore for all of them |
| Map init is re-raised on retrieve and its persisted writes and spawns are undone | The only mechanism that covers map-init handlers nobody has read; its failures (a deletion, a logged error) are loud and name their handler |

**Open.**

| Decision | What it blocks |
|---|---|
| What Triad adds to the capture manifest beyond the three inherited entries | Unknown until the serializability audit runs against this fork's content |
| Whether a stripped field should be reported anywhere | Today a strip is silent, which is how the current system's losses stayed invisible for so long |

## Rejected

**Editing content so everything serializes.** Rejected on principle and on scale. It would mean touching component definitions across the entire content tree, including inherited upstream ones, to satisfy a persistence tool. The tool adapts to the content, not the reverse, which is also what makes the layer portable rather than a Triad-only patch.

**A hand-maintained list of known-unserializable fields.** This is the mechanism the current system already uses in both of its layers, and the measurement that kills it is on that system: the keep-marker is carried by 544 prototypes and the contraband marker by 469, every entry hand-applied, with a missing entry producing silent deletion rather than an error. A list that must be complete over a content tree that keeps growing is never complete.

**Replaying map-init work by hand, one system at a time.** The retrieve's named sweeps and the 21 `ComponentStartup` seeds were this. A 2026-09-14 static read of all 306 server and shared map-init handlers (unmeasured, classified by reading each body) found about 210 that can be aboard a stored ship, about 11 whose go-live work nothing replayed (a chemical gun reading zero shots, reactor and turbine monitors with no linked machine), and no detector for the next one: every new handler was a latent bug until a play test found it.

**Re-raising map init without undoing it.** The same static read found about 70 handlers that author state on a second run: every vending machine restocking on top of its stock, magazine guns refilling, lockers filling again, artifact durability dropping each retrieve, action entities leaking. Guarding each one in place meant a guard in most of the busiest upstream systems.

**Putting appearance back along with the fields.** Tried 2026-09-14 to close the rolled-visual leak, on the grounds that the appearance sidecar rides the document. It fixed the six toilets and stranded stale visuals on about two hundred other entities, because systems set a visual only when its state changes: a visual the fire updated correctly and the revert put back never gets corrected. Standalone roster sweeps, entities showing the drift, with map init off / fields reverted / fields and appearance reverted: vents 72 / 54 / 124, scrubbers 69 / 50 / 116, cell lights 22 / 18 / 43, vending machines 16 / 9 / 28. The appearance before the fire is not the document's either; load-time seeds and startup events have already written to it.

**Writing the document pre-init so the engine map-initializes it.** `TimeOffsetSerializer` reads a pre-init entity's offset as zero and discards the stored number, so every re-based time aboard would come back at zero.

**Capturing everything the probe rejects.** Rejected because most of what fails the probe is round-scoped or derived state that regenerates correctly on its own, and persisting it would carry stale derived values across a round boundary. Some of it is not even meaningfully persistable: a type handle, a boxed object, a delegate, a native handle. Those return nothing from the capture attempt and are stripped rather than persisted as garbage.

## Verification status

**Measured, on this repo, 2026-08-19 against `feat/triad-drydock-system` @ `3c19023442`.** The 544 and 469 marker carriage counts on the current system, with inheritance folded in.

**Ported and running, verified 2026-09-09 against `feat/triad-drydock-system` @ `4d9fdcea07`,** superseding the block that said none of this existed on a branch of this fork. The probe strategy, the entity-reference context, the caching rule, the capture manifest and both sidecar shapes are in `Content.Server/_Triad/Drydock/`, and a fourth carrier, appearance, was added on top of the three this page was designed with. The engine pin has moved from 287 to 289.0.2 since the audit numbers below were measured, so those counts describe 287 and the gate is what re-checks them.

**Measured, on this fork, 2026-08-25 against `feat/triad-drydock-system` with the audit test landed.** The audit ran against this fork's full component registry at engine 287: 65 static candidates, 16 empirically confirmed unserializable leaf types, enumerated in the audit findings section above. The manifest prediction inverted in one place: vending entries gained `[DataDefinition]` upstream and no longer need capture, while `MarketData` and `LatheRecipeBatch` were confirmed. The two-door exception drift in the engine's write dispatch was found by this run's failed control (zero confirmed against a known-nonzero expectation) and is recorded in the probe section.

**Measured, on this fork, 2026-08-26 against `feat/triad-drydock-system` @ `1e6a21a535`.** The audit is now a gate. Its expected list matches the sixteen confirmed types exactly on a clean run, and both failure directions were exercised by corrupting that list: an unclassified type fails with its field site named, and a type that starts serializing natively fails as a stale entry. The two stage controls pass, so neither the static predictor nor the empirical probe is silently broken.

**Measured 2026-09-14 against `feat/triad-drydock-system` @ `82337345c1`, guards re-checked @ `1fe17d36ff`.** The roster sweep (`DrydockRosterSweepTest`, 111 hulls, run standalone) with the transaction reverting: about 119,500 entities fired, 4,365 persisted writes reverted, 265 spawned entities deleted, and zero vanished entities, removed components, handler exceptions, revert failures or logged errors. The same sweep with the knob `off` is the control. Against it the transaction cut drift that tracks live operation (entities drifting, off / on: vents 72 / 54, scrubbers 69 / 50, alert displays 21 / 12, vending machines 16 / 9, lights 8 / 1) and removed the device-network address drift. It added six kinds: the toilet seats in the known leak, an AI core now drawn empty after the store emptied it, a telephone visual key, a jukebox visual, a mini gravity generator's `PowerChargeComponent.Active` coming up and an FTL drive's uranium radiating. The last two read as go-live work that never ran with the knob off; that reading is unverified in play. `DrydockMapInitRefireTest` holds the golden corpus to its manifests with the transaction reverting and prints its report; the phase costs 83 ms on a 382-entity hull and 331 ms on a 2,319-entity hull, plus a one-off warm-up on a server's first retrieve. The whole drydock suite passed with the transaction as the default (140 tests at `1fe17d36ff`, 173 transactions, none leaked).

**Measured 2026-09-08, answering the "open, not yet examined" cost question.** The probe walk on a large grid was not negligible, it was most of the store. The per-type cache existed for serializability verdicts but the *field enumeration* was rebuilt per component per entity: an uncached generator building two reflection arrays and asking for an attribute per member, roughly 103,000 rebuilds over 500,000 member visits on a 3,500-entity capital hull. Memoizing it per type took capture on that hull from 2,994 ms to 857 ms, and to 120 ms on the next hull with the cache warm. Empty collections are cached separately, since an empty collection writes fine whatever its element type and so proves nothing about a populated one; that half is worth only tens of milliseconds. The measurement came from `DrydockPhaseTimer`, which times both pipelines by phase.

## Open questions

1. Answered 2026-08-25 by running the ported audit: 16 confirmed unserializable leaf types, and the manifest **shrinks** rather than grows, since vending entries serialize natively at 287. The three flagged findings were then resolved same-day by reading their mechanisms (see the verdict table above): all strip, so the capture manifest for this fork is currently `MarketData` and `LatheRecipeBatch`, full stop, pending only the roster sweep's empirical cross-check.
2. Should a stripped field be reported somewhere, at least once per type per store, so that silent loss stays visible?
3. Answered 2026-09-08: yes, and it was the dominant cost of a store until the field enumeration was memoized per type. See the measurement in Verification status.

One earlier question is answered on this page itself: captured state keyed to a renamed component or field is silently skipped, per the rename landmine above. The policy that acts on it, including why the re-bake ladder must not run before the skip log exists, is on [Drydock Durability Design](Drydock-Durability-Design).

## Upstream surface

The capture manifest names types this fork does not own, including a Frontier market type and engine-adjacent vending and lathe types. A rename or a field change upstream lands here as a compile error rather than as silent data loss, which is the right failure direction, but it does mean this file is on the list to check after any upstream merge that touches vending, market, or lathe code.

The layer itself touches no content and adds no component to any prototype, so it carries no merge surface of its own beyond its own files.

## Related pages

- [Drydock System Design](Drydock-System-Design), the hub
- [Ship Save Retirement Design](Ship-Save-Retirement-Design), the order the current system comes out in
- [Ship Save System Filtering](Ship-Save-System-Filtering), the mechanism this replaces
