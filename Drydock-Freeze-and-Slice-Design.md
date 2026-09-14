**Status:** discussion
**Verified:** 2026-09-09 against `feat/triad-drydock-system` (which absorbed it on 2026-09-10), engine pin 289.0.2. Every timing and every leak on this page comes from a local run of `DrydockFreezeCostTest` on 16 roster hulls and of `DrydockStoreTimingLocalTest.CompareSlicedAgainstUnsliced` on four, not from reading the code
**Scope:** moving a ship onto a private paused map before the store takes it apart, what that costs, and what it lets the store and retrieve paths stop defending against. The phase ordering itself is on [Drydock Store and Retrieve Design](Drydock-Store-and-Retrieve-Design); what a stored ship is guaranteed is on [Drydock Durability Design](Drydock-Durability-Design).

A store spends about 2.1 s on the server main thread, and it spends all of it on a ship that is still in the world, still simulating, still visible, and still being sent to every client that can see it. The proposal is to move the ship onto a private paused map first, so the disassembly happens somewhere nobody can see, nothing can reach, and nothing can change. Freezing costs about 3 ms and is measurably state-preserving.

## Why the current shape is the problem

The store is one `async Task` in `Content.Server/_Triad/Drydock/DrydockSystem.cs` with three awaits (lines 147, 305, 331). Everything between the preparation at line 250 and the despawn at line 322 is synchronous: serialize, validate, hash, drift, manifest, compress. That block is the hitch.

It is synchronous because it has to be. Between line 250 and line 322 the ship is sitting on a live station map with its components stripped, its damage and pipe gas moved into sidecars, its deed holder detached, its station membership cut, its AI cores emptied and its docks released. Any tick boundary inside that window is a tick in which somebody can watch a ship fall apart, walk aboard it, or put something in a locker on it.

So the code defends against each of those separately:

- `DrydockInProgressSystem` refuses container insertion anywhere on the grid. The subscription is **broadcast**, not component-directed, because the engine raises `ContainerIsInsertingAttemptEvent` on the crate rather than the grid. Every container insertion on the server pays two component lookups for the length of any store.
- A second `FoundOrganics` check runs after the database write (line 319) because, in the code's own words, the marker "blocks insertion, not walking aboard". A player who wanders aboard during that await sinks the store after all 2.1 s of work is done.
- The whole sequence stays in one tick because there is no defence available for the rest.

Each defence is sound. Together they are three mechanisms standing in for one missing guarantee: that the ship is unreachable while we take it apart.

## What freezing costs

Measured across 16 roster hulls from 144 to 960 entities:

| Step | Cost |
|---|---|
| Create a map and pause it while still empty | 0.2 to 9.1 ms |
| Reparent the grid onto it (`SetCoordinates`) | 0.6 to 4.7 ms |
| Recursive pause walk over every entity (`SetEntityPaused`) | 0.0 to 4.3 ms |

The reparent is what freezes the ship, not the walk. `SharedTransformSystem.ChangeMapId` reads the new map's pause state and hands it to `ChangeMapIdRecursive`, which stamps it onto every descendant (`RobustToolbox/Robust.Shared/GameObjects/Systems/SharedTransformSystem.Component.cs`, lines 705 to 733), so by the time the walk below runs, nearly every `SetEntityPaused` call returns early against a flag that already matches. The one guard on it is `_gameTiming.ApplyingState`, which is a client concern: the client moves entities across maps as they enter and leave PVS range and must not pause them for it.

Pausing the map while it is still empty is what keeps the rest cheap: `SharedMapSystem.SetPaused` calls `RecursiveSetPaused` over every descendant, so pausing an empty map walks nothing. The per-entity walk we keep afterwards is a back-stop against an engine change rather than the mechanism, it is cheap enough that it does not need slicing, and it is ours to own and therefore ours to slice if it ever grows.

## What freezing changes in the stored document

