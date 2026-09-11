**Status:** published
**Verified:** 2026-09-11 against `feat/triad-drydock-system`, working tree ahead of `623b04d9a5` (the impound review fixes, uncommitted at stamping), engine pin 289.0.2 (`RobustToolbox/MSBuild/Robust.Engine.Version.props`). Every call site, refusal reason and predicate named here was read from that tree. The forced store, the admin trigger with its dialog, and the two admin exits are built; the round-end sweep, the restart hold and every player-facing surface are not
**Scope:** what happens to a ship that is still in the world when it should not be: the impound holding area, its three triggers, the fee and the two ways out, and the round-end sweep that fills it. The store pipeline's phase ordering is on [Drydock Store and Retrieve Design](Drydock-Store-and-Retrieve-Design) and the private-map freeze it runs inside is on [Drydock Freeze and Slice Design](Drydock-Freeze-and-Slice-Design). Out of scope: the grid-split subscriber, which decides which fragment is the ship before any of this runs

A ship left in the world at the end of a round is currently a manual decision per hull, and an admin has one lever for freezing a ship they need to look at. This replaces both with one holding area: a ship that did not come home is taken from the world, parked outside the owner's berths, and released back to them for a fee. `Hold` becomes `Impound` and gains a place to put the ship, a price, and a rule that fills it without an admin present.

## Why hold is the problem

Two mechanisms do one job today, and they cost very different amounts.

`Held` is a value of `DrydockShipState`, so every guard that already reads `ship.State != DrydockShipState.Stored` refuses a held ship for nothing. `Investigating` is a `bool` column on `DrydockShip`, orthogonal to state, read at thirteen non-test sites. Every store guard is the same shape:

```csharp
if (ship.State != DrydockShipState.Stored || ship.Investigating)
    return DrydockBerthResult.WrongState;
```

The left half already refuses a held ship. The right half is a clause every current verb carries and every future verb has to remember, and forgetting it fails open. The only thing the flag does that the state does not is hide the ship from its owner's console, which is a covert admin action on a player's property and not a capability worth thirteen call sites.

> **Important:** `Held` also has no location. `TrySetState` deliberately preserves `CheckedOutRoundId` so a release can send the ship back to `CheckedOut`, which means a held ship can be frozen while its hull is still flying around. Impound removes that state entirely. There is no impounded-while-flying.

## Impound, and the three triggers

An impounded ship is **out of the owner's berths**. It sits in a system holding area, not a `DrydockBerth` row, and `BerthId` clears while `LastBerthId` remembers where it was. That is load-bearing: the way out requires a free berth of the right class, and a ship still holding its own berth would satisfy that for free.

Three things impound a ship. Two of them act on a live grid and run the same pipeline.

| Trigger | Acts on | Criterion | Fee |
|---|---|---|---|
| Round-end sweep | Hull still in the world when the round ends | Applied | 50% of appraisal (`triad.drydock.impound_round_end_fraction`) |
| Admin, ship live | Any hull, mid-round | **Skipped** | Set by the admin at the time |
| Admin, ship stored | A row in a berth | Not applicable | Set by the admin at the time |

The admin button is a ripcord. It answers "something is wrong with this hull" and "a player told us in AHelp that they have to leave," and both cases want the ship taken now regardless of what state it is in. Gating it would add an admin decision to reduce an admin decision. The terms come from one dialog (`DrydockImpoundDialog`, drawn to the `AdminImpound` artboard of the Drydock Surfaces canvas): a fee slider quoted against the current revision's appraisal, opening at 50 %; the reason the owner will read; and an "owner can reclaim" box that opens ticked, so an adjudication is the one an admin has to say out loud. The server decides which of the two takings applies by asking whether a live grid carries the hull.

The third trigger deserves separating because it costs nothing like the other two. Impounding a stored ship touches no grid at all: `DrydockStore.TryImpoundStored` is one conditional move from `Stored` to `Impounded` that vacates the berth, remembers it, writes the terms and the fee, and files the audit row, all under one commit. The condition is what refuses a row in escrow (withdraw the offer first) and a terminal row (its state is a verdict), and what stops a retrieve that claimed the row an instant earlier from being overwritten. Impounding a live ship runs the whole freeze and store, which is seconds.

## The forced store

