**Status:** discussion
**Verified:** 2026-08-28 against `origin/main` @ `87d5e014`, with Wizden numbers from `wizden/master` fetched the same day
**Scope:** replacing the thermo-electric generator's per-tick maths with a model that has device state, a per-unit ceiling, and honest energy books, while keeping the three-tile footprint, the node group, the circulators, the maps, and the flatpacks. Radiator tiers are on [Radiator Material Tiers Design](Radiator-Material-Tiers-Design). Freezer power modelling is named as a dependency here but not designed.

Players are running single TEGs at low hundreds of megawatts. We want an optimal single core to cap near 10 MW, with lazy setups well below that, and we want the cap to fall out of the machine rather than be a number pinned on top.

## The idea

Give the generator core two thermal masses, a hot face and a cold face, with finite conductance from each circulator's gas to its face, a conductance `K` through the conversion stack between them, a Carnot-bounded efficiency, and a material temperature ceiling `Tmax`. Nameplate becomes `eta(Tmax, Tc) * K * (Tmax - Tc)`, a design constant we choose, and ramp-up, load following, low-gradient rolloff, and the ceiling all emerge from the state instead of being patched in. The three tiles, `TegNodeGroup`, both circulator nodes, and every prototype id stay exactly as they are.

## Why

The current `TegSystem.GeneratorUpdate` has no device state. Each atmos tick it removes a slug of gas from each circulator's inlet net, computes the energy released if the two slugs equalised temperature, takes a fraction of it as electricity, and merges the slugs into the outlets. Four consequences:

- **Power scales with flow forever.** The effectiveness curve, `tanh(dT / 700)`, is in temperature only; there is no term in flow, so twice the moles per tick is twice the power with no saturation. Nothing on the machine caps output; only pump throughput and gas supply do. This is the whole reason one tile reaches hundreds of megawatts.
- **The books mint energy twice.** The cold slug gains `transfer * (1 - thermalEfficiency)` on top of full electrical output, so 135 J leave for every 100 J drawn from the hot side, and the multiplier uses the raw constant rather than the clamped efficiency. The `rampFactor` (1.05) then offers 5% more supply than was generated, which the class remarks acknowledge.
- **Ramping is faked.** `rampPosition`, `rampFactor`, and `rampMinimum` (5,000 W) exist because there is no thermal mass to lag.
- **Hotter is monotonically better.** No material envelope, so a 10,000 K burn is simply more output.

Our tuning is the bare C# defaults, `thermalEfficiency` 0.65 and `powerFactor` 1, which is Wizden as of our fork point. Wizden has since overridden both on the `TegCenter` prototype: 0.1 in [wiz#37728](https://github.com/space-wizards/space-station-14/pull/37728) (2025-05-26), then `powerFactor` 1.75 in [wiz#42421](https://github.com/space-wizards/space-station-14/pull/42421) and 2 in [wiz#43281](https://github.com/space-wizards/space-station-14/pull/43281). Per pass we extract up to 0.65 of the available energy against their 0.2, about 3.25 times their output for the same gas. No fork in our chain ever touched a TEG number; the drift is upstream moving away. Their nerf targets station engineering with infinite gas miners; on a ship fork the TEG is a 30,000 credit cargo crate (`CrateTeg`) with real gas logistics, so we are not adopting their numbers, we are replacing the model.

## How the machine works today, for calibration

Steady-state output reduces to a counterflow heat-exchanger form: `P = N * dT * Ra * Rb / (Ra + Rb)`, where `R` is molar flow times molar heat capacity (W/K) on each side and `N = min(0.65, 1 - Tc / Th) * tanh(dT / 700)`. The atmos interval (`atmos.tickrate`, 15 TPS) cancels. Pipe volume never enters the thermal maths; it only sets where the inlet and outlet pressures equilibrate, and flow stops entirely when the inlet net is not above the outlet net (`GetCirculatorAirTransfer`).

At a 2,400 K hot side and 300 K cold side (`N` 0.647), each side needs a capacity rate of `P / 680 W/K`:

| Target | Per side (W/K) | Plasma (200 J/mol K) | Frezon (600) | Nitrogen (30) | Burn floor (plasma, 160 kJ/mol) | Cold-loop load (35% mint) |
|---|---|---|---|---|---|---|
| 250 kW | 368 | 1.8 mol/s | 0.6 mol/s | 12 mol/s | 1.6 mol/s | 88 kW |
| 1 MW | 1,470 | 7.4 mol/s | 2.5 mol/s | 49 mol/s | 6.25 mol/s | 350 kW |
| 2 MW | 2,940 | 14.7 mol/s | 4.9 mol/s | 98 mol/s | 12.5 mol/s | 700 kW |

