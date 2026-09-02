**Status:** discussion
**Verified:** 2026-09-01 against `origin/feat/persistent-economy-v1` @ `6386c43623`
**Scope:** the player-facing console for buying imports, buying persistent sector stock, and selling off pallets at the managed POIs. The money model, the shredder and persistence are on [Market Persistence Design](Market-Persistence-Design) and are not restated here; ship-mounted pallet consoles are out of scope.

One console, the sector trade terminal, replaces the cargo request console, the market access terminal and the cargo sale console at every managed POI. Buy has two lanes that share one cart and one checkout: imports (the catalog, telepad-delivered) and sector stock (the persistent inventory, crate-machine-dispensed). Sell shows what is on the pallets grouped by what will happen to it, quotes the seller-paid levies, and sells with one button.

Mockups of every state are on the design canvas (Sector Trade Terminal, four artboards: Buy with the imports lane, Buy with the sector stock lane, Sell, and the after-payment state with deliveries pending). The canvas is private to the fork maintainers; ask for the link.

## Why

The cargo request console is the Wizden station-cargo workflow with the money source swapped to the player's bank. A player picks a product, fills in Requester and Reason, submits a request, then approves their own request to pay. Both text fields and the approve step exist for a quartermaster who is not the buyer; on Triad the buyer is always the approver, so they are two clicks and two fields of friction. On `feat/persistent-economy-v1` the player now pays list price plus the 15% sector tax (`triad.market.buy_tax`) and the console does not show it.

The persistent market turns the Trade Mall into a second supply lane beside the catalog, and today the two lanes are two unrelated consoles with two unrelated interfaces, plus a third for selling. A player doing one trade (sell salvage, buy replacement parts, order a crate) walks between three machines. The branch also added multi-crate dispensing and container-quantized pools, neither of which the market menu explains: the cart shows a slot count against a hard 30 and a pool that is short of a full canister is invisible.

## The interface

The window keeps the Nano vocabulary of the two consoles it replaces: `FancyWindow` chrome, the 2 px `#777777` panel borders and `PanelBackgroundLight` rows of the market menu, `LabelKeyText` for keys, the `StripeBack` footer. Nothing new is styled; the redesign is layout and information, not skin.

### Buy

Two columns. The left column is the catalog for the selected lane; the right column is the cart above a deliveries panel.

| Element | Imports lane | Sector stock lane |
|---|---|---|
| Source | `CargoProductPrototype` in the console's `AllowedGroups`, 55 products after the cull | the station's `CargoMarketData.MarketDataList`, listings and pool-covered containers |
| Row | icon, name, category, fixed cost, Add | icon, name, available quantity, unit price, quantity buttons (1, one stack, 5 stacks, 10 stacks, All) |
| Provenance | none | a `from the gas pool` / `from the reagent pool` tag on container listings; loose rounds say which magazines they came from |
| Short pools | not applicable | a dimmed row with the pool's fill against the container's quantum, so sellers can see what the shelf is short of |
| Delivery | telepad, one crate per cycle | crate machine, chunked by `CrateCapacity` |
| Filters | category option button, search | kind option button (materials, reagents, gases, parts, ammunition), search |

The cart holds lines from both lanes, each tagged with its lane and delivery route, with a quantity stepper and a remove button. Sector stock lines show their slot cost; the panel title shows slots used against the ceiling (`CrateCapacity` x `MaxCartCrates`) and the crate count that implies, with a thin fill bar. Import lines count against the station order capacity (`StationCargoOrderDatabaseComponent.Capacity`, 20 outstanding) and the Add button disables at the limit.

The checkout footer is one receipt: subtotal, sector tax as its own line at the replicated rate, the crate fee (`TransactionCost`, per crate) when sector stock is in the cart, total, the balance after payment, and a single Pay button carrying the total. A one-line note says where the tax goes. The tax is never folded into a displayed unit price; the row shows list price and the footer shows the spread, so the 15% is legible as policy rather than hidden in the number.

