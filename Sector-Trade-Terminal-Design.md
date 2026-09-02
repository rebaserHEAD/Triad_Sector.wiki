**Status:** discussion
**Verified:** 2026-09-01 against `origin/feat/persistent-economy-v1` @ `6386c43623`
**Scope:** the two player-facing consoles at the managed POIs: the trade terminal for buying imports and persistent sector stock, and the sale console at the pallets. The money model, the shredder and persistence are on [Market Persistence Design](Market-Persistence-Design) and are not restated here; ship-mounted pallet consoles are out of scope.

The sector trade terminal replaces the cargo request console and the market access terminal at every managed POI. It has two lanes that share one cart and one checkout: imports (the catalog, telepad-delivered) and sector stock (the persistent inventory, crate-machine-dispensed). Selling stays on its own console at the pallets, because the pallets and the telepad or crate machine are two physical stations in the same bay; that console is redesigned in the same vocabulary to show what is on the pallets grouped by what will happen to it, quote the seller-paid levies, and sell with one button.

Mockups of every state are on the design canvas (Sector Trade Terminal, four artboards: the terminal with the imports lane, the terminal with the sector stock lane, the sale console, and the terminal's after-payment state with deliveries pending). The canvas is private to the fork maintainers; ask for the link.

## Why

The cargo request console is the Wizden station-cargo workflow with the money source swapped to the player's bank. A player picks a product, fills in Requester and Reason, submits a request, then approves their own request to pay. Both text fields and the approve step exist for a quartermaster who is not the buyer; on Triad the buyer is always the approver, so they are two clicks and two fields of friction. On `feat/persistent-economy-v1` the player now pays list price plus the 15% sector tax (`triad.market.buy_tax`) and the console does not show it.

The persistent market turns the Trade Mall into a second supply lane beside the catalog, and today the two lanes are two unrelated consoles with two unrelated interfaces. A player buying replacement parts and ordering a crate walks between two machines that both dispense into the same bay. The sale console, meanwhile, shows one appraisal total and two multipliers, and says nothing about the disposition the branch now applies to every item or the levies it now deducts from the payout. The branch also added multi-crate dispensing and container-quantized pools, neither of which the market menu explains: the cart shows a slot count against a hard 30 and a pool that is short of a full canister is invisible.

## The interface

Both windows keep the Nano vocabulary of the consoles they replace: `FancyWindow` chrome, the 2 px `#777777` panel borders and `PanelBackgroundLight` rows of the market menu, `LabelKeyText` for keys, the `StripeBack` footer. Nothing new is styled; the redesign is layout and information, not skin.

### The trade terminal

Two columns. The left column is the catalog for the selected lane; the right column is the cart above a deliveries panel. The player-facing name for the persistent inventory is the **warehouse** (user, 2026-09-01); "sector stock" below is the design term for the same thing.

| Element | Imports lane | Warehouse lane |
|---|---|---|
| Source | `CargoProductPrototype` in the console's `AllowedGroups`, 55 products after the cull | the station's `CargoMarketData.MarketDataList`, listings and pool-covered containers |
| Row, countable goods | icon, name, category, fixed cost, Add | icon, name, available quantity, unit price, quantity buttons (1, one stack, 5 stacks, 10 stacks, All) |
| Row, liquids and gases | not applicable | one row per substance: icon, name, pool level in units or moles, a size dropdown, a quantity stepper, the price of the selected size, Add |
| Provenance | none | a `liquid` / `gas` tag on pool rows; loose rounds say which magazines they came from |
| Short pools | not applicable | sizes the pool cannot cover are disabled in the dropdown; the row itself carries no note about them (user, 2026-09-01) |
| Delivery | telepad, one crate per cycle | crate machine, chunked by `CrateCapacity` |
| Filters | category option button, search | kind option button (materials, reagents, gases, parts, ammunition), search |

Liquids and gases are sold by the container, chosen per purchase (user, 2026-09-01). The size ladder is discovered from prototype shape, as the branch's container maps are today, but keeps every size rather than the largest: for a liquid, the empty portable containers with a single solution, by `maxVol` (bottle 30 u, jug 200 u, and the chemical barrel shell at 1,000 u); for a gas, the tanks by `volume` (emergency 0.66 L, extended 1.5 L, double 2.5 L, standard 10 L) and the canister at its authored fill (2,769 mol for nitrogen). Price per size is the fill at the live per-unit price plus the empty shell's estimate, the arithmetic the branch already applies to its one fixed size. A cart line for a pool purchase names the substance and the container ("Omnizine · jug") and costs one slot per container.

The cart holds lines from both lanes, each tagged with its lane and delivery route, with a quantity stepper and a remove button. Sector stock lines show their slot cost; the panel title shows slots used against the ceiling (`CrateCapacity` x `MaxCartCrates`) and the crate count that implies, with a thin fill bar. Import lines count against the station order capacity (`StationCargoOrderDatabaseComponent.Capacity`, 20 outstanding) and the Add button disables at the limit.

The checkout footer is one receipt: subtotal, sector tax as its own line at the replicated rate, the crate fee (`TransactionCost`, per crate) when warehouse stock is in the cart, total, and a single Pay button. The button reads Pay with no amount; the total line directly above it is the amount, and the receipt carries no small print at all, no tax-destination note and no balance-after line (user, 2026-09-01). The balance is in the header. The tax is never folded into a displayed unit price; the row shows list price and the footer shows the spread, so the 15% is legible as policy rather than hidden in the number.

> **Important:** the client displays money; it never computes it. Every figure in the footer arrives in the interface state from the server, which is the only place the tax, fee and rounding are evaluated.

### Deliveries

The old Requests and Orders queues collapse into a read-only Deliveries panel under the cart. It lists what has been paid for and not yet dispensed, by route: telepad items with the linked telepad's countdown on the one it is teleporting, and crate machine chunks as "crate n of m" with the first waiting for pickup and the rest opening as each is taken. The panel is where "where is my stuff" gets answered, which no current console does once the Orders list drains.

### The sale console

A separate machine at the pallets, replacing the cargo sale console's four-line window with the same two-column frame as the terminal. The left column lists what is on the console's pallets, grouped by the disposition the sale will apply, in the order [Market Persistence Design](Market-Persistence-Design) defines them. The player-facing group labels (user, 2026-09-01) are **Direct to Warehouse** (the whitelist tier, listed as-is), **Disassembled** (the shred tier, with the material, reagent and round rows it becomes) and **Direct to Export** (the cash-only roster); the groups carry no explanatory subtitle. Rows carry the appraised value and any levy that applies to them. Like kinds merge into one row with a count, and a merged produce row opens into a per-reagent breakdown beneath it, one line per reagent with the summed units and value (18 tomatoes: Nutriment 126 u, Vitamin 54 u, Water 72 u from the 7/3/4 base solution, more at higher potency), since the reagents are what the sale actually puts in the warehouse (user, 2026-09-01). A contraband crate is the exception: its row reads `UNKNOWN` over a line of scrambling characters (the `[scramble rate=500 length=16 chars="ABCDEF0123456789#@$XZ"/]` tag in `#cc3333`, the species dossiers' "prior incidents" convention) with "manifest accepted" beside it, so the crate reads as carrying a hacked manifest the console cannot decode but still takes (user, 2026-09-01). The right column totals the three groups under the same labels, then quotes the sale as a receipt: appraised value, each department levy as a negative line with its rate, and "you receive", with no small print under it (user, 2026-09-01). A second panel, "warehouse after sale", previews the stock rows the sale creates or tops up, including a pool that will cross a container quantum. A single Sell button sells everything on the pallets; a Re-appraise button refreshes on demand, as today.

## The seam

The terminal is a new `_Triad` console prototype carrying a new `SectorTradeTerminalComponent` and a new UI key, placed beside the two existing server components it fronts on the same entity: `CargoOrderConsoleComponent` and `MarketConsoleComponent`. A new server `SectorTradeTerminalSystem` owns the terminal's messages and state and calls into `CargoSystem` and `MarketSystem` through public methods extracted from the existing handlers; it does not re-raise their BUI messages. The two old consoles keep their prototypes and interfaces, because a player-placed market console still needs them.

The sale console keeps `CargoPalletConsoleComponent` and its sell and appraise messages; only its state and window change. `CargoPalletConsoleInterfaceState` grows the per-entity rows, the levy lines and the shelf-after-sale preview, and the pallet menu is replaced by the new two-column window. Ship-mounted pallet consoles get the same window, with the disposition groups collapsing to a single cash-only group where the grid has no market.

```mermaid
flowchart LR
  UI[Terminal BUI] -- Add / Remove / Pay --> T[SectorTradeTerminalSystem]
  T -- imports: order pre-approved --> O[CargoSystem.Orders]
  O --> P[Telepad drains the order DB]
  T -- stock: reserve / release / purchase --> M[MarketSystem]
  M --> C[Crate machine chunks]
  T -- one state --> UI
  SUI[Sale console BUI] -- Appraise / Sell --> S[CargoSystem.Shuttle pallets]
  S -- classify + appraise --> SUI
```

**Cart.** Import lines live on the terminal component as (product id, quantity); nothing touches the order database until Pay. Countable warehouse lines are the existing `MarketConsoleComponent.CartDataList`, so the reservation semantics, the persistence snapshot folding and the `ComponentShutdown` return-to-shelf all carry over unchanged.

**Pools.** Sized containers change the pool model the branch built: pools stop converting into listings at intake and become the stock themselves. A pool cart line is a new shape, (container prototype, pool key, fill, quantity); cart-add debits the pool by fill times quantity and remove credits it back, the reservation rule [Market Persistence Design](Market-Persistence-Design) already states for container quanta. At dispense the crate machine spawns the empty container and fills it from the pool through the solution and gas systems instead of spawning a pre-filled prototype. Persistence needs nothing (pools are already rows) and capture needs nothing (the line is still `reagent:<id>` or `gas:<id>` with a quantity). The two convert-pool methods and the two largest-container maps in `MarketSystem.Triad.Shred.cs` retire in favour of a size ladder per substance kind.

**Pay.** The server checks the player's balance against the whole total first, then runs the two purchases in sequence as they run today: the imports as a `CargoOrder` record (the order is inserted already approved, approver set to the buyer, so the telepad drains it) and the stock as a `MarketCrate` record through the existing chunked dispense. Each keeps its own tax split and its own ledger line. The player sees one receipt; the ledger and the market tables see two transactions, which is what the dashboard already reads.

**State.** One `SectorTradeTerminalInterfaceState` carries the balance, both cart lists, the server-computed footer (subtotal, tax, fee, total, balance after), the slot and capacity figures, and the delivery queue (approved orders for this console with the linked telepad's remaining delay, and the crate machine's pending chunk summaries). Import product rows come from prototypes on the client as today. The sale console's state carries per-root-entity rows with disposition, value and levy, the group totals, the receipt and the shelf-after-sale preview.

**Sale preview.** The disposition decision currently runs inside `MarketSystem.UpsertMetadata` at sale time. It is extracted into a pure classification (entity to shelf, shred or cash) that appraisal can call without mutating anything; the shelf-after-sale preview runs the price manifest the shredder already collects and maps it to pool rows without crediting them. Appraisal stays on demand (the Re-appraise button and window open), never per tick, for the entity-spam reason the current handler documents.

**Placement.** The Trade Mall's request computer and market access terminal become one terminal beside the telepad and crate machine; its sale console stays at the pallets with the new window. Edison's request computer and market console become one terminal; Venmar's market console becomes a terminal. Map edits only; the old prototypes stay declared.

## Decisions

| Decision | State |
|---|---|
| One terminal fronting imports and sector stock, with one cart and one checkout | locked (user, 2026-09-01) |
| Request, Reason, Requester and Approve removed; add to cart then Pay | locked (user, 2026-09-01) |
| Selling stays on its own console at the pallets: the pallets and the dispensers are two physical stations in the bay | locked (user, 2026-09-01) |
| The sale console is redesigned in the terminal's vocabulary, showing dispositions and levies | locked |
| Player-facing vocabulary: the persistent inventory is the Warehouse; sale groups are Direct to Warehouse, Disassembled, Direct to Export; Pay and Sell buttons carry no amount | locked (user, 2026-09-01) |
| Tax shown as a footer line, never folded into unit prices; all money computed server-side | locked |
| Pay runs two purchases with two records rather than one merged record | locked |
| Old console prototypes and interfaces stay for ship-mounted use | locked |
| Liquids and gases list per substance with a size dropdown and a quantity; the pool is the stock and containers fill at dispense | locked (user, 2026-09-01) |
| The sale console merges like kinds and breaks merged produce down per reagent | locked (user, 2026-09-01) |
| The fill pressure a dispensed gas tank is filled to (it sets the moles per tank size and therefore the price) | open |
| Whether Pay keeps the old `AccessReader` gate the Approve button had (recommend no: the terminals are public POI fixtures) | open |
| Whether the order printout's Requester and Reason lines fill from the buyer and a fixed string, or the label drops them | open |
| Whether the emag interaction on the order console (hides the approver) carries over or is dropped with Approve | open |
| Sector stock kind filter roster | open |

## Rejected

**Two buy consoles with a shared visual language.** Cheaper (no new server system, shared cart and footer controls only), but the player still walks between two machines that dispense into the same bay, and the Deliveries answer stays split across two screens. The whole point of the persistent market is that the mall is one marketplace.

**A Sell tab inside the terminal.** Proposed and withdrawn the same day: the pallets are their own physical station in the bay, and a console that sells what is on the pallets belongs at the pallets, not at the dispenser across the room. The sale console keeps its component and messages and takes only the new window.

**One merged withdrawal and one merged record for a mixed cart.** A mixed transaction kind would break the `CargoOrder` / `MarketCrate` split the market dashboard reads, and the tax splits would need a new attribution rule. Two records behind one receipt cost nothing the player can see.

**Client-side tax arithmetic from the replicated cvar.** Two places evaluating rounding on money is one too many; the server already computes the taxed total for the market state on the branch, and the terminal state extends that to every line.

**Deliveries as a popup or chat line.** The telepad drains one crate per cycle over minutes and a multi-crate purchase opens the machine several times; a transient message cannot hold that.

## Verification status

**Designed, not built.** Nothing on any branch implements the terminal; the mockups are hand-drawn from the two existing menus' XAML and the branch's server code. Figures that are real: the 15% rate (`triad.market.buy_tax`), the 600 credit crate fee (`MarketConsoleComponent.TransactionCost`), 30 slots per crate (`CrateCapacity`), the 10-crate cart ceiling (`MaxCartCrates`), the 20-order station capacity (`StationCargoOrderDatabaseComponent.Capacity`), the 55 surviving imports (counted on the branch at the stamp), and the canister fill of 2,769 mol quoted from the persistence design. Every other number on the mockups (balances, stock quantities, appraisals) is illustrative; the Trade Mall ships empty.

**Supersedes part of the persistence design once built.** The "pools convert into real listings whenever they cover a full quantum" paragraph on [Market Persistence Design](Market-Persistence-Design) describes what the branch does today; the sized-container model above replaces it, and that page is re-stamped when this ships.

**Not measured.** Whether the telepad's remaining delay and the crate machine's pending chunks can be surfaced without a per-tick state push; the plan is to push on change (approve, dispense, chunk open) and let the client count the telepad delay down locally from the last known value.

## Open questions

1. Does the Sell preview's pure classification stay in step with `UpsertMetadata` once both exist, or should `UpsertMetadata` be rewritten to call it so there is one decision?
2. The persistence design's third open question (does a canister fit through the crate machine) now also gates a visible promise on the sale console's shelf-after-sale panel.
3. Does Edison's terminal show the sector-global gas pools in its sector stock lane, or only the Trade Mall's terminal, given gas sold at Edison stocks the mall?

## Upstream surface

New code lives in `Content.Shared/_Triad/Market/`, `Content.Server/_Triad/Market/` and `Content.Client/_Triad/Market/`. The Triad-marked edits are method extractions only: `CargoSystem.Orders` (add an approved order and compute the taxed cost from outside the message handler), `CargoSystem.Shuttle` (a per-entity appraisal with disposition and levy beside `GetPalletGoods`), `MarketSystem.MarketConsole` (cart reserve and release callable by the terminal) and `MarketSystem.CrateMachine` (purchase callable with an explicit console). `CargoPalletConsoleInterfaceState` and the client pallet menu are upstream files that take Triad-marked additions and a replacement window. No upstream message or component is changed, so a merge from `upstream` fights the extraction seams and the pallet state only. The three POI maps take one terminal each in place of two consoles.

## Related pages

- [Market Persistence Design](Market-Persistence-Design), the money model, list tiers and pools the terminal presents
- [Market Data System Design](Market-Data-System-Design), the capture kinds the two-record Pay preserves
