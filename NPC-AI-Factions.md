**Status:** committed
**Verified:** 2026-08-08 against `origin/main` @ `ec7d1b0096`
**Scope:** the faction relation model, how hostility is resolved, per-entity exceptions, and how ship IFF uses all of it. The queries that consume the result are on [NPC AI Utility Queries](NPC-AI-Utility-Queries).

Factions answer one question for the AI: **is this thing a valid target?** Everything else about them, including music selection on the client, is downstream of that.

An entity is in a faction because it carries `NpcFactionMemberComponent` with one or more ids in `factions`. An `npcFaction` prototype declares that faction's relations. Fifty faction prototypes ship, across four files.

## The relation model

`NpcFactionPrototype` has five fields. Three are upstream, two are Monolith additions.

| Field | Default | Meaning |
|---|---|---|
| `friendly` | empty | factions this one will not attack |
| `hostile` | empty | factions this one attacks |
| `neutral` | empty | Mono: exempt from the `defaultHostile` sweep |
| `defaultHostile` | `false` | Mono: treat every faction as hostile except friendly, neutral, and self |
| `defaultHostileIncluded` | `true` | Mono: may other factions' `defaultHostile` sweeps pick this one up |

`defaultHostile` inverts the authoring burden. Without it you list your enemies; with it you list your exceptions and everyone else is an enemy. Most combat factions in the tree set it, which makes `neutral` the field that actually gets edited.

`defaultHostileIncluded: false` is the opt-out for a faction that should exist as an identity without joining anyone's enemy list. `Mouse` and `ShipDrone` are the two that use it.

## Resolution

Relations are resolved twice, at two different times, and the split matters.

**At prototype load**, `NpcFactionSystem.RefreshFactions()` builds a `FrozenDictionary<string, FactionData>`. For a faction with `defaultHostile: true`, `GetHostileFactions` walks every other faction prototype and adds it to the hostile set unless it is neutral, friendly, itself, or carries `defaultHostileIncluded: false`. For a faction without `defaultHostile`, the hostile set is exactly what the prototype declared.

**Per entity**, `RefreshFactions(ent)` runs on `ComponentStartup` and on any prototype reload. It unions the friendly and hostile sets of every faction the entity belongs to, then unions in the entity's own `addFriendlyFactions` and `addHostileFactions`. Those two fields let a prototype extend relations without minting a faction.

> **Important:** membership in several factions is additive on both sides, so an entity can end up friendly and hostile to the same faction. `GetNearbyHostiles` handles this by filtering its own results through `IsEntityFriendly`, on the stated grounds that multiple factions should not be strictly negative. Nothing else does, so a call to `IsFactionHostile` alone can disagree with what actually gets attacked.

Two families of query answer "hostile?" and they are not equivalent:

- `IsEntityFriendly(ent, other)` is **one-way and purely faction-based**. It is true if the two share any faction, or if `ent`'s friendly set contains any of `other`'s factions. It ignores exceptions entirely.
- `IsFactionFriendly` / `IsFactionHostile` / `IsFactionNeutral` require the relation to be **mutual**, and `IsFactionHostile(target, with)` demands that *all* of `with`'s factions be hostile to `target` or that its cached hostile set contains it.

`MakeFriendly` and `MakeHostile` mutate the cached relation at runtime, one way, and trigger a full refresh across every entity.

## Per-entity exceptions

Faction relations are coarse. `FactionExceptionComponent` overrides them for named entities:

| Set | Effect |
|---|---|
| `Ignored` | never attack this entity, even from a hostile faction |
| `Hostiles` | always attack this entity, regardless of faction |

`FactionExceptionTrackerComponent` is the back-pointer, added to the *target*, so that deleting either side cleans up both. Without it a deleted entity would leave a dangling uid in someone's exception set.

`GetNearbyHostiles` layers exceptions on top of faction results: union in `GetHostiles(faction)`, then drop anything in `IsIgnored`.

Two systems write exceptions:

- **`NPCRetaliationSystem`** calls `AggroEntity` when an NPC takes damage from, or is disarmed by, an entity that has a `MobStateComponent` and is not already friendly. If `attackMemoryLength` is set, the grudge expires and `Update` calls `DeAggroEntity`. The current `Update` never removes the entry from `AttackMemories`, which is flagged in an upstream `TODO`, so an expired grudge is re-cleared every tick rather than once.
- **`NPCImprintingOnSpawnBehaviourSystem`** runs on `MapInit`, sweeps `spawnFriendsSearchRadius` for whitelist matches, and adds each to `Ignored`. If `follow` is set it also picks one at random and writes it to the `FollowTarget` blackboard key. This is how a newly spawned animal stops attacking whoever spawned it.

## Where hostility is consumed

