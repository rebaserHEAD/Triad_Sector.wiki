**Status:** published
**Verified:** 2026-08-27 against `feat/triad-market-data-system` @ `864b0ad062`; per-claim stamps in Verification status
**Scope:** capturing every currency transaction on the server into the database, and the in-game surface other systems query it through. The table shapes, indexes, and write path are on [Market Data Schema Design](Market-Data-Schema-Design). Changing any existing price, tax rate, or payout is out of scope; this system observes the economy, it does not tune it.

The economy in this fork remembers wallets and forgets everything else. Player balances persist across rounds in Postgres, but what anything traded for, how much of it moved, where, and at what modifier is gone the moment the round ends. This page proposes recording every currency transaction as a durable fact, so the sector can eventually price itself from what actually happened.

## The whole idea

Record every money-moving act as a transaction row with its line items and its payout inputs, written through a queue that never blocks the game thread. Roll those rows into a small per-prototype daily statistic that the server loads once at round start into memory. Systems that need to know what something is worth read that projection synchronously, and never touch the database.

## Why the current picture does not answer anything

**Balances are persistent; markets are amnesiac.** `BankBalance` is a column on the profile table (`Content.Server.Database/Model.cs:392`), and every `TryBankWithdraw` or `TryBankDeposit` writes the whole character profile back through `ServerPreferencesManager.SetProfile`. So Credits survive rounds. Prices, supply, demand, and the sector accounts do not.

**The ledger that exists is an aggregate counter.** `BankSystem.AddLedgerEntry` in `Content.Server/_NF/Bank/BankSystem.Ledger.cs` keeps a `Dictionary<(SectorBankAccount, LedgerEntryType), int>` on the sector service entity and `CleanupLedger` wipes it at round restart. It answers "how much did the TDF earn from vendor tax this round" and nothing else: no actor, no timestamp, no item, no unit price, no link from a tax back to the sale that produced it.

**Money moves through four substrates and only one is instrumented.**

| Substrate | Where value lives | Instrumented today |
|---|---|---|
| Player bank | `BankAccountComponent.Balance`, persisted on the profile | no |
| Sector accounts | `SectorBankComponent`, in memory, round-scoped | aggregate only |
| Physical cash | `Credit` stacks spawned and consumed | no |
| Store balances | `StoreComponent.Balance`, `FixedPoint2` per currency | no |

**The largest single payout touches no bank at all.** `CargoSystem.OnPalletSale` computes the price, deposits four sector taxes, then calls `_stack.Spawn((int)price, ...)`. The seller's money is a physical object, and nothing records that the biggest transaction in the game happened.

## What moves money

Nineteen sites, traced 2026-08-27. Every one is a capture point.

| Chokepoint | Call sites | Carries a reason |
|---|---|---|
| `TrySectorDeposit` | 15 | yes, `LedgerEntryType` |
| `TrySectorWithdraw` | 6 | yes |
| `TryBankWithdraw` | 10 | no |
| `TryBankDeposit` | 5 | no |
| `TryBankWithdrawAllowDebt` | 0 | dead code |
| `AddLedgerEntry` | 3, all inside `BankSystem.Sector.cs` | not applicable |

The sector pair already takes a `LedgerEntryType`, so widening `AddLedgerEntry` to emit a full record captures all 21 sector sites without editing any of them. The player-bank pair does not, and the context lives at the caller, so those four methods gain an optional part-filled `MarketRecord`. The caller states its kind; the money and the actor are filled at the chokepoint where the balance actually changes. That is one signature change and 15 one-line call site edits. A caller passing nothing still produces a minimal row, because an unattributed movement is a movement and dropping it would make the totals wrong.

Six sites carry payout arithmetic worth replaying rather than just recording:

- `MedicalBountySystem.RedeemMedicalBounty` walks `damageable.Damage.DamageDict` subtracting `PenaltyPerPoint` per damage type.
- `CargoSystem.OnPalletSale` stacks a vending discount, `MarketModifier.Mod`, `IgnoreMarketModifierComponent`, `TradeCrateWildcardDestinationComponent`, and four tax accumulators that can go negative into penalties.
- `VendingMachineSystem.AuthorizedVend` resolves a price three ways in sequence and discards the losers.
- `PowerTransmissionSystem.Update` converts accumulated joules to Credits through a rate curve.
- `ShipyardSystem.OnSellMessage` applies a base sale rate, then per-account tax against the pre-rate figure, then floors at zero.
- Grid appraisal appears at three sites and is ground truth for what a hull plus contents is worth.

> **Note:** hand-to-hand cash, stacks dropped on the floor, and anything paid outside a console are invisible and always will be. This system measures the formal economy only, and total Credits will never reconcile.

## Currencies in scope

