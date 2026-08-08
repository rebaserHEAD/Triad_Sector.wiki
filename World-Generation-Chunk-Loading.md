**Status:** committed
**Verified:** 2026-08-08 against `origin/main` @ `ec7d1b0`
**Scope:** The substrate every other worldgen producer sits on: config application, chunk entities, loaders, noise channels, and garbage collection. What gets placed inside a chunk is on [World Generation Debris](World-Generation-Debris).

## Turning worldgen on

Two cvars decide whether the system runs at all and which config it applies.

| Cvar | Default | Meaning |
|---|---|---|
| `worldgen.enabled` | `true` | If false, `WorldgenConfigSystem` returns without touching the map. Frontier flipped this from the upstream default. |
| `worldgen.worldgen_config` | `NFDefault` | The `worldgenConfig` prototype applied to the default map. Frontier repointed this from `Default`. |

`WorldgenConfigSystem` subscribes to `RoundStartingEvent`, resolves `GameTicker.DefaultMap`, indexes the configured prototype, and calls `Apply` on it. `Apply` walks the prototype's `components` registry, deep-copies each entry through the serialization manager, and adds it to the map entity. There is a `DebugTools.Assert` afterwards that the map ended up with `WorldController`.

The same thing can be done by hand with the admin command `applyworldgenconfig <mapId> <configId>`, gated on `AdminFlags.Mapping`. It takes exactly two arguments and validates that the map exists and the prototype resolves.