| Consumer | Path |
|---|---|
| `NearbyHostilesQuery` | the mob-side target list for every combat compound |
| `NearbyNpcTargetsQuery` | ship IFF, below |
| `NPCSteeringSystem` | avoids steering into friendlies |
| `NPCRetaliationSystem` | will not retaliate against a friendly |
| `HostileNPCDeletionSystem` | Frontier: gibs any NPC hostile to `NanoTrasen` that starts up or is reparented onto a grid with `ProtectedGridComponent.KillHostileMobs` |

## Ship IFF

Ship brains resolve targets through `NearbyNpcTargetsQuery`, which historically had no faction check at all: two armed NPC ships always fought, and escorts were not expressible.

Triad added an IFF block (PR #332). After the geometry and power checks, a candidate is skipped if either of these is friendly to the querying entity:

1. the candidate itself
2. the grid the candidate is standing on

Checking the grid second is what makes a faction stamped on a hull cover everything aboard it. The check is `IsEntityFriendly`, so only *friendly* is excluded. Hostile, neutral, and factionless candidates all remain valid targets, which means the change is a no-op wherever no factions are authored.

Every drone core inherits `NpcFactionMember` with the `ShipDrone` faction from `NpcStationAiRammer`. That faction is deliberately inert:

```yaml
- type: npcFaction
  id: ShipDrone
  defaultHostileIncluded: false
```

No `friendly`, no `hostile`, no `defaultHostile`. It exists so that content *can* declare something friendly to drones later, without changing any behavior today. `defaultHostileIncluded: false` keeps drone cores out of everyone else's `defaultHostile` sweep, so carps and turrets do not newly aggro cores just because the cores gained a faction.

> **Note:** do not add `ShipDrone` to player-side entities such as `DroneController`. NPC drones would immediately stop engaging them.

The older, cruder IFF lever still exists alongside this: the `ShuttleAIIgnore` tag on a grid, blacklisted by the `NearbyShuttleTargets` query. It is per-grid and absolute. The `NearbyShuttleTargetsLongRange` query used by the Quake drone does not declare that blacklist, so the Quake does not honor the tag.

Neither mechanism expresses positive allegiance. There is no "defend this grid" behavior; a friendly faction only makes a drone ignore you.

## Faction files

| File | Count | Contents |
|---|---|---|
| `Resources/Prototypes/ai_factions.yml` | 14 | upstream base set (`NanoTrasen`, `Syndicate`, `Xeno`, `Zombie`, `SimpleHostile`, `SimpleNeutral`, `Passive`, `PetsNT`, `Mouse`, `Dragon`, `Wizard`, `Revolutionary`, `AllHostile`, `Monolithic`), heavily edited by Mono to use `defaultHostile` |
| `Resources/Prototypes/_Mono/ai_factions.yml` | 7 | `CC`, `TSFMC`, `TSFMCTurret`, `USSP`, `USSPTurret`, `MD`, `Chimera` |
| `Resources/Prototypes/_NF/ai_factions.yml` | 22 | Frontier POI and expedition factions |
| `Resources/Prototypes/_Triad/ai_factions.yml` | 7 | `TDF`, `TDFTurret`, `SD`, `SDTurret`, `TIC`, `TICTurret`, `ShipDrone` |

The Triad set follows one shape: each in-universe faction gets a body faction that is `defaultHostile` and neutral to `CC` and `SimpleNeutral`, plus a paired `*Turret` faction that is friendly to the body faction. Turrets are split out so a turret can be hostile to more things than the people it guards are.

## Where the code lives

| Concern | Path |
|---|---|
| Relation resolution, hostility queries | `Content.Shared/NPC/Systems/NpcFactionSystem.cs` |
| Per-entity exceptions | `Content.Shared/NPC/Systems/NpcFactionSystem.Exception.cs` |
| Prototype and cached data | `Content.Shared/NPC/Prototypes/NpcFactionPrototype.cs` |
| Membership component | `Content.Shared/NPC/Components/NpcFactionMemberComponent.cs` |
| Exception components | `Content.Shared/NPC/Components/FactionExceptionComponent.cs`, `FactionExceptionTrackerComponent.cs` |
| Retaliation | `Content.Server/NPC/Systems/NPCRetaliationSystem.cs` |
| Imprinting | `Content.Server/NPC/Systems/NPCImprintingOnSpawnBehaviourSystem.cs` |
| Protected-grid deletion | `Content.Server/_NF/NPC/Systems/HostileNPCDeletionSystem.cs` |
| Ship IFF check | `Content.Server/NPC/Systems/NPCUtilitySystem.cs`, `NearbyNpcTargetsQuery` case in `Add` |
| Faction prototypes | `Resources/Prototypes/ai_factions.yml` and the three fork files above |
| `ShuttleAIIgnore` tag | `Resources/Prototypes/_Mono/tags.yml` |
