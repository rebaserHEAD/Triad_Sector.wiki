**Status:** committed
**Verified:** 2026-08-08 against `origin/main` @ `ec7d1b0`
**Scope:** Mid-round grid and dungeon spawns driven by `BluespaceErrorRule`, their schedulers, and their cleanup. Round-start grids are on [World Generation Points of Interest](World-Generation-Points-of-Interest); what a spawned dungeon contains is on [World Generation Dungeons](World-Generation-Dungeons).

## The schedulers

`TriadStandard` runs five event schedulers alongside `NFAdventure`. Four of them can put grids in the world, and every one of those does it through the same rule, `BluespaceErrorRule`.

| Scheduler | Table | First event | Gap between events |
|---|---|---|---|
| `BluespaceEventScheduler` | `MajorBluespaceEventsTable` | 1800 s | 2700 s to 3600 s |
| `BluespaceDungeonEventScheduler` | `DungeonBluespaceEventsTable` | 600 s | 2100 s to 2400 s |
| `BluespaceSalvageEventScheduler` | `SalvageBluespaceEventsTable` | 420 s | 2100 s to 2400 s |
| `MonoMonolithicEventsScheduler` | `MonoMonolithicEventsTable` | 600 s | 420 s to 1200 s |
| `BasicStationEventScheduler` | `BasicGameRulesTable` | component defaults | component defaults |
| `SmugglingEventScheduler` | `MajorSmugglingEventsTable` | 1800 s | 28800 s to 43200 s |

Each table is an `AllSelector` handing the scheduler the full candidate list, because the actual filtering lives on each event's `StationEvent` component. `SmugglingEventScheduler` is listed for completeness; it spawns paperwork, not grids.

`StationEvent` gates worth knowing, with their units, because they are not all the same:

| Field | Unit | Meaning |
|---|---|---|
| `earliestStart` | minutes | Earliest round time the event may fire |
| `reoccurrenceDelay` | minutes | Cooldown before the same event may fire again |
| `duration`, `maxDuration` | seconds | How long the rule stays active before `Ended` runs |
| `weight` | relative | Selection weight within the table |
| `minimumPlayers`, `maximumPlayers` | players | Population gates |

The `BaseStationEvent*Delay` parents set the `GameRule` `delay`, which is the warning window between the rule being added and started: `Short` is 10 to 20, `Long` is 40 to 60, and Frontier's `NFModerate` is 30 to 40. Triad re-parented several events onto `BaseStationEventNFModerateDelay` to slow the sector down.

## How a bluespace event places a grid

`BluespaceErrorRule.Started` is the whole mechanism, and it is short:

1. Resolve the default map. Set the spawn anchor to the map origin.
2. Create a scratch map to load grids onto.
3. For each entry in `groups`, roll a count between `minCount` and `maxCount`, and for each one roll a position with `_random.NextVector2(minimumDistance, maximumDistance)` if `minimumDistance` is above zero.
4. Dispatch on the group type, dungeon or grid (below).
5. Name the result, sync its warp point, stamp `addComponents` onto it, record it on the rule, and register it with `AutoExtendRuleSystem` if `extendIfPopulated`.
6. Delete the scratch map.

> **Important:** the position is rolled once per spawned grid with no spacing check against anything. There is no equivalent of the POI system's retry loop, and no check against debris. Two grids from the same event, or a grid and an asteroid, can land on top of each other, and the only thing that usually saves it is `TryFTLProximity` searching for clear space on arrival.

**Grid groups** (`GridSpawnGroup`) pick a path from `paths` using a round-robin-ish scheme: index into the front `count - (i % count)` entries at random, then move the chosen entry to the back of the list. That biases against immediate repeats within one event without forbidding them. The grid is loaded onto the scratch map, and if it has `Shuttle` it is warped to the anchor with `TryFTLProximity`, which is what finds clear space. A grid without `Shuttle` never moves off the scratch map and is deleted with it, so `- type: Shuttle` in `addComponents` is doing real work on several of the shipped events.

