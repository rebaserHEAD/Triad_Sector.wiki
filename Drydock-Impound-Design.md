**Status:** published
**Verified:** 2026-09-11 against `feat/triad-drydock-system` @ `b9e9ed11be`, engine pin 289.0.2 (`RobustToolbox/MSBuild/Robust.Engine.Version.props`). Every call site, refusal reason and predicate named here was read from that tree. Everything on this page is built: the forced store, the admin trigger with its dialog and the impound card, the two admin exits, the owner's reclaim and abandon, the round-end sweep and the restart hold. What has and has not been exercised is in Verification status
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

The admin button is a ripcord. It answers "something is wrong with this hull" and "a player told us in AHelp that they have to leave," and both cases want the ship taken now regardless of what state it is in. Gating it would add an admin decision to reduce an admin decision. The terms come from one dialog (`DrydockImpoundDialog`, drawn to the `AdminImpound` artboard of the Drydock Surfaces canvas): a fee slider quoted against the current revision's appraisal, opening at the sweep's own share (`triad.drydock.impound_round_end_fraction`, carried on the panel state because the cvar is server-only, so an impound by hand charges what the sweep would have unless the admin moves it); the reason the owner will read; and an "owner can reclaim" box that opens ticked, so an adjudication is the one an admin has to say out loud. The server decides which of the two takings applies by asking whether a live grid carries the hull. While the hull is in the lot the panel draws the `AdminImpounded` card under the header: who took it and when, the admin's own words if there were any, the share and appraisal the fee was cut from, whether the owner may act, and where a release would seat it, with the frozen fee large beside it.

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

**Minds are relocated, not deleted.** `ShipyardSystem.FoundOrganics` returns the first child that is not a ghost, carries a mind, and either has a live session or is not physically dead. That set is connected players, SSD bodies, and living mind-carrying NPCs. All three move to a spawn point on the map the hull came from, chosen by role first (2026-09-13): a spawn point for the job the occupant's mind holds, then any spawn point on a station that offers that job, then anywhere, so a faction crew lands at their own base and a contractor at the civilian outpost. Within a tier bus-served stops come first (`PublicTransitSystem` maintains that list live and prunes it when a stop is deleted in-game), then distance. Player ships are never a drop-off, whatever crew jobs they list. The home map is read off the store context before the freeze, never off the grid: after the freeze the grid is on a private staging map, and an unfiltered spawn-point query would offer another sector, or a hull mid-store on a paused map of its own, where a body put down past that store's last organics gate is written into its document. Nothing without a mind ever blocked a store, so nothing without a mind needs handling.

**Ghosts are lifted off on every store, not only an impound.** A ghost never blocks (the organics walk skips it by design), but one still parented to the hull rode the freeze onto the staging map and was deleted with the grid, which stranded an admin mid-aghost. Each organics gate now first moves every ghost aboard onto the home map where it floated, or where the hull was once the hull has left (`AStoreLiftsAGhostOffTheHull`, `AnImpoundPutsOccupantsDownByRoleAndLiftsGhosts`).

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

> **Note:** `Destroyed` means the hull is gone, not the data, and its revisions are **not** pruned. The ordinary `triad.drydock.keep_images` (3) ladder does not reclaim them, because a player may turn up later with a very good reason to ask for the ship back and the panel's existing `Restore` verb is the answer, documented as "an admin rebuilt a ship judged lost. Always a human decision, never a rule." Retention is indefinite and deliberate: storage is the cheap side of that trade.

The last row falls out for nothing. If the server dies mid-round the sweep never runs, so the absence of a sweep row is itself the signal, and it is a system failure too.

## The fee

A percentage of the ship's appraisal, clamped so it can never exceed it. Zero is legal.

**Frozen at impound.** `AppraisedValue` lives on `DrydockRevision`, per revision, so both a frozen and a recomputed fee are possible. The player is quoted a number when the ship is taken, and a later re-appraisal must not move a debt they have already been shown.

**Paid from the owner's selected character**, matching the sale-reversal path, which withdraws from the same place.

**The money goes nowhere, for now.** The fee is destined for the Triad Frontier Administration and will be wired to it during the economy update. Until then it is a sink: withdrawn from the player and not credited anywhere. That is a deliberate stub rather than an oversight, and it wants a named seam at the withdrawal site so the econ work has one place to attach rather than a search.

**Redeemable or locked is a separate flag**, set by the admin at impound, and it is not inferable from the fee. The AHelp case wants a zero fee that releases itself: a player leaves, an admin parks the ship, they pull it out free next round. The something-is-wrong case wants the opposite, frozen until an admin says otherwise, fee irrelevant. Same state, opposite redemption rules, so the flag has to be explicit.

