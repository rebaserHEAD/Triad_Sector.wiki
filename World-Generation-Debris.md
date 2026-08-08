**Status:** committed
**Verified:** 2026-08-08 against `origin/main` @ `ec7d1b0`
**Scope:** Everything that decides what a loaded chunk contains: biome selection, spacing, carving, selection, and the grids that get built. Chunk loading itself is on [World Generation Chunk Loading](World-Generation-Chunk-Loading); hand-placed grids are on [World Generation Points of Interest](World-Generation-Points-of-Interest).

## Biome selection

A biome is not a region of the map. It is a set of components stamped onto a chunk entity the moment that chunk is created, and it decides everything the chunk will ever produce.

`BiomeSelectionComponent` lives on the map and carries a `biomes` list. On `ComponentStartup` the system indexes every entry and re-sorts the list by `priority`, descending, in place. On `WorldChunkAddedEvent` it walks that sorted list and takes the first biome that passes both tests, then calls `Apply` to copy the biome's `chunkComponents` onto the chunk and returns. Running off the end of the list logs an error and leaves the chunk bare.

The two tests:

- **Distance.** If the biome sets `distanceRange`, the squared length of the chunk's centre point (`ChunkToWorldCoordsCentered`) must fall within the squared range. `DistanceRange` squares itself in its setter, so the comparison never takes a square root. A biome with no `distanceRange` passes unconditionally.
- **Noise.** For each entry in `noiseRanges`, the named channel is evaluated at the chunk's integer coordinates and must fall strictly inside at least one of the listed `Vector2` ranges.

> **Important:** every live biome on Triad has an empty `noiseRanges`, inherited from `NFBiomeBase`. Band selection is therefore purely radial. The noise mechanism is real and still wired, it just has no shipped users, which is worth knowing before assuming a chunk's biome varies with anything but distance.

`BiomePrototype.ChunkComponents` carries `[AlwaysPushInheritance]`, so a child biome's `chunkComponents` merge with its parents' rather than replacing them. This is load bearing and not obvious from reading the YAML: `NFAsteroidsNear` declares only a `SimpleDebrisSelector` and a `NoiseDrivenDebrisSelector` table, and gets its `DebrisFeaturePlacerController`, its `NoiseRangeCarver`, its `PointSetDistanceCarver`, and the selector's `noiseChannel: Wreck` from `NFBiomeBase`.

## The bands

`NFBiomeBase` is the abstract root and supplies the four common components: `DebrisFeaturePlacerController` on channel `Density`, `NoiseDrivenDebrisSelector` on channel `Wreck`, `NoiseRangeCarver` cutting the range (0.4, 0.6) on channel `Carver`, and `PointSetDistanceCarver`.

| Biome | Priority | `distanceRange` | Density channel | What it adds |
|---|---|---|---|---|
| `NFAsteroidsNear` | 2 | 0 to 5000 m | `Density` | Small through Enormous, rock and scrap only, light wreck table |
| `NFAsteroidsMid` | 1 | 5000 to 9500 m | `Density` | Extra Enormous through Extra Gigantic across all seven rock materials, heavy wreck table including brass |
| `NFAsteroidsFar` | 0 | 9500 to 18000 m | `Density` | Medium through Huge in all materials, plus ice only at the top four rungs, and `MonoDroneSpawnerT1` in the wreck table |
| `MonoWorldgenVeryFarT1` | -1 | 18000 to 22000 m | `DensityRare` | Same rock table as Far, wreck channel switched to `WreckRare`, `MonoDroneSpawnerT1` at `prob: 3` |
| `MonoWorldgenVeryFarT2Inner` | -2 | 22000 to 25000 m | `DensityRare` | Inherits T1, swaps in `MonoDroneSpawnerT2Inner` |
| `MonoWorldgenVeryFarT2Middle` | -3 | 25000 to 30000 m | `DensityRare` | Inherits T1, swaps in `MonoDroneSpawnerT2Middle` |
| `MonoWorldgenVeryFarT2Far` | -4 | none | `DensityVeryRare` | Inherits T1, swaps in `MonoDroneSpawnerT2Far`. Unbounded range and lowest priority, so it is the catch-all past 30 km |