**Dungeon groups** (`DungeonSpawnGroup`) pick a `DungeonConfigPrototype` from `protos` with the same round-robin scheme, create their own map and an empty grid on it, and call `DungeonSystem.GenerateDungeon` with the target coordinates. The job does the FTL move itself once generation finishes, and the staging map is recorded on the rule for deletion at the end.

Naming has three modes, checked in order: `nameLoc` picks a random localised string; otherwise `nameDataset` is resolved and transformed by `nameDatasetType`, which is `FTL` for vgroid-style designations, `Nanotrasen` for shuttle-style prefixed names, or `Verbatim`. Dungeon groups default `nameWarp` to false because they load too late for warp naming, and use a `WarpPointDungeon` entity placed by the dungeon config instead.

## Group fields

| Field | Default | Applies to | Meaning |
|---|---|---|---|
| `paths` | empty | grid | Map files to choose from |
| `protos` | empty | dungeon | `dungeonConfig` prototypes to choose from |
| `minimumDistance`, `maximumDistance` | 0 | both | Ring around the map origin |
| `minCount`, `maxCount` | 1 | both | How many to spawn |
| `nameLoc`, `nameDataset`, `nameDatasetType` | empty, null, `FTL` | both | Naming |
| `nameGrid` | `true` grid, `false` dungeon | both | Name the grid after the file if no dataset applies |
| `nameWarp` | `true` grid, `false` dungeon | both | Rename the warp point |
| `hideWarp` | `false` | both | Make that warp point admin-only |
| `addComponents` | empty | both | Components stamped on the spawned grid |

Rule-level fields on `BluespaceErrorRule`:

| Field | Default | Meaning |
|---|---|---|
| `groups` | required | Named spawn groups |
| `deleteGridsOnEnd` | `true` | Whether to clean the grids up |
| `extendIfPopulated` | `true` | Keep extending the rule while players are on or near the grids |
| `rewardAccounts` | empty | Sector accounts and the fraction of the appraised grid value each receives |

`AutoExtendRuleSystem.AutoExtend` sets the extension window to an eighth of the event's duration by default, re-checking at half that interval, so a populated grid keeps buying itself more time rather than vanishing under its occupants.

## Ending an event

`Ended` walks every grid the rule spawned and, for each:

- If the grid carries `ClaimableGrid` and is claimed, the whole cleanup returns early. Claiming a grid keeps it.
- If `deleteGridsOnEnd`, it deletes `NFSalvageMobRestrictions` mobs bound to the grid, strips the ones that wandered off if they are allowed to, appraises the grid with `PricingSystem`, detaches players to the map, deletes the grid, and puts the players back at their old map positions.
- Each entry in `rewardAccounts` is credited `appraisedValue * coefficient` as a `LedgerEntryType.BluespaceReward`.

Finally, every staging map recorded from a dungeon spawn is deleted.

> **Note:** the early return on a claimed grid exits the loop over all grids, not just that one, so on a multi-grid event a single claimed grid leaves its siblings in the world too. That is the shipped behaviour, not a description of intent.

## The shipped roster

| Event | Scheduler | What lands | Ring | Duration | Cooldown |
|---|---|---|---|---|---|
| `BluespaceVaultError` | Major | `/Maps/_Triad/Bluespace/tdfvault.yml` | 5000 to 10000 m | 1020 to 1350 s | 360 min |
| `BluespaceVaultSmallError` | Major | `/Maps/_Triad/Bluespace/tdfvaultsmall.yml` | 5000 to 10000 m | 590 to 780 s | 360 min |
| `BluespaceCacheError` | Major | `/Maps/_Triad/Bluespace/syndiecache.yml` | 9500 to 14000 m | 1200 to 1500 s | 300 min |
| `BluespaceSyndicateFTLInterception` | Major | `/Maps/_NF/Bluespace/syndieftlintercept.yml` | 5000 to 10000 m | 1800 to 2400 s | 360 min |
| `BluespaceSalvage` | Salvage | 2 to 3 of thirteen scrap shuttles | 1000 to 5000 m | 1800 s | 30 min (default) |
| `BluespaceDungeonBasalt` | Dungeon | `NFVGRoidBasalt` | 1500 to 5000 m | 1800 s | 120 min |
| `BluespaceDungeonSnow` | Dungeon | `NFVGRoidSnow` | 1500 to 5000 m | 1800 s | 120 min |
| `BluespaceDungeonCave` | Dungeon | `NFVGRoidCave` | 1500 to 5000 m | 1800 s | 120 min |
| `BluespaceDungeonChromite` | Dungeon | `NFVGRoidChromite` | 1500 to 5000 m | 1800 s | 120 min |
| `BluespaceDungeonScrap` | Dungeon | `NFVGRoidScrap` | 1500 to 5000 m | 1800 s | 120 min |
| `MonolithFragmentSmallAppearance` | Monolithic | One of three monolith asteroid maps | 3000 to 7000 m | 1350 to 1560 s | 45 min |