## Leaving the holding area

**The owner pays.** Each impounded ship of the account's is a card above the berth list on the shipyard console, drawn to the `Impound` artboard: the ship, its class and the tag, then the reason it was taken and the fee on two labelled lines (the appraisal share and the no-deadline note came off the card on 2026-09-12), and beside them a berth picker that opens on the berth the server would choose (the ship's last if it is free and fits, else the smallest free berth that fits) and lists every free berth with the too-small ones greyed, then Reclaim, then Abandon…. Reclaim greys on a fee the balance cannot cover and the small print says why. Paying requires all three of `redeemable`, a balance that covers the fee, and a picked berth.

The console takes the money first and moves the row second, and gives the money back on every refusal, the order a berth purchase uses. The row move is `DrydockStore.TryRedeemImpound`: one conditional update on `Impounded`, the owner, `redeemable`, and the fee the console read, into a berth that gets the three checks a named berth gets. The fee the console charged travels with the call, and a row whose fee is any different by then refuses as `Conflict`, so an admin who re-impounded on new terms between the card's read and the press cannot have the old price honoured. The audit row is `ImpoundRedeemed` with the owner as actor and subject and what was paid as the reason; the terms stay on the row.

A locked ship still shows, to the `ImpoundLocked` artboard: its reason, a line saying an admin holds it and to ahelp, a LOCKED pill, and neither button. No fitting berth means a picker with nothing to pick and a greyed Reclaim, and the existing buy and upgrade flows are the answer.

**Or the owner abandons it.** A player who does not want to pay the fee can walk away from the ship instead. The row goes to `Abandoned` through `DrydockStore.TryAbandonShip`, conditional on `Impounded`, the owner and `redeemable`, with `ShipAbandoned` on the timeline saying what it would have cost.

**Abandon pays nothing, and that is the whole difference from sell.** Selling scraps a ship the owner controls and credits them for it: `shipyard-console-sell-body` quotes the price, the percentage and the appraisal it came from, and frees the berth. Abandoning gives up a ship the owner does not currently control and returns no money at all, so its dialog body must quote no figure. The two share a shape, not a payout, and a body that reads like sell's would promise a credit that never arrives.

It reuses the sell confirmation's structure, which already exists as `shipyard-console-sell-title`, `-body`, `-warning` ("Cannot be undone."), `-placeholder` ("Type {$ship} to confirm"), `-button` and `-name-mismatch`, with its own keys throughout. Typing the ship's name is the right bar for the same reason it is on sell: irreversible from where the player stands, and a mis-click must not reach it.

> **Note:** with nothing expiring, abandon is voluntary tidying rather than a forcing function. An impounded ship holds no berth and costs its owner nothing to ignore, so a player who never presses either button simply keeps a card on their console. That is fine, and worth knowing so nobody later mistakes abandon for the mechanism that bounds the holding area. Nothing bounds it, on purpose.

> **Important:** a **locked** impound cannot be abandoned, and this is the one gate on this page that fails open if it is forgotten. A locked ship is one an admin froze pending a decision, so letting its owner abandon it hands them a button that ends the adjudication from the other side. Abandon checks `redeemable` exactly as pay does.

`Abandoned` is its own state rather than a flavour of `Destroyed`, because the four verdicts exist so an admin reads a cause instead of inferring one. `Destroyed` says the hull could not have saved itself. `Abandoned` says an intact ship's owner walked away from it on purpose. Those want different answers when somebody asks for it back a month later.

**Nothing expires.** An unredeemed ship keeps its place in the holding area indefinitely, and every state that has revisions keeps them indefinitely, `Abandoned` and `Destroyed` included. Images are cheap next to the cost of not having one when a player turns up with a good reason, and the ordinary `triad.drydock.keep_images` (3) ladder does not reclaim them.

**Or an admin releases it.** Two exits on the panel, both for nothing and both into a berth, because an impounded ship holds none and a stored ship must. `Release` (`DrydockStore.TryReleaseImpound`, drawn to the `AdminImpounded` artboard) is one press: the hull's last berth if it is still free and fits, else the smallest free berth that fits, which is the seating rule a store uses; with nothing free it refuses and the ship stays in the lot. `Restore to…` is the same exit with the berth chosen. Either way the timeline row is `ImpoundReleased`, never `Restore`, which is the word for a hull judged lost. `Grant berth` is beside both for an owner with no room. The restore's live-grid guard stops mattering for free, because impound removes the hull before the row ever reads `Impounded`.

## The round-end sweep