> **Important:** the client displays money; it never computes it. Every figure in the footer arrives in the interface state from the server, which is the only place the tax, fee and rounding are evaluated.

### Deliveries

The old Requests and Orders queues collapse into a read-only Deliveries panel under the cart. It lists what has been paid for and not yet dispensed, by route: telepad items with the linked telepad's countdown on the one it is teleporting, and crate machine chunks as "crate n of m" with the first waiting for pickup and the rest opening as each is taken. The panel is where "where is my stuff" gets answered, which no current console does once the Orders list drains.

### Sell

The left column lists what is on the console's pallets, grouped by the disposition the sale will apply, in the order [Market Persistence Design](Market-Persistence-Design) defines them: listed on the shelf, decomposes into stock (with the material, reagent and round rows it becomes), and cash only. Rows carry the appraised value and any levy that applies to them. The right column totals the three groups, then quotes the sale as a receipt: appraised value, each department levy as a negative line with its rate, and "you receive". A second panel, "shelf after sale", previews the stock rows the sale creates or tops up, including a pool that will cross a container quantum. One button sells everything on the pallets; a Re-appraise button refreshes on demand, as today.

## The seam

The terminal is a new `_Triad` console prototype carrying a new `SectorTradeTerminalComponent` and a new UI key, placed beside the three existing server components it fronts on the same entity: `CargoOrderConsoleComponent`, `MarketConsoleComponent` and `CargoPalletConsoleComponent`. A new server `SectorTradeTerminalSystem` owns the terminal's messages and state and calls into `CargoSystem` and `MarketSystem` through public methods extracted from the three existing handlers; it does not re-raise their BUI messages. The three old consoles keep their prototypes and interfaces, because ship-mounted pallet consoles and any player-placed market console still need them.

```mermaid
flowchart LR
  UI[Terminal BUI] -- Add / Remove / Pay / Sell --> T[SectorTradeTerminalSystem]
  T -- imports: order pre-approved --> O[CargoSystem.Orders]
  O --> P[Telepad drains the order DB]
  T -- stock: reserve / release / purchase --> M[MarketSystem]
  M --> C[Crate machine chunks]
  T -- sell: classify + appraise --> S[CargoSystem.Shuttle pallets]
  T -- one state --> UI
```

**Cart.** Import lines live on the terminal component as (product id, quantity); nothing touches the order database until Pay. Stock lines are the existing `MarketConsoleComponent.CartDataList`, so the reservation semantics, the persistence snapshot folding and the `ComponentShutdown` return-to-shelf all carry over unchanged.

**Pay.** The server checks the player's balance against the whole total first, then runs the two purchases in sequence as they run today: the imports as a `CargoOrder` record (the order is inserted already approved, approver set to the buyer, so the telepad drains it) and the stock as a `MarketCrate` record through the existing chunked dispense. Each keeps its own tax split and its own ledger line. The player sees one receipt; the ledger and the market tables see two transactions, which is what the dashboard already reads.

**State.** One `SectorTradeTerminalInterfaceState` carries the balance, both cart lists, the server-computed footer (subtotal, tax, fee, total, balance after), the slot and capacity figures, the delivery queue (approved orders for this console with the linked telepad's remaining delay, and the crate machine's pending chunk summaries), and, for Sell, per-root-entity rows with disposition, value and levy plus the shelf-after-sale preview. Import product rows come from prototypes on the client as today.

**Sell preview.** The disposition decision currently runs inside `MarketSystem.UpsertMetadata` at sale time. It is extracted into a pure classification (entity to shelf, shred or cash) that appraisal can call without mutating anything; the shelf-after-sale preview runs the price manifest the shredder already collects and maps it to pool rows without crediting them.

**Placement.** The Trade Mall's three consoles become one terminal; Edison's request computer and market console become one terminal whose Sell tab reports no pallets if the grid has none; Venmar's market console becomes a terminal. Map edits only; the old prototypes stay declared.

## Decisions

