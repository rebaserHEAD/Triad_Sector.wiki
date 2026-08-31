**Status:** committed
**Verified:** 2026-08-30 against `feat/persistent-economy-v1`; per-claim stamps in Verification status
**Scope:** the tables, indexes, write path, retention, and in-game query surface for market data. What gets captured and why is on [Market Data System Design](Market-Data-System-Design). Grafana dashboard design is out of scope until the datasource question is settled.

Seven tables, one queue, one in-memory projection. This page is the shape of the storage and the contract other systems read it through. The capture system has been live since 2026-08-27; the seventh table, `market_inventory`, landed with [Market Persistence Design](Market-Persistence-Design).

> **Read [Market Data System Design](Market-Data-System-Design) first.** It carries the capture surface, the currency roster, and the decisions this schema implements.

## The whole idea

Write raw transactions append-only through a bounded queue that never blocks the game thread, the same way `AdminLogManager` already does. Roll them into a small per-prototype daily statistic. Load that statistic once at round start into a frozen dictionary, and let systems read it synchronously without ever seeing a database.

## Why the write shape and the read shape differ

They are different problems and one table cannot serve both. Writes are high-frequency, append-only, and must never stall a tick. Reads are point lookups on a prototype id, from code that cannot await, at a rate that would melt any query path. So raw rows optimise for cheap appends, the rollup optimises for a small load, and nothing in the game reads the raw tables at all.

## The tables

### `market_transaction`

One row per money-moving act. The header.

| Column | Notes |
|---|---|
| `id` PK | |
| `round_id` FK → `round`, nullable | nullable because pre-round rows exist before a round does |
| `occurred_at` | UTC |
| `kind` | text; the capture kinds, including the persistent-economy additions `GasSale`, `DeadDropSpawn` and `ContrabandTurnIn` |
| `ledger_entry_type` | text, nullable; the existing `LedgerEntryType` name, so rows join to the sector ledger |
| `actor_user_id` FK → `player`, nullable | null for machine-driven income |
| `currency` | text, the `CurrencyPrototype` id |
| `rail` | `Bank` / `Cash` / `StoreBalance` / `CashSlot` / `Mixed` / `Voucher` / `None` |
| `gross`, `tax`, `net` | `long`, minor units |
| `list_price` | `long`, nullable; what it would have cost undiscounted |
| `succeeded` | a refused purchase is demand data, not an error |
| `fail_reason` | text, nullable |
| `location_name`, `console_proto`, `market_mod` | see Location on the system design page |
| `ship_guid` | nullable, links a transaction to a drydock hull |
| `calc` | the payout trace, populated only where the arithmetic is non-trivial |

`list_price` exists because price paid is not price of thing. Vouchers buy ships at zero and Ironman players pay nothing at vendors, so a single amount column poisons "what is a hull worth" with every voucher redemption.

### `market_transaction_split`

Who got paid out of one transaction: `transaction_id`, `account`, `entry_type`, `amount`, primary key on all but the amount.

One pallet sale fires up to eight `TrySectorDeposit` and `TrySectorWithdraw` calls. Recording those as separate headers would produce nine unrelated rows for one sale and destroy the link from a tax back to the sale that produced it, which is precisely what the existing in-memory ledger cannot answer.

### `market_transaction_line`

The pricing corpus, and the only table anything downstream learns from.

| Column | Notes |
|---|---|
| `id` PK, `transaction_id` FK | |
| `occurred_at` | denormalized from the header on purpose |
| `line_index`, `parent_line_index` | position within the transaction, and the containing line's position; null parent means a root |
| `entity_proto` | text |
| `direction` | `Sale` / `Purchase`; sell-side and buy-side must not average together |
| `quantity`, `unit_price`, `line_total` | |
| `multiplier` | the per-entity market modifier that applied |
| `price_source` | `Static` / `Stack` / `Mob` / `Drifting` / `Material` / `Solution` / `VendOverride` / `Fallback` / `Gas` |

Lines form a tree, and two invariants govern reading them.

**Every line carries only its own value, and all lines of a transaction sum to its gross.** `GetPriceWithVendingDiscount` recurses into `ContainerManagerComponent` and returns one number, and the pallet enumeration uses `_lookup.GetEntitiesIntersecting`, which cannot see inside a container. Left alone, a crate of forty steel sheets records as one line reading `CrateGeneric = 1200`, which teaches a pricing model what a crate is worth and nothing about steel. The collector reports each node's own contribution, so the crate line is the shell and each sheet is its own line. There is no subset to filter on and nothing to double-count: `SUM(line_total)` over a transaction is its gross.

