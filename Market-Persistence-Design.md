**Status:** published
**Verified:** 2026-08-30 against `feat/persistent-economy-v1`; per-claim stamps in Verification status
**Scope:** persistent Trade Mall inventory, real purchase taxation into a sector pot, the inverted list model with manifest shredding, and the smuggling ledger. The storage shape is on [Market Data Schema Design](Market-Data-Schema-Design); long-term material-derived pricing is out of scope beyond the seams it needs.

Make the Trade Mall the sector's marketplace: what players sell there survives round restarts and is buyable next round, taxation becomes money players actually pay rather than printed deposits, and every price modifier flattens to 1.0 so the purchase tax is the only spread.

## The money model

A single purchase tax (`triad.market.buy_tax`, default 15 %) rides on top of list price at market consoles, cargo order consoles, managed-POI vendors and shipyard hull purchases, and the drydock load fee (`triad.load_ship_price`) stops being deleted and joins it. The collected tax is the **sector pot**: zero-storage, split evenly on the spot between TFA, TDF, Medical and Edison with the integer remainder to TFA, arriving in the ledger as `SectorTaxShare`. Passive ticking income is retired for all five accounts and every account opens at zero.

Department activity income stays direct and becomes real: pallet `ItemTax` is deducted from the seller's payout instead of being printed. Two deliberate carve-outs:

- **Contraband sells clean, and BlackMarket never charges a seller.** Anything carrying `Contraband` pays no department coefficient, and `BlackMarket` coefficients are mirror-only deposits on every item, contraband or not (the Fentanyl brick carries no `Contraband` component), so the hidden meter counts the flow while the seller keeps every credit. The negative penalty coefficients (the omniscient pallet debit) are removed outright.
- **Vendors off the managed POIs pay nothing.** `SectorPurchaseTax` marks the five managed stations (Trade Mall, Venmar, Medical Dispatch, Edison, Auric Outpost); vendors anywhere else, player ships included, charge list price untaxed. Vendor markups themselves are untouched; every vendor marks up at 2x or more, so no vendor sells below the flat pallet price.

> **Note:** the `Frontier` account is refaced as the TFA in every player-facing string; the enum member and database text stay `Frontier`. BlackMarket disappears from the creditflow cartridge and ledger printout entirely.

## The inverted list model

The old whitelist/blacklist pair becomes three tiers, decided per sold entity:

1. **Whitelist** (unchanged membership, plus `PointDisk` staying listed): lists as-is. Two guards police it: a seed packet carrying runtime `Seed` data stays export-only rather than respawning as the base variety, and a non-stack item whose live appraisal deviates from its prototype estimate beyond 1 % is carrying state and shreds instead.
2. **Hard-reject roster** (the `blacklist` field): `Currency`, `Contraband`, `Actor`, `Mind`, `MindContainer`, `Body`, `MobPrice`, `XenoArtifact`. Cash-only export, never listed, never shredded.
3. **Everything else shreds, and everything decomposes.** The entity's price manifest (below) breaks it down: material, reagent and gas rows credit per-POI pools, unspawned magazine fill lists as loose rounds, and `authored:`/`unattributed:` value converts to materials through a ladder - the item's cheapest lathe recipe's inputs where one exists, else a synthetic fallback basket (cloth-heavy for clothing, a steel/plastic/glass scrap mix for the rest; deliberately made-up recipes, never offered anywhere). Every material credit is scaled so its value equals the manifest row's value, so the basket choice cannot mint or destroy stock. The unlisted middle (clothing, tools, cells, toys) stops evaporating for cash.

Pools convert into real listings whenever they cover a full quantum: a material pool at one stack's worth lists the stack entity, a reagent pool at a chemical barrel's fill lists the filled barrel at content value plus shell, a gas pool at a canister's fill lists the canister. Container mappings are discovered from prototype shape at startup (largest single-reagent portable container per reagent, largest single-gas canister per gas), never from naming conventions. Remainders stay pooled; nothing is lost. Gas has a second intake beyond the shredder: moles sold at any gas sale point in the sector (Edison's, today) credit the sector market's `gas:` pools, captured as `GasSale` with one line per gas. That is the bluespace gas storage: what Edison buys in stocks the Trade Mall's canister shelf, and the mall never hosts a sale point of its own.

## The price manifest

`PriceCalculationEvent` gains an opt-in `Contributions` list. Ordinary appraisals pass null and pay nothing; a collector that asks gets typed rows (`material:Steel`, `reagent:Omnizine`, `gas:Oxygen`, `entity:CartridgeRifle`, `authored:<proto>`) from the pricing ladder and from the four converted aggregate subscribers (`MaterialStorage`, `BallisticAmmoProvider`, `GasTank`, `GasCanister`). Whatever no row explains surfaces as an `unattributed:<proto>` gap row, so the row sum always equals the price through partial migration and the tracker itself measures what is left to convert. The manifest is simultaneously the shredder's input, the future true-key capture lines, and the seam the long-term derived price table replaces.

## Persistence

`CargoMarketData` gains a `persistKey`; only the Trade Mall carries one (`TradeMall`, set through the `MarketFrontierOutpostPersistent` station prototype, a child rather than a gameMap component override because overrides replace components wholesale and would drop the whitelist). Listings and pools live in `market_inventory`, loaded on station map-init with unknown prototype ids dropped per row, saved dirty-flagged on a ~10 s debounce, and flushed by the station's `ComponentShutdown` at round restart.

