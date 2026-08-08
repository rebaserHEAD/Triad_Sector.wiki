**Status:** committed
**Verified:** 2026-08-08 against `origin/main` @ `ec7d1b0`
**Scope:** How the fixed station grids are chosen and placed at round start, and the full shipped roster. Mid-round grids are on [World Generation Bluespace Events](World-Generation-Bluespace-Events).

## When it runs

Points of interest are placed once, by the `NFAdventure` game rule, which is the first entry in the `TriadStandard` preset (`Resources/Prototypes/_Triad/game_presets.yml`). `NfAdventureRuleSystem.Started` runs the whole placement pass synchronously and then broadcasts `StationsGeneratedEvent`.

The rule enumerates every `pointOfInterest` prototype, filters on the current preset, and sorts each one into a bucket by its `spawnGroup`:

| `spawnGroup` value | Bucket | Generator |
|---|---|---|
| `CargoDepot` | Depots | `GenerateDepots` |
| `MarketStation` | Markets | `GenerateMarkets` |
| `Required` | Required | `GenerateRequireds` |
| `Optional` | Optional | `GenerateOptionals` |
| anything else | Unique, keyed by the group name | `GenerateUniques` |

The five generators then run in that order. There is no cross-generator budget: each one places what its own rules say and appends the resulting positions to a shared `_stationCoords` list used for spacing.

> **Important:** the preset filter is applied twice, once when bucketing in `NfAdventureRuleSystem` and again inside each generator. Both check `spawnGamePreset` against `_ticker.CurrentPreset.ID`, and an empty `spawnGamePreset` means "any preset". If the ticker has no current preset at all, every generator returns having placed nothing.

## The prototype

`pointOfInterest` is an inheriting prototype.

| Field | Default | Meaning |
|---|---|---|
| `name` | required | Station and grid name |
| `gridPath` | required | Map file to load, as a `ResPath` |
| `spawnGroup` | `Optional` | Which generator handles it |
| `minimumDistance` | 5000 | Inner radius of the ring it spawns in, in metres |
| `maximumDistance` | 10000 | Outer radius |
| `spawnChance` | 1 | Used by the unique generator only |
| `spawnGamePreset` | empty | Presets this POI is allowed in; empty means all |
| `addComponents` | empty | Components stamped on the loaded grid. Carries `[AlwaysPushInheritance]`, so children merge with their parents' set |
| `nameWarp` | `true` | Rename the grid's warp points to match the station |
| `hideWarp` | `false` | Make those warp points admin-only |

Three abstract bases live in `Resources/Prototypes/_NF/PointsOfInterest/base.yml`. `BaseMobilePOI` supplies the defaults every live POI inherits: `minimumDistance: 4000`, `maximumDistance: 8000`, `spawnGroup: Optional`, an orange `IFF`, and the preset list `[ TriadStandard, NFAdventure, NFPirate, MonoAllAtOnce ]`. `BasePOI` adds `ForceAnchor`, and `BaseRepairablePOI` adds `InitRepairSnapshot`.

## The five generators

**Depots** (`GenerateDepots`) is the only one with real spacing logic. It reads `nf14.worldgen.cargo_depots` for a count, divides a full turn by that count, and starts from a random offset of `_random.NextAngle() / depotCount`. For each depot it picks a prototype at random from the depot pool, takes a random radius between that prototype's `minimumDistance` and `maximumDistance`, rotates the offset vector, and advances the angle by one step. Each depot's name gets a letter appended (`Cargo Depot A` through `Z`, then numbers), and the owning station's `TradeCrateDestination.DestinationProto` is rewritten to the matching `CargoA` through `CargoZ`, or `CargoOther` past 26.

**Markets** (`GenerateMarkets`) shuffles the pool and walks it, placing at a random ring coordinate until `nf14.worldgen.market_stations` have landed. No prototype is used twice.

**Optionals** (`GenerateOptionals`) is identical to Markets but capped by `nf14.worldgen.optional_stations`.

**Requireds** (`GenerateRequireds`) walks the pool with no count cap and no shuffle. Every prototype in the bucket is placed, every round.

**Uniques** (`GenerateUniques`) handles every other `spawnGroup` value as its own pool. For each pool it shuffles, then walks entries rolling `_random.NextFloat(0, 1) <= spawnChance`, and breaks out of the pool on the first successful spawn. So a custom group is "pick at most one of these, weighted by each entry's own chance".