**A refused transaction writes a header and no lines.** Nothing changed hands, so there is nothing to price. That invariant is what lets the pricing index stay unfiltered: it cannot contain a failed sale by construction. Demand analysis reads headers.

The tree is expressed in transaction-local indices rather than a global line id, and not as a foreign key. A global reference would force the writer to insert parents, round-trip for their generated ids, then insert children, turning one batched insert into a per-depth sequence. Indices are known before anything is written, so a whole tree inserts in one pass. A unique index on `(transaction_id, line_index)` is what stops a writer bug silently corrupting the tree instead of failing.

`price_source` says which knob produced a number. Without it you know an item sold for 400 and not which component to edit. `Fallback` exists specifically because `VendingMachineSystem.AuthorizedVend` contains `if (price == 0) price = 20;`, and any model trained on that reads 20 as a real signal.

### `market_price_stat`

The rollup, permanent, and the only table the game loads.

Primary key `(entity_proto, currency, direction, day)`, holding `trade_count`, `units`, `total_value`, `min_unit`, `max_unit`.

### `market_round_participant`

`round_id`, `user_id`, `character_name`. A player transacts many times per round under one character; storing the name per transaction repeats a string thousands of times to say something true once. It also supplies the per-capita denominator.

### `sector_account_sample`

`round_id`, `sampled_at`, `account`, `balance`. Replaces tick income as transaction rows.

### `market_inventory`

The persistent shelf, added 2026-08-30 by [Market Persistence Design](Market-Persistence-Design). State, not history: one row per `(poi_key, kind, proto_id)`, rewritten wholesale per POI inside one transaction on save. The transaction tables above are the audit trail; this is what a point of interest currently has listed.

| Column | Notes |
|---|---|
| `id` PK | |
| `poi_key` | text, the `persistKey` authored on the station's `CargoMarketData` (`TradeMall`) |
| `kind` | text: `Item` / `Reagent` / `Gas` / `Material`; the namespace `proto_id` lives in |
| `proto_id` | entity prototype id for items; reagent, gas, or material id for pools |
| `stack_proto` | text, nullable; mirrors the in-memory market data for stackables |
| `quantity` | `long`, x100 fixed-point across all kinds: items x100, reagent centiunits, centimoles |
| `unit_price` | `long`, minor units; the latest appraisal, zero on pool rows (pools are valued live at conversion) |
| `updated_at` | UTC |

One unique index on the natural key, no other index, and no foreign keys: inventory has no subjects to outlive.

## Indexes

Driven by queries we know will run, not by what looks tidy.

| Table | Index | Serves |
|---|---|---|
| transaction | BRIN on `occurred_at` | every Grafana range scan |
| transaction | `(round_id)` | per-round totals |
| transaction | `(kind, occurred_at DESC)` | breakdown by kind |
| transaction | `(actor_user_id, occurred_at DESC)`, partial on not null | per-player history |
| split | `(transaction_id)` | one sale's tax breakdown |
| line | `(transaction_id)` | one transaction's items |
| line | `(transaction_id, line_index)` unique | the tree's integrity |
| line | `(entity_proto, direction, occurred_at DESC)` including `unit_price` and `quantity` | the rollup, and every pricing question |
| stat | primary key only | |

BRIN rather than BTREE on `occurred_at` because the table is append-only in timestamp order, which is the case BRIN exists for. On tens of millions of rows that is kilobytes of index against hundreds of megabytes, and nothing ever does a point lookup on a timestamp here.

The pricing index is covering so the rollup never touches the heap. It needs no filter for refused transactions: they write a header and no lines, so the index cannot contain one by construction, and a filter naming `succeeded` would not work from here anyway since that column lives on the header.

> **Important:** BRIN and covering indexes are Postgres-only. They are declared in `Content.Server.Database/ModelPostgres.cs`, which already carries a GIN index and check constraints for exactly this reason. SQLite gets plain BTREE and only ever sees test data.

Nothing is indexed on `succeeded`, `currency`, or `rail` alone. All three have a handful of distinct values and none will beat a sequential scan without a leading column.

## The write path

`AdminLogManager` already solves this exact problem in this repo: high-frequency game-thread events into this Postgres, at production volume. The shape is copied rather than reinvented.

