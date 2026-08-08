**Status:** committed
**Verified:** 2026-08-07 against `fix/prod-error-sweep-2` @ `21089c15`
**Scope:** every rule that decides what a saved ship keeps, across both filter layers, plus the marker components that drive them. The order the layers run in is on [Ship Save System Pipeline](Ship-Save-System-Pipeline).

Two layers decide what survives. The purge deletes live entities before serialization; the sanitizer rewrites the serialized document afterwards. Neither is derived from anything: both are hand-maintained tables, so an unlisted case falls through to that layer's default.

## The purge predicate

`IsInvalidEntity` returns true to delete. The checks are ordered early-returns, so an earlier row wins over every later one. Reading it as a priority list is the only correct reading.

| Order | Check | Verdict |
|---|---|---|
| 1 | Entity does not exist | Keep |
| 2 | `EntityLifeStage` is `Terminating` or later | Keep |
| 3 | Has `Consent` or `MindContainer` | **Delete** |
| 4 | Has `SavingContraband` | **Delete** |
| 5 | Has `HLPersistOnShipSave` | Keep |
| 6 | Has `MapGrid` | Keep |
| 7 | Has `WallMount` | Keep |
| 8 | Has `TwoWayLever` | Keep |
| 9 | `Physics.BodyType` is `Static` | Keep |
| 10 | Has `ContainedSolution` or `Solution` | Keep |
| 11 | `Transform.Anchored` | Keep |
| 12 | In a container, and inside a persistent storage root | Keep |
| 13 | Anything else | **Delete** |

> **Important:** rows 3 and 4 sit above every keep rule. A mob or a contraband item inside a ship stash is deleted anyway, because the mind and contraband checks run before the keep-marker check.

Row 10 is archaeology worth knowing. Reagent solutions are child entities: each named solution is its own entity parented into a `solution@{name}` container slot. Child entities are loose by row 13's definition, so without this explicit exception every beaker, bottle, and dispenser on the ship would empty on save. The engine serializer does not drop them; the purge would.

The walk itself is `PurgeInvalidEntities`. It enumerates the grid transform's direct children, then recurses into container contents, and only recurses into a container whose owner it decided to keep. A deleted container takes its contents with it.

## Persistent storage roots

Row 12 defers to `IsInsidePersistentStorage`, which walks up the container chain from the entity, at most 64 levels, and stops at the first owner matching one of these.

| Owner has | Keeps contents | Note |
|---|---|---|
| `HLPersistOnShipSave` with `saveContents: true` | Yes | The ship stash case |
| `Machine` | Yes | So machines keep their upgraded parts |
| `Airlock` | Yes, conditionally | Only when the airlock has no `ContainerFill`, so prefilled doors do not keep door electronics |
| `PoweredLight` | Yes | Also nulls `HasLampOnSpawn` on the light |

> **Note:** the `PoweredLight` branch mutates game state from inside a predicate. It sets `HasLampOnSpawn` to null so the light does not spawn a second lamp on load alongside the one it just preserved.

## Blanket pre-passes

These run outside the predicate and delete or reset unconditionally.

| Pass | Target | Effect |
|---|---|---|
| `RemoveEdgeSpreaderComponentComponentsOnGrid` | Every `EdgeSpreader` on the grid | Deleted. Puddles, smoke, foam, and kudzu never persist |
| `RemComp<SpreaderGridComponent>` | Grid root | Removed |
| `ResetFabricatorsOnGrid` | Every `Lathe` on the grid | Queue and current recipe cleared, `Loop` and `SkipBad` unset, `LatheProducing` removed |
| `ResetGeneralRecordsConsolesOnGrid` | Every `GeneralStationRecordConsole` | Active key and filter nulled |
| `CleanupBrokenDeviceLinks` | Every `DeviceLinkSource` on the grid | Links to missing or dying sinks removed |
| `RemComp<ShipRepairDataComponent>` | Grid root | Removed, re-added on load |

Edge spreaders are adjacency-flood simulation, not serializable state. The simulation is discarded rather than seeded and rebuilt.

## Marker components

These are the levers content authors pull. Counts are declaration sites, not composed hits: many of these are abstract bases, so far more concrete prototypes inherit the marker.

