**Status:** committed
**Verified:** 2026-08-08 against `origin/main` @ `ec7d1b0`
**Scope:** How the sector gets its contents and why the system is shaped this way. Ship spawning, shipyard, salvage expeditions, and planet biomes are out of scope.

The sector is one map. Nothing in it is authored as a whole: a hand-made station grid is loaded at the origin, and everything else is placed by four independent producers that never talk to each other. This page explains what those producers are, when each one runs, and why the split exists. The field-by-field detail lives on the reference pages linked from each section.

## The map, and the five things on it

At round start the game ticker loads the default map from the `game.map` cvar. On Triad that is `Venmar` (`Resources/Prototypes/_Triad/Outpost/venmar_station.yml`), which puts Venmar Station at the origin. Everything else arrives from one of these:

| Producer | When it runs | What it makes | Lifetime |
|---|---|---|---|
| Chunk substrate | Continuously, as loaders move | Chunk entities, which own everything else | Unloaded when nobody is near |
| Debris fields | On chunk load | Asteroids, wrecks, drone spawners | Garbage collected on chunk unload |
| Points of interest | Once, at round start | Fixed station grids at fixed distance bands | The whole round |
| Bluespace events | On a scheduler, mid round | Temporary grids and procedural dungeons | Deleted when the event ends |
| Dungeon generator | On demand, from the two above | Tiles, ore, mobs, loot inside a grid | Whatever spawned it |

> **Important:** the producers do not coordinate. A point of interest does not know a debris field exists, and vice versa. Every anti-overlap guarantee in the system is a local check inside one producer, which is why they are all listed separately on [World Generation Debris](World-Generation-Debris) and [World Generation Points of Interest](World-Generation-Points-of-Interest) rather than in one place.

## Nothing exists until somebody looks at it

The world is not generated at round start. It is divided into 128 m chunks (`WorldGen.ChunkSize`), each of which is a real entity parented to the map, and a chunk only materialises its contents when a loader comes within range. Ship consoles carry `WorldLoader` with a radius; players carry an implicit two-chunk radius; a few odd things like the salvage radar and kinetic projectiles carry `ChunkLoader`.

The reason is cost. The banded region alone runs to 18 km, which at 128 m chunks is on the order of 60,000 chunks, and a single Gigantic asteroid is 276 floor tiles (`floorPlacements`) with a wall entity on most of them. Simulating that eagerly is not affordable, so the substrate trades storage for recomputation: a chunk's contents are decided by noise functions of its position, so the same chunk regenerates the same way every time it is loaded and nothing has to be kept between visits.

That trade is the single most load-bearing decision in the system, and it explains most of the oddities downstream. Debris cannot be permanent, because the chunk that owns it will unload. Points of interest cannot be debris, because they have to survive the round. The two categories are separate producers because they have opposite lifetimes, not because they make different-looking things.

Details: [World Generation Chunk Loading](World-Generation-Chunk-Loading).

## Distance is the difficulty dial

Every producer reads the same input: distance from the map origin. Nothing else varies across the sector.

- Debris fields pick a biome by the distance band the chunk centre falls into (`distanceRange` on `spaceBiome`), and each band names its own asteroid size table, wreck table, and density channel.
- Points of interest roll a position between `minimumDistance` and `maximumDistance`, so a POI is pinned to a ring rather than a point.
- Bluespace events do the same, with `minimumDistance` and `maximumDistance` on the spawn group.

The result is a set of concentric rings that get bigger, rarer, and more hostile outward: small rocks and light wrecks inside 5 km, the material variety and the large size rungs from 5 km to 9.5 km, ice and long spacing to 18 km, and Monolith's drone-seeded outer bands past that. There is no biome noise in play on Triad: the `noiseRanges` mechanism exists on `spaceBiome` and every live biome leaves it empty, so band selection is purely radial.

> **Note:** distances in the debris system are measured to the centre of the chunk, and distances in the POI and event systems are measured to the grid's spawn offset. They are the same origin but not the same rounding, so a POI nominally "in" a band can sit a chunk outside it.