| Decision | State |
|---|---|
| One terminal fronting imports, sector stock and pallet sale, with one cart and one checkout | locked (user, 2026-09-01) |
| Request, Reason, Requester and Approve removed; add to cart then Pay | locked (user, 2026-09-01) |
| Sell tab in the same terminal | locked (user, 2026-09-01) |
| Tax shown as a footer line, never folded into unit prices; all money computed server-side | locked |
| Pay runs two purchases with two records rather than one merged record | locked |
| Old console prototypes and interfaces stay for ship-mounted use | locked |
| Whether Pay keeps the old `AccessReader` gate the Approve button had (recommend no: the terminals are public POI fixtures) | open |
| Whether the order printout's Requester and Reason lines fill from the buyer and a fixed string, or the label drops them | open |
| Whether the emag interaction on the order console (hides the approver) carries over or is dropped with Approve | open |
| Sector stock kind filter roster | open |

## Rejected

**Two consoles with a shared visual language.** Cheaper (no new server system, shared cart and footer controls only), but the player still walks between three machines to complete one trade, and the Deliveries answer stays split across two screens. The whole point of the persistent market is that the mall is one marketplace.

**One merged withdrawal and one merged record for a mixed cart.** A mixed transaction kind would break the `CargoOrder` / `MarketCrate` split the market dashboard reads, and the tax splits would need a new attribution rule. Two records behind one receipt cost nothing the player can see.

**Client-side tax arithmetic from the replicated cvar.** Two places evaluating rounding on money is one too many; the server already computes the taxed total for the market state on the branch, and the terminal state extends that to every line.

**Deliveries as a popup or chat line.** The telepad drains one crate per cycle over minutes and a multi-crate purchase opens the machine several times; a transient message cannot hold that.

## Verification status

**Designed, not built.** Nothing on any branch implements the terminal; the mockups are hand-drawn from the two existing menus' XAML and the branch's server code. Figures that are real: the 15% rate (`triad.market.buy_tax`), the 600 credit crate fee (`MarketConsoleComponent.TransactionCost`), 30 slots per crate (`CrateCapacity`), the 10-crate cart ceiling (`MaxCartCrates`), the 20-order station capacity (`StationCargoOrderDatabaseComponent.Capacity`), the 55 surviving imports (counted on the branch at the stamp), and the canister fill of 2,769 mol quoted from the persistence design. Every other number on the mockups (balances, stock quantities, appraisals) is illustrative; the Trade Mall ships empty.

**Not measured.** Whether the telepad's remaining delay and the crate machine's pending chunks can be surfaced without a per-tick state push; the plan is to push on change (approve, dispense, chunk open) and let the client count the telepad delay down locally from the last known value.

## Open questions

1. Does the Sell preview's pure classification stay in step with `UpsertMetadata` once both exist, or should `UpsertMetadata` be rewritten to call it so there is one decision?
2. The persistence design's third open question (does a canister fit through the crate machine) now also gates a visible promise on the Sell tab's shelf-after-sale panel.
3. Does Edison's terminal show the sector-global gas pools in its sector stock lane, or only the Trade Mall's terminal, given gas sold at Edison stocks the mall?

## Upstream surface

New code lives in `Content.Shared/_Triad/Market/`, `Content.Server/_Triad/Market/` and `Content.Client/_Triad/Market/`. The Triad-marked edits are method extractions only: `CargoSystem.Orders` (add an approved order and compute the taxed cost from outside the message handler), `CargoSystem.Shuttle` (a per-entity appraisal with disposition and levy beside `GetPalletGoods`), `MarketSystem.MarketConsole` (cart reserve and release callable by the terminal) and `MarketSystem.CrateMachine` (purchase callable with an explicit console). No message, state or component upstream owns is changed, so a merge from `upstream` fights nothing beyond the extraction seams. The three POI maps take one console each in place of two or three.

## Related pages

- [Market Persistence Design](Market-Persistence-Design), the money model, list tiers and pools the terminal presents
- [Market Data System Design](Market-Data-System-Design), the capture kinds the two-record Pay preserves
