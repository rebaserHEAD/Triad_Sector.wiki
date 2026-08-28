**Status:** discussion
**Verified:** 2026-08-28 against `origin/main` @ `87d5e014`
**Scope:** a material ladder for the heat exchanger (radiator) tile: recipes, the four knobs each rung changes, and the supply chains behind them. The glow ladder, the contact hazard, and the body thermal model stay as they are. The generator this feeds is [TEG Thermal Model Design](TEG-Thermal-Model-Design).

Today every radiator is the same 2 steel tile with one set of numbers. We want a ladder of four materials, each rung changing a different physical property, so that choosing a radiator reads as engineering rather than picking a bigger number. The ladder exists to make the hot cold loop of the redesigned TEG buildable at ship scale.

## The idea

Keep one radiator entity model and vary four DataFields per material: emissive area (`radiationCoefficient`), fin-to-fin spreading (`bodyLinkConductance`), gas-to-fin coupling (`pipeConductance`), and the temperature at which the tile starts taking damage. Copper widens the fins, lithium heat pipes make a long array behave as one sheet, and diamond does both with a higher ceiling. Every material already exists as a stack in the tree, so the ladder is prototypes plus one small code change.

## Why

The radiator body radiates on a fourth-power law toward 2.7 K (`Atmospherics.TCMB`) in vacuum, `power = alpha * (tileLoss / 293.15^4) * dT^4`, with `alpha` 140 (`radiationCoefficient`) and `tileLoss` 30 (`atmos.superconduction_tile_loss`). That is 4.2 kW per tile at 293 K and it climbs steeply:

| Body temperature | Shed per steel tile |
|---|---|
| 200 K | 0.9 kW |
| 300 K | 4.2 kW |
| 600 K | 72 kW |
| 900 K | 370 kW |
| 1,000 K | 560 kW |
| 1,500 K | 2.9 MW |

Two consequences drive the design. First, a radiator field only performs hot, so a TEG cold loop wants to run at 600-900 K, not cold; the reasoning and the whole-plant numbers are on [TEG Thermal Model Design](TEG-Thermal-Model-Design). Second, in that band the material's melting point is not the limit, because the cold loop can never be hotter than the TEG's own hot face. What limits a large array is how much emitting area a tile carries and whether heat reaches the far tiles.

Spreading is the weak link today. At 800 W/K (`bodyLinkConductance`), passing 100 kW to the next tile needs a 125 K drop per tile, so a long steel chain runs hot at the feed and cold at the tail, and the tail radiates at a fraction of its rating. Real space radiators solve this with liquid-metal heat pipes, which is where the lithium rung comes from.

> **Note:** `alpha` is not a material property. It means "this tile glows like 140 exposed floor tiles" and reuses the engine's space-tile heat-loss constant. Back-solved, 140 is about 10 m² of black surface per tile, consistent with a heavily finned tile of oxidised steel at emissivity 0.9. The body's 2,500 J/K (`bodyHeatCapacity`) is about 5 kg of steel, roughly fifteen times lighter than that fin area implies; it was chosen for a one-second glow response and we keep it.

## Decisions

**D1, the four rungs. Locked as a direction, numbers open.**

| Tier | Recipe | Real basis | `radiationCoefficient` | `bodyLinkConductance` | `pipeConductance` | Damage ceiling |
|---|---|---|---|---|---|---|
| Steel (today) | 2 Steel | k 50 W/m K, emissivity 0.85 oxidised | 140 | 800 | 8,000 | 1,588 K |
| Copper-cored | 2 Steel + 2 Copper | copper fin core (k 400) carries about twice the fin area at the same fin efficiency | ~250 | ~6,000 | ~12,000 | ~1,300 K (copper melts at 1,358 K) |
| Lithium heat-pipe | 2 Steel + 1 Copper + 1 Lithium | sealed lithium heat pipes, the working fluid real 1,200-1,900 K space radiators use | ~250 | ~25,000 | ~15,000 | 1,588 K (steel shell; lithium boils at 1,615 K) |
| Diamond-film | 2 Steel + 1 Copper + 1 Diamond | CVD diamond skin, k about 2,000, the highest of any bulk solid; graphitises near 1,800 K in vacuum | ~450 | ~25,000 | ~20,000 | ~1,800 K |

At a 900 K cold loop a steel tile sheds about 370 kW and a diamond tile about 1.2 MW, so a 23 MW rejection field is roughly 60 well-fed steel tiles or 20 diamond tiles, and only the diamond array equalises end to end. Copper's lower ceiling is a real trade: the best spreader in the band the TEG uses, useless for burn-chamber exhaust.

