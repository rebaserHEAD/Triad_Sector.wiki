**Status:** committed
**Verified:** damage ladder re-checked 2026-08-07 against `SupermatterComponent` and `SupermatterSystem.GetStatus`. Full crystal-loop audit 2026-07-21 against `feat/edison-rework`, since merged to `main` as PR #339 and PR #383
**Scope:** the Edison plant loop, from crystal to the three outputs. General atmospherics is out of scope.

The Edison Power Plant is built around a supermatter crystal: a reactor that turns gas chemistry into power, radiation, and heat. Run well, the plant produces three sellable or usable products at once. Run badly, it produces one crater.

This guide covers the whole loop: what the plant provides, how the crystal actually works, and how to harness each of its effects. Numbers are taken from the live code. Server operators can retune most of them through the `supermatter.*` cvars named throughout.

## What the plant provides

| Product | Made by | Where it goes |
|---|---|---|
| Electricity to sell | Radiation collectors + TEG, fed by the crystal | Power Transmission Point, pays the plant's sector account every 20 seconds |
| Useful gases | Crystal waste (plasma + oxygen), the energy-to-plasma converter, and the O2/N2 miners | Canisters for the shipyard, atmos resupply, burn setups |
| AME fuel | Anti-matter fabricator (plasteel + power) | AME jars for ship engines |

Everything above scales with how hard you dare to run the crystal. The plant's whole game is picking a power level, holding it stable, and routing the three outputs.

## How the crystal works

The crystal is an atmospherics machine. Every atmos tick it:

1. **Absorbs 15% of the gas on its tile, and returns it the same tick.** The absorbed share is what the monitoring console displays and what every threshold below refers to, but it is not consumed: the crystal reads it, heats it, and puts it all back. The only gas it actually destroys is ammonia. Everything else is pass-through.
2. **Reads the mix.** Each gas contributes to four modifiers: power production, radiation transmission, waste heat, and heat resistance.
3. **Generates power** from temperature and from matter it has consumed (anything that touches it).
4. **Releases waste**: hot plasma and oxygen, merged back onto its tile.
5. **Decays power** by (power / 500)³ per tick. CO2 suppresses this decay (see [Pushing it harder](#pushing-it-harder-co2-and-the-power-ladder)).

Power is the master stat. Radiation output is roughly `2 + power × (1 + transmit/10) × 0.003` rads, so both raw power and transmit-boosting gases (tritium, plasma) raise collector income. Waste heat also scales with power, which is what the TEG eats.

> **Note:** the crystal is inert at round start. It produces nothing, takes no damage even in vacuum, and stays that way until something touches it or an emitter bolt hits it. First contact is logged to admins.

## The gas menu

Modifiers apply per gas as a fraction of the absorbed mix. Transmit raises radiation output. Heat raises waste temperature (and with it, crystal damage risk). Power ratio raises or lowers power generation from temperature. Heat resistance raises the temperature the crystal tolerates before taking damage.

| Gas | Transmit | Heat | Power | Heat resist | Practical read |
|---|---|---|---|---|---|
| Nitrogen | 0 | -1.5 | -1 | 1 | The stabilizer. Cools the reaction and suppresses power. Your default coolant, mined on site. |
| Oxygen | 1.5 | +1 | +1 | 1 | Mild everything. Fine in small amounts, mined on site. |
| Plasma | 4 | +15 | +1 | 1 | Hot and radioactive. Boosts collector income hard, but the waste heat is severe. |
| Tritium | 30 | +10 | +1 | 1 | The radiation monster. Small fractions massively boost collector output. |
| CO2 | 0 | +0.1 | +1 | 1 | The power battery. Suppresses power decay so power climbs. High risk, see below. |
| N2O | 0 | -5 | -1 | 6 | The armor coolant. Six times heat resistance lets the crystal tolerate far hotter chambers. |
| Frezon | 3 | -10 | -1 | 2 | The supercoolant. Strong cooling with a radiation bonus, at frezon prices. |
| Water vapor | 2 | +12 | +1 | 1 | Bad. Heavy waste heat and it cuts radiation transmission by up to 25%. Keep it out. |
| Ammonia | 0 | +1 | +1 | 1 | Crystal food. Consumed directly for bonus power (10 power per mole eaten) once its partial pressure passes about 1 kPa. |

## Sourcing the exotic gases

The miners hand you O2 and N2 for free. Everything else on the gas menu is made, and the plant's own outputs are the feedstock for most of it. Each recipe below is the live reaction chemistry.

| Gas | Recipe | Conditions |
|---|---|---|
| Tritium | Burn a little plasma in a lot of oxygen | Fire (above 373 K); O2:plasma at 30:1 or richer for pure tritium |
| CO2 | The same burn, run lean | O2:plasma below 10:1 makes the burn product CO2 instead |
| Frezon | Cold-burn tritium in oxygen with an N2 catalyst | Below 73 K only; efficiency climbs toward the top of that window |
| N2O | React ammonia with oxygen | Above 323 K; the byproduct is mostly water vapor |
| Ammonia | Not synthesized; bring canisters | Standard ammonia canisters, wrenched onto the fill line |

**Tritium.** A plasma fire's product depends on the oxygen ratio at the moment of burning. From 10:1 to 30:1 O2:plasma the output slides from all-CO2 to all-tritium; past 30:1 it is pure tritium. Practical setup: a sealed burn room with a huge oxygen atmosphere (the O2 miner is your friend), a thin plasma trickle from the crystal's own waste line, an igniter, and a scrubber pulling the product out. Two warnings: tritium itself ignites at 700 K, so scrub it out before the room gets there, and the burn feeds itself (hotter fires convert faster), so meter the plasma, not the oxygen.

**CO2.** Run the burn lean instead (below 10:1) and the product is CO2 for the power ladder. A ratio between the two thresholds yields a proportional mix of both, which suits the plant fine: one burn room can feed the collector seasoning and the ladder at once.

**Frezon.** The cold fire: oxygen plus tritium with nitrogen as the catalyst, below 73 K. It consumes 8 parts oxygen per part tritium, and conversion efficiency scales with temperature *within* the window, so hold the reaction vessel near the top of it rather than as cold as possible. Only the freezer loop reaches these temperatures, and the feedstock is tritium you already paid a burn for: this is why frezon coolant costs what it costs.

**N2O.** Ammonia and oxygen react above 323 K, fastest in a hot, rich, even mix. Per mole of each consumed you get half a mole of N2O and 1.5 moles of water vapor. That byproduct is the crystal's worst gas: **filter the water vapor out before anything from this reaction reaches the chamber.** One more trap: N2O decomposes above 850 K, so an N2O-armored chamber must keep its gas below that or the armor burns off exactly when it is earning its keep.

## Cold start procedure

The plant ships with everything you need: three emitters aimed at the crystal, large O2 and N2 miners, freezer and heater thermomachines, filter plumbing, fifteen radiation collectors (six ringing the chamber, twelve with full plasma tanks), a complete TEG, a 20+ segment space radiator array, basic and advanced SMES units, a substation, and the three product machines.

1. **Seal the chamber.** Check every tile of the crystal chamber for breaches first. If any of the 9 tiles around the crystal is space, a powered crystal takes escalating damage (up to 2 per tick).
2. **Fill with nitrogen.** Run the N2 miner line into the chamber until you have a comfortable atmosphere. A pure N2 start keeps the waste heat multiplier at its 0.5 floor.
3. **Close the circulation loop.** The chamber does not cool itself: the crystal returns its absorbed gas hotter every tick, and room gas only sheds heat while moving through pipes. The mix must circulate: scrubbers pull the whole chamber mix into the loop, the inline filters split plasma and oxygen waste off to canisters, the remainder runs through the radiator array (free heat dump to space) and the freezer (final trim), and the vents return it cold. Target the crystal's tile temperature below 313 K; damage begins above `313.15 K × heat resistance`.
4. **Wake the crystal.** A few emitter bolts. Each bolt adds power (scaled by its damage), and the first one flags the crystal as active.
5. **Watch the console.** The supermatter monitoring console (in the control room, refreshes at 1 Hz) shows the absorbed mix, integrity, power, power loss, radiation output, and your current temperature limit. Green integrity and slowly settling power means you are stable.

> **Important:** keep the absorbed-moles reading under 1,800. Above that (`supermatter.mole_penalty_threshold`) the crystal takes mole damage, stops being able to heal, and becomes eligible for a singularity delamination.

## Chamber pressure targets

Every crystal threshold is measured in moles, but your pumps and analyzers speak kPa, and the conversion moves with temperature. Two rules cover it (derived from the 2,500 L tile volume and the ideal gas law the atmos sim runs on):

| Rule | Formula | What it means |
|---|---|---|
| **Sweet spot** | tile pressure ≤ 2 × temperature (K) | Below ~600 total moles per tile, both of the crystal's heat-damage multipliers sit on their minimum. The chamber is as forgiving as it gets. |
| **Hard ceiling** | tile pressure < 40 × temperature (K) | 12,000 moles per tile is the 1,800-absorbed line: mole damage, no healing, singuloose eligibility. Never approach this by accident. |

Worked examples, read on a gas analyzer (or the chamber air alarm, once you have linked it an air sensor):

| Chamber temp | Sweet spot | Hard ceiling |
|---|---|---|
| 100 K (deep coolant) | ≤ 200 kPa | ~4,000 kPa |
| 150 K (freezer loop) | ≤ 300 kPa | ~6,000 kPa |
| 293 K (room temp start) | ≤ 585 kPa | ~11,700 kPa |

Practical settings:

- **Intake / fill**: inject cold N2 until the chamber reads inside the sweet spot for its temperature, then stop. More gas is not more safety; past the sweet spot every degree of overheat does more damage, and thermal mass just slows your cooldown response.
- **Cooling loop pumps**: run them at the 4,500 kPa maximum. Loop pressure is throughput, not chamber content; the faster the coolant cycles through the freezer, the tighter your temperature control.
- **Trust the console over the gauge.** Pressure is the proxy you dial; the monitoring console's absorbed-moles reading is the number the crystal actually cares about. If the two disagree, the console wins.

> **Note:** a hot crystal raises chamber pressure without adding moles. A pressure climb at constant mole count is a temperature problem, so fix the cooling, not the vents.

## Setting up the chamber air alarm

The chamber's air alarm is the fastest way to run the vents and scrubbers as one system, and the scrubbers are your waste-harvest intake: everything they pull enters the loop, where the filter array splits the waste off to canisters and the rest circulates back.

**Vents (cold gas in):**

- Direction: releasing, pressure check on external bound.
- External bound: your sweet-spot target from the table above (for a 150 K freezer loop, around 300 kPa). The vents then hold the chamber at that pressure against scrubbing losses and thermal contraction. The crystal itself consumes nothing but ammonia; your N2 inventory only leaves the chamber if a scrubber or a breach takes it.

**Scrubbers (circulation intake):**

- Set them to **Siphon mode**. Siphon pulls the entire chamber mix into the loop regardless of the gas list, which is what circulation cooling needs. The gas selection UI only matters in Scrub mode.
- The separation happens downstream: set the loop's **inline gas filters** to divert plasma and oxygen (the crystal's waste) to canisters, and let everything else ride the loop through the radiators and freezer back to the vents.
- CO2, N2O, Frezon, or ammonia builds: make sure the inline filters are not diverting your working gas, or the loop will quietly remove it from circulation.
- Raise the scrubber volume rate from the 200 L/s default at higher power; circulation speed is your temperature control bandwidth. Use wide net if the scrubber sits a tile off the chamber.

**Sensor thresholds:** as shipped, **the chamber has no air sensor and none is linked to the alarm**, so the alarm shows no atmosphere and its thresholds do nothing. Build an air sensor in the chamber and link it to the alarm with a network configurator; that gives you readouts, thresholds, and the klaxon. Then set the temperature **danger** threshold just under your damage limit (for a stock mix, around 310 K). The klaxon only plays on a Danger trip; a Warning trip changes the lights silently. If you want an earlier audible alert, set the warning threshold lower and wire the alarm's warning port to a siren (see the automation section).

> **Important: turn Auto Mode off on the chamber's own air alarm.** Air alarm control is strictly link-scoped: an alarm only commands the vents and scrubbers on its own device list, only hears the sensors on that list, and other alarms cannot force it to do anything (their sync packets are filtered to their own linked devices before they ever leave). The trap is therefore local, and it is guaranteed to fire: with Auto Mode on, the chamber's own sensor tripping into Danger and later recovering re-stamps the Filtering preset onto the chamber's own devices on **each** mode change. That reset puts the scrubbers back in **Scrub mode with the default gas list**, vent bounds back to 101 kPa, and rates back to 200 L/s. Your circulation intake stops siphoning, coolant stops moving through the radiators, and the chamber begins a slow thermal runaway at exactly the moment it is already in trouble. Two rules cover it: Auto Mode off on the chamber alarm, and make sure no chamber device is also linked to a second alarm that still has Auto Mode on (a device on two lists obeys both). The mode buttons on the alarm UI are recipes, not toggles: any deliberate mode press also re-stamps every linked device, so re-apply Siphon and your custom bounds after using one. The chamber alarm ships linked to exactly the three chamber scrubbers and nothing else; until you link a sensor the Auto Mode trap is dormant (the alarm never trips), but set Auto Mode off **before** you link one, not after.

## The chamber circuit, part by part

The as-built loop, walking it in flow order from the crystal. Compass directions are relative to the crystal.

| Part | Where | Role |
|---|---|---|
| 3 scrubbers | North chamber wall | Loop intake. The only extraction point in the chamber. |
| 3-stage filter bank | West, just outside the chamber | Splits waste out of the circulating mix. |
| Pump pair | Southwest and southeast corners | Drives circulation down into the radiator array and back up. |
| Radiator array | South, in space | Bulk heat rejection. Passive, no configuration. |
| 2 freezers | East of the chamber | Final temperature trim on the return. |
| Canister port + pump | East, past the freezers | N2 fill and top-up line from the miner bank. |
| Return pressure pump | Directly south of the chamber | Pressurizes the return line. **This is the chamber-pressure knob.** |
| 3 passive vents | South chamber wall | Loop return. The chamber equalizes toward the return line's pressure. |
| 3 emitters | North, south, and west, aimed at the crystal | Startup only. |
| 6 radiation collectors | Ringing the chamber | Income. Full plasma tanks as shipped. |
| Air alarm | Northeast interior wall | Runs the three scrubbers. No sensor linked as shipped; build and link one for readouts and thresholds. |

The circulation: scrubbers siphon the chamber mix into the loop, the filter bank strips the waste gases, the pump pair drives the remainder through the radiator array where space does the heavy cooling, the freezers trim the return to target, and the return pump feeds it back into the chamber through the passive vents.

```mermaid
flowchart LR
    CH["Chamber + crystal"] -->|"3 scrubbers, siphon"| FB["Filter bank (3 stages)"]
    FB -->|"plasma / O2 / vapor"| CAN[("Waste canisters")]
    FB --> PP["Pump pair, 4,500 kPa"]
    PP --> RAD["Radiator array, in space"]
    RAD --> FRZ["Freezers, loop target temp"]
    FRZ --> RET["Return pump = pressure knob"]
    RET -->|"3 passive vents"| CH
    N2["N2 miner fill line"] --> RET
```

**Why the return pump is the pressure knob:** the chamber has no vent pumps, only passive vents, and a passive vent simply equalizes the room with its pipe. The chamber therefore settles at whatever pressure the return pump maintains. Set every other pump in the loop to maximum (4,500 kPa, they are circulation drivers, not throttles) and set the **return pump to your sweet-spot target** from the pressure table. That one setting fills the chamber, holds it there, and automatically tops it up as the scrubbers pull mix out.

Optimal settings for the circuit as it stands:

| Device | Setting |
|---|---|
| Chamber scrubbers | Siphon, maximum volume rate, wide net off |
| Filter bank (3 filters) | Filters here take multiple gases at once: set **each** filter to divert plasma + oxygen (+ water vapor as insurance), maximum transfer rate. Works whether the bank is plumbed in series or parallel. |
| Pump pair (radiator legs) | Maximum, 4,500 kPa |
| Freezers | On, set to your loop target temperature (the colder the loop, the lower your sweet-spot kPa, so set the return pump to match) |
| Return pressure pump | **Your chamber target: about 2 × loop temperature in kPa** |
| N2 fill pump | Same target as the return pump; idle after first fill |
| Emitters | Fire to wake the crystal, then off |
| Collectors | All on. The tank plasma depletes very slowly (0.0001% per rad); top up from your harvested plasma when the gauge finally drops. |
| Air alarm | Auto Mode off; build and link an air sensor, then temperature danger threshold ~310 K |

> **Note:** positions and roles above are read from the map data; confirm each pump's flow direction against the arrows on the device before trusting a setting, and swap any pump that points against the loop. If you change the working gas (N2O, Frezon), re-check that no filter stage is set to your coolant.

## Run configurations

The gas menu tells you what each dial does. These are three complete settings of the machine: mix, band, filter deltas, and what to watch. All percentages are fractions of the **absorbed mix** on the monitoring console, not what is in your canisters.

One load-bearing rule first: the mix's combined power ratio (the Power column weighted by fraction, clamped at zero) decides whether chamber heat feeds back into power. N2, N2O, and frezon count -1, everything else +1. As long as the negative gases outweigh the positive ones, the ratio clamps to zero and temperature adds no power at all: the crystal only holds what emitters and matter put into it, minus decay. Every configuration below keeps N2 in the majority for exactly this reason. The mix itself is the interlock that keeps heat from becoming a feedback loop.

### Safe idle

| | |
|---|---|
| Mix | Pure N2 |
| Power band | 200-400 |
| Cooling | Freezer loop at 150 K, barely loaded |
| Filters | Stock (plasma + O2 + vapor out) |
| Watch | Nothing. That is the point. |

Fill, wake the crystal with three or four bolts, walk away. With a power ratio of zero and no matter feed, power just decays, and slowly: at 300 the loss is about 0.2 per tick, so the crystal coasts for a long while. Expect roughly 3 rads at the crystal, trickle income from the collectors, and negligible waste. This is the configuration the plant should sit in whenever nobody is watching the console.

### Collector farm

| | |
|---|---|
| Mix | ~75% N2, 15-20% tritium, 5-10% ammonia |
| Power band | 1,500-2,000, self-sustaining |
| Cooling | Loop at 150 K, moderate load |
| Filters | Plasma + O2 + vapor out; make sure **no stage** diverts tritium or ammonia |
| Watch | Radiation output (income), ammonia fraction (fuel gauge) |

Two gases carry this recipe. **Tritium is the amplifier**: at transmit 30, every 10% of the mix adds another +0.3 to the radiation multiplier (10% is 1.3x, 20% is 1.6x), and its +10 heat is mostly cancelled by the N2 majority: at 15% tritium the waste heat modifier sits on its 0.5 floor, and even at 20% it is only around 0.9, a fraction of what plasma seasoning would cost you. **Ammonia is the fuel**: it is the only gas the crystal consumes, at 10 power per mole eaten, starting once its partial pressure clears about 1 kPa. At a 300 kPa chamber, a 5% ammonia fraction is 15 kPa, comfortably in the burn zone; the crystal eats around two thirds of its absorbed share every tick, and that matter power holds the crystal near 1,600 with no thermal coupling at all. Compared to safe idle that is roughly triple the radiation on the collectors, from a chamber that is still N2-majority docile.

Ammonia depletes, so plumb its canister into the fill line and top the fraction back up when the console shows it thinning. If income sags while power looks healthy, check for water vapor in the mix (it cuts transmission by up to 25%) and for a filter stage quietly stealing your tritium.

De-escalation is trivial: stop feeding ammonia and the crystal settles back to idle on its own.

### The CO2 ladder

| | |
|---|---|
| Mix | 25-35% CO2, remainder N2 (keep N2 the largest share) |
| Power band | Your choice of rung: 1,000 / 2,500 / 4,000 |
| Cooling | Full circulation, loop as cold as you can hold it |
| Filters | Plasma + O2 + vapor out; CO2 must **not** be in any filter's gas list |
| Watch | Power, power loss, integrity, temperature. All of them. |

Prerequisites: air sensor linked and Auto Mode off, a person at the console for the whole climb, and tesla coils grounded around the chamber if you intend to pass 5,000.

The mechanism is in [Pushing it harder](#pushing-it-harder-co2-and-the-power-ladder); the operational detail that matters here is the lag. The powerloss inhibitor ramps toward the CO2 fraction at 0.02 per tick, so the crystal answers a mix change over tens of seconds, not instantly. Change the CO2 fraction in small steps and wait for the response before judging it.

The climb:

1. Start from a stable, sweet-spot N2 chamber. Inject CO2 to about 25% of the absorbed mix.
2. Feed power with emitter bursts. Decay shrinks as the inhibitor ramps, so each burst now sticks instead of bleeding away.
3. Hold at each rung (1,000 / 2,500 / 4,000) until power, temperature, and integrity are all flat. Before the next rung confirm: integrity 100%, temperature at least 20 K under your limit, moles steady inside the sweet spot.
4. 4,000 is the last stable rung. Past 5,000 the crystal takes continuous power damage, bolts upgrade, anomalies spawn, and a delamination becomes a tesla. Same line as the power ladder table: an engineering project on one side, an incident report on the other.

**Abort criteria.** Any one of these means stop climbing and pull the rip cord:

- Integrity below 100%
- Temperature within 20 K of the limit and rising
- Absorbed moles drifting up past the sweet spot (mole-heavy plus a delam is a singularity; never risk the combination)
- Power accelerating faster than you planned while the console's power loss reads near zero

**The rip cord.** Set a filter stage to pull CO2, or siphon the chamber down and refill with N2. The inhibitor unwinds at 0.05 per tick, two and a half times faster than it builds, and the restored decay is savage at altitude: a 5,000-power crystal sheds around 1,000 power per tick once the inhibitor clears. A CO2 climb is the most recoverable emergency the plant has, **provided your scrubbers can actually turn the mix over**. Circulation throughput is your abort authority, which is why the ladder gets full pump rates even when the temperatures look easy.

## Harvesting electricity

Radiation and heat are the two convertible outputs.

**Radiation collectors.** Fifteen ship with the plant, and six of them ring the chamber itself with full plasma tanks, already in line of sight of the crystal. Enable them and they convert received rads into HV power. Income scales with crystal power and the transmit gases in the mix: a tritium- or plasma-seasoned chamber multiplies collector output.

**The TEG.** The plant's thermoelectric generator is fully assembled with both circulators, and it lives in the **north hall**, not at the chamber: it sits right next to the energy-to-plasma converter, with the plant's second radiator bank behind it as the cold side. The as-built intent is a pairing: the converter's 5,273 K plasma feeds the hot circulator, the north radiators chill the cold loop, and the temperature difference generates. You can also extend the chamber's hot waste line north as an alternative hot feed. Either way, the bigger the temperature difference, the more it generates.

The full power path, radiation and heat converging on the same bank:

```mermaid
flowchart LR
    SM["Crystal"] -->|"radiation"| RC["Radiation collectors"]
    CONV["Energy-to-plasma converter"] -->|"5,273 K plasma"| HOT["TEG hot loop"]
    NR["North radiator bank"] --> COLD["TEG cold loop"]
    HOT --> TEG["TEG"]
    COLD --> TEG
    RC --> SMES["SMES bank"]
    TEG --> SMES
    SMES --> SUB["Substation"]
    SUB --> PTP["Power transmission point"]
    PTP -->|"credits every 20 s"| EDI[("Edison account")]
    SMES -.->|"surplus"| CONV
    SMES -.->|"surplus"| AME["Anti-matter fabricator"]
    AME --> JARS[("AME jars")]
```

**Selling it.** Route generation into the SMES bank, then the substation, then feed the **Power Transmission Point**. It draws a default 100 kW (right-click for the power draw knob) and deposits Credits into the plant's sector account every 20 seconds, scaled by the average power you actually delivered over that window. Returns diminish logarithmically: doubling the feed does not double the payout, so find the knee where your surplus is best spent on the other two products instead.

> **Note:** the transmission point's payouts land in the plant's own **Edison** sector account. The Plant Manager tracks income on the Edison tab of the CreditFlow Lite PDA app and pays crew from the station administration terminal in the office. The plant manager's request computer next to the cargo telepads orders supplies against the buyer's personal account, and a cut of each purchase flows back to the Edison account.

## Harvesting gases

**Crystal waste.** Every tick the crystal exhales plasma and oxygen scaled by its power and heat multiplier. Filter the chamber loop: plasma to canisters (sell it, burn it, feed the collectors' tanks), oxygen back to storage or the return line. A high-power crystal is a free plasma miner.

**The energy-to-plasma converter.** Feeds on HV power (100 kW default, adjustable) and synthesizes plasma at 5,273 K into its internal canister slot. This is the shortcut when you want plasma volume without running the crystal hot, and the output is hot enough to drive a TEG hot loop or a burn chamber on its own. Gas output scales with power fed, with the same logarithmic diminishing returns as the other sinks.

**The miners.** The large O2 and N2 station miners are unlimited supply for coolant, breathing mix, and export canisters. They are the boring, reliable half of the gas business.

## Producing AME fuel

The **anti-matter fabricator** converts plasteel plus 6 GJ of energy into one AME fuel jar. At its default 100 kW draw that is glacial; give it megawatts once the SMES bank is healthy. Load plasteel, set the draw knob, and collect jars from the output slot. The material light tells you when it is starved.

Jars are the plant's premium product in the sense that every AME-powered ship in the sector needs them. Whether a megawatt belongs here or at the transmission point is a real decision with real numbers; see [The credit math](#the-credit-math).

## The credit math

Every number here is from the live payout code, so the routing decisions can be planned instead of guessed.

**The transmission point's curve.** Deposits land every 20 seconds, scaled by the average power delivered over the window:

| Delivered power | Credits/s | Per hour |
|---|---|---|
| 100 kW (default draw) | 1 | 3,600 |
| 1 MW | 10 | 36,000 |
| 5 MW | 50 | 180,000 |
| 10 MW | 75 | 270,000 |
| 20 MW | ~99 | ~356,000 |
| 57 MW and up | 150 (hard cap) | 540,000 |

Below 5 MW the rate is linear, 1 credit per 100 kJ, and every watt pays the same. That is the knee: past 5 MW each *doubling* of delivered power adds only about 32% more income, and at roughly 57 MW the payout caps at 150 credits/s no matter what you feed it. (Pedantry corner: the formula actually steps up about 14% right as you cross 5 MW, an artifact of how the logarithmic branch is tuned. The plant does not care; your spreadsheet might.)

The routing rule falls straight out: **the first 5 MW of surplus always goes to the transmission point.** Past the knee each additional megawatt earns less, and past the cap it earns nothing, which is where the other two machines come in.

**The converter's curve.** The energy-to-plasma converter spends 200 kJ per mole of 5,273 K plasma, linear up to 2.5 MW (12.5 mol/s), capped at 150 mol/s. Its logarithmic branch is tuned generously: just past 2.5 MW the output jumps to about 20 mol/s, a bonus over the linear rate that fades as you push higher (about 44 mol/s at 10 MW). If you feed it at all, feed it a little over 2.5 MW; the draw-knob UI shows the live mol/s estimate, so you can see the curve for yourself.

**Jars versus credits.** An AME jar costs 6 GJ plus 500 plasteel (the hopper holds 15,000, thirty jars' worth) and lists at 400 credits, 4,000 from fuel vendors. Sold at the transmission point's linear rate, that same 6 GJ earns 60,000 credits, so on raw joules the transmission point beats jar fabrication by an order of magnitude. Jars earn their keep in two situations: fleet supply (your own AME ships, and player crews who pay player prices), and as the sink for energy past the payout cap, where the marginal credit is zero. The fabricator's own efficiency also diminishes hard past 1 MW: 1 MW in is fully effective (a jar every 100 minutes), 10 MW in is only a quarter effective (a jar every 40 minutes). Feed it modestly and let it run long.

## Pushing it harder: CO2 and the power ladder

Power decays by (power/500)³ per tick, which normally self-limits the crystal. CO2 defeats this: with more than 20 absorbed moles and over 20% CO2 in the mix, the powerloss inhibitor ramps up and power climbs instead of settling. This is how you reach serious collector and TEG numbers. It is also how you reach the ladder below.

| Power | What happens |
|---|---|
| > 500 | Lightning bolts begin arcing to nearby machines (5% per tick, range grows with power) |
| ≥ 1,000 / 2,000 | Additional bolt chances |
| ≥ 5,000 | `power_penalty_threshold`: the crystal takes power damage, bolts upgrade to charged, anomalies begin spawning, and a delamination now becomes a **tesla** |
| ≥ 7,000 | Severe: more anomalies, more bolts |
| ≥ 9,000 | Critical: supercharged bolts, constant escalation |

Anomalies (bluespace, gravity, pyroclastic) spawn 5 to 10 tiles from the crystal and despawn after 60 seconds. Ground the lightning with tesla coils if you run above 5,000, and treat 5,000 as the line between an engineering project and an incident report.

## Damage, the console, and automation

Damage sources: gas hotter than your temperature limit, more than 1,800 absorbed moles, power above 5,000, and space exposure. Healing: below 1,800 moles with coolant colder than the limit, the crystal slowly repairs itself. Damage gain is hardcapped at 1.8 per tick, so trouble announces itself long before it lands.

| Damage | Status | What you hear |
|---|---|---|
| 0 | Normal / Caution | Caution trips on chamber temperature alone (above ~305 K) |
| ≥ 100 | Warning | Engineering radio reports, every 120 s (`supermatter.yell_timer`) |
| ≥ 300 | Danger | Escalated reports |
| ≥ 500 | Danger | Announcements switch to common radio, everyone hears (`DamageEmergencyThreshold`) |
| ≥ 550 | Emergency | Console status flips, the Emergency link port fires, the alarm sound changes (`DamagePenaltyPoint`) |
| ≥ 900 | Delaminating | 60-second countdown |

The crystal is also a **device-link source** with a port per status level (Inactive through Delaminating). Wire them with a multitool to shutters, sirens, or emergency vent valves and the plant automates its own alarm response. This is the single best quality-of-life wiring on the station.

The **chamber air alarm has its own link ports** too: `AirDanger`, `AirWarning`, and `AirNormal`, driven by its sensor thresholds. These fire even with Auto Mode off, so disabling Auto Mode (as this guide tells you to) costs you nothing: you keep threshold-driven sirens, shutters, and status boards while the alarm keeps its hands off your scrubber configuration. Wire `AirWarning` to a siren for the early audible alert the klaxon does not give you.

The examine text and the monitoring console both report integrity, which is just damage over 900 inverted: 100% is pristine, 0% is delamination.

## Troubleshooting

Symptom-first, because that is the order trouble arrives in. Every fix links back to the section that explains it.

| Symptom | Likely cause | Fix |
|---|---|---|
| Pressure climbing, moles steady | Temperature problem, not a gas problem | Fix the cooling, not the vents ([pressure targets](#chamber-pressure-targets)) |
| Temperature climbing at constant power | Circulation stalled: scrubbers re-stamped to Scrub mode, a filter diverting your coolant, or a pump fighting the loop | Verify Siphon mode, filter gas lists, pump arrows ([air alarm](#setting-up-the-chamber-air-alarm), [circuit](#the-chamber-circuit-part-by-part)) |
| Power climbing when you did not ask | CO2 above 20% of the absorbed mix | Filter CO2 out of the loop; decay returns within seconds ([the CO2 ladder](#the-co2-ladder)) |
| Integrity falling, temperature green | Moles past 1,800 absorbed, power past 5,000, or a breach beside the crystal | The console shows which threshold is hot: dump mix, cut the power feed, or seal the tile ([damage](#damage-the-console-and-automation)) |
| Integrity falling, temperature red | Plain overheat | Maximum circulation, colder freezer target, N2O or frezon if the mix must stay hot ([gas menu](#the-gas-menu)) |
| Collectors earning almost nothing | Low power, no transmit gas, water vapor in the mix, or empty collector tanks | Season with tritium, scrub the vapor, check the tanks ([collector farm](#collector-farm)) |
| Rads healthy, account flat | Transmission point still at its 100 kW default draw, or the SMES bank is starved | Raise the draw toward your true surplus ([harvesting electricity](#harvesting-electricity)) |
| Ammonia fraction keeps vanishing | It is fuel; the crystal is eating it, and a filter stage may be helping | Top up from the fill line; confirm no filter lists ammonia ([collector farm](#collector-farm)) |
| Air alarm shows no atmosphere | No sensor is linked as shipped | Build one, link it, Auto Mode off first ([air alarm](#setting-up-the-chamber-air-alarm)) |

One reassurance worth internalizing: damage is hard-capped at 1.8 per tick, so the run from first Warning (100 damage) to the delamination point (900) takes at least ~450 atmos ticks, minutes of wall clock even in the worst case. The plant never goes from green to countdown without telling you.

### The delamination drill

Sixty seconds on the clock, and recovery works until the last one: any tick where damage drops below 900 cancels the countdown, and the crystal announces the all-clear itself. Move in this order.

1. **Cut every input.** Emitters off. Ammonia feed closed. A filter stage onto CO2 if any is in the mix.
2. **Read the console once.** The delamination type is decided by the crystal's state, and the state names your play:
   - **Moles red (1,800+ absorbed): singularity track.** Worst case. Dump the chamber: scrubbers at full siphon, divert the whole loop into empty canisters (or pull the emergency vent valves if you wired them), and do not return the mix. Refill cold N2 behind the dump; healing needs the mole count under the line first.
   - **Power red (5,000+): tesla track.** Get the CO2 out and wait. Once the inhibitor clears, decay sheds around 1,000 power per tick at that altitude and pulls the crystal back under the line on its own.
   - **Neither: explosion track.** Plain overheat. Flood cold N2, freezers at minimum setpoint, every pump at maximum.
3. **Watch integrity, not the clock.** Healing beats the timer whenever the coolant is colder than the damage limit and moles are under 1,800.
4. **If it is not turning, call it early.** The announcements accelerate on their own: 10-second cadence, then 5, then every second. Singularity: evacuate the sector, not the room. Tesla: away from machines and cables, it hunts conductors. Explosion: out of the chamber's room and behind bulkheads, survivable.

The rehearsal is free. The delam type gates on numbers you can read on the console any day of the week, so a crew that knows which track the chamber currently sits closest to is just executing a decision that was already made.

## Delamination

At 900 damage the crystal announces a delamination and starts a 60-second countdown. The type is decided by the crystal's state:

| Condition | Result |
|---|---|
| Absorbed moles ≥ 1,800 | **Singularity.** The crystal is consumed by a newborn singularity. Evacuate the sector, not the room. |
| Power ≥ 5,000 | **Tesla.** The crystal converts into a ball of lightning that hunts conductors. |
| Otherwise | **Explosion.** Large, but survivable outside the chamber. |

Server operators can disable singularity and tesla outcomes (`supermatter.do_singuloose`, `supermatter.do_tesloose`) or force a type for events (`supermatter.do_force_delam`).

**Recovery is possible until the last second.** Healing below 900 damage cancels the countdown, and the crystal announces the all-clear. The play is always the same: flood cold nitrogen, dump the mix if it is mole-heavy, and kill whatever was feeding power. During the countdown the announcements accelerate (10 s, 5 s, then every second), so you will know exactly how much time you have.

## Safety rules

- **Never touch the crystal.** Contact turns you to ash and feeds the crystal your mass as power. This includes bumping into it.
- **Anything that touches it is consumed.** Items, mobs, projectiles. Bullets feed it power equal to their damage. Do not shoot the crystal unless you are deliberately powering it.
- **Do not drag things into the chamber.** A stray locker is a power spike. (Genuine trash is silently eaten without powering it, so roundstart cleanup will not wake the crystal.)
- **Watch water vapor.** It is the only gas that is bad at everything.
- **Suit up for radiation.** Collector-grade output means the chamber corridor needs a rad suit at higher power.

## Quick reference

| Value | Number | Cvar |
|---|---|---|
| Gas absorbed per tick | 15% of tile | (component: `gasEfficiency`) |
| Temperature damage limit | 313.15 K × heat resistance | `supermatter.heat_penalty_threshold` |
| Mole penalty (damage, no healing, singuloose) | 1,800 absorbed | `supermatter.mole_penalty_threshold` |
| Power penalty (damage, tesloose, anomalies) | 5,000 | `supermatter.power_penalty_threshold` |
| Severe / critical power | 7,000 / 9,000 | `...severe` / `...critical` |
| Delamination point | 900 damage | (component) |
| Delam countdown | 60 s | (component: `delamTimer`) |
| Damage hardcap per tick | 1.8 | (0.002 × delam point) |
| Warning / Danger / Emergency status | 100 / 300 / 550 damage | (component) |
| Common-radio announcements start | 500 damage | (component: `DamageEmergencyThreshold`) |
| Announcement cadence | 120 s | `supermatter.yell_timer` |
| Ammonia power gain | 10 per mole | `supermatter.ammonia_power_gain` |
| Base radiation | 2 rads + power scaling | `supermatter.rads_base` |
| Transmission point deposit period | 20 s | (component) |
| AME jar cost | 6 GJ + plasteel | (component: `energyPerSpawn`) |
| Converter plasma temperature | 5,273 K | (component: `spawnMixture`) |

---

*Numbers current as of the Edison rework port (engine 277). The monitoring console, waste math, and delamination behavior described here match the Triad fork's code, including fixes not present upstream. The run configurations, sourcing recipes, payout curves, and troubleshooting drill are derived from the same source.*
