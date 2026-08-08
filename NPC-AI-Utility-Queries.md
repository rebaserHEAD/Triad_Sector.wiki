**Status:** committed
**Verified:** 2026-08-08 against `origin/main` @ `ec7d1b0096`
**Scope:** how an NPC picks a target or an item: the query pipeline, the scoring maths, the full roster of queries, filters, considerations and curves, and the two ways a query gets invoked. The planner that consumes the result is on [NPC AI HTN Core](NPC-AI-HTN-Core).

Nothing in the HTN core knows how to choose anything. Every "which one" decision, which enemy to shoot, which gun to pick up, which puddle to mop, goes through one scored query system driven by `NPCUtilitySystem`.

## The pipeline

```mermaid
flowchart LR
    Q[query list<br/>gather candidates] --> F[filter list<br/>remove candidates]
    F --> C[considerations<br/>score 0..1 each]
    C --> CV[curve<br/>reshape each score]
    CV --> G[running geometric mean<br/>multiply, early-out at 0]
    G --> R[GetHighest<br/>one EntityUid]
```

A `utilityQuery` prototype has three fields: `query` (an ordered list mixing gatherers and filters), `considerations` (the scoring terms), and `limit` (default 128, how many candidates may be scored).

`NPCUtilitySystem.GetEntities` runs the `query` list in order. Entries deriving from `UtilityQueryFilter` remove candidates; everything else adds them. So a filter placed before the gatherer that would feed it does nothing, and order in YAML matters.

Every consideration then scores every surviving candidate.

## Scoring

Each consideration returns a raw score, its curve reshapes that into 0 to 1, and the reshaped values are combined as a **running geometric mean**:

```
adjusted = clamp(pow(conScore, 1 / considerationCount), 0, 1)
score   *= adjusted
```

Taking the n-th root of every term up front means the running product only ever decreases and equals the true geometric mean once all terms are applied. Two consequences follow, and both are load-bearing:

- **any consideration returning 0 kills the candidate outright.** This is why `BoolCurve` gates such as `TargetAccessibleCon` work as hard filters even though they are scoring terms.
- **the loop early-outs.** When `bestOnly` is set (the default) and a candidate's running score has already fallen below the best seen, scoring stops for that candidate. Cheap considerations are therefore worth listing before expensive ones such as `TargetInLOSCon`.

`UtilityResult.GetHighest` returns the winner, or `EntityUid.Invalid` if nothing scored above zero. `GetLowest` exists and is not used by any shipped query.

### Curves

| Curve | Behavior |
|---|---|
| `BoolCurve` | greater than 0 becomes 1, else 0 |
| `InverseBoolCurve` | exactly 0 becomes 1, else 0 |
| `QuadraticCurve` | `clamp(slope * (x - xOffset)^exponent + yOffset, 0, 1)`; defaults `slope: 1`, `exponent: 1`, `yOffset: 0`, `xOffset: 0` |
| `PresetCurve` | indirection to a `utilityCurvePreset` prototype |

Two presets ship:

| Preset | Curve | Effect |
|---|---|---|
| `TargetDistance` | `slope: -1`, `exponent: 1`, `yOffset: 1` | linear falloff, near scores 1, at vision radius scores 0 |
| `TargetHealth` | `slope: 1.0`, `exponent: 0.4`, `xOffset: -0.02` | prefers healthier targets on a steep early curve |

`TargetDistanceCon` divides distance by the NPC's current vision radius before curving, so the same preset means different absolute distances for a mouse and a turret.

## Gatherers

Five `UtilityQuery` types can add candidates.

| Type | Adds | Notes |
|---|---|---|
| `ComponentQuery` | entities within vision radius holding all listed components | looks up on the first component then filters the rest with `HasComp`; put the rarest component first |
| `InventoryQuery` | the owner's inventory slots, recursed through children | |
| `NearbyHostilesQuery` | `NpcFactionSystem.GetNearbyHostiles(owner, vision)` | the mob-side target source, see [NPC AI Factions](NPC-AI-Factions) |
| `NearbyNpcTargetsQuery` | entities with `ShipNpcTargetComponent` within `range` (default 2000) | Mono; the ship-side target source. Detailed below |
| `PuddlesQuery` | nothing | dead: `Add` has no case for it, so using it throws `NotImplementedException` |