**D2, the damage ceiling becomes per-component. Locked.** Overheat damage is gated on the White glow bucket today (`OverheatDamage` in `Content.Server/Atmos/EntitySystems/HeatExchangerSystem.cs`), so every material shares 1,588 K. Add an `overheatTemperature` DataField on `HeatExchangerComponent` and gate on it; the bucket ladder stays purely visual. About five lines.

**D3, prototype surface. Locked.** One entity variant per material for each of straight, bend, inline, and end-cap; a `GasBinary` construction node per variant; RPD entries in `Resources/Prototypes/_Triad/RPD/rpd.yml`; sprite recolours. Copper and lithium share the mining and smelting pipeline, so the two middle rungs cost one supply chain.

**D4, materials rejected from the ladder. Locked.** Gold has emissivity 0.02 and is an infrared mirror. Plastitanium's k is 22, worse than steel. Coal as a carbon-carbon precursor is physically the best answer (emissivity 0.95, k above 1,000, burns in atmosphere) but at 0.03 per unit it undercuts copper unless a lathe intermediate carries the cost, and that is new content; diamond fills the carbon slot with its rarity already in the tree. Plasteel only ever makes sense as a hot-side shell for a burn-chamber radiator, a different problem.

**Open:** the exact `alpha` and conductance values above are engineering estimates and will be tuned against the TEG's cold-loop target once that model exists. Whether the diamond rung needs an additional gate beyond material rarity is open.

## Supply chains

| Material | Source | Refining | Cost |
|---|---|---|---|
| Copper | `AsteroidRockCopper` and `WallRockCopper` veins in the salvage mineral spawners (`Resources/Prototypes/_NF/Entities/Markers/Spawners/Random/Salvage/minerals.yml`), 1-5 chunks per vein (`minOreYield`, `maxOreYield`); the laser drill emits `CopperOre15` stacks | `SheetCopper` at 100 ore per sheet, in the `OreSmelting` and `OreSmeltingKiln` packs on `OreProcessor` and `OreProcessorIndustrial` | 10 per sheet (`price` 0.1), not in any cargo catalog |
| Lithium | same pipeline, 1-3 chunks per vein | `SheetLithium` | 30 per sheet |
| Diamond | mining drop | none | 20 per unit, marked "extremely rare" in `Resources/Prototypes/Reagents/Materials/materials.yml` |

## Rejected

- **Making the fin stack the TEG's per-unit cap.** Rejected 2026-08-28 by arithmetic: a compact gas-to-solid exchanger at 1,000 m² per m³ and a few hundred W/m² K gives a one-tile core on the order of 100 kW/K, which times a 2,000 K gradient passes hundreds of megawatts. The exchanger is not the bottleneck; the cap belongs on the conversion stack, see [TEG Thermal Model Design](TEG-Thermal-Model-Design).
- **A cryogenic top tier.** Rejected by the fourth-power law: a 200 K radiator sheds 0.9 kW, so shedding a 10 MW TEG's waste at 200 K needs about 20,000 tiles. No material fixes that.
- **Raising the steel ceiling above 1,588 K for TEG use.** Not needed: the cold loop never exceeds the TEG hot face (1,300 K at the top tier), so headroom above that is unused in this loop.

## Verification status

- The radiation law, its coefficients, the bucket boundaries, the body model, the construction recipe, and every supply-chain fact were read from the code at the stamped ref.
- The per-tile shed table is arithmetic on that formula, not an in-game measurement.
- Every value in the D1 table for copper, lithium, and diamond is an engineering estimate from published material properties; none has been tuned or played.
- Nothing has been built.

## Open questions

- Can the existing radiator field shed 20-40 MW at ship scale at 600-900 K without simulation cost problems? Needs a scale test with `HeatExchangerSystem` under load.
- Does `GasThermoMachine` (the freezer) need a lift-proportional power cost before any of this matters? It is fixed-draw today, so a freezer bypasses the radiator economy entirely. Owned by the TEG page but it decides whether this ladder is decorative.
- Sprite work: recolours versus distinct fin geometry per tier.

## Upstream surface

`HeatExchangerComponent` and `HeatExchangerSystem` already carry the Triad body model and are marked; the ceiling field lands beside those marks. Radiator prototypes in `Resources/Prototypes/Entities/Structures/Piping/Atmospherics/binary.yml` and the `GasBinary` graph are upstream files that Wizden touches occasionally; the new variants go under `_Triad/` and reference the base prototypes, so a merge fights only the shared graph file. The material stacks are Mono's and change rarely.