The two live triggers run the ordinary store pipeline with three changes. Everything else, including both failure gates, is untouched.

| Demand | Impound |
|---|---|
| `NoBerth`, `BerthTooSmall`, `BerthOccupied` | **Dropped.** The holding area is not a berth |
| `HazardAboard` | **Purged before the check**, so the existing gate passes |
| `OrganicsAboard` | **Evicts and continues**, at all three gates |
| `InProgress` | Skipped, the ship is already storing |
| `Cancelled` | The sweep holds the restart, see below |
| `SerializeFailed` | Cannot be forced |
| `ValidationFailed` | **Must never be forced** |

**Hazards are deleted, not refused.** `HasHazardAboard` runs three queries: `NukeComponent` with `Status == NukeStatus.ARMED`, any `ActiveTimerTriggerComponent`, and any `SingularityComponent`. Armed nukes and singularities are deleted outright. The timer query is the odd one, because `ActiveTimerTriggerComponent` is not a hazard component: the trigger system adds it to anything with a running countdown, so deleting every carrier would take innocuous hardware with it. The reason it blocks at all is narrow, that a countdown is an ordinary data field which would resume on thaw, so **stripping the component** cancels the countdown and keeps the object.

Deleting the singularity buys something beyond the impound. `EventHorizonSystem.ConsumeTiles` drives `AutomaticAtmosSystem.OnTileChanged` into adding `GridAtmosphereComponent` mid-batch, and `InvalidateAllTiles` then enumerates a transiently empty chunk and throws `DebugAssertException`. It is compiled out in `FULL_RELEASE`, so it kills dev builds only, and a singularity riding a hull onto a freshly created staging map is a good way to reach it.

**Minds are relocated, not deleted.** `ShipyardSystem.FoundOrganics` returns the first child that is not a ghost, carries a mind, and either has a live session or is not physically dead. That set is connected players, SSD bodies, and living mind-carrying NPCs. All three move to a spawn point on the map the hull came from, bus-served stops first (`PublicTransitSystem` maintains that list live and prunes it when a stop is deleted in-game), then by distance. The home map is read off the store context before the freeze, never off the grid: after the freeze the grid is on a private staging map, and an unfiltered spawn-point query would offer another sector, or a hull mid-store on a paused map of its own, where a body put down past that store's last organics gate is written into its document. Nothing without a mind ever blocked a store, so nothing without a mind needs handling.

> **Important:** none of this is undone when serialize or validate refuses afterwards. Hazards are deleted and occupants moved at the gates, before the document exists, because a mind must never reach it and a countdown must never resume from it; a refusal after them hands the hull back to its station intact but emptied, with its crew at the drop-off. Both are survivable and neither is a duplicate, which is the trade the gates exist to make, and the admin panel says so in the refusal.

> **Important:** there are three `FoundOrganics` calls in `DrydockSystem.cs`, not one, and they exist because somebody can walk aboard mid-pipeline. In impound mode each one relocates what it finds and continues rather than returning `OrganicsAboard`. Patching only the first leaves two gates that still refuse.

The eviction is the behaviour the gate's own comment has been waiting for: "Relocating loose occupants onto the docked station is the eventual behaviour; until that exists this refuses, which is the safe direction to be stricter in."

## Four verdicts for a ship that did not come home

Today `Stranded` means "checked out in a round that is over," which puts the player who ran out of time in the same bucket as the ship whose document would not write. Splitting it is most of the value here, because each bucket then carries its own remedy and an admin does not have to work out which case they are looking at.

| Verdict | Cause | Remedy |
|---|---|---|
| **Impounded** | The hull could have got itself home and did not | Owner pays the fee |
| **Destroyed** | The hull could not have got itself home | Admin `Restore` from a kept revision, by hand |
| **Stranded** | It could have, the save failed | Admin restores, free |
| No sweep row at all | The server never reached round end | Admin restores, free |

The criterion separating the first two is deliberately small: **a piloting console (`ShuttleConsoleComponent`) and at least one dock (`DockingComponent`, YAML name `Docking`)**. Not `CargoShuttleConsoleComponent` or `EmergencyShuttleConsoleComponent`, which also exist.