| Piece | Admin logs | Ours |
|---|---|---|
| Queue | `ConcurrentQueue<AdminLog>` | `ConcurrentQueue<MarketTransaction>` |
| Flush interval | `adminlogs.queue_send_delay_seconds`, 5 s | `triad.market.queue_send_delay_seconds` |
| Flush trigger | `adminlogs.queue_max`, 5000 | `triad.market.queue_max` |
| Pre-round queue | `adminlogs.pre_round_queue_max`, 5000 | `triad.market.pre_round_queue_max` |
| Hard drop | `adminlogs.drop_threshold`, 20000 | `triad.market.drop_threshold` |
| Observability | Prometheus gauges for depth, cap reached, dropped | same |
| Persistence | `IServerDbManager` | `IServerDbManager.RunTriadDbCommand` |

The pre-round queue is not optional. Rows created before a round has an id are held and stamped once it exists, and character spawn sits exactly on that boundary.

Over the drop threshold, drop and increment a counter rather than stall the tick. For telemetry, dropping is correct, and a visible drop count is the honest version of it.

### One part of the admin log pattern not to copy

`AdminLogSystem.Shutdown()` calls `_adminLogs.Shutdown()` without awaiting the `Task` it returns, from inside a `void` override. The final flush is fire-and-forget and can lose to process exit. The deploy pipeline restarts at round end, so that is systematic loss of the end-of-round selling rush, not random loss. We drain on `RoundRestartCleanupEvent`, where there is still a live tick, and treat shutdown as a backstop.

### Write load, in proportion

Every bank transaction today writes an entire character profile, jobs, antag preferences, traits, loadouts and all, through `SaveCharacterSlotAsync`. One batched append-only row is materially cheaper than what already happens per transaction. The queue exists to protect the tick, not to protect the database.

## Retention

Raw transactions, splits, and lines live for `triad.market.retention_days`. `market_price_stat` is permanent and tiny.

This is the optimisation that makes the rest affordable. Text enum names and a covering index are comfortable across a season of data and uncomfortable across a year, and the rollup means nothing is lost when raw rows age out.

## The in-game query surface

No consumer can await, so nothing in the game touches the database. Systems read a projection.

```csharp
// Server-only. Nothing here is async, by design.
public sealed class MarketDataSystem : EntitySystem
{
    public bool IsReady { get; private set; }

    // Point lookup. FrozenDictionary, struct key, struct result: no allocation.
    public bool TryGetStat(MarketKey key, out MarketPriceStat stat);

    // For scans. Enumerating this per tick is wrong.
    public IReadOnlyDictionary<MarketKey, MarketPriceStat> Snapshot { get; }
}
```

Five rules make misuse structurally hard:

1. **No async method on the public surface.** `MarketDataStore` holds every query and is reachable only from `MarketDataSystem`. What cannot be awaited will not be awaited in a tick two years from now.
2. **`TryGetStat` returns false when not ready, never zeros.** A not-loaded stat returning zero lets a naive caller compute a unit price of zero and sell something for nothing. False forces the caller to state its fallback.
3. **Struct in, struct out.** This may run per entity inside the pallet sell loop.
4. **The projection is immutable and swapped whole**, built off-thread and published on the game thread by polling the load task in `Update`.
5. **Server-only, not shared.** Clients already receive prices through bound user interface state.

### The buffer is also the cache

The write queue already holds every transaction on its way out. Feeding it into a per-prototype accumulator costs one pass over data already in hand and makes the system reactive within a round, so a player dumping ten thousand units of steel moves the price before the round ends. `TryGetStat` returns snapshot merged with live delta.

### Pricing plugs into the event that already exists

`PricingSystem.GetPrice` sets `ev.Price = 0`, raises `PriceCalculationEvent`, returns early if `ev.Handled`, and otherwise adds materials, solutions, stack, and static price on top. A market-informed provider sets `Price` and `Handled`, and every existing caller keeps calling `_pricing.GetPrice` unchanged.

`GetPrice` already recurses into containers, so pricing a crate walks its contents today. Line capture rides a walk that happens regardless.

> **Note:** historical queries such as "show me steel over 30 days" are real, are not hot-path, and live on `MarketDataStore` as async methods reachable only from admin commands. Keeping them off `MarketDataSystem` is what stops that surface growing an await.

## Decisions