Single-digit mol/s of plasma-grade gas per side is a megawatt. That is the number to keep in mind when reading the redesign's targets.

## Decisions

**D1, device state and the per-tick order. Locked.**

1. Circulators move gas exactly as today; the pressure-driven, one-way transfer is honest and keeps the atmos puzzle.
2. Slug to face, effectiveness form: `eps = 1 - exp(-UA / (n * Cm))`, `Q = eps * n * Cm * (Tgas - Tface) * dt`. Unconditionally stable at 15 TPS and gives flow diminishing returns.
3. Core conduction `Qcore = K * (Th - Tc) * dt`, capped so it cannot overshoot equalisation.
4. Conversion `eta = (1 - Tc / Th) * (sqrt(1 + ZT) - 1) / (sqrt(1 + ZT) + Tc / Th)`, with `ZT` rolling off below about 200 K, because real thermoelectrics go inert there (`ZT` carries an explicit factor of `T`). The `tanh` term goes away; small gradients give small Carnot and small `Qcore` on their own.
5. Offer `MaxSupply = eta * Qcore / dt`. Whatever the grid did not draw last tick becomes heat to the cold face: an open-circuit thermoelectric is a heat pipe. Strict conservation, no ramp state, no minted 5%.
6. Faces integrate by their heat capacity `C`. Above `Tmax` the stack degrades (`UA` or `K` falls per tick over the limit), repairable through the existing `Repairable` path.

**D2, a governor on hot-side intake. Locked.** The hot gas can be 3,000 K; the face must sit below `Tmax`. At the top-tier `UA` a 3,000 K feed dumps about 10 MW into a 250 kJ/K face and climbs 40 K/s, so without a throttle players slag cores in seconds. The circulator limits intake to hold `Tmax` minus a margin. The player-side alternative (a volume pump) stays available but the device protects itself.

**D3, calibration targets. Direction locked, values open.**

| Knob | Real-materials reference (~120 kW) | 10 MW top tier |
|---|---|---|
| `Tmax` | 900 K (skutterudite, half-Heusler) | 1,300 K (segmented, silicon-germanium outer stage) |
| `ZT` | ~1.2 (10% at 900 K / 300 K) | ~2.5 (30% at 1,300 K / 200 K) |
| `K` | ~2 kW/K | ~30 kW/K |
| `UA` hot | ~5 kW/K | ~25 kW/K |
| `UA` cold | ~5 kW/K | ~60 kW/K |
| `C` face | ~250 kJ/K (about 2 minutes to warm) | ~1 MJ/K (about 30 seconds) |

The real-materials column is what a serious present-day Seebeck stack filling one tile would do: about 15 m² of module area in a plate exchanger, 9,000-10,000 40 mm modules, 50 kW with commercial bismuth telluride, 120-150 kW with skutterudite, 250-300 kW with segmented legs. Ten megawatts from one tile is about 70 W/cm², 35-70 times today's best, so at the top tier the power density is the granted fiction and the physics shape is what we keep.

Output against cold-loop quality at the top tier:

| Cold face | `eta` | Output |
|---|---|---|
| 200 K, frezon and freezer | ~30% | ~10 MW |
| 400 K, plasma coolant and radiators | ~20% | ~5.5 MW |
| 600 K, starved water-vapour vent | ~12% | ~2.5 MW |
| no cold loop | 0 | 0 |

**D4, the cold loop runs hot. Locked.** Radiators shed on a fourth-power law (numbers on [Radiator Material Tiers Design](Radiator-Material-Tiers-Design)). Solving the whole plant for 10 MW electrical:

| Cold face | `eta` | Burn | Rejected | Steel radiators needed |
|---|---|---|---|---|
| 200 K | 36% | 28 MW | 17.5 MW | ~20,000 |
| 300 K | 32% | 31 MW | 21 MW | ~5,100 |
| 600 K | 20% | 50 MW | 40 MW | ~550 |
| 900 K | 10% | 95 MW | 85 MW | ~230 |
| 1,000 K | 8% | 120 MW | 110 MW | ~215 |

Radiator count bottoms out near a cold face of 0.75 times the hot face, the textbook optimum for a radiator-limited heat engine; fuel pushes the other way. The playable sweet spot is 600-900 K: a few hundred tiles glowing orange, the core at 10-20%, most of the burn leaving as light. Colder is not better, and "insane gradients" buy efficiency on the cold side only down to the `ZT` floor.

