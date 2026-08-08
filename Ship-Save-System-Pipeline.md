**Status:** committed
**Verified:** 2026-08-07 against `fix/prod-error-sweep-2` @ `21089c15`
**Scope:** the ordered save and load paths, their gates, and the files each side writes. What survives the save is on [Ship Save System Filtering](Ship-Save-System-Filtering); the signature is on [Ship Save System Tamper Protection](Ship-Save-System-Tamper-Protection).

Both directions are described in the order the code runs them. Section order matches call order, and each table row is a step or a gate at that step.

## Entry points

| Entry point | Trigger | Notes |
|---|---|---|
| `ShipyardConsoleSaveMessage` | Save button on a shipyard console | The normal path |
| `ShipyardConsoleLoadMessage` | Load button with a file selected | Carries the whole file plus its client-side path |
| `saveship <deed_entity_id>` | Console command, `AdminFlags.Debug` | Calls `TrySaveShip` directly, skipping every console gate |

There is no automatic or round-end save. `TrySaveShip` has exactly two callers, the console handler and the command, and `TrySaveGridAsShip` has exactly one, `TrySaveShip`.

## Save: gates

Evaluated in `OnSaveMessage` in this order. Every failure plays the console deny sound and stops.

| Order | Condition | Player-facing result |
|---|---|---|
| 1 | Actor entity valid | Silent return |
| 2 | ID card present in `ShipyardConsole-targetId` | `shipyard-console-no-idcard` |
| 3 | Passes `ShipSaveWhitelist` and `ShipSaveBlacklist` | Silent return, no popup |
| 4 | Target is an `IdCard` | `shipyard-console-invalid-idcard` |
| 5 | ID carries a `ShuttleDeed` | `shipyard-console-no-deed` |
| 6 | Actor has a mind with a `UserId`, and the session resolves | "Unable to save ship - player session not found" |
| 7 | Deed names a shuttle | "Unable to save ship - grid not found" |
| 8 | Grid lacks `ShipSavingBlacklist` | "ERROR! UNAUTHORIZED DEED DETECTED." |
| 9 | Grid obeys `ShipSaveLimit` counts | `shipyard-grid-save-limit-message` per breached limit |
| 10 | Deed was not bought with a voucher | "Failed to store ship due to the usage of voucher." |
| 11 | No living or revivable mind aboard | "Failed to store ship; {name} detected on board." |

The organics check is `FoundOrganics`, which walks the grid's transform children recursively. Ghosts do not block a save; a body whose mind still has a session, or which is not dead physically, does.

> **Important:** gates 3 and 11 are the only ones with no popup or a name-bearing popup respectively. A blacklisted player sees the save and load strip hidden client-side instead, so the silent server-side return is a second line rather than the message they read.

## Save: grid preparation

`TrySaveGridAsShip` runs these against the live grid before anything is serialized. All of them mutate real game state.

| Order | Step | Effect |
|---|---|---|
| 1 | `CleanupBrokenDeviceLinks` | Removes `DeviceLinkSource` links whose sink no longer exists or is queued for deletion |
| 2 | `PurgeInvalidEntities` | Deletes every loose entity that no keep rule saves |
| 3 | `RemoveEdgeSpreaderComponentComponentsOnGrid` | Deletes every `EdgeSpreader` entity on the grid |
| 4 | `ResetFabricatorsOnGrid` | Clears each `Lathe` queue and current recipe, unsets `Loop` and `SkipBad`, removes `LatheProducing` |
| 5 | `ResetGeneralRecordsConsolesOnGrid` | Nulls the active key and filter on every `GeneralStationRecordConsole` |
| 6 | `RemComp<ShipRepairDataComponent>` | Dropped from the grid root, re-added on load |
| 7 | `RemComp<SpreaderGridComponent>` | Dropped from the grid root |

Steps 4 and 5 exist because in-progress fabricator jobs and a live `StationRecordsFilter` throw during serialization. Step 3 exists because puddles, foam, smoke, and kudzu are adjacency-flood simulation rather than serializable state.