## Placement and spacing

Every generator except Depots calls `GetRandomPOICoord`, which reads two cvars:

| Cvar | Default | Meaning |
|---|---|---|
| `nf14.worldgen.min_poi_distance` | 400 | Minimum metres between two placed POIs |
| `nf14.worldgen.poi_placement_retries` | 10 | How many times to reroll a position that violates the minimum |
| `nf14.worldgen.cargo_depots` | 4 | Depot count |
| `nf14.worldgen.market_stations` | 1 | Market count |
| `nf14.worldgen.optional_stations` | 6 | Optional count |
| `nf14.worldgen.distance_modifier` | 1 | Declared but never read anywhere in the solution |

The retry loop rolls `_random.NextVector2(min, max)`, checks it against every already-placed coordinate, and rerolls on a violation. After the retry budget is exhausted it returns the last candidate regardless, so the minimum separation is a strong preference and not a guarantee.

> **Note:** POI placement does not consult debris at all. The only thing keeping asteroids off a station is the `WorldGenDistanceCarver` component that the POI itself stamps onto its grid through `addComponents`, which the debris placer reads later. A POI that does not carry one will have rocks generated right up against it.

## Loading the grid

`TrySpawnPoiGrid` does the work:

1. `TryLoadGrid` at the chosen offset with `rot: _random.NextAngle()`. Failure aborts and the POI is silently skipped.
2. Look up a `gameMap` prototype whose ID equals the POI's ID. If one exists, call `InitializeNewStation` with `stationProto.Stations[proto.ID]`, which is what gives the POI jobs, records, warp naming, and a lobby entry.
3. Set the grid's entity name to the station name (or the depot's lettered override).
4. Add the POI's `addComponents` to the grid.
5. If `nameWarp`, sync warp points to the station if there is one, otherwise to the grid, passing `forceAdminOnly: true` when `hideWarp` is set.

> **Important:** step 2 matches on identifiers three times over. The `gameMap` prototype ID, the key inside its `stations` dictionary, and the `pointOfInterest` ID must all be the same string, or the grid loads with no station attached and no error is logged. This is the single most common way a new POI ends up nameless and jobless.

Rotation is also worth knowing: this path always passes a random angle. `GameMapPrototype.RandomRotation` is not consulted here, so setting `randomRotation: false` on the paired `gameMap` (as `TDFOutpost` does) has no effect on POI placement.

## The shipped roster

Twenty live prototypes plus three abstract bases. Eleven further POIs are present in the tree but commented out, including `Courthouse`, `Lodge`, `Trade`, `AnomalousGeode`, `Jupiter`, `PDVHelios`, `USSP`, `Polaris`, `ZenithPOI`, `HammerOfTheUnion`, and the TSFMC pair.