Read it as "could this hull have saved itself", not as "is this a ship". The distinction matters because [Drydock System Design](Drydock-System-Design) locks the opposite-sounding rule on 2026-08-25: with no console surviving a grid split, "a store is still allowed, since a hull that lost its console is still somebody's ship". Both are true at once. A store runs from the **station's** shipyard console against a docked hull, refusing with `shipyard-console-store-not-docked`, so a console-less hull is storable if the owner gets it home. The criterion only ever decides what the sweep does for an owner who did not.

> **Note:** `Destroyed` means the hull is gone, not the data, and its revisions are **not** pruned. The ordinary `triad.drydock.keep_blobs` (3) ladder does not reclaim them, because a player may turn up later with a very good reason to ask for the ship back and the panel's existing `Restore` verb is the answer, documented as "an admin rebuilt a ship judged lost. Always a human decision, never a rule." Retention is indefinite and deliberate: storage is the cheap side of that trade.

The last row falls out for nothing. If the server dies mid-round the sweep never runs, so the absence of a sweep row is itself the signal, and it is a system failure too.

## The fee

A percentage of the ship's appraisal, clamped so it can never exceed it. Zero is legal.

**Frozen at impound.** `AppraisedValue` lives on `DrydockRevision`, per revision, so both a frozen and a recomputed fee are possible. The player is quoted a number when the ship is taken, and a later re-appraisal must not move a debt they have already been shown.

**Paid from the owner's selected character**, matching the sale-reversal path, which withdraws from the same place.

**The money goes nowhere, for now.** The fee is destined for the Triad Frontier Administration and will be wired to it during the economy update. Until then it is a sink: withdrawn from the player and not credited anywhere. That is a deliberate stub rather than an oversight, and it wants a named seam at the withdrawal site so the econ work has one place to attach rather than a search.

**Redeemable or locked is a separate flag**, set by the admin at impound, and it is not inferable from the fee. The AHelp case wants a zero fee that releases itself: a player leaves, an admin parks the ship, they pull it out free next round. The something-is-wrong case wants the opposite, frozen until an admin says otherwise, fee irrelevant. Same state, opposite redemption rules, so the flag has to be explicit.

## Leaving the holding area

**The owner pays.** An Impounded section renders above the berth list on the shipyard console, laid out like the escrow card. Each row carries the ship, the reason, the fee, and a berth picker below the pay button listing only free berths of the owner's that fit the class. Paying requires all three of `redeemable`, a balance that covers the fee, and a picked berth. On success the transition is `TrySetState(expected: Impounded, target: Stored)` with the picked `BerthId`, which is also what settles a double click, since the expected-state check arbitrates in the database.

A locked ship still shows, with its reason and no pay button. No fitting berth means an empty picker and a disabled button, and the existing buy and upgrade flows are the answer.

**Or the owner abandons it.** A player who does not want to pay the fee can walk away from the ship instead. The row goes to `Abandoned`.

**Abandon pays nothing, and that is the whole difference from sell.** Selling scraps a ship the owner controls and credits them for it: `shipyard-console-sell-body` quotes the price, the percentage and the appraisal it came from, and frees the berth. Abandoning gives up a ship the owner does not currently control and returns no money at all, so its dialog body must quote no figure. The two share a shape, not a payout, and a body that reads like sell's would promise a credit that never arrives.

It reuses the sell confirmation's structure, which already exists as `shipyard-console-sell-title`, `-body`, `-warning` ("Cannot be undone."), `-placeholder` ("Type {$ship} to confirm"), `-button` and `-name-mismatch`, with its own keys throughout. Typing the ship's name is the right bar for the same reason it is on sell: irreversible from where the player stands, and a mis-click must not reach it.

> **Note:** with nothing expiring, abandon is voluntary tidying rather than a forcing function. An impounded ship holds no berth and costs its owner nothing to ignore, so a player who never presses either button simply keeps a card on their console. That is fine, and worth knowing so nobody later mistakes abandon for the mechanism that bounds the holding area. Nothing bounds it, on purpose.

> **Important:** a **locked** impound cannot be abandoned, and this is the one gate on this page that fails open if it is forgotten. A locked ship is one an admin froze pending a decision, so letting its owner abandon it hands them a button that ends the adjudication from the other side. Abandon checks `redeemable` exactly as pay does.