| Component | Field | Declared on | Effect |
|---|---|---|---|
| `HLPersistOnShipSave` | `saveContents` | 40 prototypes | Survives the purge. With `saveContents: true` its contents survive too |
| `SavingContraband` | `examineText` | 90 prototypes | Deleted on save regardless of anchoring or storage |
| `ShipSaveLimit` | `limitId` | 5 prototypes | Counted against `ShipSaveLimits` before the save is allowed to start |
| `ShipSavingBlacklist` | none | Jobs, TDF hulls, the console blacklist | Blocks the player or the grid, see below |
| `SpawnOnShipLoad` | `Spawn`, `DeleteSelfAfterSpawn` | Load-time markers | Spawns its `Spawn` prototype when the ship is loaded |

Both persistence markers carry examine text, so a player can check an item before committing to a save: `persistonshipsave-component-examine` and the `ship-saving-contraband-*` strings, the latter behind a detailed-examine verb rather than the base examine.

## Contraband classes

`SavingContraband` is applied through three abstract bases, which set the examine text and nothing else. The class in the text is flavor and policy; the mechanical effect is identical in all cases.

| Base | Examine string | Meaning |
|---|---|---|
| `BaseClass1ShipContraband` | `ship-saving-contraband-1-text` | Legal to own, seized on save. Typically things that cannot serialize |
| `BaseClass2AShipContraband` | `ship-saving-contraband-2a-text` | TDF faction property |
| `BaseClass2AShipContrabandSilent` | none | Same effect, no examine text |

Class 2 and class 3 have locale strings and many users, but no base prototype: those prototypes declare `SavingContraband` directly with `examineText: ship-saving-contraband-2-text` or `-3-text`.

## Entity limits

Checked before the save starts, by `CheckGridEntityLimits`. Entities carrying `ShipSaveLimit` are counted per `limitId` and compared against the `shipSaveLimits` prototype. Breaching any limit aborts the save with a message naming each breached class.

| `limitId` | Max | Carried by |
|---|---|---|
| `CivilianStash` | 2 | `CivilianStorageStash` |
| `MilitaryStash` | 1 | `MilitaryStorageStash` |
| `MedicalStash` | 2 | `MedicalSecureStorage` |
| `HydroponicsStash` | 1 | `BotanicalStorageUnit` |
| `FuelStash` | 1 | `FuelStorageStash` |

All five live in `Resources/Prototypes/_Triad/ship_save_limits.yml` under the id `ShipSaveLimits`, and every limited entity is a ship stash inheriting `BasePersistentStorage`, which carries `HLPersistOnShipSave` with `saveContents: true`.

The lookup is by world AABB on the grid's map and then filtered to entities whose `GridUid` is the grid, so a stash on a neighbouring docked ship does not count.

## Save blacklisting

`ShipSavingBlacklist` blocks two different things through two different mechanisms, which is worth keeping straight.

| Target | Mechanism | Effect |
|---|---|---|
| Player | The console's `shipSaveBlacklist` `EntityWhitelist` matches `components: [ShipSavingBlacklist]` | `IsShipSaveWhitelistValid` fails, and the client hides the save and load strip entirely |
| Grid | `HasComp<ShipSavingBlacklistComponent>` on the deed's shuttle | Save aborts with "ERROR! UNAUTHORIZED DEED DETECTED." |

Players get it from jobs through `AddComponentSpecial`: the TDF enforcement line (chief enforcer, warden, patrol team leader, enforcer, junior enforcer, medic) and the Frontier security guard, SR, and STC roles. Grids get it declared on the hull prototype, currently the TDF adjutant, fling, grunder, jester, mercy, and phalanx. It is present but commented out on the ravager.

## Sanitizer: dropping whole entities

`SanitizeShipSaveNode` walks each prototype group in the serialized document and each entity in that group. An entity is removed outright by the first of these that matches.

| Order | Rule | Source of truth |
|---|---|---|
| 1 | Prototype id is in `FilteredPrototypes` | 37 ids, see below |
| 2 | Entity node carries no `components` sequence | Structural |
| 3 | Entity is an implanter containing a blocked implant | `BlockedContainedImplantPrototypes` |
| 4 | A serialized component is in `FilteredEntityByComponentTypes` | Unless its paired exception is present |
| 5 | The prototype declares a component in `FilteredEntityByComponentTypes` | Unless its paired exception is present |
| 6 | The sanitized component list came out empty | Structural |