Warnings run on the clock players already watch, the round-end countdown (announced in character as an incoming coronal mass ejection since 2026-09-13; it was the Monolithic Emission before). `RoundEndWarningSystem` raises `RoundEndWarningEvent` at the call and again at 15 and 5 minutes left (only marks shorter than the countdown, so a 10-minute comms call reaches the 5-minute mark alone), and announces each mark to the sector. At every one of those raises, each owner online with a drydock hull still out is told, on their own session rather than to the sector, how many minutes are left to store it and what share of the appraisal reclaiming it will cost. It is their ship and their fee. A recall clears the schedule, so a later call warns again from the top (2026-09-13; the first build warned once per round and never re-armed after a recall). The auto call's countdown is `triad.round_end.countdown_minutes`, 30 in the Triad preset with `shuttle.auto_call_time` at 340 so the round still ends at 6 h 10 min.

The sweep lives on `DrydockSystem.Sweep.cs`. It starts from `RoundEndedEvent`, which the ticker raises inside `EndRound` before the restart window opens, and queries ships where `State == DrydockShipState.CheckedOut` and `CheckedOutRoundId` is the round that just finished. Each row is re-read before it is judged, because a store or an admin may have moved it since the query, and every verdict write is conditional on `CheckedOut` for the same reason. Then, per hull: no live grid carrying the id, or a grid with no piloting console or no dock, is written off (`DrydockStore.MarkDestroyed`, one conditional update that vacates a berth the row still showed and files `ShipDestroyed` with the sweep as actor and the reason naming which); a grid with both goes through the forced store with a null actor, the configured share, and the owner free to reclaim, its reason the sentence the owner reads on the card; and a forced store that refuses leaves the row checked out with a `ShipStranded` row naming the refusal. Rows from earlier rounds are never the sweep's: their hulls are long gone, and they are the panel's Stranded chip.

The forced store runs **inline** for the sweep: no job, no slicing, and the engine's own serializer whatever `triad.drydock.tick_budget_ms` and `triad.drydock.sliced_serialize` say, through the `inline` argument on `TryImpoundShip`. Slicing exists to protect bystanders from tick hitches and costs roughly twice the total wall time to do it; there are no bystanders left and the restart is waiting. That also settles the watchdog question that was open here: an inline store has no job for the slice watchdog to cancel, and its awaits are the database's.

`game.round_restart_time` is 120 s by default (`Content.Shared/CCVar/CCVars.Game.cs`) and nothing in the tree overrides it for this fork; the only setter anywhere is Wizden's `Resources/ConfigPresets/WizardsDen/salamander.toml` at 300. So the window already exists, and the sweep mostly drains inside it.

> **Important:** the sweep does not simply trust that window. A capital hull is seconds of store, not one: capture measured 857 ms after memoization, validate about 1250 ms, serialize about a second. Twenty ships fits inside 120 s until the night it does not, and what happens then is the restart truncating the sweep, which is the `Cancelled` failure arriving by another door. So the restart is held until the sweep drains, with a ceiling.

The hold is **inside `RestartRound()`**, one marked call at the top of the upstream method, ahead of the replay finaliser and the server-update check so both still run exactly once on the pass that goes through: `DrydockSystem.HoldRestartForSweep(RestartRound)`. Three separate things call `RestartRound`, the round-end system's timer, `MaxTimeRestartRuleSystem` and `InactivityTimeRestartRuleSystem`, and the one line covers all three. The hold starts the sweep itself when the round's end never did, which is an admin restart from inside a round, and while a sweep is filing it reschedules the restart a second out through `Timer.Spawn` and returns true. Past `triad.drydock.impound_restart_ceiling_seconds` (180 by default, see the knobs) it returns false: the restart goes ahead, the store in flight aborts on its next resume guard as the world is flushed, and every hull the sweep had not reached is filed as `ShipStranded` with a reason saying the ceiling passed. A ceiling of zero holds nothing.

The sweep writes an audit row per ship whatever the outcome, carrying the verdict. That row is what makes the table above readable by an admin instead of inferable.

## Every player decision is reversible by an admin

This is the rule that indefinite retention buys, and it is worth stating on its own because it is the reason the retention policy is not merely generous storage.

Nothing a player does here destroys data. Abandon, sell and redeem all leave every revision in place, so an admin holds the ship's most recent state no matter which button its owner pressed. That makes any player-side decision an admin can undo, and the panel already proves the pattern: `drydock-admin-restore-from-sale` reads "undo the sale: the ship returns to a berth, and by default the price is taken back from the owner", with `SaleReversed` on the timeline. Reversing an abandon is the same move with less arithmetic, because abandon moved no money: it is the panel's `Restore to…`, and out of `Abandoned` the timeline row is `AbandonReversed` rather than `Restore`, the word for a hull judged lost.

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
| No terminal state ever prunes revisions | A player may ask for a restoration much later with a good reason. An image is cheap next to not having one |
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