> **Important:** the config is applied to the *default* map only, and only at round start. A map created later (a bluespace event's staging map, an expedition map) never gets a `WorldController` and therefore never generates debris, which is why those producers build their contents themselves.

The shipped config is two components:

```yaml
- type: worldgenConfig
  id: NFDefault
  components:
    - type: WorldController
    - type: BiomeSelection
      biomes: [ NFAsteroidsNear, NFAsteroidsMid, NFAsteroidsFar,
                MonoWorldgenVeryFarT1, MonoWorldgenVeryFarT2Inner,
                MonoWorldgenVeryFarT2Middle, MonoWorldgenVeryFarT2Far ]
```

Wizden's `Default` config and its `Failsafe`, `AsteroidsFallback`, and `AsteroidsStandard` biomes are still in `Resources/Prototypes/World/` but are unreachable while the cvar points at `NFDefault`.

## Chunks

A chunk is 128 m square (`WorldGen.ChunkSize`) and is a real entity, not a data structure. `WorldGen` holds the coordinate conversions: `WorldToChunkCoords` divides and floors, `ChunkToWorldCoords` multiplies, and `ChunkToWorldCoordsCentered` adds half a chunk so distance checks measure to the middle of the tile.

`WorldControllerComponent` on the map holds the index.

| Field | Default | Meaning |
|---|---|---|
| `chunkProto` | `WorldChunk` | The entity prototype spawned per chunk |
| `chunks` | empty | `Vector2i` to `EntityUid` index of every chunk that has been created |

The `WorldChunk` prototype (`Resources/Prototypes/Entities/World/chunk.yml`) inherits `MarkerBase`, carries `WorldChunk`, and draws a blue cross from `Markers/cross.rsi` so chunks are visible with markers on. `WorldChunkComponent` stores the chunk's `coordinates` and its owning `map`. Chunk entities are named `Chunk X/Y` when created.

Two states matter and they are different components. Having `WorldChunk` means the chunk exists in the index. Having `LoadedChunkComponent` as well means at least one loader is currently in range, and that component carries the `Loaders` list.

## Loaders

`WorldControllerSystem.Update` runs on a one second accumulator (`_updateInterval`), not every tick. Each pass rebuilds the desired set of loaded chunks from scratch, from three sources:

| Source | Radius | Notes |
|---|---|---|
| `WorldLoader` component | `radius` in metres, converted to `ceil(radius / 128) + 1` chunks | Skipped entirely if `disabled` is true |
| Mind containers | `PlayerLoadRadius`, a hard-coded 2 chunks | Ghosts are excluded; anything else with a mind qualifies |
| `ChunkLoader` component | `loadingDistance` in metres, same conversion | If `requirePower` is set, an unpowered `ApcPowerReceiver` skips it |

Loader positions are led by velocity: the loader's world position plus its map linear velocity times the update interval, so a fast ship loads chunks slightly ahead of itself rather than arriving in unloaded space.

Shipped `WorldLoader` radii, all on consoles rather than on hulls:

| Prototype | `radius` |
|---|---|
| `BaseComputerShuttle` and its children | 700 m |
| `ComputerShuttleSyndie` | 1536 m |
| `ComputerGunneryConsole`, `ComputerTabletopGunneryConsole` | 384 m |
| `DroneController`, `ComputerDroneControl` and its station variant | 256 m |
| `BaseComputerTraffic` and the outpost traffic consoles | `disabled: true` |

Shipped `ChunkLoader` users are `MachineSalvageRadar` (80 m, `requirePower: true`), `GrapplingHook` (32 m), and the kinetic shuttle projectiles (16 m).

> **Note:** the radius conversion adds one chunk, and `GridPointsNearEnumerator` walks a disc rather than a square (`x*x + y*y <= r*r`). A 700 m console therefore loads `ceil(700/128) + 1 = 7` chunks of radius, a disc about 1.9 km across holding roughly 150 chunks. The conversion, not the metre value on the prototype, is where the load footprint actually gets decided.

Chunks that were loaded and are no longer in the desired set get `LoadedChunkComponent` removed with `RemCompDeferred`. Chunks in the set that do not exist yet are created on the spot, and their `Loaders` list is written every pass.

## Chunk lifecycle events

Three by-ref events carry the whole chunk contract. Everything downstream, debris included, hangs off these.

| Event | Raised when | Targets |
|---|---|---|
| `WorldChunkAddedEvent` | A chunk entity is first created and indexed. It is not loaded yet. | The map, broadcast |
| `WorldChunkLoadedEvent` | `LoadedChunkComponent` starts up on a chunk | The map and the chunk, broadcast |
| `WorldChunkUnloadedEvent` | `LoadedChunkComponent` shuts down, or the chunk itself is deleted while loaded | The map and the chunk |

Biome selection listens to `Added`, so a chunk's component set is decided once, at creation, and survives every later load and unload. Debris placement listens to `Loaded` and `Unloaded`, so contents cycle. That split is deliberate and is what makes a chunk regenerate identically.

Chunk load and unload debug logging is gated behind `hardlight.world.debug_chunk_logs` (default `false`), which reports counts and load time in milliseconds.

## Local loading inside a grid

Chunk loading gets a grid into the world. `LocalityLoaderSystem` handles the second stage, waking a grid's contents only once somebody is genuinely close.

`LocalityLoaderComponent` has one field, `loadingDistance`, defaulting to 32 m. Every tick the system walks entities that still carry it, checks the nine chunks around the entity, and for each loader registered on any of those chunks compares squared distance. If a loader is within range, it raises `LocalStructureLoadedEvent` on the entity and removes the component. There is no unloading counterpart: this fires once and is gone.

Two overrides matter. If the entity is not on a map with a `WorldController` at all, the event fires immediately. If the loader itself carries `ChunkLoader`, that component's `loadingDistance` is used instead of the loadable entity's own, so a salvage radar decides its own reach.

`LocalStructureLoadedEvent` is what `SimpleFloorPlanPopulator` and `RandomEntityPopulator` listen to, which is why an asteroid's rock walls and gas deposits do not exist until a ship is nearly on top of it.

## Noise channels

All positional variation in the system comes from `noiseChannel` prototypes evaluated through `NoiseIndexSystem`.

`NoiseIndexSystem.Get` ensures a `NoiseIndexComponent` on the holder (usually a chunk or the map), and on first request for a channel builds a `NoiseGenerator` from the prototype with a seed from `_random.Next()`, caching it on the component.

> **Important:** the seed comes from the shared random source at first evaluation, not from a stored world seed. Noise is stable for the life of the holder entity, and not reproducible across rounds or across holders. There is no "sector seed" to write down.

`NoiseGenerator.Evaluate` applies its transforms in a fixed order, and the order is easy to get wrong when tuning:

1. Multiply input coordinates by `inputMultiplier`.
2. Apply `noiseCoordinateProcess` if set.
3. Sample FastNoise with `noiseType`, `fractalType`, and a fractal lacunarity of `fractalLacunarityByPi` times pi.
4. If `remapTo0Through1`, map from (-1, 1) to (0, 1).
5. For each entry in `clippingRanges`, if the value falls strictly inside, replace it with `clippedValue` and stop checking.
6. Apply `noisePostProcess` if set.
7. Multiply by `outputMultiplier`.
8. Add `minimum`.

So `minimum` is a floor added last, not a clamp, and `clippedValue` is scaled by `outputMultiplier` like any other value. Channels are inheriting prototypes, and every field above lives on a `NoiseChannelConfig` base class that `NoiseChannelPrototype` derives from.

> **Note:** on `origin/main` that base is not itself marked `[DataDefinition]`. The branch `fix/prod-error-sweep-2` adds the attribute with a `// Triad:` marker citing engine 286 analyzer `RA0057`, on the grounds that a derived type being a prototype does not make its base a data definition. Treat the attribute as pending rather than shipped until that branch merges.

Shipped channels:

| Channel | Purpose | Shape |
|---|---|---|
| `Density` | Debris spacing for every live biome except the far rings | Perlin, remapped, `inputMultiplier: 3`, `outputMultiplier: 5000`, `minimum: 0.25`, clips (0.4, 0.6) to `15.258` |
| `DensityRare` | Monolith far rings | As `Density` with `clippedValue: 25` |
| `DensityVeryRare` | The outermost unbounded ring | As `Density` with `clippedValue: 30` and `outputMultiplier: 7500` |
| `DensityUnclipped` | Wizden's `AsteroidsStandard` only, unreachable on Triad | `inputMultiplier: 60`, `outputMultiplier: 50`, `minimum: 45` |
| `Wreck` | Per-point wreck probability | Clips (0.0, 0.4) to zero, `inputMultiplier: 16`, `outputMultiplier: 0.35` |
| `WreckRare` | Far-ring wreck probability | `outputMultiplier: 0`, `minimum: 0.2`, so it evaluates to a flat 0.2 everywhere |
| `Carver` | Cuts points out of the debris field | Remapped, `inputMultiplier: 500`, no output scaling |
| `Temperature` | Declared, no consumer in the tree | Remapped, `inputMultiplier: 6` |

## Garbage collection

Deleting a chunk's worth of grids in one tick is a stall, so debris goes through `GCQueueSystem` instead of straight deletion.

An entity opts in by carrying `GCAbleObject` with a `queue` naming a `gcQueue` prototype. `TryGCEntity` falls back to a plain `QueueDel` for anything without the component, and also for anything arriving at a queue that is already past its `depth`.

`gcQueue` fields:

| Field | Meaning |
|---|---|
| `depth` | Hard cap. Past this, new arrivals are deleted immediately instead of queued. |
| `minDepthToProcess` | The queue idles below this length, so churn near the threshold costs nothing. |
| `timeDeletePerObject` | Monolith addition. Milliseconds of budget granted per object over `minDepthToProcess`, so a deep backlog drains faster than a shallow one. |
| `trySkipQueue` | Raises `TryGCImmediately` on the entity to let it opt out of queueing. |

The only shipped queue is `SpaceDebris` (`Resources/Prototypes/GC/world.yml`): `depth: 150`, `minDepthToProcess: 25`, `trySkipQueue` commented out by Monolith. `NFBaseDebris` carries `GCAbleObject` pointing at it.

Per tick, `GCQueueSystem` shuffles the queue list (so no queue starves), and works each queue until either its own dynamic budget or the global `entgc.maximum_time_ms` (default 10, raised from upstream 5) runs out. Before each deletion it raises `TryCancelGC` on the entity, and `DebrisFeaturePlacerSystem` cancels if the owning chunk is loaded again, which is how a player turning around mid-flight keeps the rocks they were just looking at.

## Where the code lives

| Concern | Path |
|---|---|
| Chunk size and coordinate maths | `Content.Server/Worldgen/WorldGen.cs` |
| Chunk creation, loaders, lifecycle events | `Content.Server/Worldgen/Systems/WorldControllerSystem.cs` |
| Chunk enumeration helper | `Content.Server/Worldgen/GridPointsNearEnumerator.cs` |
| Shared helpers for worldgen systems | `Content.Server/Worldgen/Systems/BaseWorldSystem.cs` |
| Config application and admin command | `Content.Server/Worldgen/Systems/WorldgenConfigSystem.cs` |
| Config prototype | `Content.Server/Worldgen/Prototypes/WorldgenConfigPrototype.cs` |
| Noise channel prototype and generator | `Content.Server/Worldgen/Prototypes/NoiseChannelPrototype.cs` |
| Noise index | `Content.Server/Worldgen/Systems/NoiseIndexSystem.cs` |
| Local loading | `Content.Server/Worldgen/Systems/LocalityLoaderSystem.cs` |
| Chunk loader component | `Content.Server/_Mono/Worldgen/Components/ChunkLoaderComponent.cs` |
| Garbage collection | `Content.Server/Worldgen/Systems/GC/GCQueueSystem.cs`, `Content.Server/Worldgen/Prototypes/GCQueuePrototype.cs` |
| Chunk components | `Content.Server/Worldgen/Components/` |
| Configs and channels | `Resources/Prototypes/World/`, `Resources/Prototypes/_NF/World/`, `Resources/Prototypes/_Mono/Entities/World/Biome/basic.yml` |
| GC queue | `Resources/Prototypes/GC/world.yml` |