Vision radius comes from `GetVisionRadiusKey`, which returns `AggroVisionRadius` when a `Target` key exists and `VisionRadius` otherwise.

### `NearbyNpcTargetsQuery`

The ship layer's only target source. It rejects a candidate if any of these hold:

- `NeedGrid` is not `Either` and the candidate's on-grid state does not match it (default is `OnGrid`)
- the candidate is on the querying entity's own grid
- world distance exceeds `range`
- `NeedPower` is set and the candidate is unpowered
- the candidate's grid passes the query's `Blacklist`, which is how the `ShuttleAIIgnore` tag exempts a hull
- **Triad IFF**: the candidate, or the grid it is standing on, is friendly to the querying entity

The IFF check is `_npcFaction.IsEntityFriendly`, applied to the entity first and then its grid, so a faction stamped on a hull covers everything aboard it. Hostile, neutral, and factionless candidates all remain valid, so nothing changes where no factions are authored.

`range` defaults to 2000 in C#. Triad reverted Monolith's doubling to 4000 for performance; the one place still asking for 4000 is the `NearbyShuttleTargetsLongRange` query used by the Quake drone.

> **Important:** `ShipNpcTarget` is declared on six roots: `BaseMobSpecies`, `BaseBorgChassis`, `PlayerSiliconHumanoidBase`, `BaseComputerShuttle`, `ComputerGunneryConsole`, and `DroneController`. A drone therefore attacks any grid carrying a crewmember, a borg, a shuttle console, or a gunnery console. There is no "is this ship armed" test.

## Filters

| Type | Removes |
|---|---|
| `ComponentFilter` | candidates missing any listed component |
| `RemoveAnchoredFilter` | anchored candidates |
| `PuddleFilter` | anything that is not a puddle, or whose solution would fully evaporate |
| `ClothingSlotFilter` | nothing; dead in the same way as `PuddlesQuery`, and its only use is a commented-out query |

## Considerations

Twenty implementations, all scoring one candidate against the owner. `Curve` is required on every one.

| Consideration | Returns | Origin |
|---|---|---|
| `TargetIsAliveCon` | 1 if alive | upstream |
| `TargetIsCritCon` | 1 if critical | upstream |
| `TargetIsDeadCon` | 1 if dead | upstream |
| `TargetHealthCon` | 1 minus damage fraction toward `targetState`, or toward the earliest incapacitating state | upstream |
| `TargetDistanceCon` | distance divided by vision radius, clamped | upstream |
| `TargetInverseDistanceCon` | `1 / (distance + 1)` | Mono |
| `TargetInLOSCon` | 1 if unoccluded within vision radius plus 0.5 | upstream |
| `TargetInLOSOrCurrentCon` | as above, but the existing `Target` inside range always scores 1 | upstream |
| `TargetAccessibleCon` | 0 if inside a container, unless that container is an unwelded entity storage | upstream |
| `TargetMeleeCon` | `damage * attackRate / 100` of the candidate's melee weapon | upstream |
| `TargetAmmoCon` | ammo count over capacity | upstream |
| `TargetAmmoMatchesCon` | 1 if the held ballistic gun's whitelist accepts the candidate | upstream |
| `FoodValueCon` | 1 if edible, open, digestible, and the owner is hungry enough | upstream |
| `DrinkValueCon` | 1 if drinkable, open, not a bad drink, hydration above 1, owner thirsty | upstream |
| `TargetOnFireCon` | 1 if flammable and burning | upstream |
| `OrderedTargetCon` | 1 only for the entity in `CurrentOrderedTarget` | upstream |
| `TurretTargetingCon` | 1 unless the owner's `TurretTargetSettings` exclude the candidate | upstream |
| `GunTargetGoodCon` | 1 if `NPCCombatSystem.InRangeGoodTarget` passes, honoring `shootThroughThreshold` (default 2) | Mono |
| `TargetIsStunnedCon` | 1 if the candidate has the `Stun` status effect | Frontier |
| `TargetIsNotStunnedCon` | the inverse | Frontier |

The class named `TurretTargetingCon` lives in `TargetTargetingCon.cs`, which is a naming mismatch to be aware of when searching.

## The query roster

Fifteen `utilityQuery` prototypes ship.