Every removal records the entity's uid, and a final pass strips those uids out of every `ContainerContainer` `ent` and `ents` entry and every `Storage.storedItems` key, so nothing is left holding a dangling reference.

`FilteredPrototypes`, matched case-insensitively:

| Group | Ids |
|---|---|
| Computers and boards, 11 | `CommsComputerCircuitboard`, `ComputerDNAScanner`, `ComputerExpeditionDiskPrinter`, `ComputerFundingAllocation`, `ComputerPsionicsRecords`, `ComputerRoboticsControl`, `ComputerShuttleRecords`, `ComputerTabletopShuttleAntag`, `DnaScannerConsoleComputerCircuitboard`, `IDComputerCircuitboard`, `StationAiUploadComputer` |
| POI and debug vendors, 23 | The three `DEBUGVendingMachine*` entries, `VendingMachineAmmoPOI`, `VendingMachineAstroVendPOI`, `VendingMachineBoozePOI`, `VendingMachineBountyVendPOI`, `VendingMachineCigsPOI`, `VendingMachineEngivendPOI`, `VendingMachineExpeditionaryFlatpackVend`, `VendingMachineFlatpackVend`, `VendingMachineFuelVend`, `VendingMachineGamesPOI`, `LessLethalVendingMachinePOI`, `VendingMachineMediDrobePOI`, `VendingMachineMercVend`, `VendingMachinePickNPackPOI`, `VendingMachinePottedPlantVendPOI`, `VendingMachineSalvagePOI`, `VendingMachineSyndieContraband`, `VendingMachineTankDispenserEVAPOI`, `VendingMachineVendomatPOI`, `VendingMachineYouToolPOI` |
| Other, 3 | `PortalBlue`, `PortalRed`, `ReactorGasPipe` |

`FilteredEntityByComponentTypes`, 17 entries: `CommunicationsConsole`, `ContrabandPalletConsole`, `CriminalRecordsConsole`, `DnaSequenceInjector`, `DoorRemote`, `EmergencyShuttleConsole`, `GeneticAnalyzer`, `Ghost`, `GhostRole`, `HumanoidAppearance`, `IdCard`, `IdCardConsole`, `MarketConsole`, `NFCargoOrderConsole`, `Pda`, `ShipyardConsole`, `Store`. `GeneralStationRecordConsole` is present but commented out, which is why records consoles instead get reset in the purge phase.

One exception pair exists: an entity with `ShipyardConsole` is kept if it also has `ShipyardListing`, so a player's own shipyard console survives while POI consoles do not.

`BlockedContainedImplantPrototypes`, 3 entries: `DeathRattleImplantColcomm`, `RadioImplantColcomm`, `UplinkImplant`. The rule drops the implanter, not just the implant, and it matches on uids resolved in an earlier pass over the whole document.

## Sanitizer: stripping components

Any component whose serialized `type` is in `FilteredTypes` is dropped from the entity, keeping the entity itself.

| Component | Why |
|---|---|
| `Joint` | Stale joints crash the physics solver on load |
| `Docking` | Dock joints are rebuilt by `DockingSystem` |
| `StationMember` | The loaded ship joins a station at load time |
| `NavMap` | Rebuilt |
| `ShuttleDeed` | A fresh deed is issued at load |
| `IFF` | Re-ensured at load |
| `LinkedLifecycleGridParent` | Re-ensured at load |
| `AccessReader` | Access is re-derived from the new deed holder |
| `DeviceNetwork`, `DeviceNetworkComponent` | Frequency networks re-join on load |
| `UserInterface` | Runtime session state |
| `ActionGrant` | Runtime |
| `Mind`, `MindContainer` | Nothing with a mind may persist |
| `VendingMachine` | Stock is regenerated from the prototype at map init |
| `Forensics` | Fingerprints and fibres are not carried across |

> **Important:** device *links* are not in this table. `DeviceLinkSource.LinkedPorts` is a persisted `[DataField]`, so button-to-door wiring survives a save while broadcast device networks do not.

## Sanitizer: field-level edits

Components that survive can still be edited. These run inside the same loop, after the `FilteredTypes` check.