`EntitySerializer` writes a `paused` key for any map-initialized entity carrying the flag, so a frozen ship's document gains one line per entity. Across all 16 hulls the added-line count equalled the added-`paused` count exactly: **the only additions are paused flags**. The only removal is the grid's own `pos`, because the grid moved to the origin of its new map.

This is not a fidelity loss. A stored ship is frozen, so the flag is accurate rather than corrupting, and it does useful work on the way back: the deserializer applies `EntData.Paused` during `StartEntities`, so a ship loaded onto a paused map arrives already frozen with no extra walk.

## The pause leak, and why the sweep existed

Pausing is only worth anything if a paused ship actually holds still. The drift control serializes a frozen ship, ticks, serializes again, and ticks and serializes once more, so that a first window that differs and a second that does not can be read as settling rather than simulation.

It found a leak, and reading the code would not have. `PowerNetSystem.UpdateApcPowerReceiver` iterated with `AllEntityQuery<ApcPowerReceiverComponent>()`, which includes paused entities, and the battery branch then called `SetCharge` on them. A frozen ship kept draining its internal APC batteries at `IdleLoad` per second, and `BatterySystem.PostSync` copied the result back into the battery component.

The method sat next to four sibling handlers that all honour pausing through `EntityPausedEvent`, and it contradicted a contract its neighbours state outright: `PreSync` and `PostSync` both carry the comment *"Ignoring entity pausing. If the entity was paused, neither component's data should have been changed."* This was a bug against a stated invariant, not a missing feature, which is why no custom powernet freezing is needed.

Before the fix, the roster inventory was four keys across 14 hulls: `startingCharge` (11 hulls), `enabled`, `powerLoad` and the component `type` lines (2 hulls each). All four are the four writes in that one method. After switching to the paused-skipping `EntityQueryEnumerator`, every frozen hull holds still.

> **Important:** the fix is server-wide, not drydock-only. Any paused map previously drained battery-backed APCs. The power suite passes 21 of 21 with it (the two skips are pre-existing `[Ignore]` attributes on `TestSupplyRamp` and `TestBatteryRamp`).

## Locked decisions

**Fake the departure, do not use real FTL.** Real FTL is a multi-tick state machine that calls `EnsureComp<FTLComponent>`, and its updates run on `EntityQueryEnumerator<FTLComponent, ShuttleComponent>`, the paused-skipping enumerator. Pausing a ship mid-jump therefore stalls the state machine forever and the component never clears, which is exactly the state the store strips at line 241 because a reborn ship carrying it errors every tick. Real FTL would also introduce a `CanFTL` cooldown refusal the store does not have today.

Faking it is faithful rather than approximate. `SetupFTL` plays a startup sound and a thruster visual, and then `UpdateFTLTravelling` reparents the grid onto the hyperspace map. The ship "vanishing" in a real jump **is** a map reparent, so playing the sound, waiting the startup window and reparenting produces the same thing an observer at the dock already sees.

**Do not copy the thruster half of the effect.** `DisableLinearThrusters` and `EnableLinearThrustDirection` mutate live ship state, and unlike a real jump the ship is about to be serialized, so it would come back with thrusters latched north-firing.

**Keep real `TryFTLDock` for inbound legs.** Retrieve and the store's unwind both have to place a ship at a station dock, which is what `TryFTLDock` and `FTLAntiCollisionSystem` exist for. Outbound has no placement problem because the drydock map is empty.

**The drydock staging map is its own, and paused.** The shipyard map is explicitly unpaused (`SetPaused(ShipyardMap.Value, false)` in `Content.Server/_NF/Shipyard/Systems/ShipyardSystem.cs`), and retrieve currently loads onto it.

## What the store stops defending against

- `DrydockInProgressSystem` deletes entirely, and with it the broadcast subscription every container insertion on the server pays for. The `DrydockInProgressComponent` keeps its other role as the re-entrancy sentinel, which can become a plain set in the system rather than a networked component.
- The post-await `FoundOrganics` check (line 319) becomes unreachable and deletes.
- `_docking.UndockDocks` (line 236) **stays**. A faked departure does not undock for us.