| POI | Group | Ring | File |
|---|---|---|---|
| `TDFOutpost` ("Auric Outpost") | Required | 4500 to 5500 m | `Resources/Prototypes/_Triad/PointsOfInterest/tdfoutpost.yml` |
| `Medical` | Required | 1650 to 2700 m | `Resources/Prototypes/_NF/PointsOfInterest/medical.yml` |
| `Edison` | Required | 5650 to 7400 m | `Resources/Prototypes/_NF/PointsOfInterest/edison.yml` |
| `Mining` ("Derelict Drillsite") | Required | 5500 to 9500 m | `Resources/Prototypes/_Mono/PointsOfInterest/derelictdrillsite.yml` |
| `Sevastopol` | Required | 5000 to 10000 m | `Resources/Prototypes/_Mono/PointsOfInterest/sevastopol.yml` |
| `CargoDepot` | CargoDepot | 8000 to 10000 m | `Resources/Prototypes/_NF/PointsOfInterest/depots.yml` |
| `CargoDepotAlt` | CargoDepot | 8000 to 10000 m | `Resources/Prototypes/_NF/PointsOfInterest/depots.yml` |
| `TradeMall` | MarketStation | 3500 to 6500 m | `Resources/Prototypes/_NF/PointsOfInterest/trademall.yml` |
| `CaseysCasino` | Optional | 4250 to 5600 m | `Resources/Prototypes/_NF/PointsOfInterest/caseys.yml` |
| `Omnichurch` | Optional | 4200 to 6900 m | `Resources/Prototypes/_NF/PointsOfInterest/omnichurch.yml` |
| `Lancelot` | Optional | 12000 to 16000 m | `Resources/Prototypes/_Mono/PointsOfInterest/Dungeon/lancelot.yml` |
| `AutomatedTanker` | Optional | 12000 to 16000 m | `Resources/Prototypes/_Mono/PointsOfInterest/Dungeon/ruin_tanker.yml` |
| `Tinnia` | RestStop | 3400 to 5800 m | `Resources/Prototypes/_NF/PointsOfInterest/tinniasrest.yml` |
| `Bahama` | RestStop | 3400 to 5800 m | `Resources/Prototypes/_NF/PointsOfInterest/bahamamamas.yml` |
| `McHobo` | Scrapyard | 6250 to 7600 m | `Resources/Prototypes/_NF/PointsOfInterest/mchobo.yml` |
| `Grifty` | Scrapyard | 6250 to 8600 m | `Resources/Prototypes/_NF/PointsOfInterest/grifty.yml` |
| `ThePit` | Arena | 5200 to 6200 m | `Resources/Prototypes/_NF/PointsOfInterest/thepit.yml` |
| `AnomalousLab` | ScienceLab | 7000 to 10800 m | `Resources/Prototypes/_Mono/PointsOfInterest/anomalouslab.yml` |
| `LPBravo` | SyndicateFOB | 12000 to 18000 m | `Resources/Prototypes/_NF/PointsOfInterest/lpbravo.yml` |
| `NorthPole` | Christmas | 6150 to 8850 m | `Resources/Prototypes/_NF/PointsOfInterest/northpole.yml` |

Reading that roster against the generators gives the actual per-round outcome:

- The five Required POIs spawn every round, unconditionally.
- Four depots are drawn with replacement from a pool of two, so `CargoDepot` and `CargoDepotAlt` both appear more than once.
- One market from a pool of one, so `TradeMall` is effectively required.
- `nf14.worldgen.optional_stations` is 6 but the Optional pool holds 4, so all four optionals spawn every round and the tier is effectively required as shipped. Adding a fifth optional POI is the point at which the cap starts doing anything.
- Six unique groups each yield at most one: `RestStop` picks one of `Tinnia` or `Bahama`, `Scrapyard` picks one of `McHobo` or `Grifty`, and `Arena`, `ScienceLab`, and `SyndicateFOB` each hold a single entry at the default `spawnChance: 1` and therefore always spawn. `Christmas` holds only `NorthPole` at `spawnChance: 0`, so it never produces anything.

The net effect is that almost nothing about the shipped POI layout is actually random except position.

The Triad re-banding is visible in the file comments: `LPBravo` moved from `10000, 13000` to `12000, 18000`, and `Lancelot` and `AutomatedTanker` from `10000, 15000` to `12000, 16000`.

`Edison` is a special case in that its POI is a thin wrapper and the substance lives in `Resources/Prototypes/_NF/PointsOfInterest/EdisonPort/`, which holds the plant's own entities, tiles, and decals. Operating it is documented in [Running the Edison Supermatter](Running-the-Edison-Supermatter).

## Where the code lives

| Concern | Path |
|---|---|
| Placement generators | `Content.Server/_NF/GameRule/PointOfInterestSystem.cs` |
| Bucketing and round-start entry point | `Content.Server/_NF/GameRule/NfAdventureRuleSystem.cs` |
| Prototype definition | `Content.Server/_NF/GameRule/PointOfInterestPrototype.cs` |
| Rule component | `Content.Server/_NF/GameRule/Components/NFAdventureRuleComponent.cs` |
| Cvars | `Content.Shared/_NF/CCVar/NFCCVars.cs` |
| POI prototypes | `Resources/Prototypes/_NF/PointsOfInterest/`, `Resources/Prototypes/_Mono/PointsOfInterest/`, `Resources/Prototypes/_Triad/PointsOfInterest/` |
| POI map files | `Resources/Maps/_NF/POI/`, `Resources/Maps/_Mono/POI/`, `Resources/Maps/_Triad/POI/` |
| Active preset | `Resources/Prototypes/_Triad/game_presets.yml` |