The `9500, 18000` on `NFAsteroidsFar` is a Monolith edit; upstream Frontier ended the banded region earlier.

## The placement pipeline

`DebrisFeaturePlacerSystem` handles `WorldChunkLoadedEvent` on any chunk carrying `DebrisFeaturePlacerController`. In order:

1. If `DoSpawns` is false, return. It is set false immediately after the check, so a crash mid-generation does not retry forever, and it is set back to true on unload.
2. Evaluate the `densityNoiseChannel` at the chunk's coordinates plus (0.5, 0.5), that is, at the chunk centre. If the result is exactly zero, return.
3. Choose the point set. If the controller already has `ownedDebris` entries from a previous load, reuse those keys (dropping deleted entries). Otherwise generate fresh points with the Poisson sampler.
4. For each point, in order: skip if the point already holds a live entity; re-evaluate density at the point and skip if it is zero and `densityClip` is set; roll `randomCancelChance` and skip on success; skip if anything collides in the safety box; raise `PrePlaceDebrisFeatureEvent` on the controller and the chunk and skip if handled; raise `TryGetPlaceableDebrisFeatureEvent` to get a prototype; spawn it.
5. Every spawned grid gets `OwnedDebris` pointing back at the controller with its point as `lastKey`, plus `SpaceDebris`.

Step 3 is why a chunk regenerates identically. The point set is stored on the chunk component and outlives an unload, so revisiting a chunk gets the same layout, not a fresh roll.

Controller fields:

| Field | Default | Meaning |
|---|---|---|
| `densityNoiseChannel` | required | Channel supplying the Poisson minimum spacing |
| `densityClip` | `true` | Whether a zero density at the point itself cancels placement |
| `randomCancelChance` | `0.85` | Per-point cancel roll. Monolith raised it from Wizden's 0.35. |
| `safetyZoneRadius` | `24.0` | Half-extent of the clearance box, in metres |
| `ownedDebris` | empty | The point-to-entity index, persisted on the chunk |

### Density is spacing, not count

The density value is passed straight into `PoissonDiskSampler.SampleRectangle` as `minimumDistance`. It is a distance in metres, so bigger means fewer rocks. The `Density` channel's comment in `noise_channels.yml` says exactly this, in capitals, because it reads backwards.

The sample rectangle is inset from the chunk: `offs = (128 - 128/8) / 2 = 56`, giving a 112 m square centred on the chunk centre and a 16 m gutter at the chunk boundary. Points are emitted in the sampler's local frame and translated by `ChunkToWorldCoordsCentered`.

The sampler always emits a first point regardless of spacing (`AddFirstPoint` loops until it finds one). With `Density` producing values well above 112 m across most of its range, the common case is one candidate point per chunk, which then faces the 85 % cancel roll. Chunks that fall inside the channel's clipped band get `15.258 * 5000` metres of spacing, which is one candidate point and nothing more.

> **Note:** the arithmetic above is derived from the channel configs and the sampler, not measured in a running round. Treat the "one candidate per chunk" reading as unverified static analysis; the mechanism (output equals spacing in metres) is certain, the resulting counts are not.

### Clearance

Before placing, the system takes `Box2.UnitCentered` enlarged by `safetyZoneRadius`, translates it to the candidate point, and calls `FindGridsIntersecting`. Any hit at all cancels the placement. This is the only mechanism preventing debris from spawning on top of a station, a ship, or another rock, and it only runs at placement time, so it does not stop a grid from later moving into a rock.

## Carvers

Carvers subscribe to `PrePlaceDebrisFeatureEvent` and set `Handled`, which drops the point. Both shipped carvers bail early if the event is already handled, so they compose without double-rolling.