## Save: appraisal

After preparation and before serialization, the grid is priced: `AppraiseGrid` times `triad.load_ship_price` (default `0.3`), rounded. Because it runs after the purge, the figure prices the ship as it will be saved, not as the player was flying it. The result goes into the envelope's `appraisal` field and into the `SaveSigned` audit row.

## Save: serialization

`MapLoaderSystem.SerializeEntitiesRecursive` is called on the single grid entity with these non-default options.

| Option | Value | Reason |
|---|---|---|
| `MissingEntityBehaviour` | `Ignore` | Referenced entities off the grid, such as players and admin observers, are not pulled in |
| `ErrorOnOrphan` | `false` | Orphaned references do not abort the save |
| `LogAutoInclude` | `null` | Auto-include logging is off to avoid log spam and the stall it causes on a large grid |

The returned `MappingDataNode` then goes through `ShipSaveYamlSanitizer.SanitizeShipSaveNode` and is written to a string with `YamlMappingFix`, never to disk on the server.

## Save: envelope and delivery

| Order | Step | Effect |
|---|---|---|
| 1 | `TriadTamperPolicyService.SignSave` | Wraps the YAML in an `AuthenticatedShipFile` and signs it with the active key |
| 2 | `RecordSaveAsync` | Queues a `SaveSigned` audit row carrying the ship hash, public key, and appraisal |
| 3 | `SendShipSaveDataClientMessage` | Pushes the signed envelope text to that player's client only |
| 4 | `ShipSavedEvent` | Raised locally for bookkeeping |

The client writes it to `/Exports/{ShipName}_{yyyyMMdd_HHmmss}.yml` in `UserData` and caches the text in memory under the same path.

Only after `TrySaveGridAsShip` returns true does `TrySaveShip` tear the ship down: it removes the `ShuttleDeed` from the ID card, removes every other deed pointing at that shuttle, deletes the shuttle's station entity, and queues the grid for deletion.

## Load: gates

Evaluated in `OnLoadMessage` in this order.

| Order | Condition | Player-facing result |
|---|---|---|
| 1 | Actor entity valid | Silent return |
| 2 | ID card present in the slot | `shipyard-console-no-idcard` |
| 3 | Passes `ShipSaveWhitelist` and `ShipSaveBlacklist` | Silent return |
| 4 | Target is not a `ShipyardVoucher` | "Error: Stored ships cannot be called in with vouchers." |
| 5 | Console has an owning station | `shipyard-console-invalid-station` |
| 6 | Target is an `IdCard` | `shipyard-console-no-idcard` |
| 7 | ID does not already carry a `ShuttleDeed` | `shipyard-console-already-deeded` |
| 8 | Passes the console's `AccessReader`, if it has one | `comms-console-permission-denied` |
| 9 | Actor has a mind with a `UserId`, and the session resolves | `shipyard-console-load-failed` |
| 10 | `YamlData` is not empty | `shipyard-tamper-blocked-empty-payload`, plus a `LoadRejected` audit row |
| 11 | `EvaluateLoad` allows | The decision's own reason string, plus an audit row |

Gate 10 is a forensic gate rather than a validation one. A legitimate client always sends the file bytes alongside the path; an empty payload means a modified client is trying to reach a disk-load fallback that no longer exists. `SourceFilePath` survives only as audit metadata and as the target for the migrate and delete messages.

## Load: name resolution

The ship name is resolved once, before evaluation, so the audit row and the spawned ship agree. Three tiers, first hit wins.

| Tier | Source |
|---|---|
| 1 | `shipName:` in the inner YAML, else the first plausible `name:` line |
| 2 | The file name of `SourceFilePath`, without extension |
| 3 | `LoadedShip_{yyyyMMdd_HHmmss}` |

Tier 1 is a line scan, not a parse. A `name:` value is accepted only if it is longer than three characters and contains neither "Component" nor "System".

## Load: grid instantiation