| Decision | State |
|---|---|
| BRIN on `occurred_at`, Postgres-only | locked |
| Covering, partial index for the pricing lookup | locked |
| `calc` populated only for the six non-trivial payout sites | locked |
| `round_time` not stored, derived from `round` | locked |
| Character name lives on the participant table | locked |
| Loadout spawns get a header and no lines | locked |
| Container contents captured as child lines, via a collector overload on `PricingSystem` | locked |
| `triad.market.retention_days` default | open |
| Whether the rollup runs at round end or on a cron | open |

## Rejected

**Storing `round_time` on every row.** Derivable from `occurred_at` against a tiny table, and a denormalization that can drift from its source. This is the opposite call to denormalizing `occurred_at` onto lines, deliberately: that one avoids joining the largest table in the schema, this one avoids storing a derivable value.

**A `jsonb` column on both providers.** SQLite has none, and the integration tests run on SQLite. `calc` is `text` in the shared model with the Postgres type applied in `ModelPostgres.cs`.

**Npgsql binary COPY for the flush.** Faster in principle. Plain EF `AddRange` with `SaveChangesAsync` already carries up to 5,000 admin log entities in production here, which is better evidence than a benchmark, and COPY would need a provider split for no measured gain.

**Indexing low-cardinality columns**, per the section above.

**Re-walking containers ourselves to get leaf prices.** Calling `GetPriceWithVendingDiscount(child, grid, includeContents: false)` per child would reach leaf items without touching an upstream file, but it re-raises `PriceCalculationEvent` once per child on top of the recursion that already happened. A collector overload on `PricingSystem` gets the same detail in the single traversal that runs anyway. There is precedent for the shape: Frontier already added a predicate variant of `GetPrice` immediately below the one the sell path uses. The cost is a `// Triad:` marked method in a file we already diverge in.

## Verification status

**Measured, on this repo, 2026-08-27 against `feat/triad-market-data-system` @ `87d5e01467`.** The `AdminLogManager` queue design and all four of its cvar defaults. `ModelPostgres.cs` as the established seam for provider-specific column types and index methods. `AdminLogSystem.Shutdown` not awaiting its task. `SetProfile` writing the whole profile through `SaveCharacterSlotAsync` on every balance change. The `ev.Handled` short-circuit and container recursion in `PricingSystem.GetPrice`. The `price == 0` fallback constant in `VendingMachineSystem`. The `triad.` cvar prefix convention.

**Reasoned, not measured.** That BRIN outperforms BTREE here, which follows from append-only timestamp ordering but has not been measured on our data. That the covering index removes heap access for the rollup. That a frozen dictionary of a few thousand entries is negligible memory.

**Estimated.** Everything downstream of row volume, including whether retention needs to be aggressive. See the estimate caveat on [Market Data System Design](Market-Data-System-Design).

**Built and migrated, 2026-08-27 at `3aa9eb7d50`.** All six tables exist in `Content.Server.Database/Model.Market.cs`, wired into `Model.cs`, with migrations generated for both providers and both snapshots updated in the same change. The project builds with zero errors. Verified in the generated Postgres migration: `jsonb` on `calc`, `Npgsql:IndexMethod` of `BRIN` on both `occurred_at` indexes, `Npgsql:IndexInclude` of `unit_price` and `quantity` on the pricing index, and `filter: "actor_user_id IS NOT NULL"` on the actor index. Verified in the SQLite migration: enum columns as `TEXT`, amounts as `INTEGER`, `DateOnly` mapping cleanly.

**Implemented, 2026-08-27 at `f91c53c653`.** The queue, writer, manager, retention purge and every capture site named on [Market Data System Design](Market-Data-System-Design) are in the tree and build clean. Four unit tests over the line tree pass, covering the line-sum invariant, transaction-local indices, loose items, and split signing.

**Exercised against a real database, 2026-08-27.** The migration applies cleanly to a fresh SQLite database and produces all six tables with the expected columns and the unique `(transaction_id, line_index)`. Six integration tests pass: a full transaction round-trips with its tree and splits, enums come back as names, minor units survive unscaled, a refused transaction writes a header and no lines, retention drops expired rows and keeps recent ones, the collecting price path returns the same total as the plain one against a real crate with real contents, and a pallet sale runs end to end with a crate and an ore box on the pad, its container tree, tax splits and payout read back out of the database.