`NoiseRangeCarver` evaluates its `noiseChannel` at the point's chunk-space coordinates and cancels if the value falls inside any of its `ranges`. `NFBiomeBase` sets one range, (0.4, 0.6), on channel `Carver`.

> **Note:** the `Carver` channel has `inputMultiplier: 500` applied to chunk-space coordinates. One metre of world movement is 1/128 of a chunk unit, which becomes about 3.9 units of noise space, far past the correlation length of the underlying Perlin. The component's own docstring describes carving "byways through the debris field", but as configured neighbouring candidate points are decorrelated, so it reads as a per-point rejection roll with no spatial structure. Unverified static analysis: confirm with a visualiser before tuning it, and do not assume the rejection rate is the width of the range, since remapped Perlin is not uniform.

`PointSetDistanceCarver`, from Frontier, is the anti-clutter pass around important grids. Any entity carrying `WorldGenDistanceCarver` publishes a list of `distanceThresholds`, each a `maxDistance` and a `prob`. On `ComponentInit` the thresholds are squared and sorted descending into `SquaredDistanceThresholds`. At placement time the carver walks every carver entity in the world, finds the tightest threshold the candidate point falls inside, takes the minimum probability across all of them, and rolls it. The cargo depots ship the canonical set: `prob: 0.0` inside 500 m and `prob: 0.3` inside 1000 m, giving each depot a hard dead zone and a thinned halo.

## Selecting what to place

Two selectors answer `TryGetPlaceableDebrisFeatureEvent`, and the ordering between them is explicit.

`SimpleDebrisSelector` is handled inside `DebrisFeaturePlacerSystem` itself and fills in `DebrisProto` if it is still null. `NoiseDrivenDebrisSelector` subscribes with `after: [typeof(DebrisFeaturePlacerSystem)]`, evaluates its `noiseChannel` at the point as a probability, and on a successful roll overwrites whatever the simple selector picked. So the wreck table displaces the asteroid table rather than competing with it, and the wreck channel's value is the share of debris points that become wrecks. A probability outside [0, 1] is logged as an error and skipped.

If both selectors decline, the placer tries the chunk entity as a second target, and failing that counts a failure. Failures are aggregated and logged once per chunk rather than per point.

Both selectors read their table through `EntitySpawnCollectionCache`, which is a faster, cached `EntitySpawnCollection`. Entries are bucketed by `orGroup`, and each group rolls exactly one winner against the group's cumulative probability. That is why every entry in the shipped tables carries `orGroup: debris` or `orGroup: wreck`: the `prob` values are relative weights inside the group, not independent chances, and they are not normalised. A single-entry group is special-cased and always spawns.

## Ownership, movement, and collection

`OwnedDebris` links a piece back to its controller with the point it was keyed at.

- On `MoveEvent`, if the piece has crossed into another chunk, the system removes it from the old controller's index, resolves or creates the new chunk, and re-keys it there. If the piece has left the map entirely it logs an error and drops the ownership component.
- On `ComponentShutdown` the index entry is nulled, and cleared outright if the entity is terminating.
- On `WorldChunkUnloadedEvent` every owned piece is handed to `GCQueueSystem.TryGCEntity`, and `DoSpawns` flips back to true.
- On `TryCancelGC` the deletion is cancelled if the owning chunk is loaded again.

`LocalityLoaderSystem` also subscribes to `EntityTerminatingEvent` on `SpaceDebris` to unparent players off a dying grid and to clean up `NFSalvageMobRestrictions` mobs bound to it.

## Building the grid

A debris prototype is an ordinary entity with `MapGrid`. Its shape is built by `BlobFloorPlanBuilder` on `ComponentStartup`, before anything else sees it.

The algorithm is a single-origin Eden growth. Place a tile at the origin; every placement adds its four neighbours to a frontier set if they are untaken and inside `radius`; then loop `floorPlacements` times picking a random frontier point, placing it, and with probability `blobDrawProb` also placing each of its four neighbours. Tiles are picked at random from `floorTileset` with a random content variant. The whole set is written in one `SetTiles` call.