Nine `currency` prototypes exist. Four are in scope.

| Prototype | What it is | Listings priced in it | Track |
|---|---|---|---|
| `Speso` | Credits, the real thing | 0, spent on the bank rail | yes |
| `Spesso` | counterfeit Credits (`SpaceCashCounterfeit`) | 0 | yes |
| `Telecrystal` | syndicate uplink | 157 | yes |
| `TriadCommerceCredit` | the TDF uplink currency, our equivalent of Frontier's FMC | 89 | yes |
| `WizCoin` | wizard | 26 | no |
| `StolenEssence` | revenant | 3 | no |
| `FederationMilitaryCredit` | Frontier's security currency | 0 | no |
| `Doubloon` | pirate, in-content "Data Chits" | 0 | no |
| `DebugDollar` | debug | 0 | no |

MonoCoins are excluded and exclude themselves: they are not a `CurrencyPrototype`, they have their own system, their own table keyed on `UserId`, and their own network messages. No filter logic is needed.

`Spesso` is kept despite being unspendable, because counterfeit inflow measured against real inflow is a forgery signal available no other way.

> **Important:** the tracked set is a cvar allowlist keyed on prototype id, not a compile-time enum. Content can add a currency without a migration, and either of the two bugs below can be fixed without one.

## Location

Location is already encoded and costs no engine change.

Pallet consoles are POI infrastructure, not ship equipment: 11 prototypes, 39 placements across 17 maps, of which 27 placements across 14 maps are non-dev, and every one of those sits on a POI, outpost, trade station, or dungeon. Zero sit on player hulls. The market tier is the prototype id itself (`ComputerPalletConsoleNFVeryHighMarket` and its five siblings), authored per map.

So location is two columns, `console_proto` and `location_name`, both free at every site. `location_name` comes from `GetOwningStation` plus `MetaData`, which `PointOfInterestSystem.TrySpawnPoiGrid` sets from `PointOfInterestPrototype.Name`. Cardinality is 14 maps and six tiers.

Vending machines are the one surface where the hull question is still live, since they are general furniture and do sit on ships. They carry `MarketModifier` and `GetEstimatedVendPrice` overrides the base price, so they are a genuine price surface rather than only a sink.

## Decisions

| Decision | State | Reasoning |
|---|---|---|
| Enum values persist as text, not ints | locked | `LedgerEntryType` is a `byte` enum already renumbered twice by mid-list insertions, most recently `PowerTransmission`. Persisting ints silently relabels history on the next one |
| Amounts are `long` minor units | locked | the bank is `int`, store balances are `FixedPoint2` hundredths, one column holds both |
| `occurred_at` denormalized onto line rows | locked | every pricing and rollup query starts from a line and filters by time; without it they all join the largest table |
| Currency and prototype stored as strings | locked | content adds currencies and prototypes without a migration |
| Taxes are splits of one transaction, not separate transactions | locked | one pallet sale fires up to eight sector calls; recorded separately the link back to the sale is destroyed, which is the existing ledger's exact failure |
| Tick income is a balance sample, not transactions | locked | 5 accounts at a 10 s interval (`AccountIncreaseInterval`) is 1,800 rows/hour, roughly 40 % of the corpus, and fully reconstructible from `IncreasePerSecond` |
| Line items ship in v1 | locked, implemented | without lines there is no rollup, no projection, and no in-game consumer, leaving a Grafana-only feature |
| Character creation is a recorded transaction | locked | `DefaultBalance` is 75,000 per character, minted from nothing at every spawn, and it dominates every inflow chart if omitted |
| Retention window default | open | raw rows are bounded, `market_price_stat` is permanent; the number is unset |
| Whether the rollup runs at round end or on a cron | open | round end is simplest and the deploy pipeline already restarts there |
| What pricing policy consumes the projection | open | deliberately separate from the data surface so the model can change without touching capture |

## Rejected

**A prototype dimension table.** Would shrink `entity_proto` from roughly 20 bytes to 4 across the line table. At an estimated 10 to 30M rows a year that buys a few hundred megabytes and costs a join in every Grafana panel and every rollup. Revisit past roughly 100M line rows, by which point retention should have made the raw table cold.

**Table partitioning.** Not at this volume. BRIN indexing gets most of what partitioning is usually reached for here, and partitioning stays a v2 lever.

**Enums as integers.** Rejected on correctness rather than size, per the decisions table.

**A POI identity component.** Proposed, then withdrawn once placement data showed pallet consoles sit only on 14 authored maps and the station name is copied straight off `PointOfInterestPrototype.Name`. Adding an engine-side component to recover an id we can already infer is unjustified scope.