| Component | Edit |
|---|---|
| `Transform` on the grid root | `rot` removed |
| `SpreaderGrid` | `updateAccumulator` removed, both casings |
| `Battery` | `currentCharge` forced to `0`, both casings |
| `ResearchServer` | `points` and `pointsPerSecond` removed |
| `TechnologyDatabase` | `unlockedTechnologies`, `unlockedRecipes`, `currentTechnologyCards`, `mainDiscipline` removed |
| `ReagentDispenser` | `storageSlots`, `storageSlotIds`, `autoLabel` removed |
| `Solution` named `buffer` | `canReact` forced to `false` |
| `Appearance` | Paint style applied, see the known edge below |

Every entity node also loses its `mapInit` and `paused` keys, and the document's `nullspace` sequence is emptied, so exports stay scoped to the grid payload.

## Sanitizer: fill components

`StorageFill`, `ContainerFill`, `EntityTableContainerFill`, and `SurplusBundle` are handled differently from everything else. They are not stripped from the serialized node. Instead, when the *prototype* declares one, the name is added to the entity's `missingComponents` list, so the load path never adds the component and the container does not refill.

Two exemptions keep their fills:

| Exemption | Rule |
|---|---|
| `AirAlarm` | The only entry in `FillComponentWhitelistPrototypes` |
| Anything with a `Door` component | Detected on the prototype, or on a serialized `Door` component node |

When an entity qualifies, every fill component name is removed again from the merged `missingComponents` set before it is written.

## Known edges

**Two field-level branches are unreachable.** `VendingMachine` and `DeviceNetwork` are both in `FilteredTypes`, so their component nodes are dropped before the loop reaches the code that would clear `Inventory`, `EmaggedInventory`, `ContrabandInventory`, and `devices`. The end state is the same or stricter, so the effect is dead code rather than a behavior bug.

**The paint branch never fires.** `GetPaintStylePrototype` looks for a serialized component named `SprayPainted` with a `paintedPrototype` field. No such component exists in the codebase; the real one is `SprayPaintOnMapInitComponent`, whose `Style` field is an ordinary `[DataField]` re-applied at `MapInitEvent`. `paintStylePrototype` is therefore always null, and both `ApplyPaintStyleToAppearance` and the synthesized-`Appearance` branch are dead. Spray paint does persist, through the live `SprayPaintOnMapInit` path, so this is a cleanup candidate rather than a defect.

**Fill suppression means machines come back at prototype stock.** A player who restocks a booze dispenser or buys a vending machine down gets it reverted at load: depleted machines come back full, and added stock is gone. Prototype-defined stock survives because it is regenerated, which is the same mechanism seen from the other side.

**Keep-markers are an allow-list, so new item types default to loss.** A loose item survives only if it carries `HLPersistOnShipSave`, or is anchored, wall-mounted, a lever, static-bodied, a solution, or inside a persistent storage root. Notably `DrinkGlassBase` carries the marker while the bottle bases do not, so a mixed cocktail in a glass survives a save and a loose bottle does not.

## Where the code lives

| Piece | Path |
|---|---|
| Purge predicate and pre-passes | `Content.Server/_Triad/Shipyard/ShipyardGridSaveSystem.cs` |
| Sanitizer and all its tables | `Content.Server/_HL/Shipyard/ShipSaveYamlSanitizer.cs` |
| Keep-marker component | `Content.Shared/_HL/Shipyard/HLPersistOnShipSaveComponent.cs` |
| Keep-marker examine | `Content.Shared/_Triad/Shipyard/Save/PersistOnShipSaveSystem.cs` |
| Contraband marker and examine verb | `Content.Shared/_Triad/Shipyard/Save/Contraband/` |
| Limit component and prototype | `Content.Shared/_Triad/Shipyard/Save/ShipSaveLimitComponent.cs`, `ShipSaveLimitsPrototype.cs` |
| Limit values | `Resources/Prototypes/_Triad/ship_save_limits.yml` |
| Contraband bases | `Resources/Prototypes/_Triad/base_contraband.yml` |
| Ship stashes | `Resources/Prototypes/_Triad/Entities/Structures/Storage/ShipPersistent/ship_stash.yml` |
| Save blacklist component | `Content.Shared/_Triad/Shipyard/Save/ShipSavingBlacklistComponent.cs` |
| Console blacklist wiring | `Resources/Prototypes/_NF/Entities/Structures/Machines/Computers/computers_shipyard.yml` (Triad-marked) |
| Load-time spawner | `Content.Shared/_Triad/Shipyard/Load/SpawnOnShipLoadComponent.cs` |