Concurrency needs no locks: cart-add already moves stock off the shared list (a reservation), the server is single-threaded, and the save snapshot folds every outstanding console cart back in so reserved-but-unpaid stock survives a crash. A destroyed console returns its cart to the shelf. Purchases dispense as multiple crates: the cart ceiling is several crates' worth of slots and the crate machine opens once per greedily-packed chunk.

Everything is gated behind `triad.market.persist_inventory`, default off until live-verified, the same rollout as `triad.market.enabled`.

## The smuggling ledger

BlackMarket is the smuggling economy's meter, not a department: hidden from creditflow, its tick retired, no pot share. The loop becomes queryable end to end through three captures: `DeadDropSpawn` when a pod arrives (cargo appraised as lines), `PalletSale` with the mirror split when contraband sells openly, and `ContrabandTurnIn` when goods are fenced for TCC, whose speso appraisal deposits to BlackMarket as `SmugglingIncome`.

## Decisions

| Decision | State |
|---|---|
| Buyer-side tax only, 15 % default, one rate for every input | locked |
| Zero-storage pot, remainder to TFA | locked |
| All console market modifiers flat at 1.0; vendor markups untouched | locked |
| Ticking income retired, accounts open at zero, Trade Mall ships empty | locked |
| Contraband sells clean; penalty coefficients removed; BM mirror | locked |
| List model inverted; `Storage`/`StorageFill` off the roster; `PointDisk` stays listed | locked |
| TFA reface is loc-only; enum and DB text stay `Frontier` | locked |
| Voucher purchases untaxed by construction | locked |
| No machine prints under full material cost: material-use efficiency removed from hyperlathes, the industrial ore processor and upgrade kits | locked |
| Gas sold at any sale point credits the sector market's pools; the mall never hosts one | locked |

## Rejected

**A sixth `Sector` account holding the pot.** A balance would sit where nothing can spend it, and draining it on a timer adds a moving part for no observable difference; the zero-storage split shows each department's cut arriving on the source transaction instead.

**Folding BlackMarket into TDF.** TDF is the police; the anti-smuggling bounty and the TCC exchange already put it on the enforcement side, which folding would erase.

**Setting `persistKey` through gameMap station components.** `SpawnEntity` component overrides replace a component wholesale, which would silently drop the market whitelist. Measured against `StationSystem.InitializeNewStation` before the child-prototype route was taken.

**Shredding contraband.** The pools would launder smuggled goods into legal stock; contraband stays a sealed mcguffin sold for cash, with the BM mirror counting the flow.

## Verification status

**Built, 2026-08-30 on `feat/persistent-economy-v1`, flag off.** Every section above is implemented and compiles with zero new warnings: the pot and its five inputs, seller-paid ItemTax with the contraband carve-outs, the inverted disposition with both guards, the shredder and pools with shape-discovered container maps, persistence with the cart-folding snapshot, multi-crate dispensing, the gas and smuggling captures, the BM hiding and TFA reface.

**Tested.** `MarketInventoryStoreTest` round-trips all four inventory kinds and proves delete+insert semantics; `SectorPurchaseTaxTest` pins the buy-tax floor arithmetic, the four-way split with remainder-to-TFA, and a real pallet sale paying seller-side ItemTax with closing splits; the pre-existing `PalletSaleCaptureTest` still covers the line tree.

**Not exercised.** Nothing here has run in-game or against prod; the claims above rest on the compiler, the analyzer gate and the integration tests. Capture lines still read `PricedNode` own-prices rather than manifest keys, so `InferPriceSource` is still in service.

**Estimated, from the 67 h prod capture (rounds 329-337).** At 15 % the pot pools ~470K/h, ~117K per department per hour, 87 % of it drydock load fee. Parity against today: TFA +18 %, TDF -14 %, Medical +23 %, Edison +82 %, BlackMarket -73 %.

## Open questions

1. Does the 15 % rate hold once the terminal cull shrinks the CargoOrder base the simulation was built on?
2. Which prototypes shred to pure residue? Until measured, the answer lives in the `unattributed:` gap rows.
3. Does a gas canister physically fit through the crate machine? `EntityStorage` insertion is the untested assumption under canister listings.

## Upstream surface

**`Content.Server.Database`** gains one table and one migration pair, the same both-providers-in-one-change rule as the original schema. **`PricingSystem`**, **`CargoSystem.Shuttle`**, **`CargoSystem.Orders`**, **`VendingMachineSystem`**, **`GasDepositSystem`**, **`DeadDropSystem`**, **`ContrabandTurnInSystem`** and the four converted price subscribers take `// Triad:` marked edits. New code lives in `Content.Server/_Triad/Bank/` and `Content.Server/_Triad/Market/`. The removed printed-coefficient YAML is commented out, not deleted, so upstream merges surface conflicts.

## Related pages

- [Market Data Schema Design](Market-Data-Schema-Design), the storage this rides on, including `market_inventory`
- [Market Data System Design](Market-Data-System-Design), the capture surface and currency roster
- [Drydock System Design](Drydock-System-Design), where the load fee this pot mostly consists of comes from