`Abandoned` is its own state rather than a flavour of `Destroyed`, because the four verdicts exist so an admin reads a cause instead of inferring one. `Destroyed` says the hull could not have saved itself. `Abandoned` says an intact ship's owner walked away from it on purpose. Those want different answers when somebody asks for it back a month later.

**Nothing expires.** An unredeemed ship keeps its place in the holding area indefinitely, and every state that has revisions keeps them indefinitely, `Abandoned` and `Destroyed` included. Blobs are cheap next to the cost of not having one when a player turns up with a good reason, and the ordinary `triad.drydock.keep_blobs` (3) ladder does not reclaim them.

**Or an admin releases it.** Two exits on the panel, both for nothing and both into a berth, because an impounded ship holds none and a stored ship must. `Release` (`DrydockStore.TryReleaseImpound`, drawn to the `AdminImpounded` artboard) is one press: the hull's last berth if it is still free and fits, else the smallest free berth that fits, which is the seating rule a store uses; with nothing free it refuses and the ship stays in the lot. `Restore to…` is the same exit with the berth chosen. Either way the timeline row is `ImpoundReleased`, never `Restore`, which is the word for a hull judged lost. `Grant berth` is beside both for an owner with no room. The restore's live-grid guard stops mattering for free, because impound removes the hull before the row ever reads `Impounded`.

## The round-end sweep

Warnings run during the round-end countdown, on the clock players already watch: any ship still out will be impounded.

The round ends, the sweep queries ships where `State == DrydockShipState.CheckedOut` and `CheckedOutRoundId` is the round that just finished, and works through them. `triad.drydock.sliced_serialize` goes **off** for the sweep, because slicing exists to protect bystanders from tick hitches and costs roughly twice the total wall time to do it. There are no bystanders left and the restart is waiting.

`game.round_restart_time` is 120 s by default (`Content.Shared/CCVar/CCVars.Game.cs`) and nothing in the tree overrides it for this fork; the only setter anywhere is Wizden's `Resources/ConfigPresets/WizardsDen/salamander.toml` at 300. So the window already exists.

> **Important:** the sweep must not simply trust that window. A capital hull is seconds of store, not one: capture measured 857 ms after memoization, validate about 1250 ms, serialize about a second. Twenty ships fits inside 120 s until the night it does not, and what happens then is the restart truncating the sweep, which is the `Cancelled` failure arriving by another door. Hold the restart until the sweep drains, with a ceiling.

The hold belongs **inside `RestartRound()`**, not at a call site. Three separate things call it: `Content.Server/GameTicking/GameTicker.RoundFlow.cs` line 473, `MaxTimeRestartRuleSystem`, and `InactivityTimeRestartRuleSystem`, the last two on their own `Timer.Spawn`. Guarding one leaves two that can still pull the rug mid-sweep.

The sweep writes an audit row per ship whatever the outcome, carrying the verdict. That row is what makes the table above readable by an admin instead of inferable.

## Every player decision is reversible by an admin

This is the rule that indefinite retention buys, and it is worth stating on its own because it is the reason the retention policy is not merely generous storage.

Nothing a player does here destroys data. Abandon, sell and redeem all leave every revision in place, so an admin holds the ship's most recent state no matter which button its owner pressed. That makes any player-side decision an admin can undo, and the panel already proves the pattern: `drydock-admin-restore-from-sale` reads "undo the sale: the ship returns to a berth, and by default the price is taken back from the owner", with `SaleReversed` on the timeline. Reversing an abandon is the same move with less arithmetic, because abandon moved no money.

For that to hold, the impound fields must **persist through every exit** rather than being cleared on the way out. A row that left the holding area keeps its fee, reason and lock until the next impound overwrites them, so a reversal has something to restore to and the timeline can still say what the ship was taken for.

> **Important:** reversible in fact, final in the interface. The player-facing dialog keeps sell's "Cannot be undone." wording, and no surface advertises that an admin can undo it. The fee exists to discourage spurious restoration requests, and a UI that tells every player their decisions are negotiable spends exactly that. Admins get a safety net; players get a decision.

## Locked decisions