**Retention needs no exemption.** Pruning runs only inside `FileRevision` and `TryPromoteRevision`, both of which are triggered by filing a new revision. A terminal ship never files one, so `Sold`, `Destroyed` and `Abandoned` keep whatever images they had, frozen, with no policy to write.

New cvars alongside the twelve existing `triad.drydock.*`:

| Cvar | Default | What it does |
|---|---|---|
| `triad.drydock.impound_round_end_fraction` | 0.5 | Fraction of appraisal the sweep charges, and where the admin dialog's slider opens |
| `triad.drydock.impound_restart_ceiling_seconds` | 180 | How long the sweep may hold the restart past the round-restart window. Zero holds nothing |

Existing knobs the sweep reads: `triad.drydock.enabled` and `triad.drydock.read_only`, which stop it starting at all, and `game.round_restart_time`, the window it mostly drains inside. It ignores `triad.drydock.sliced_serialize` and `triad.drydock.tick_budget_ms` on purpose, see above.

The fee's seam is `RouteDrydockFeeToTfa` in `Content.Server/_Triad/Shipyard/ShipyardSystem.Triad.Drydock.cs`, an empty method called after every successful drydock withdrawal and, with a negative amount, before every refund (berth and impound alike, 2026-09-13). The console still withdraws under `MarketTransactionKind.DrydockImpound` and refunds under it on a refusal, so the market ledger keeps the kind; the economy update fills in one method body rather than finding call sites.

## Verification status

- Every refusal reason, predicate and call site named here was read from `feat/triad-drydock-system` @ `b9e9ed11be` on 2026-09-11.
- The thirteen `Investigating` sites are an exact reference count, not an estimate.
- Store timings are the freeze-and-slice measurements, which are DebugOpt: absolute values are pessimistic and the ratios are the point.
- **Built and pinned by tests:** the forced store with its three bent gates, `TryImpoundStored`, `TryReleaseImpound`, the `ImpoundReleased` action on both admin exits, the admin dialog, the `Release` verb and the `AdminImpounded` card (`DrydockStoreTest`, `DrydockAdminWindowTest`); the owner's reclaim and abandon at the store, at the console with the money moving and coming back, and as the card draws (`DrydockStoreTest`, `DrydockConsoleTest`, `DrydockConsoleMenuTest`); the sweep's verdicts, the write-off's `Restore` and the abandon's `AbandonReversed`, and the hold (`DrydockSweepTest`).
- **Not verified:** the eviction, the hazard purge and the drop-off need a live grid with minds aboard and have no fixture; no impound surface has been opened in a running client. The sweep is exercised against a round of the fixture's own, never a real round end: the `RoundEndedEvent` hook, the marked line in `RestartRound` and the countdown warning have not run outside the type checker. The ceiling has been proven only as "zero holds nothing"; a sweep that outlives it has not been staged.
- **Settled static analysis (2026-09-11):** nothing derives from `ShuttleConsoleComponent`, by the semantic index, so the criterion's component check is exact.

## Open questions

**Does a queued sweep job trip the slice watchdog while it waits?** Answered by not queueing: the sweep runs each store inline, with no job, so there is nothing for the watchdog to cancel and no queue for a hull to wait in. The question stays here because it is the reason the sweep is unsliced rather than merely unbudgeted.

**What is the sweep's ceiling, in seconds?** Picked at 180 as a default and stated as a pick, not a measurement. The reasoning: twenty hulls at the worst measured store cost is a few minutes, most of it inside the 120 s window the sweep starts in, and the watchdog process pings a server that keeps ticking rather than one that restarts on time, so a held restart is not a dead server to it. Raise it if a real sweep ever writes `ShipStranded` rows for the ceiling; that row is what says it was too low.

**Where should an un-abandon land?** As built it lands in a berth: the panel's `Restore to…` out of `Abandoned`, with `AbandonReversed` on the timeline. The true undo, back to `Impounded` with the fee intact so the admin's generosity is a second, chosen press, is still the recommendation and still not built; it needs a verb of its own on the panel and nothing else, since the row keeps the terms.

## Upstream surface

Nearly none. Every piece this needs is already public or already ours. The eviction uses `PublicTransitSystem`, which is Frontier content we carry. The restart hold is the one touch on upstream code: one marked, inserted call at the top of `GameTicker.RestartRound` in `Content.Server/GameTicking/GameTicker.RoundFlow.cs` (nothing there is commented out, since nothing was replaced), with the dependency behind it on a Triad partial, `Content.Server/_Triad/GameTicking/GameTicker.Triad.cs`, so the upstream file gains no field. A merge that rewrites `RestartRound` conflicts on that one line.