**D5, the merge seam. Locked.** New system and component under `Content.Server/_Triad/`, reusing `TegNodeGroup`, `TegNodeGenerator`, and `TegNodeCirculator` untouched. On `TegCenter`, comment out `TegGenerator` with a `// Triad:` marker and add ours. Upstream `TegSystem` stays compiled and idle. Prototype ids unchanged, so the 19 maps that place a TEG and the Mono flatpacks need nothing. Wizden has touched `teg.yml` three times in a year for balance; this seam keeps every one of those merges off our file.

**D6, a conservation test. Locked.** An integration test asserting that gas enthalpy plus electrical output is constant across many ticks. It would have caught the 35% mint on the day it was written.

**Open:** face heat capacities (response feel), the degradation rate above `Tmax`, whether idle heat to the cold face (step 5) needs an idle bypass so a lit TEG at zero draw does not read as punishing, and whether tiers map to machine parts or research.

## Rejected

- **Adopting Wizden's `thermalEfficiency` 0.1 and `powerFactor` 2.** Rejected: it cuts output about 3.25 times and changes nothing structural; flow still scales unboundedly, so it moves the hundreds-of-megawatts problem, it does not remove it.
- **Closing the 35% mint on the current code and stopping there.** Rejected as a standalone change: at constant output the hot loop must then supply 1.54 times the power (electricity is 0.65 of heat drawn) and the cold loop reject 0.54 times instead of 0.35, a hidden 54% fuel nerf with none of the model's benefits.
- **A flow-effectiveness curve as the per-unit cap.** Rejected by arithmetic on the exchanger: a compact one-tile fin stack passes hundreds of megawatts at burn gradients, so an area cap would sit far above where play happens. The cap belongs on `K` and `Tmax`.
- **Cryogenic cold loops as the skill ceiling.** Rejected by the radiator law (20,000 tiles at 200 K) and by the second law: refrigerating the sink below the radiator temperature costs at least as much power as it gains. Only an infinite-COP freezer makes it look good, which is the dependency below.
- **Self-powering the core.** Wizden tried it in [wiz#29072](https://github.com/space-wizards/space-station-14/pull/29072) and reverted in [wiz#29434](https://github.com/space-wizards/space-station-14/pull/29434). The 1 kW APC dependency (`powerLoad` on `ApcPowerReceiver`) stays.

## Verification status

- Everything about the current code (the per-tick maths, both mints, the ramp, the node-group topology, the devnet consumer, the crate, the map count) was read at the stamped ref. The Wizden values were diffed against `wizden/master` and each attributed to its pull request.
- The sizing table and the whole-plant tables are arithmetic on the code's formula and on published material properties. None is an in-game measurement.
- The "hundreds of megawatts" figure is a player report, not a server metric.
- Nothing has been built. No conservation test exists yet.

## Open questions

- `GasThermoMachine` is a fixed-draw temperature setter today. Without a lift-proportional cost (ideal COP is `Tc / (Th - Tc)`) or a hard cooling cap well below TEG-scale rejection, a freezer bypasses the radiator economy and D4 is decorative. This is part of the TEG work, not a follow-up.
- Can the radiator field shed 20-40 MW at ship scale? A scale test of `HeatExchangerSystem` under load.
- Gas miner output against a burn of about 200 mol/s at the top tier.
- What consumes hundreds of megawatts today. If it is SMES flex, the cap costs nobody anything; if a Mono system such as ship weapons or shields sinks it, the ladder should be sized against that draw.
- The only rich telemetry consumer, `SensorMonitoringConsoleSystem`, is unreachable: `SensorConsoleCircuitboard` has no recipe and no placement. A Mono lathe recipe would give players face temperatures and efficiency without new UI.

## Upstream surface

`Content.Server/Power/Generation/Teg/` is pure upstream and stays that way; the seam in D5 means we own only new files plus one commented-out line in `Resources/Prototypes/Entities/Structures/Power/Generation/teg.yml`, which already carries a `ThermalSignature # Mono` edit. `TegVisuals` in `Content.Shared/Power/Generation/Teg/SharedTeg.cs` is reused for appearance. The guidebook page `Resources/ServerInfo/Guidebook/Engineering/TEG.xml` describes hot-side-cools and cold-side-heats behaviour that remains true, but its cold-loop advice (freezer loops, "relatively cooler") inverts under D4 and will need rewriting when this ships.