| Field | Meaning |
|---|---|
| `floorTileset` | Tile definitions to pick from, uniformly |
| `floorPlacements` | Number of main-loop iterations |
| `blobDrawProb` | Chance each of the four neighbours is also filled per iteration, so real tile count exceeds `floorPlacements` |
| `radius` | Clamp on the frontier, in tiles |

> **Important:** `radius` clamps the frontier, it does not set the size. Growth is compact from one seed, so the width of a finished blob is set by tile count alone, roughly `2 * sqrt(tiles / pi)`. At shipped fill levels the frontier never reaches the clamp, which makes `radius` effectively inert on every asteroid prototype in the tree.

Once a loader gets close, `LocalStructureLoadedEvent` fires and the populators run.

`SimpleFloorPlanPopulator` walks every tile on the grid, looks the tile definition up in its `entries` dictionary, and rolls that tile's spawn collection. This is what turns a floor plan into rock walls: one roll per tile, so a 276 tile Gigantic asteroid does 276 rolls.

`RandomEntityPopulator` (Frontier) is the counted alternative. Each entry set has `params` with `prob`, `min`, `max`, and `canBeAirSealed`. It rolls `prob` for the set, picks a uniform count between `min` and `max`, and for each one tries up to ten random tiles, rejecting air-blocked tiles unless `canBeAirSealed` is set, and removing each chosen tile from the pool so entries do not stack. Running out of candidate tiles ends that set early. This is how gas deposits get placed inside solid rock.

## The size ladders

Sizes are abstract prototypes carrying only a `BlobFloorPlanBuilder`, multi-inherited alongside a material prototype. `NFAsteroidDebrisGigantic`, for example, is `parent: [NFBaseAsteroidDebris, NFBaseAsteroidGas, NFBaseAsteroidGigantic]`.

| Asteroid rung | `floorPlacements` | `radius` | Gas |
|---|---|---|---|
| Small | 16 | 6 | no |
| Medium | 24 | 8 | no |
| Large | 36 | 10 | no |
| Extra Large | 52 | 12 | no |
| Huge | 72 | 16 | no |
| Extra Huge | 96 | 18 | no |
| Enormous | 124 | 20 | yes |
| Extra Enormous | 156 | 22 | yes |
| Massive | 192 | 24 | yes |
| Extra Massive | 232 | 24 | yes |
| Gigantic | 276 | 26 | yes |
| Extra Gigantic | 324 | 28 | yes |

| Wreck rung | `floorPlacements` | `radius` |
|---|---|---|
| Small | 52 | 12 |
| Medium | 72 | 14 |
| Large | 96 | 16 |
| Extra Large | 124 | 18 |
| Huge | 156 | 20 |
| Extra Huge | 192 | 22 |
| Enormous | 232 | 24 |

The Monolith-added `RandomMetadata` on the size prototypes is what gives rocks their four-hex-and-a-discoverer names.

## Materials

Eight families, each an abstract prototype supplying a tileset, a populator table, and an IFF colour. All twelve size rungs exist for each family, so the tree holds well over a hundred concrete debris prototypes.

| Family | Tile | IFF colour | Gas parent |
|---|---|---|---|
| `NFBaseAsteroidDebris` | `FloorAsteroidSand` | `#d67e27` | `NFBaseAsteroidGas` |
| `NFBaseAsteroidRockDebris` | `FloorAsteroidSand` | `#BF8C5C` | `NFBaseAsteroidRockGas` |
| `NFBaseAsteroidIceDebris` | `FloorIce` | `#d6fffc` | `NFBaseAsteroidIceGas` |
| `NFBaseAsteroidAndesiteDebris` | `FloorCaveDrought` | `#95c280` | `NFBaseAsteroidAndesiteGas` |
| `NFBaseAsteroidBasaltDebris` | `FloorBasalt` | `#b5b5b5` | `NFBaseAsteroidBasaltGas` |
| `NFBaseAsteroidSandDebris` | `FloorLowDesert` | `#cad17b` | `NFBaseAsteroidSandGas` |
| `NFBaseAsteroidChromiteDebris` | `FloorChromite` | `#8178cc` | `NFBaseAsteroidChromiteGas` |
| `NFBaseAsteroidScrapDebris` | `Lattice` | `#fcdec7` | none |