| Order | Step | Effect |
|---|---|---|
| 1 | `TryPurchaseShuttleFromYamlData` | Writes the inner YAML to `/UserData/ShipyardTemp/shipyard_load_{utc}_{guid}.yml` |
| 2 | `TryPurchaseShuttleFromFileSafe` | Wraps the strict load so a throw becomes a clean false |
| 3 | `TryAddShuttle` | Creates the shipyard map if needed, `TryLoadGrid` at offset `(500 + index, 1)` |
| 4 | `TryFinalizeLoadedShuttle` | Post-load fixups, below |
| 5 | `finally` | Deletes the temp file, best effort |

The shuttle index advances by the loaded grid's local AABB width plus a 1 m buffer, so successive loads in a round stage side by side on the shipyard map.

## Load: post-load fixups

`TryFinalizeLoadedShuttle`, in order.

| Order | Step | Effect |
|---|---|---|
| 1 | Shield teardown | Queues `ShipShieldedComponent.Shield` for deletion and removes the component |
| 2 | `EnsureComp` | Re-adds `Physics`, `Shuttle`, and `IFF` to the grid |
| 3 | `TryResetUseDelays` | Resets every `UseDelay` on the grid so cooldowns do not carry across rounds |
| 4 | `CreateSpawnOnShipLoadEntities` | Spawns each `SpawnOnShipLoad.Spawn` at its marker, deleting markers that ask for it |
| 5 | `PurgeJointsAndResetDocks` | Removes deserialized `Joint` components and nulls stale docking joint references |
| 6 | Station join | Adds the grid to the console grid's station, if any |
| 7 | `TryFTLDock` | Docks the loaded grid to the console's grid |

Step 5 exists because a joint deserialized from YAML can name a body UID that no longer resolves, which the physics solver will not survive. `DockingSystem` recreates real weld joints during docking.

## Load: settlement

Back in `OnLoadMessage`, once a grid exists.

| Order | Step | Effect |
|---|---|---|
| 1 | Appraisal | Recomputed from the loaded grid, `AppraiseGrid` times `triad.load_ship_price` |
| 2 | Bank check | No `BankAccount` gives `shipyard-console-no-bank`; a failed withdraw deletes the grid and gives `cargo-console-insufficient-funds` |
| 3 | Company | `CompanyComponent` copied from the ID card, else from a voucher |
| 4 | `ShipBoughtEvent` | Raised on the shuttle |
| 5 | Station membership | The temporary membership added during load is removed again, so station-wide events do not target the ship |
| 6 | Station creation | Only if `VesselComponent.VesselId` indexes a `GameMapPrototype` |
| 7 | FTL lock | `FTLLockComponent` ensured and toggled on |
| 8 | Access levels | The console's `NewAccessLevels` are added to the ID card |
| 9 | Deeds | `ShuttleDeed` ensured on both the ID card and the grid, `LoadedFromSave` set true |
| 10 | Console locks | Every `ShuttleConsole` on the grid gets a `ShuttleConsoleLock` bound to the shuttle |
| 11 | Ownership | `RegisterShipOwnership` for the offline-owner reaper |
| 12 | Records | The ID's station record is transferred, or a fresh captain record is created from the character profile |
| 13 | Vessel extras | `VesselPrototype.AddComponents` applied, if the vessel resolves |
| 14 | Ship access | `ShipAccessReader` ensured on every door and entity storage on the grid |
| 15 | Lifecycle | `LinkedLifecycleGridParent` ensured so sale cleans up properly |
| 16 | Announcements | Radio and IC messages on `ShipyardChannel`, and on `SecretShipyardChannel` if set |
| 17 | `ShipyardShuttleLoadEvent` | Raised locally |

`LoadedFromSave` on the deed is what blocks reselling a called-back ship, and the shuttle record written when `CanTransferDeed` is set carries the same flag.

## Load: client file disposition

Only after a fully successful load does the server push file messages back down, in this order.