The disassembly also stops costing anything on the network. PVS only sends a map entity as part of a chunk a session is viewing, so a map with no viewers sends nothing. Today every component removal in `StripListedComponents`, every field cleared by `CaptureAndStrip`, and all three sidecar injections dirty on a ship in view of everyone nearby. Afterwards they are zero-viewer churn. The one exception class is `AddGlobalOverride`, which bypasses PVS regardless of map; the list is short and explicit, and the entry that could touch a ship is `ShipShieldsSystem`.

## The freeze and the slicing are separable

This is the decision the page most wants a reader to take away.

**The freeze alone** costs about 3 ms and delivers the unobservable disassembly, the zero-viewer network cost, the deleted insertion blocker and the deleted boarding race. It adds no new failure modes beyond the staging map lifecycle and a move-back on unwind. The 2.1 s hitch remains.

**The slicing** is a second step with its own costs. It does not reduce work: the round trip takes as long as it did, spread across ticks. It is now built and measured, and the measurement is below.

The store is already an `async Task` whose continuations resume on the main thread through `RobustSynchronizationContext`, so slicing is `await NextTick()` inserted between slices rather than a rewrite into a state machine.

## Retrieve

Retrieve today is already correct and does not need the freeze. Load, `Revive` and `TryFTLDock` all happen inside one tick, which `DrydockSystem.Retrieve.cs` states directly: *"Everything from here to the dock is synchronous, so one re-check covers it."*

Pausing is a **precondition for slicing retrieve**, not an independent fix. The moment `Revive` spreads across ticks that guarantee is gone. Loading onto a paused drydock map instead of the unpaused shipyard map restores it, and the `paused` flags already in the document mean the ship arrives frozen for free.

The price of arriving frozen is that anything which registers the ship with the world must wait for the thaw, because paused-skipping queries cannot see it. Station recreation learned this the hard way (2026-09-13: the nav map lost every beacon); the rule and the fix are on [Drydock Store and Retrieve Design](Drydock-Store-and-Retrieve-Design).

## Rejected, with the measurement

**Taking validate's tally after `CreateEntities` instead of after `StartEntities`.** The idea was sound and the tallies agree: six hulls produced an identical per-prototype tally from `EntityDeserializer.Entities` minus `ToDelete` as from walking the started scratch grid. It was rejected on measurement. `StartEntities` is 21 to 43 ms and does not scale with entity count, while `parse` and `CreateEntities` do and are roughly half each, so skipping startup saves only 25 to 35 percent of validate and the ratio shrinks as hulls grow (2.0x on Hound, 1.34x on Stubby). It also introduces a new error class: deleting loaded-but-never-started entities walks them flat rather than as a tree, so `SharedDeviceLinkSystem.OnSourceRemoved` logs once per dangling link, 45 `[ERRO]` lines across six ships.

**Skipping validate's parse by feeding the serializer's own `MappingDataNode` straight to the deserializer.** Worth about 35 percent of validate, rejected because it stops testing the YAML emit and parse round trip, which is part of what validate exists to prove.

**A second RobustToolbox server or client to take the save off-thread.** Rejected earlier: it buys 912 ms and adds a lockstep deployment coupling on the check that protects players' ships.

**Tick throttling either path.** Rejected: throttling paces repeated work, and a store is one-shot.

## What slicing actually bought

Built on `feat/triad-drydock-system` and measured on 2026-09-09 by `DrydockStoreTimingLocalTest.CompareSlicedAgainstUnsliced`, which runs both arms against the same hulls in the same server, three repeats each, and times both with the same instrument. Worst tick in milliseconds, DebugOpt:

| Vessel | Unsliced min | Unsliced median | Unsliced max | Sliced min | Sliced median | Sliced max |
|---|---|---|---|---|---|---|
| Kestrel | 654 | 759 | 992 | 338 | 388 | 402 |
| Prospector | 1465 | 2156 | 3182 | 943 | 1010 | 1254 |
| Windreign | 1477 | 1480 | 2333 | 959 | 970 | 1017 |
| Zeros | 1221 | 1853 | 1917 | 798 | 862 | 874 |

