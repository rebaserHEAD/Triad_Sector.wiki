**Status:** committed
**Verified:** 2026-08-08 against `origin/main` @ `ec7d1b0`
**Scope:** The procedural dungeon generator: configs, layers, the job runner, and the vgroid recipe that consumes it. Who asks for a dungeon is on [World Generation Bluespace Events](World-Generation-Bluespace-Events); asteroid grids use a different builder, covered on [World Generation Debris](World-Generation-Debris).

## What the generator is

`DungeonSystem` builds tiles, walls, ore, mobs, and loot inside a grid that already exists. It does not create the grid and it does not place it in the world. Callers create a grid, hand it a `DungeonConfig` and a seed, and get back a list of `Dungeon` objects describing the tiles that were claimed.

Three things use it on Triad:

- Bluespace dungeon events, which generate a whole vgroid from `NFVGRoid*` configs.
- `RoomFillSystem`, which stamps a single prefab room where a `RoomFill` marker sits, including the room markers scattered inside asteroids.
- The `dungen` admin commands, for testing.

## Config

`DungeonConfig` is a data definition; `dungeonConfig` prototypes are that plus an ID, so a config can be inlined in a layer or referenced by name.

| Field | Default | Meaning |
|---|---|---|
| `layers` | empty | The ordered list of `IDunGenLayer` steps to run |
| `data` | empty | Shared `DungeonData` values, keyed by `DungeonDataKey` |
| `reserveTiles` | `false` | After each layer, add every produced tile to the run's reserved set so later dungeons cannot build on them |
| `minCount`, `maxCount` | 1 | How many times to run the whole layer list |
| `minOffset`, `maxOffset` | 0 | Random polar offset applied to the position before each run |

`DungeonData` exists to stop configs repeating themselves. It is five dictionaries (`Colors`, `Entities`, `SpawnGroups`, `Tiles`, `Whitelists`) keyed by a `DungeonDataKey` enum with fixed slots: `Walls`, `Cabling`, `Junction`, `CornerWalls`, `Fill`, `Entrance`, `EntranceFlank`, `WallMounts`, `Window`, `CornerClutter`, `Decals`, `FallbackTile`, `WidenTile`, and `Rooms`. Layers read the slots they care about, so a themed dungeon is usually one layer list plus a different `data` block.

When a `PrototypeDunGen` layer runs another config, the child's data is cloned and the parent's data is applied over it, so outer configs win.

## Running a dungeon

`GenerateDungeon` builds a `DungeonJob` and queues it on a `JobQueue` with a 0.002 second per-tick slice, so generation is spread across ticks rather than stalling one. `GenerateDungeonAsync` does the same and awaits the result.

`DungeonJob.Process`:

1. Set `grid.CanSplit = false` for the duration, so a half-built dungeon never triggers a grid split.
2. Seed a `Random` from the job seed and offset the start position by the config's polar offset.
3. Run the layers through `GetDungeons`, accumulating a list of `Dungeon` results and a reserved-tile set.
4. If target coordinates were supplied, call `ShuttleSystem.TryFTLProximity` to move the grid there and delete the staging map.
5. Re-enable splitting and run `CheckSplits`.
6. Wake every HTN NPC found under the grid.

Step 4 is the one that matters for placement: the FTL proximity search is what keeps a generated vgroid from landing inside something, and it is also why dungeon events do not need their own collision check.

> **Important:** post-generation layers operate on `dungeons[^1]`, the most recently produced dungeon, not on all of them. Layer ordering is therefore load bearing, and a post-gen layer placed before any generator layer will throw. Generators append to the list; post-gen layers mutate the tail.

Two other knobs sit on the system rather than the config. `CCVars.ProcgenPreload` makes every `DungeonRoomPrototype` atlas load at round start instead of on first use, and `GetDungeonRotation` derives a quarter-turn rotation from the low bits of the seed.

## The layer catalog

Layers split into generators, which produce a new `Dungeon`, and post-generation layers, which decorate the last one.

Generators:

| Layer | What it does |
|---|---|
| `NoiseDistanceDunGen` | Noise fill bounded by `size` and shaped by a `distanceConfig` falloff. The primary asteroid-blob generator. |
| `NoiseDunGen` | Noise fill by flood, with `iterations`, a `tileCap` and a `capStd` standard deviation on that cap |
| `PrefabDunGen` | Places rooms from `presets` (room packs) drawing rooms from the `Rooms` whitelist. The classic station-style dungeon. |
| `PrototypeDunGen` | Runs another `dungeonConfig` by ID, merging data down |
| `ExteriorDunGen` | Runs a config on an exterior tile of the attached dungeon, so a structure grows off the outside |
| `ReplaceTileDunGen` | Overwrites existing non-empty tiles by noise threshold, with a `variantWeight` |
| `FillGridDunGen` | Fills unreserved tiles with the `Fill` entity, optionally limited by `allowedTiles` |

Placement layers, which spawn things rather than tiles:

| Layer | What it does |
|---|---|
| `OreDunGen` | Places `count` groups of `entity`, each `minGroupSize` to `maxGroupSize`, restricted by `tileMask` or `entityMask`. Spawns over existing entities. |
| `EntityTableDunGen` | Spawns `minCount` to `maxCount` picks from an entity table |
| `MobsDunGen` | Spawns `minCount` to `maxCount` picks from a spawn-entry `groups` list |

Post-generation layers, each mutating the last dungeon:

| Layer | What it does |
|---|---|
| `CorridorDunGen` | Connects room entrances with corridor segments |
| `WormCorridorDunGen` | Generates worm-shaped corridors instead |
| `SplineDungeonConnectorDunGen` | Connects separate dungeons through subdivided spline points |
| `BoundaryWallDunGen` | Walls and tiles every free index on room edges |
| `DungeonEntranceDunGen` | Places external doors on a number of rooms |
| `RoomEntranceDunGen` | Places tiles and entities on room entrances |
| `EntranceFlankDunGen` | Spawns entities either side of an entrance |
| `JunctionDunGen` | Places entities at junctions |
| `MiddleConnectionDunGen` | Places entities on the middle connections between rooms |
| `ExternalWindowDunGen`, `InternalWindowDunGen` | Windows on external and internal areas |
| `WallMountDunGen` | Spawns on room boundary tiles |
| `AutoCablingDunGen` | Runs cabling through the dungeon |
| `CornerClutterDunGen`, `CorridorClutterDunGen` | Clutter in corners and corridors |
| `CorridorDecalSkirtingDunGen` | Decal skirting along corridors |
| `BiomeDunGen` | Temporarily applies a `biomeTemplate` over valid tiles, then removes it. Only works if no biome is already present. |
| `BiomeMarkerLayerDunGen` | Spawns a marker layer over the dungeon rooms |

## The vgroid recipe

The five bluespace dungeon events all use the same five-file recipe, differing only in material. Reading `Resources/Prototypes/_NF/Procedural/basalt_vgroid.yml` top to bottom is the fastest way to understand the generator, and its header comment states the intent directly: generate the large mass, generate smaller masses offset, generate normal dungeons around the border, run paths, then spawn ores and fill.

`NFVGRoidBasalt` is the entry config and its layers run in this order:

1. `PrototypeDunGen: NFVGRoidBlobBasalt`, a single `NoiseDistanceDunGen` at `size: 272, 272` with a `DunGenEuclideanSquaredDistance` falloff at `blendWeight: 0.80`, threshold 0.50, OpenSimplex2 FBm at frequency 0.010 over five octaves. This is the rock body.
2. `PrototypeDunGen: NFVGRoidExteriorBasalt`, which itself runs `NFVGRoidExteriorDungeonsBasalt` (two to three copies of `ExteriorDunGen` placing the `NFLavaMercenary` station config on the rock's edge, each stuffed with salvage, treasure, and equipment spawner tables and three tiers of mercenary mobs) and then a `SplineDungeonConnectorDunGen` to link them. Both configs set `reserveTiles: true`.
3. `PrototypeDunGen: NFVGRoidSmallPathsBasalt`, a `ReplaceTileDunGen` using ridged noise at threshold 0.75 to cut walkable paths through the mass.
4. `EntityTableDunGen` placing 7 to 12 `NFVGRoidInteriorRoomMarker` entities, which `RoomFillSystem` later turns into prefab rooms.
5. `BiomeDunGen` applying the `NFVGRoidLava` biome template over `FloorBasalt`.
6. A long run of `OreDunGen` layers: one `WarpPointDungeon` so the grid has a warp target, then elemental spawners, then eleven ore and decorative wall types masked to `WallRockBasalt` with counts from 100 down to 10 and group sizes from 1 to 16, then five `SpawnMobMercenaryT3`.
7. A closing `EntityTableDunGen` placing 5 to 11 entries from `VgroidGasDepositTable`, added by Monolith.

The `NFVGRoidSmallerBasalt` config, a second offset mass at `minOffset: 40` and `maxOffset: 60`, exists but is commented out of the layer list, as is `NFVGRoidInteriorDungeonsBasalt`.

`Resources/Prototypes/_NF/Procedural/dungeon_configs.yml` holds the station-style configs those exterior dungeons draw from: `NFLavaMercenary`, `NFMineshaft`, `NFSnowyLabs`, `NFCaveFactory`, `NFMedSci`, `NFFactoryDorms`, `NFVirologyLab`, `NFSalvageOutpost`, `NFLavaBrig`, `NFHaunted`, `NFExperiment`, and the `NFPlanetBase` layer stack they mostly inherit from.

## Room fill markers

`RoomFillComponent` is the small end of the generator, and it is what connects dungeons to the debris field.

On `MapInitEvent`, if the marker is on a grid, `RoomFillSystem` picks a room prototype matching `roomWhitelist` and sized between `minSize` (default 3 by 3) and `maxSize` (default 10 by 10), spawns it centred on the marker's tile, and deletes the marker. `clearExisting` (default true) bulldozes whatever was there first, and `rotation` (default true) allows the room to be turned.

This is how a `NFAsteroidRoomMarker` at `prob: 0.0002` in an asteroid's populator table becomes an actual sealed room inside a rock. The odds are per tile, so a Small asteroid at 16 tiles will effectively never have one and a Gigantic at 276 tiles is roughly seventeen times more likely to.

> **Note:** the room prototype is picked with `new Random()`, seeded from the clock, not from any world or dungeon seed. Room selection inside asteroids is not reproducible.

## Console commands

| Command | Purpose |
|---|---|
| `dungen` | Generate a dungeon config onto a grid, with completion for config IDs |
| `dungen_preset_vis` | Visualise a dungeon preset |
| `dungen_pack_vis` | Visualise a room pack |

## Where the code lives

| Concern | Path |
|---|---|
| System, job queue, template cache | `Content.Server/Procedural/DungeonSystem.cs` |
| Console commands | `Content.Server/Procedural/DungeonSystem.Commands.cs` |
| Room spawning helpers | `Content.Server/Procedural/DungeonSystem.Rooms.cs` |
| Job runner and layer dispatch | `Content.Server/Procedural/DungeonJob/DungeonJob.cs` |
| Per-layer implementations | `Content.Server/Procedural/DungeonJob/DungeonJob.*.cs` |
| Config and shared data | `Content.Shared/Procedural/DungeonConfig.cs`, `Content.Shared/Procedural/DungeonData.cs` |
| Layer definitions | `Content.Shared/Procedural/DungeonGenerators/`, `Content.Shared/Procedural/DungeonLayers/`, `Content.Shared/Procedural/PostGeneration/` |
| Room fill | `Content.Server/Procedural/RoomFillSystem.cs`, `Content.Server/Procedural/RoomFillComponent.cs` |
| Vgroid configs | `Resources/Prototypes/_NF/Procedural/basalt_vgroid.yml` and its cave, chromite, scrap, and snow siblings |
| Station-style configs | `Resources/Prototypes/_NF/Procedural/dungeon_configs.yml`, `Resources/Prototypes/Procedural/dungeon_configs.yml` |
| Room and pack prototypes | `Resources/Prototypes/Procedural/dungeon_presets.yml`, `Resources/Prototypes/Procedural/dungeon_room_packs.yml`, `Resources/Prototypes/_NF/Procedural/Themes/` |
| Dungeon loot spawners | `Resources/Prototypes/_NF/Entities/Markers/Spawners/Random/dungeon_items_*.yml` |