| Order | Message | Effect on the client |
|---|---|---|
| 1 | `MigrateShipFileMessage` | Only when the decision was `LoadMigrated`. Overwrites the file in place with the re-signed envelope |
| 2 | `DeleteLocalShipFileMessage` | Moves the file to `/Exports/backup`, appending a timestamp on collision |

Migrate is deliberately deferred until the load has succeeded, so a failed load leaves the player holding their original envelope. The order matters: migrating first and then moving means the backup copy is the migrated one.

> **Note:** `DeleteLocalShipFileMessage` never deletes. The file is moved to `/Exports/backup`, which is the first place to look after a reported data loss.

## Client file layout

All paths are inside the client's `UserData`.

| Path | Written by | Contents |
|---|---|---|
| `/Exports/<name>_<yyyyMMdd_HHmmss>.yml` | Save handler | A signed envelope, one per save |
| `/Exports/backup/` | Delete handler | Envelopes consumed by a successful load |
| `/Exports/ship_index.txt` | Index flush | Newline-joined list of known ship paths, rate-limited to one write per second |
| `/UserData/ShipyardTemp/` | Server, during load | Transient inner YAML, deleted in a `finally` |

The client's ship list is built by enumerating `*.yml` under `UserData` recursively and keeping paths that contain `Exports`, do not contain `Exports/backup`, and do not contain `ship_index`.

## Known edges

**A failed save leaves the ship purged.** The purge runs inside `TrySaveGridAsShip` before serialization. If anything after it throws, the catch returns false, `TrySaveShip` returns false, and the grid is never deleted. The player keeps their ship, minus everything the purge deleted, and sees only "Failed to store ship".

**The save-time appraisal is advisory.** It is written into the envelope outside the signed payload and shown in the load list rounded to two significant figures. The actual charge is recomputed from the loaded grid, so editing the envelope's `appraisal` field changes the displayed price and nothing else.

**`SpawnOnShipLoad` is not filtered to the grid.** `CreateSpawnOnShipLoadEntities` collects candidates with `GetEntitiesIntersecting` over the grid's world AABB on its map and skips only the grid entity itself. `CheckGridEntityLimits` performs the same lookup and then filters on `GridUid`; the spawn pass does not.

**Two save and load events have no subscribers.** `ShipSavedEvent` and `ShipyardShuttleLoadEvent` are each constructed and raised at exactly one site and subscribed nowhere, as of this page's verification stamp. They are hooks waiting for a consumer, not part of any live behavior.

**`IsInsidePersistentStorage` writes while it reads.** The predicate nulls `PoweredLightComponent.HasLampOnSpawn` on any powered light it walks past before returning true. See [Ship Save System Filtering](Ship-Save-System-Filtering).

## Where the code lives

| Piece | Path |
|---|---|
| Save gates | `Content.Server/_Triad/Shipyard/ShipyardSystem.Triad.Consoles.cs` |
| Save orchestration | `Content.Server/_Triad/Shipyard/ShipyardGridSaveSystem.cs` |
| Load gates and settlement | `Content.Server/_Triad/Shipyard/ShipyardSystem.Triad.Consoles.cs` |
| Load-from-YAML, post-load fixups | `Content.Server/_Triad/Shipyard/ShipyardSystem.Triad.cs` |
| Grid staging, joint purge, organics scan | `Content.Server/_NF/Shipyard/Systems/ShipyardSystem.cs`, `ShipyardSystem.Consoles.cs` (Triad-marked) |
| Console subscriptions | `Content.Server/_NF/Shipyard/Systems/ShipyardSystem.cs` (Triad-marked) |
| `saveship` command | `Content.Server/_Triad/Shipyard/ShipSaveCommands.cs` |
| Client file store and messages | `Content.Client/_Triad/Shipyard/Save/ShipFileManagementSystem.cs` |
| Save and load net messages | `Content.Shared/_Triad/Shipyard/Save/`, `Content.Shared/_NF/Shipyard/Events/` |
| Round-trip test | `Content.IntegrationTests/Tests/_Triad/Shipyard/TamperProtection/SaveLoadRoundTripTests.cs` |