| Decision | Why |
|---|---|
| Impound replaces `Held` entirely | One freeze mechanism, and it is the one that costs nothing per verb |
| An impounded ship holds no berth | Otherwise the redemption gate is satisfied for free |
| No impounded-while-flying state | The hull is always saved and parked first, which is what `Held` never did |
| The admin trigger skips the criterion | It is a ripcord; gating it adds the decision it exists to remove |
| The criterion is console plus dock | Deliberately small, and it reads as "could it have saved itself" |
| The fee freezes at impound | A quoted debt must not move under the player |
| Redeemable is a flag, not a fee of zero | AHelp and adjudication want opposite behaviour at the same fee |
| Minds relocate, hardware is deleted | An SSD body is somebody's character |
| `Investigating` is retired | Thirteen call sites for a covert freeze the state already provides |
| The sweep respects `triad.drydock.read_only` | Read-only exists to stop a build we do not trust from writing revisions. Writing twenty of them from that build is worse than losing a round nobody was keeping |
| Nothing in the holding area expires | An impounded ship holds no berth and costs nobody anything to sit there. A deadline would destroy ships to solve a problem that does not exist |
| No terminal state ever prunes revisions | A player may ask for a restoration much later with a good reason. A blob is cheap next to not having one |
| Every player decision is reversible by an admin | Retention is what makes it true, and the sale reversal is the existing precedent. The interface still says final |
| Impound fields persist through every exit | A reversal needs something to restore to, and the timeline needs to keep saying what the ship was taken for |
| Abandon is an exit, and it pays nothing | It is the answer to "I will not pay the fee", not a sale. Paying for it would make impound a way to cash out a ship you could not reach |
| Abandon is name-typed, and refused on a locked ship | Same bar as sell, because it is equally irreversible for the player. Locked ships are exempt so an owner cannot end an adjudication from their side |
| The fee is a sink until the economy update | It is owed to the Triad Frontier Administration, which has nowhere to receive it yet. A stub with a named seam beats a fake destination |

## Rejected, with the reason

**Retiring `Held` and `Investigating` together, adding nothing.** It leaves `Delete ship record` as the only lever for "stop this, I need to look at it", which is destructive and has no undo. That is a worse panel, not a leaner one.

**Keeping `Investigating` alongside impound.** Thirteen call sites and a column across both providers, to do what one enum value already does. Its one distinct capability, hiding a ship from its owner, is a covert action on a player's property that nobody asked for.

**Raising `game.round_restart_time` to cover the sweep.** A flat multi-minute delay taxes every round, including the ones with no ship out, and still truncates the sweep on the night it runs long.

**Keeping a retired audit member that no row can hold.** The general rule stands: `DrydockAuditAction` is explicitly numbered and stored as an `int`, so deleting a member whose rows exist makes `action.ToString()` yield "15", the `drydock-admin-action-15` lookup miss, and old timelines render broken keys. `InvestigationOpened = 15` and `InvestigationClosed = 16` were deleted anyway, because the premise does not hold here: the drydock has never shipped, nothing writes those ints any more, and the test database is disposable. Numbering above them is untouched, so nothing re-maps. `Hold = 6` and `Release = 7` were not deleted but renamed, which keeps the ints and costs nothing either way.

**Deleting every `ActiveTimerTriggerComponent` carrier.** Wider than the problem. Stripping the component cancels the countdown, which is the entire reason the gate exists.

## Schema and knobs

New on `DrydockShip`: `ImpoundFee` (int, credits), `ImpoundReason` (nullable text) and `ImpoundRedeemable` (bool). `StateChangedAt` already carries when and the audit row already carries who, so neither needs a column. None of the three is cleared on the way out of the holding area; the next impound overwrites them, and on any state other than `Impounded` they are the last impound's residue.

`DrydockShipState` gains `Impounded` (2, formerly the `Held` label on the same int), `Destroyed` (5) and `Abandoned` (6). The three new columns are the only migration this needs: `state` is an int column, so a new enum member is a C#-side change on both providers.

`DrydockAuditAction` is explicitly numbered and stored as an int, so the label moves and the number does not. `Hold = 6` becomes `Impound = 6` and `Release = 7` becomes `ImpoundReleased = 7`: a row already written as 6 means "an admin froze this hull", which is what an impound is, so renaming reads old rows correctly and adds no dead members. New from 26: `ImpoundRedeemed`, `ShipAbandoned`, `AbandonReversed`, `ShipDestroyed`, `ShipStranded`, and `ClaimReleased` for the retrieve-unwind that had been borrowing `Release`.