| Query | Gathers | Used by |
|---|---|---|
| `NearbyMeleeTargets` | hostiles | every melee combat compound |
| `NearbyGunTargets` | hostiles | turret and ranged combat compounds |
| `OrderedTargets` | hostiles, gated on `OrderedTargetCon` | rat servant, ordered-target compounds |
| `NearbyStunTargets` | hostiles, gated on not-stunned | Frontier stun turret |
| `NearbyChimeraMeleeTargets` | hostiles, ignores dead | Mono chimera mobs |
| `NearbyMeleeWeapons` | melee weapons that are items and unanchored | `PickupMeleeCompound` |
| `NearbyGuns` | guns that are items | ranged pickup |
| `InventoryGuns` | guns in the owner's own inventory | ranged combat |
| `NearbyAmmo` | ammo items matching the held gun | reload behavior |
| `NearbyFood` | food | mouse and ruminant compounds |
| `NearbyDrink` | drink | mouse and ruminant compounds |
| `NearbyOnFire` | flammable entities that are burning | firebot |
| `NearbyPuddles` | puddles that will not evaporate | cleanbot |
| `NearbyShuttleTargets` | `NearbyNpcTargetsQuery`, blacklisting the `ShuttleAIIgnore` tag, scored by `TargetInverseDistanceCon` | every ship brain except Quake |
| `NearbyShuttleTargetsLongRange` | as above at `range: 4000`, and **without** the `ShuttleAIIgnore` blacklist | Quake drone only |

> **Note:** `NearbyShuttleTargetsLongRange` declares no `blacklist` and no `considerations`. Missing the blacklist means the Quake ignores the `ShuttleAIIgnore` opt-out that every other drone honors. Missing considerations means every candidate scores a flat 1, so `GetHighest` returns whichever the dictionary happens to order first rather than the nearest.

## The two invocation paths

A query reaches the world in one of two ways, and the difference is entirely about cadence.

**`UtilityOperator`, once per plan.** A primitive task whose operator is `UtilityOperator` runs the query during *planning* and writes two keys as plan effects: `key` (default `Target`) and `keyCoordinates` (default `TargetCoordinates`, written as `EntityCoordinates` anchored to the winner). If nothing scores, the operator returns invalid and the branch fails. This is acquisition.

**`UtilityService`, during execution.** A service attached to a primitive task re-runs the query while the plan continues, writing `key` and optionally `coordinatesKey`. This is re-selection, and it is how a drone switches targets without discarding its attack plan.

Services only fire on updates where `CheckServices` is true, which happens when a completed planning job is discarded in favor of the current plan. In practice that means once per `planCooldown` (0.45 s) on brains with `constantlyReplan: true`, and never on brains without it.

Target *tracking* is unaffected by this pacing. Because `TargetCoordinates` is anchored to the target entity rather than to a snapshot position, a moving target stays tracked every tick. Only target *switching* runs at service cadence.

## Where the code lives

| Concern | Path |
|---|---|
| Pipeline, scoring, all consideration bodies | `Content.Server/NPC/Systems/NPCUtilitySystem.cs` |
| Query prototype | `Content.Server/NPC/Queries/UtilityQueryPrototype.cs` |
| Service definition | `Content.Server/NPC/Queries/UtilityService.cs` |
| Gatherers and filters | `Content.Server/NPC/Queries/Queries/` |
| Consideration types | `Content.Server/NPC/Queries/Considerations/`, `Content.Server/_NF/NPC/Queries/Considerations/` |
| Curves and presets | `Content.Server/NPC/Queries/Curves/` |
| Acquisition operator | `Content.Server/NPC/HTN/PrimitiveTasks/Operators/UtilityOperator.cs` |
| Ship target marker | `Content.Server/_Mono/NPC/HTN/ShipNpcTargetComponent.cs` |
| Query prototypes | `Resources/Prototypes/NPCs/utility_queries.yml`, `Resources/Prototypes/_NF/NPCs/utility_queries.yml`, `Resources/Prototypes/_Mono/NPCs/Shuttle/shuttle.yml`, `Resources/Prototypes/_Mono/NPCs/Shuttle/specific.yml`, `Resources/Prototypes/_Mono/Entities/Mobs/Chimera/htn.yml` |