Each family's populator table is the same three-entry shape in one `orGroup: rock`: a soft mineral wall at high weight, a hard mineral wall at low weight, and a room marker at `prob: 0.0002`. Scrap is the exception, using `NFScrapMineralSoft` and `WallSolidRust` with no room marker.

Gas deposits are gated twice. The gas parents are only attached from Enormous upward, and scrap never gets one at all. Each gas parent is a `RandomEntityPopulator` set with `prob: 0.4`, `min: 2`, `max: 6`, `canBeAirSealed: true`, choosing between five deposit sizes in one `orGroup: deposit`. The five-size deposit table is a Triad edit, marked `#Triad Change start` in the file.

The room markers (`NFAsteroidRoomMarker` and its per-material siblings) carry `RoomFill`, which is handled by the dungeon generator: see [World Generation Dungeons](World-Generation-Dungeons).

## What every debris grid carries

`NFBaseDebris` is the shared root and explains most of the behaviour a player sees:

- `OwnedDebris` and `LocalityLoader` for the placement and populate cycle
- `GCAbleObject` on the `SpaceDebris` queue
- `MapGrid` and `LinkedLifecycleGridParent`
- `ProtectedGrid` with `preventArtifactTriggers`, and `PreventPilot`
- `IFF` with `HideLabel, HideLabelAlways, AlwaysShowColor`
- `ClaimableGrid` and `DetectedAtRangeMultiplier` with `visualBias: 1024`, both Monolith additions

## Where the code lives

| Concern | Path |
|---|---|
| Biome selection | `Content.Server/Worldgen/Systems/Biomes/BiomeSelectionSystem.cs` |
| Biome prototype | `Content.Server/Worldgen/Prototypes/BiomePrototype.cs` |
| Placement pipeline and simple selector | `Content.Server/Worldgen/Systems/Debris/DebrisFeaturePlacerSystem.cs` |
| Noise-driven selector | `Content.Server/Worldgen/Systems/Debris/NoiseDrivenDebrisSelectorSystem.cs` |
| Poisson sampling | `Content.Server/Worldgen/Tools/PoissonDiskSampler.cs` |
| Spawn table cache | `Content.Server/Worldgen/Tools/EntitySpawnCollectionCache.cs` |
| Noise carver | `Content.Server/Worldgen/Systems/Carvers/NoiseRangeCarverSystem.cs` |
| Distance carver | `Content.Server/_NF/Worldgen/Systems/Carvers/DistanceProbabilityFilterSystem.cs` |
| Floor plan builder | `Content.Server/Worldgen/Systems/Debris/BlobFloorPlanBuilderSystem.cs` |
| Per-tile populator | `Content.Server/Worldgen/Systems/Debris/SimpleFloorPlanPopulatorSystem.cs` |
| Counted populator | `Content.Server/_NF/Worldgen/Systems/Debris/RandomEntityPopulatorSystem.cs` |
| Biome definitions | `Resources/Prototypes/_NF/World/Biomes/basic.yml`, `Resources/Prototypes/_Mono/Entities/World/Biome/basic.yml` |
| Noise channels | `Resources/Prototypes/World/noise_channels.yml` |
| Asteroid prototypes | `Resources/Prototypes/_NF/Entities/World/Debris/asteroids.yml` |
| Wreck prototypes | `Resources/Prototypes/_NF/Entities/World/Debris/wrecks.yml` |
| Debris root prototype | `Resources/Prototypes/_NF/Entities/World/Debris/base_debris.yml` |
| Drone spawner debris | `Resources/Prototypes/_Mono/Entities/World/Debris/drone.yml` |