**Per-item lines for loadout spawns.** Loadout prices come from `LoadoutPrototype.Price`, a constant, so per-item lines carry no price signal. Loadout popularity is a different question and deserves its own narrow table if anyone wants it.

**Blocking on the write.** Never seriously considered, but stated so nobody proposes it: the game thread enqueues and never awaits.

## Verification status

**Measured, on this repo, 2026-08-27 against `feat/triad-market-data-system` @ `87d5e01467`.** All call-site counts in the chokepoint table, via Roslyn call-graph queries. The currency roster and listing counts, via the prototype index. Pallet console placement counts and their maps. The 150 prototypes carrying `MarketModifier`. The four prototypes carrying `DriftingPrice`. `AccountIncreaseInterval` at 10 s and five live `SectorBankAccount` values. `DefaultBalance` at 75,000. `BankBalance` as a profile column and its write path through `SetProfile`. The `ev.Handled` short-circuit in `PricingSystem.GetPrice`.

**Reasoned, not measured.** That the six payout sites listed above are the only ones whose arithmetic is worth replaying. That `location_name` is stable enough to serve as a location key, which rests on only one of five `TrySpawnPoiGrid` call sites passing `overrideName`.

**Estimated, explicitly not measured.** Row volume. The tick-income figure of 1,800 rows/hour is measured; the player-activity figures behind the 10 to 30M rows a year estimate assume 40 players and one money action per player per three minutes. Both need re-checking against a live round, and if real volume is several times the estimate, partitioning moves from v2 to v1.

**Not attempted.** Whether Grafana has a Postgres datasource pointed at `ss14_triad`. The Grafana API is currently refusing connections with a TLS certificate verification failure, so this is unknown rather than absent.

**No prior art found.** Two searches across the SS14 fork family and the hosting ecosystem turned up persistent *balances* in the Frontier lineage and an open upstream discussion on a credit economy, but nothing persisting market state. This design cannot lean on a proven shape and should not imply it does.

## Open questions

1. What retention window do raw transactions and lines get, and does anything need them beyond the rollup?
2. Does the pricing policy replace `DriftingPriceSystem` or sit beside it behind a cvar during comparison?
3. Should refused transactions feed demand analysis, given they are deliberately excluded from the price index?
4. What does the market console's existing `CargoMarketDataComponent.MarketDataList` become once a durable corpus exists? It is a per-station, round-scoped, in-memory version of the same idea.
5. Does the counterfeit signal justify surfacing anything in-game, or is it admin-only?

## Upstream surface

**The bank is Frontier's.** Adding a `LedgerEntryType` parameter to `TryBankWithdraw` and `TryBankDeposit` edits `Content.Server/_NF/Bank/BankSystem.cs`, which upstream also modifies. Defaulted so sibling call sites still compile, and marked `// Triad:`.

**The ledger is Frontier's.** Widening `AddLedgerEntry` in `BankSystem.Ledger.cs` must leave its dictionary behaviour and the ledger printout byte-for-byte unchanged, because the sector BUI reads them.

**The cargo sell loop is upstream's, carrying Frontier and Mono edits.** Capturing line items rides the existing walk in `SellPallets`, which already calls `_pricing.GetPrice` per entity and discards everything but the sum.

**The database schema is shared.** New tables and a migration land in `Content.Server.Database`, which every fork in the chain also migrates. Both providers in the same change, or the snapshot desyncs and the next migration anyone writes is malformed.

**`PricingSystem` is upstream's.** The market price provider subscribes to `PriceCalculationEvent` and must set `Handled`, because `GetPrice` returns early on it and otherwise adds materials, solutions, stack, and static price on top.

## Two bugs found while tracing

Neither belongs on this branch; both want their own issue.

**Dead-drop rewards pay a currency nothing prices.** `ForensicScannerSystem.GiveReward` awards `FederationMilitaryCredit`. Triad swapped the TDF uplink and contraband turn-in to `TriadCommerceCredit` but not the payout. Worse, both currencies' display keys resolve to the string `TCC`, so a player earns something labelled TCC that their TCC uplink refuses, with no message explaining why.

**The pirate uplink is an empty store.** `StorePresetPirateUplink` whitelists `Doubloon` and declares six `UplinkPirate*` categories. `UplinkPirateWeapons` appears in exactly two places, its category declaration and the preset. No listing anywhere carries it.

Two dead prototypes turned up alongside them: `ComputerPalletConsoleNFMarket` and `ComputerTabletopPalletConsoleNFLowMarket` have zero placements anywhere.

## Related pages

- [Market Data Schema Design](Market-Data-Schema-Design), the tables, indexes, write path, retention, and the in-game query surface
- [Drydock System Design](Drydock-System-Design), the other database-backed system on this fork and the source of the `RunTriadDbCommand` seam this one reuses