**Corrected by testing, 2026-08-27 at `c19e4db8f6`.** The end-to-end sale test refuted the line model this page carried for four commits, measuring 55,000 in root lines against a 64,900 payout. The collector reports each node its own value, so roots alone were never going to reconcile against a payout. The code was right and the documentation was wrong, here and in four files. `MarketRecord.RootLineTotal` is now `LineTotal` and sums every line, the payout trace carries `lineTotalMinor`, and the invariant text in `Model.Market.cs`, `MarketRecord.cs`, `MarketRecordTreeTest` and `MarketDataStoreTest` says what the code does. The store test fixture claimed a gross of 20,000 against 27,000 of lines and now agrees with itself. The sale test is no longer ignored and passes.

**Found by testing, and fixed.** A steel sheet carries a `SolutionContainerManager`, and solutions are entities held in containers, so the pricing recursion reaches a sheet's own steel solution and the collector emits a node for it. Both price paths recurse identically so no total was ever wrong, but capture would have filled the corpus with solution entities. Sale capture now drops nodes worth nothing and re-parents their children onto the nearest kept ancestor.

**Run on a real server against real Postgres, 2026-08-27.** The migration applies to `ss14_triad` on PostgreSQL 16 at boot with no errors, and all six tables exist. The provider-specific declarations are live rather than merely generated: `jsonb` on `calc`, BRIN on both `occurred_at` indexes, the `actor_user_id IS NOT NULL` partial index, enums as `text` and amounts as `bigint`. With `triad.market.enabled=true` and a round running, the sector sampler wrote five accounts through the real queue and writer, twice, on timestamps 60.0s apart, with balances accruing exactly as `IncreasePerSecond` predicts. Ticking income produced zero transaction rows over the same window, which is the suppression working rather than an absence of activity. No market errors or warnings in the run.

**Extended, 2026-08-30 on `feat/persistent-economy-v1`.** `market_inventory` added to `Content.Server.Database/Model.Market.cs` with migrations generated for both providers and both snapshots updated in the same change; the `MarketInventoryKind` names, x100 quantities and delete+insert-per-POI semantics round-trip through the real database layer in `MarketInventoryStoreTest`. The `GasSale` / `DeadDropSpawn` / `ContrabandTurnIn` kinds and the `Gas` price source are text-persisted additions costing no migration.

**Still not attempted.** Anything against prod, or any round with players in it. The capture sites outside the pallet sale (player bank, store, ATM, shipyard) still rest on the compiler and the integration tests rather than on a row landing on a running server, because each one needs a connected client to drive it. The pallet sale is covered end to end by `PalletSaleCaptureTest`, but against the pooled SQLite database rather than Postgres.

## Open questions

1. What is the retention default, and does anything need raw rows beyond the rollup window?
2. Does the live delta merge into `TryGetStat` on day one, or does v1 ship snapshot-only for determinism?
3. Should `market_price_stat` be keyed by day or by round? Day is simpler; round matches how players experience the sector.
4. Does the rollup need a per-location dimension, or is the aggregate enough for a first pricing model?
5. Why does `RaiseComponentEvent` not reach `CargoSystem`'s `CargoPalletSellMessage` subscription in the integration harness? It is the shape `StoreTests` uses successfully, and the appraise handler provably never fires. The sale test invokes `OnPalletSale` directly to get past it, which means nothing on that path proves the bus dispatch itself works.

## Upstream surface

**`Content.Server.Database` is shared.** Six new tables and a migration land in a project every fork in the chain also migrates. Both providers in one change, or the snapshot desyncs and the next migration anyone writes is malformed.

**`ModelPostgres.cs` is upstream's** and gains Postgres-only index declarations. Small surface, but a merge conflict point.

**`IServerDbManager` is not touched.** Queries go through `RunTriadDbCommand`, the seam the drydock already established for exactly this reason: feature-owned stores that make no sense in core, kept out of upstream files so a pull conflicts on nothing.

**`PricingSystem` gains a collector overload.** Reaching leaf prices inside containers needs the recursion that already runs to report each entity's own contribution rather than only the sum. That is a `// Triad:` marked addition to `Content.Server/Cargo/Systems/PricingSystem.cs`, a file Frontier and Mono both already edit.

**`AdminLogManager` is not touched.** Its design is copied, not extended. Sharing a queue would couple market data's retention and drop policy to admin logging's, and the two have different tolerances for loss.

## Related pages

- [Market Data System Design](Market-Data-System-Design), what is captured, from where, and why
- [Drydock System Design](Drydock-System-Design), the schema-locking precedent and the origin of `RunTriadDbCommand`