About half the worst tick at the median, and the tail collapses hardest: Prospector's worst case goes from 3182 ms to 1254 ms. The spread matters as much as the peak, because an unsliced store's cost swings by a factor of two between runs and a sliced one does not.

Per phase, on the sliced arm, the worst any single tick paid (`triad.drydock.tick_budget_ms` = 2):

| Phase | Worst tick (ms) |
|---|---|
| Validate | 1253 |
| Serialize | 1007 |
| Sidecars | 679 |
| Appraise | 28 |
| Gate | 15 |
| Drift | 12 |
| Commit | 10 |
| Capture | 10 |
| Manifest | 9 |
| Strip, Freeze, Hash, Compress, Purge, Prepare | under 3 each |

> **Important:** every phase the budget cvar governs is already at or under 28 ms, and most are under 3 ms. The entire remaining hitch is three rows, and the largest of them is a self-check rather than work the stored ship needs.

`Validate` is `DetectRoundTripMismatch`: a scratch load of the document, two prototype tallies and an immediate delete of a complete duplicate hull, all in one run with no suspension between them. The nightly roster sweep catches the same class of bug offline, on a copy of the fleet, with nobody in the round. Putting it behind a cvar defaulted off on the live box would take the worst tick from about 1254 ms to about 1007 ms for one cvar, at the cost of the gate that protects a player's ship from a bad write. That is the open decision, and it is now priced.

`Serialize` is the floor under whatever is left, and it needs an upstream change: `EntitySerializer.Truncate` is `{ get; private set; }`, assigned only inside the two `SerializeEntityRecursive` overloads, so a content-side batched serialize cannot work. `SerializationOptions.ErrorOnOrphan` was checked and is not a workaround: the orphan gate fires on every reference to the truncated parent. The coherent upstream ask is a `SerializeEntityRecursive(root, batch)` overload.

`Sidecars` is ours, and its floor is a pre-phase whole-server `AllEntityQuery` snapshot rather than the sliced loop, so scoping that query to the grid is a fork-side fix.

## Verification status

- Freeze cost and document delta: measured on 16 roster hulls, `DrydockFreezeCostTest`.
- Frozen ships hold still: asserted on those 16 hulls after the enumerator fix, with the live-map drift (46 to 240 changed lines) as the control that the comparison means something.
- Validate stage split: measured on six hulls, `DrydockValidateStagesTest`.
- The enumerator fix: power suite 21 of 21, drydock roster round trip passes in isolation.
- Slicing built and green: the drydock suite is 80 of 80 on `feat/triad-drydock-system`, over two consecutive full runs.
- Worst-tick comparison: four hulls, three repeats, both arms on one instrument, cross-checked against the pipeline's own per-tick accounting, which agreed to within 1 ms on every hull.
- **Not verified:** nothing here has been play-tested, and the departure effect has not been seen in game. The numbers above are DebugOpt, so the absolute values are pessimistic and the ratio is the point. Four un-yieldable blocks found during the measurement have no spans of their own yet and are unmeasured: the gate-tail reparent, `AppraiseHull`, `GenerateRepairData` and `InitializeNewStation`.

## Open questions

- Should `DetectRoundTripMismatch` move behind a cvar, defaulted off live? Priced above at roughly 250 ms of worst tick.
- One staging map reused across stores, or one per store?
- Does a ship shield entity survive to the freeze, given `AddGlobalOverride` bypasses PVS? Shields are `save: false` with unsaved linkage, so this is a check rather than an expected problem.
- How long should the faked departure window be, and should it match `DefaultStartupTime`?

## Upstream surface

The enumerator change is in upstream content (`Content.Server/Power/EntitySystems/PowerNetSystem.cs`), marked `// Triad:` with the original commented out. It is a genuine upstream bug worth offering back: any paused map drains battery-backed APCs, and the sync passes either side of it document the opposite as an invariant.