## Why the debris is disposable and the POIs are not

A debris grid is built from a prototype at spawn time by `BlobFloorPlanBuilder`, which grows a blob of floor tiles and then hands it to a populator that drops a wall entity on most of them. Nothing about that grid is saved. When the owning chunk unloads, every piece it owns goes into a garbage collection queue and is deleted a few at a time to keep the tick honest.

A point of interest is a hand-authored map file loaded from disk, usually paired with a `gameMap` prototype so it can be initialised as a real station with jobs, records, and a name. It is placed once and never collected.

This is also why mid-round content is a third category. A bluespace event needs a grid that is authored (or at least procedurally coherent), lives longer than a chunk visit, and still goes away. It gets that by spawning onto its own map, warping in with `TryFTLProximity`, and deleting itself when the game rule ends, with an appraisal paid into sector accounts on the way out.

Details: [World Generation Bluespace Events](World-Generation-Bluespace-Events).

## The fork stack, and who owns which layer

Four codebases contributed and their contributions are cleanly stratified, which matters when deciding where a change belongs.

| Layer | Owner | What it is |
|---|---|---|
| Chunks, noise, Poisson placement, blob builder, GC | Wizden | The substrate. Discontinued upstream, still load bearing here. |
| POI system, biome distance bands, asteroid and wreck ladders, materials, gas, carvers | Frontier | Almost all of the content, and the reason the sector reads as a sector. |
| Far rings past 18 km, drone spawners, chunk loader component, dynamic GC pacing, player load radius | Monolith | The outer sector and the tick-cost work. |
| Distance re-banding on POIs and events, gas deposit tables, event pacing | Triad | Mostly tuning on top, marked `// Triad:` and `# Triad`. |

Wizden's own `Default` worldgen config and its `AsteroidsStandard` and `AsteroidsFallback` biomes are still in the tree but are not reachable: `worldgen.worldgen_config` defaults to `NFDefault`, whose biome list does not include them.

> **Note:** `WorldControllerSystem` carries a maintainer note saying it no longer exists upstream, so `// Mono` markers were not required in it. Treat the whole `Content.Server/Worldgen/` tree as fork-owned code rather than upstream code you are patching.

## What this system does not do

Worth stating plainly, because each of these has been assumed at some point:

- There is no persistence. Debris regenerates from noise, and a rock a player mined out returns intact once the chunk cycles.
- There is no global budget. Nothing counts how many asteroids or grids exist sector-wide; density is a purely local function of position.
- There is no exclusion between producers. A bluespace event can arrive on top of a debris field, and only the event's own `TryFTLProximity` search keeps it from landing inside a rock.
- Sensors do not create anything. What a radar console paints and what the world contains are unrelated in the shipped system.

## Where the code lives

| Concern | Path |
|---|---|
| Chunk constants and coordinate maths | `Content.Server/Worldgen/WorldGen.cs` |
| Chunk lifecycle and loaders | `Content.Server/Worldgen/Systems/WorldControllerSystem.cs` |
| Config application at round start | `Content.Server/Worldgen/Systems/WorldgenConfigSystem.cs` |
| Biome selection | `Content.Server/Worldgen/Systems/Biomes/BiomeSelectionSystem.cs` |
| Debris placement | `Content.Server/Worldgen/Systems/Debris/DebrisFeaturePlacerSystem.cs` |
| Point of interest placement | `Content.Server/_NF/GameRule/PointOfInterestSystem.cs` |
| Round-start POI sorting | `Content.Server/_NF/GameRule/NfAdventureRuleSystem.cs` |
| Bluespace event grids and dungeons | `Content.Server/_NF/StationEvents/Events/BluespaceErrorRule.cs` |
| Dungeon job runner | `Content.Server/Procedural/DungeonJob/DungeonJob.cs` |
| Worldgen cvars | `Content.Shared/CCVar/CCVars.Worldgen.cs`, `Content.Shared/_NF/CCVar/NFCCVars.cs` |
| Active preset | `Resources/Prototypes/_Triad/game_presets.yml` |