The two vaults are the only events paying out `rewardAccounts`: the large one splits 0.7 to `TDF`, 0.1 to `Frontier`, and 0.1 to `Medical`, and the small one 0.9 to `TDF` and 0.1 to `Frontier`. Both set `extendIfPopulated: false` with the comment that vaults should run a fixed clock. `BluespaceVaultSmallError` also carries `maximumPlayers: 30` so it stops appearing on busy rounds.

`BluespaceCacheError` is the one whose name causes confusion: its `name` field is `Auric Outpost`, because that string is what the TDF radio announcement uses as a sender. The grid is a syndicate weapons cache and has nothing to do with the `TDFOutpost` POI, which is also called Auric Outpost.

Several events sit commented out in the tree and are not in any table: `BluespaceCave`, `BluespaceWizardFederationScout`, `BluespaceBloodMoon`, `BluespaceBrokenMcDelivery`, and Monolith's `BluespacePreFractureFTLInterception`, the last disabled by Triad. Mono's other schedulers (the damaged-AI, Asakim, and Chimera shuttle spawners) are commented out in `Resources/Prototypes/_Mono/GameRules/base.yml`, leaving `MonoMonolithicEventsScheduler` as the only live one.

The Triad tuning is visible throughout: distances re-banded outward on the vaults and the interception, `reoccurrenceDelay` raised from 8 hours to 6 on the interception and from 15 minutes to 45 on the monolith fragment, and several events re-parented to the moderate delay base.

## The other mid-round spawner

`BluespaceCargoRule` shares the name but not the mechanism. It picks a random station, takes its largest grid, scales the grid's local bounds by `nf14.events.crate_generation_grid_bounds_scale` (default 0.6), and tries up to 25 random tiles looking for one that is not space, not air-blocked, not occupied by a hard static body, and optionally atmospherically safe. It then spawns a crate and a flash effect there. It places entities on an existing grid rather than creating one, so it is not part of world generation proper.

## Where the code lives

| Concern | Path |
|---|---|
| Spawn rule | `Content.Server/_NF/StationEvents/Events/BluespaceErrorRule.cs` |
| Rule component and spawn groups | `Content.Server/_NF/StationEvents/Components/BluespaceErrorRuleComponent.cs` |
| Duration extension | `Content.Server/_Mono/StationEvents/AutoExtendRuleSystem.cs` |
| Crate spawner | `Content.Server/_NF/StationEvents/Events/BluespaceCargoRule.cs` |
| Event gates | `Content.Server/StationEvents/Components/StationEventComponent.cs` |
| Schedulers and tables | `Resources/Prototypes/_NF/GameRules/roundstart.yml`, `Resources/Prototypes/_Mono/GameRules/base.yml` |
| Grid events | `Resources/Prototypes/_Triad/Events/bluespace_grids_events.yml`, `Resources/Prototypes/_NF/Events/nf_bluespace_grids_events.yml` |
| Dungeon events | `Resources/Prototypes/_NF/Events/nf_bluespace_dungeons_events.yml` |
| Salvage events | `Resources/Prototypes/_NF/Events/nf_bluespace_salvage_events.yml` |
| Monolith events | `Resources/Prototypes/_Mono/GameRules/monolithic.yml`, `Resources/Prototypes/_Mono/Events/mono_monolithic_events.yml` |
| Delay bases | `Resources/Prototypes/_NF/Events/events.yml`, `Resources/Prototypes/_NF/Events/nf_events.yml` |