The `Impound` row is where an impound's numbers survive, because the ship row keeps only the latest impound's terms. Its actor is the admin, or null for the sweep, and never the owner; its subject is the owner; its berth is the one vacated; and its reason is built by `DrydockImpound.AuditReason`: the reason given, then the fee with the share and appraisal it was taken against, then whether the owner may reclaim it, then how many occupants were moved off. The revision an impound files carries the same actor.

`DrydockRetrieveResult` gains `Impounded` in place of `Held`, plus `Destroyed` and `Abandoned` **appended at the end**: that enum numbers implicitly and its own `NoStagingMap` comment warns that renumbering silently re-maps every value after it.

**Retention needs no exemption.** Pruning runs only inside `FileRevision` and `TryPromoteRevision`, both of which are triggered by filing a new revision. A terminal ship never files one, so `Sold`, `Destroyed` and `Abandoned` keep whatever blobs they had, frozen, with no policy to write.

New cvars alongside the twelve existing `triad.drydock.*`:

| Cvar | Default | What it does |
|---|---|---|
| `triad.drydock.impound_round_end_fraction` | 0.5 | Fraction of appraisal the sweep charges |
| `triad.drydock.impound_restart_ceiling_seconds` | to be picked | How long the sweep may hold the restart |

Existing knobs the sweep reads: `triad.drydock.enabled`, `triad.drydock.read_only`, `triad.drydock.sliced_serialize`, `triad.drydock.tick_budget_ms`, `game.round_restart_time`.

## Verification status

- Every refusal reason, predicate and call site named here was read from `feat/triad-drydock-system` on 2026-09-11, working tree ahead of `623b04d9a5`.
- The thirteen `Investigating` sites are an exact reference count, not an estimate.
- Store timings are the freeze-and-slice measurements, which are DebugOpt: absolute values are pessimistic and the ratios are the point.
- **Built:** the forced store with its three bent gates, `TryImpoundStored`, `TryReleaseImpound`, the `ImpoundReleased` action on both admin exits, the admin dialog and the `Release` verb. Store-layer behaviour is pinned by `DrydockStoreTest` (the filing path with the audit row's actor, subject, berth and reason; the berthed path's single move, its refusals from any other state, and the release's three outcomes) and the verb row by `DrydockAdminWindowTest`.
- **Not verified:** the eviction, the hazard purge and the drop-off need a live grid and have no fixture; the dialog has not been opened in a running client. The round-end sweep and the restart hold are not written. The `AdminImpounded` card on the detail panel is not built.
- **Unverified static analysis:** that no fork subclasses `ShuttleConsoleComponent` in a way the criterion should also accept. Confirm before wiring the test.

## Open questions

**Does a queued sweep job trip the slice watchdog while it waits?** `triad.drydock.slice_watchdog_seconds` (120) is a deadlock detector, not a time limit: `ProcessJobs` cancels a job whose `SecondsSinceProgress` exceeds it, and that exists to catch an `await` inside the pipeline that skipped the slice wrapper, which asserts in debug and hangs forever in release. An unsliced sweep store is a few seconds of blocking work and comes nowhere near it. The risk is queue depth instead. The sweep enqueues one job per ship and they process in turn, so if that per-job stopwatch runs while a job waits, the twentieth ship can be cancelled at 120 s of waiting before it ever starts a phase. Settle whether the clock starts at enqueue or at the first phase before writing the sweep.

**What is the sweep's ceiling, in seconds?** It has to exceed the worst plausible drain and stay under whatever patience the watchdog process has for a server that will not restart.

**Where should an un-abandon land?** Back to `Impounded` with its fee intact is the true undo, and an admin who wants to be generous then releases it to a berth for nothing using the control that already exists. The alternative, landing it straight in a berth, folds two decisions into one button and makes the admin's generosity implicit rather than chosen. Recommended but not settled.

## Upstream surface

None. Every piece this needs is already public or already ours. The eviction uses `PublicTransitSystem`, which is Frontier content we carry; the restart hold is a fork-side change to `GameTicker`, which is upstream content and wants a `// Triad:` marker with the original commented out.
