**Status:** committed
**Verified:** 2026-09-13 against `feat/triad-drydock-system` for where the station is recreated; 2026-09-09 @ `4d9fdcea07`, engine pin now 289.0.2; the sequences are built and running here rather than read from the reference implementation, see Verification status. The console tier's faction, voucher and docking gates, the named retrieve refusals and the two gun findings carry their own stamps, 2026-09-05 @ `14a7716138b` and 2026-09-06 @ `c7847936649`. Earlier claims keep their 2026-08-26 stamp @ `3ba069f90f`
**Scope:** the ordered store and retrieve paths, the two tiers they run across, and the rules that fix their order. Failure behaviour and the guarantees a stored ship gets are on [Drydock Durability Design](Drydock-Durability-Design). The storage schema is on [Drydock System Design](Drydock-System-Design) and the capture mechanism on [Drydock State Fidelity Design](Drydock-State-Fidelity-Design).

Both directions are long ordered sequences where the order is the design, not an accident of how it was written. This page names the phases, the rules that fix their order, and the one boundary a contributor most needs to know about before adding a step.

> **Read this page for direction.** [Ship Save System Pipeline](Ship-Save-System-Pipeline) is the equivalent walk for the system that runs today.

## Two tiers

The work splits across two layers with different jobs, and conflating them is most of why the sequence reads as undifferentiated.

The **console tier** answers "may this person do this, to this ship, right now": the operator has a live session, a card is in the slot, the ship's stamped account matches, neither the operator nor the hull is faction issue, the ship is docked to the station this console belongs to, and for retrieve, that the card is not already carrying a deed and is not a voucher. It also owns the stored-ship list, the mapping from a refusal to something a player can read, and minting or removing the card deed.

The **pipeline tier** answers "can this ship be moved, and how": the phases below. It knows nothing about cards, consoles or sessions.

Keeping them apart matters because the console tier is where the player-facing work lands, and it should not need to understand serialization to add a button.

Both tiers now exist on the branch. The console tier is a partial of the shipyard system in `Content.Server/_Triad/Shipyard/ShipyardSystem.Triad.Drydock.cs`, reached from a drydock tab on the shipyard console; the whole of its contact with upstream is the subscriptions in `ShipyardSystem.Initialize` and a marked line per state field, so a merge that changes the console conflicts in one place. The master switch (`triad.drydock.enabled`) is server-only and therefore travels to the client on the console's interface state, which hides the tab outright rather than offering buttons that would all be refused.

The faction gate reads the same three signals the ship-save path refuses on, because the rule is the same rule (2026-09-06): TDF and TFA crews are issued their vessels on voucher and the drydock is the civilian garage. The job stamps `ShipSavingBlacklistComponent` on the character, a faction vessel carries it on its grid through `BaseVesselFaction`, and a deed bought on a voucher says so in `PurchasedWithVoucher`. A store refuses on any of the three; a retrieve refuses the blacklisted character and a `ShipyardVoucher` card in the slot; and a voucher purchase brings no bundled berth, since the hull it buys can never be stored. The console checks the component directly as well as through its own `shipSaveBlacklist`, so a console a mapper forgot to configure still refuses.

The docking gate is the physical half of the same idea: a store is a hand-over at a berth, not a remote command. Any dock on the ship whose partner sits on a grid of the console's owning station counts. The deed card on the tab carries `Docked`, so Store is greyed with the reason before the press, and the server refuses regardless.

## Three kinds of mutation, and the law that orders them

This is the single most important structural fact on this page. Store steps are not interchangeable; they sort by what an abort can undo, and the order follows from that.

| Kind | On abort | Steps |
|---|---|---|
| **Atomic gate-mutation** | succeeds fully or moves nothing | occupant eject |
| **Snapshot-reversible** | fully undone from an in-memory snapshot | pipe gas, damage, vessel prototype, strip list, fidelity capture |
| **Accepted-irreversible** | never undone, by design | AI core sanitize, undock, transient FTL strip |

> **Important:** every snapshot-reversible step must run **before** every accepted-irreversible one. That is the law. Put a reversible step after the undock and you have widened the abort surface for nothing; put an irreversible one before the sidecars and an aborted store hands back a ship that is quietly different from the one the player had.

The accepted cost is stated plainly in the source: a rare post-serialize abort leaves the ship floating undocked with an emptied AI core. Intact and usable, not identical. That trade is deliberate, because the alternative is making undocking and core deletion reversible, which is far more machinery than the failure is worth.

Occupant eject sits outside both categories on purpose. It classifies before it moves anybody, so a refusal relocates nobody, and it refuses outright when the ship is undocked and there is nowhere to set people down. Once it succeeds the occupants stay off even if a later phase aborts, which is accepted: they are standing on a station, unharmed.

## The store path

```mermaid
flowchart TD
    A[Admit: authorization, hazards, organics] --> B[Evict: occupants off]
    B --> C[Claim: stamp id, reserve]
    C --> D[Prepare reversible]
    D --> E[Prepare irreversible]
    E --> F[Freeze: block insertion]
    F --> G[Serialize in memory]
    G --> H[Validate: two-tier diff]
    H --> I[Seal: checksum then compress]
    I --> J[Commit: one transaction, recheck organics]
    J --> K[Dispose: despawn]
    G -.failure.-> Z[Unwind to end of Prepare reversible]
    H -.mismatch.-> Z
    J -.failure.-> Z
```

| Phase | Does | Notes |
|---|---|---|
| Admit | authorization, then hazard and organics gates | mutates nothing, so a refusal is free. A mind inside AI apparatus refuses the store rather than being evicted |
| Evict | moves every living mob off, loose or caged | breaks open containers; refuses if undocked |
| Claim | stamps the ship id on the grid deed, reserves the id | the stamp precedes serialize so the id rides inside the image |
| Prepare, reversible | gas and damage sidecars, vessel prototype, strip list, fidelity capture | strip list is held as deep copies so the abort can restore |
| Prepare, irreversible | empties unoccupied AI cores, undocks, drops transient FTL | cores are deleted immediately, not queued, because serialize runs later in the same tick |
| Freeze | marks the store in progress | blocks container insertion across the commit await |
| Serialize | in memory, ignoring external and null-space references | a ship's image must be self-contained |
| Validate | reloads onto an inert scratch map and diffs | **retired**, replaced by the image store's read-back gate inside the write transaction; see [Drydock Grid Image Design](Drydock-Grid-Image-Design), "Save" |
| Seal | SHA-256 over the uncompressed document, then compress | **retired** with the checksum and blob columns; an image is rows, not a checksummed, compressed document |
| Commit | the image's rows, its revision row and revision GC in one transaction | re-checks organics, because the await yielded |
| Dispose | despawns the grid | |

**The abort unwinds only to the end of Prepare-reversible**, in a `finally` keyed on a success flag rather than duplicated at each early return. Its order: drop the in-progress marker, strip gas sidecars, strip damage sidecars, restore stripped components, **re-book the station**, restore the fidelity snapshot.

That station re-book is the subtle one. Restoring the membership component does not restore the station's own grid set, because cutting the component fired a shutdown handler that removed the entry. The component comes back; the set entry has to be re-added explicitly. A restore that looks complete and is not is exactly the class of bug this system cannot afford.

> **Important:** the reference implementation had an unprotected window here, and **the port closed it** (verified 2026-09-09). In the original, the `try` whose `finally` performs the unwind began *after* the irreversible preparation steps while the fidelity capture that clears live fields ran *before* them, so a throw inside AI sanitization, the undock or the FTL strip escaped with no restore at all: the ship stayed alive with vending stock cleared, sidecars riding, the strip list cut and station membership torn down. In `DrydockSystem.TryStoreShip` the `try` now opens ahead of every restorable mutation, before the pipe-gas sidecars and the fidelity capture, and well before the AI sanitize and the undock. The unwind is safe to run after a partial undock because it only restores what was snapshotted.

The abort path is exercised rather than assumed. `DrydockAbortTest` induces the fault through the owner foreign key, storing for an account with no `player` row, so the throw happens inside the filing write, after the sidecars, the strip list and the fidelity capture, and the unwind runs across its whole surface from a fault the database really produces rather than a seam cut for the test. Its control is the station re-book: commenting out the re-add makes the test fail with the station's grid set empty while everything else looks restored, which is the "restore that looks complete and is not" named below, measured.

## Concurrency: the double-submit is closed at the pipeline gate

Both console handlers are fire-and-forget async handlers with no guard of their own, and they do not need one for correctness. The pipeline reserves the ship id **synchronously, in the same block as the gate check, strictly before its first await**, on both directions; the retrieve side marks the reservation with a sentinel that the gate checks before anything else. Two racing calls, a double-click or two sessions, cannot both pass, because the second finds the first's reservation before either has yielded. The source marks this as a red-team fix, and the sentinel-before-liveness-check ordering in the gate is deliberate: a sentinel entry must refuse on its own, since the liveness check would misread it as stale.

What the console tier's lack of a guard does cost is cosmetic, duplicate popups and refreshes, never a duplicate ship.

## The round boundary

A round restart mid-store resolves correctly by accident of ordering, and the ordering is worth preserving on purpose. If the restart lands during the commit await, the write still completes, the grid is deleted by round cleanup rather than by Dispose, and the post-commit steps degrade to no-ops against a dead grid: the ship is stored. If the restart lands before commit, nothing was written, and the player has whatever their last store holds, which is the same outcome as any round ending with an unstored ship. The registry is wiped wholesale at round restart, which is correct because it is round-scoped by definition.

## The retrieve path

| Phase | Does | Notes |
|---|---|---|
| Admit | station validity, staging map, registry gate, ownership, one-ship-per-card | all before any await; the retrieve asks the shipyard to stage its map the way a purchase does, because the shipyard builds it on the first purchase of a round and tears it down at round end |
| Claim | reserves the id with a sentinel, synchronously | gate and claim must not be separated by an await |
| Fetch | index row, then walks revisions newest to oldest | the durability ladder, see the durability page |
| Materialize | loads the blob onto the shared staging map; re-checks the dock target | **retired.** Replaced outright by the owned loader's Construction and Start; see [Drydock Grid Image Design](Drydock-Grid-Image-Design), "What the loader keeps of the retrieve's guarantees" |
| Restore | captured fields, scrubs, charged machines, NPC wake, damage, repair baseline | one synchronous block; see the ordering note below |
| Rebind | deed first, then console locks, ownership, shuttle record | the deed is what the rest keys off |
| Present | FTL-docks at the requesting station, then recreates the ship's own station | **cannot fail the retrieve**: no docking config falls back to proximity placement with a log line. The station is recreated only after the dock's move has thawed the ship; see the note below |
| Confirm | replaces the sentinel with the real grid id | success only; failures release instead |

**A refused retrieve names its reason** (`DrydockRetrieveResult`, 2026-09-05): disabled, no station, no staging map, not found, not owned, already out, impounded, in escrow, sold, written off, abandoned, lost the claim, no readable revision, station lost, cancelled. The row's state is read before the claim so the answer is specific, and the claim still decides. The console carries one message per reason and pushes a fresh state after every refusal, so the client's indicator comes down instead of running to its timeout. Before this, every refusal shared one sentence, and a ship sitting stored in its berth was told it "may already be out" because a fresh round had no staging map yet.

The Restore and Revive groupings from earlier drafts are conceptual, not sequential. The verified execution order interleaves them: fidelity restore, scrubs, gravity re-fire, NPC wake, **then** damage, then the repair baseline. That is safe because the whole block is synchronous, so nothing observes intermediate state, and two orderings inside it are genuinely load-bearing: damage is applied only after the grid has fully materialized, so destructible thresholds evaluate against final state rather than tripping mid-settle, and the deed is rebound before the locks that key off it.

**A throw during Restore or Rebind scraps the grid and fails the whole retrieve loudly, without falling back to an older revision.** The ladder only steps on fetch-side faults: a missing blob, a failed decompress, a checksum mismatch, a loadless blob. Once rehydration has begun, a failure propagates, because retrying an older revision after half-applying a newer one is how you get a chimera. The record survives; the player retries.

**Retired.** The image system's load-side failure does fall back, up to twice, and pins nothing: [Drydock Grid Image Design](Drydock-Grid-Image-Design), Decisions, "A load that fails steps the ladder past its revision." An image has no checksum or decompress step; the pre-flight gate and content drift are its fetch-side faults. This paragraph is kept for why the no-chimera rule exists at all, which still holds: `Abandon` deletes what a failed load allocated before the ladder tries the next revision.

**Revive has no store-side partner, and that is the honest shape.** A loaded grid never re-fires map initialization, so everything gated on it has to be re-run by hand on arrival: NPC brains wake (and their stale targets are cleared), charged machines like gravity generators get their activation re-fired because their fields come back already full so the charge loop sees no edge, and the repair baseline is regenerated because it hangs off ship purchase, which a retrieve is not.

Naming Revive as its own phase is what stops the next person adding a map-init-gated feature and wondering why it is inert on retrieved ships.

> **Important:** nothing that registers the ship with the wider world runs while it is frozen. Joining a station raises `StationGridAddedEvent` and `StationPostInitEvent`, and their subscribers look the ship's entities up with queries that skip paused entities. Recreated on the staging map, the station rebuilt the nav map's beacon list empty (a 22-beacon hull came back with 0 until one was re-anchored), left faxes and holopads on stale names, and registered the scrapped staging map as an FTL destination. The station is now recreated in the tail after the dock (2026-09-13, `AStationBeaconAboardComesBackOnTheNavMap`), and the nav map, fax and holopad refreshes were fixed at the source to include paused entities as well.

**Some things stay with the round, and the retrieve removes them rather than the store.** Research points and unlocked technology are reset on every database aboard. Mechs and everything mech (equipment, parts and frames, boards, tech disks) are deleted by the first sweep, driven by `drydockStrip` rules in `Resources/Prototypes/_Triad/Drydock/strip.yml`, with any item a stripped holder carries dropped onto the deck (2026-09-13, `MechsAndMechKitDoNotRideAShip`). Neither is contraband: nothing is seized and no permit applies. Both happen at retrieve because a store that refuses after its preparation cannot undo a deletion, and because a retrieve-side rule also cleans every ship filed before it. A mech itself never reaches the retrieve: `BaseMech` is `save: false`, so the store already leaves it and its contents out of the document.

## The map-init boundary

The exact mechanism, verified at engine 287: the image carries per-entity `mapInit` and `paused` keys, and the deserializer restores those entities straight to the `MapInitialized` lifestage (`RobustToolbox/Robust.Shared/EntitySerialization/EntityDeserializer.cs`, `SetMapInitLifestage`). **`MapInitEvent` never re-fires for a stored ship's entities**, and `ComponentStartup` always does. So the whole question of "what breaks on a retrieved ship" reduces to one census: every map-init subscriber, classified by what its handler's effect is made of.

That census was taken 2026-08-25: **305 subscriptions across 288 files** (188 server, 114 shared). They fall into four classes.

| Class | What the handler does | On a retrieved ship | Examples |
|---|---|---|---|
| One-shot content generation | spawns, fills, randomizes into serialized state | already happened, effect rides the image; **not re-firing is required**, a re-fire would duplicate or re-roll | spawners, storage and container fills, loadouts, random sprites and names, cut-wire and spray-paint on-init, vending stock |
| Serialized-field defaulting | resolves or defaults DataFields, guarded by null or zero checks | resolved value rides the image, no-op either way | frequency resolution, radar signature enable, suit sensor mode |
| Mob and player scoped | actions, body init, traits, AI imprinting | occupants are evicted at store; NPC wake is already a Revive step | actions, body parts, hunger, sleep |
| **Runtime registration or construction** | builds non-serialized state or registers with a live system | **never happens again; the entity is inert in that dimension** | the Revive list, plus the gaps below |

The fourth class is the only dangerous one, and the Revive list is its hand-maintained answer. The census found the reference list is **incomplete**, with two gaps confirmed by single-caller proof:

**Wire panels come back empty.** `WiresSystem` builds each entity's wire set only in its map-init handler, and `SetOrCreateWireLayout` has exactly one caller: that handler. The serial number and wire seed are serialized DataFields and survive, but the wire list itself is runtime objects. Every airlock, air alarm, APC and vending machine on a retrieved ship has a wires panel with nothing in it, silently, until Revive learns to rebuild layouts.

**The device network is dead.** `DeviceNetworkSystem.ConnectDevice` is called from the map-init auto-connect and from the singleton-server system, nowhere else. Retrieved devices never reconnect: air alarms see no sensors or scrubbers, sensor monitoring sees nothing, device lists reference addresses that no longer answer. Revive must re-run auto-connect for every device carrying the component.

Both gaps are latent in the reference implementation too; this census is what found them. A third followed when the remaining suspects were read:

**Research clients come back unlinked.** Registration is pure component state, but neither side of it is a DataField: the server's client list is view-variables only and the client's server reference is a plain property. Nothing serializes, and the only writers are the map-init handler (which registers against servers on the same grid) and the manual server-selection UI. A retrieved ship carrying its own R&D server has every lathe and console disconnected from it until a player opens the selection menu by hand. Revive re-runs the same-grid registration, which is the map-init handler's own logic verbatim.

So the port grows Revive from three entries to **six**, and the roster round-trip test grows three assertions: wires non-empty, devices connected, and research clients registered, post-retrieve.

**The indirect tail is also empty.** Systems that *poll* lifestage instead of subscribing were the last place a map-init dependency could hide. A structural search for every content read of the `MapInitialized` lifestage found 21 sites, and all of them treat "map-initialized" as the ordinary live state (terminating-entity checks, skip-until-initialized guards, display branches). The only one that does one-time work on seeing the flag is the store system, which refreshes its listings on component startup *because* the entity is already initialized: the self-healing direction. A retrieved entity, restored to that lifestage, behaves exactly as a live one to all 21.

The rest of the suspect list resolved clean, each for a stated reason: **station-limited network** self-heals, because its packet filter lazily re-stamps the owning station on the next packet when the field is empty; **nav map beacons** are field defaulting (class two), with the grid's nav data rebuilt from grid-added and anchor events; **solar panels** are picked up by the per-tick query walk, so the map-init call is only an eager first compute; the **Mono radar signature** applies a serialized field; and one-shot generation broadly (class one is roughly a third of the census and *depends* on not re-firing).

Two contrasts worth writing down. The system running today strips the `mapInit` keys from exports, so legacy loads re-run map-init from scratch: it never had this gap class, and paid instead with re-rolled wires and re-fired one-shot handlers on every load. And time is a fifth, quieter dimension: fields marked with the engine's time-offset serializer are corrected at load, but an unmarked absolute timestamp crosses the round boundary carrying the previous round's clock. The ownership timestamp is already re-derived at Rebind for exactly that reason; any new timestamp field aboard a ship needs the serializer mark or a Revive step.

## Not state at all

**Some things aboard are not state and must never be written.** The ship shield is the worked example (2026-09-06): the emitter raises the shield entity whenever it has power and stamps the grid with a marker pointing at it. Both rode the document, the marker came back pointing at nothing, and the emitter never raised another. The fix is at the source, not in either save path: the shield prototype opts out of saving with the engine's `save: false`, and the two linkage components are unsaved components. Anything derived from a live machine and rebuilt by it belongs in that category, and a save path that learns to delete it by hand is a symptom.

**Derived state a system computes once is the same class, seen from the other side.** Ship guns were the second worked example (2026-09-06): the gun component's effective fire rate, projectile speed and spread are unsaved fields that the shared gun system fills only on map init, so a retrieved turret carried zeros and refused every shot at the first check, with every link to its gunnery server intact and the console reporting the shot as taken. The fix is again at the source: the server gun system refreshes them on component startup, which a normal spawn then repeats on map init. A Revive step would have worked and would have been the wrong place, since any gun loaded already initialized, by any path, had the same hole. The diagnosis is worth keeping too: the console path does not fire, it arms an auto-shoot timer that the update loop services next tick, so a test that samples on the same tick sees nothing whatever the cause.

The same ship carried a second, order-dependent fault that the suite exposed by failing once: a gunnery console registers with its server only on its own power edge, and the server's connect re-registered every turret but never a console. A ship whose power net comes alive in a single tick, which is what a retrieve is, resolves the order between console and server arbitrarily, and the losing console reports no server until its power is cut and restored. That is a registration-runtime gap in the sense of the census above, fixed where the registration lives: the server's connect now picks up every powered, unlinked console on its grid. The harness forces the losing order by raising the console thirty ticks before the server.

## The third path

Store and retrieve are not the whole surface. The console tier also serves a **list**: an owner's stored ships, refreshed after every store and retrieve. It touches neither pipeline and it is the path the player-facing work leans on hardest.

What the list filters on is a decision worth stating, because it is the same decision that closes the duplication hole. The implementation this was ported from hid ships that were live this round using a process-local registry. Ours filters on the database row instead: a ship is offered only while its row is stored and not under investigation. A registry does not survive a restart and does not span two server processes, where a row does both, and the filter then agrees by construction with the conditional update that retrieve actually gates on. The list is only presentation; refusing a second retrieve is the row's job, and it does that whether or not the console ever drew the row.

## The fourth path

The re-bake ladder on [Drydock Durability Design](Drydock-Durability-Design) gives both pipelines a caller that is not a console: a **system principal**, and the phase model already says exactly which phases it uses. A tier 2 semantic re-bake is a retrieve without a player glued to a store without a player: fetch, materialize and restore on the staging map where materialize already lands, then prepare, freeze, serialize, seal and commit straight back. It skips Admit's authorization, Evict, Rebind, Present and Confirm, because there is no card, no deed and nobody watching. It **keeps the sentinel claim**, because concurrency does not care who the caller is. Nothing about the phases changes; the console tier is simply not involved, which is what the tier split was cut for.

Tier 1, the document re-bake, does not appear here at all. It never materializes anything, so it touches neither pipeline: it is a pure YAML transform plus a database write, and it lives entirely on the durability page.

## Invariants, which belong to no phase

Some correctness properties are not any step's job. They are properties of the whole round trip, and they are verified by exercising it rather than by unit-testing a phase.

| Invariant | How it is checked |
|---|---|
| The reborn hull is physically alive | load a real roster vessel, round-trip it, then tick physics; a grid whose broadphase or contact list came back inconsistent throws every tick |
| No entity is dropped, duplicated or substituted | the store-side validation diff, plus a round-trip test on stack counts |
| Every roster vessel survives a round trip | a sweep that stores each vessel prototype in turn |

Modeling these as phases would be wrong. Naming them as invariants tells you they need round-trip tests, not unit tests, and that a change anywhere in either sequence can break them.

## An await is a window

Not a phase, a rule, and it applies at both tiers. Every `await` yields the game thread and the world keeps running underneath it. Anything checked before one must be re-checked after it.

The pipeline re-checks organics after the commit await. The console tier re-checks that the console, the card and the operator still exist after each of its awaits, because a player can walk away, a card can be pulled, and a console can be destroyed mid-operation. Any new await inherits the obligation, and the set of things to re-check depends on which tier it sits in.

## What the port lands on

| Dependency | Origin | Present in this fork |
|---|---|---|
| Shuttle records, sector services, extra station information, market data, shipyard | Frontier | yes |
| Ship repair data | Monolith | yes |
| Vending inventory entry, lathe recipe batch, station AI, nuke, singularity, HTN, node container | Wizards' Den | yes |
| Ship size classification | the reference implementation | yes, ported 2026-08-19 |

Ship size classification is now at `Content.Shared/_Triad/ShipSize/`: six hull classes by filled tile count, inclusive breakpoints at 96, 192, 384, 768 and 1536 tiles. Its 13 breakpoint cases pass.

**The port surface is larger than the pipeline files.** The console tier lives in `_NF/Shipyard` rather than alongside the storage systems, and it has a client-side row control with it. Any inventory that counts only the storage directory is short by that tier.

## Engine drift

The reference implementation was written against engine `278.0.0`. This fork was pinned to `287.0.0` when the port started, nine major versions ahead, so the port was never a copy and API drift had to be assumed until each call was checked. **The pin has since moved to `289.0.2`** (2026-09-05, upstream), eleven versions ahead of the reference, and the drydock crossed that hop with the rest of the branch.

Two checks came back clean. The engine it was written against is itself a fork, but its three custom commits are all physics performance work and touch nothing the drydock uses, so there is no custom engine to reproduce. Both serialization entry points exist at our pin, including the reader and writer overloads the in-memory path needs.

**Drift is not hypothetical, and the first ported file hit it.** Ship size classification came across with an integration test that reached for a map manager property on the server test instance and for map and grid creation on the map manager itself. None of the three exist at `287.0.0`; both creation calls now live on the shared map system. Two lines on a 67-line port, but it was the first file out of the gate. Budget for it per file.

**The second ported file hit it too, and silently.** The serializability audit test compiled clean at `287.0.0` and ran green while reporting zero gaps against a known-nonzero control, because the engine's write dispatch now throws the no-coverage failure through two doors and the test matched only one. The behavioural half of drift does not show up as a compile error, which is why every ported oracle needs a control it must trip. Details on [Drydock State Fidelity Design](Drydock-State-Fidelity-Design); the ported probe inherits the same fix.

### What the store port actually changed

The store path landed on 2026-08-26. Three deltas from the reference, plus one bug the tooling caught.

**The protective `try` opens before the first mutation that has to be undone**, rather than after the whole preparation. This is the unprotected-store-window landmine, now closed. Every preparation step clears a live field or removes a live component, so under the old arrangement a throw anywhere in preparation escaped with the ship left blanked and nothing to put it back. There is no useful work between the gates and the `try`, so nothing is lost by opening it early.

**Identity lives on a drydock-owned grid component**, not as a field added to another fork's deed component. Two reasons, and the second is the real one. A field on an upstream component conflicts on every pull from that fork. And a deed is a card: it can be dropped, destroyed or reissued, while identity has to outlive all three. The restore path explicitly mints a fresh deed against an existing ship id, which is only coherent if the id was never the deed's to hold in the first place.

**The in-memory active-ship registry is gone.** The reference needed it because two tables gave it nowhere else to record that a ship was out flying; the `state` column does that job durably, and unlike a process-local dictionary it survives a restart. That closes the sequential double-retrieve properly rather than for as long as the process lives.

> **Closed by the retrieve port, below.** The registry also closed the *concurrent* window, two retrieves racing before either records anything. The state column only closes that if the transition is a conditional update, `set checked out where state is stored`, rather than a read-then-write. On SQLite the difference does not show; on Postgres at read-committed, both transactions can read `Stored`. The claim was written as the conditional update, and every other move of the row has since taken the same shape.

**The gate caught a real bug in the commit that introduced it.** `Guid` has no engine serializer, so the identity field, typed as one, would have been dropped silently on every store: not refused, not logged, just absent, and a retrieved ship would come back with no identity at all. That is the one piece of state nothing else on the grid can reconstruct. It persists as text under a pinned key now. The general rule this leaves behind is worth stating plainly: **no `Guid` data field, anywhere in this system.**

### What the retrieve port changed

Retrieve landed on 2026-08-26.

**The claim lives in the database.** One conditional update, set checked out where the row says stored, taken before anything is materialized. Two racing retrieves both ask, one wins, and the loser never touches a map. Every failure after the claim releases it, because a ship left checked out is a ship nobody can get back without an administrator. The reference used a process-local dictionary, which is correct for exactly one process that never restarts.

**Revive is six steps, not three.** The three the reference carries are gravity, HTN wake, and the repair baseline. The map-init census found three more, and each is a system whose entire runtime registration lives behind that event:

| Step | What breaks without it |
|---|---|
| Wire layouts | `WiresList` is not a data field and the only thing that ever built it was map init, so every panel on the ship opens empty: nothing to cut or pulse, on every airlock and every APC aboard |
| Device network join | Membership is registration held by the network system rather than state on the device, so alarms, sensors and consoles come back present, powered, and deaf |
| Research client registration | The server link is a plain property, and the registration that sets it scans the grid on map init |

The wires step needed the only upstream visibility change in the whole drydock: that method was private. Signature and body are untouched and the change is marked, so a merge surfaces it.

**Two more engine drifts**, both caught at compile time: the grid-load overload that takes a reader and a target map, and the largest-grid lookup, which takes a bare component rather than an entity. That brings the port's drift count to four, which is close to what this page told us to budget.

> **Superseded.** This block said nothing called store or retrieve yet. Both have since run on the test server and in play tests, and Verification status below carries what that found.

## Verification status

**Measured, on this fork, 2026-08-19 against `feat/triad-drydock-system` @ `0ce709055a`.** The dependency inventory, each entry resolved by symbol search. The presence of both engine serialization entry points and their overload shapes. The engine pin difference and the content of the three custom engine commits. The absence of any caller for the stored-ship delete path.

**Built here and executed, verified 2026-09-09 against `feat/triad-drydock-system` @ `4d9fdcea07`,** superseding the block that said nothing here had run against this fork's content. Every phase, every ordering rule, the three kinds of mutation and the law between them, the abort order including the station re-book, and the tier split are implemented in `Content.Server/_Triad/Drydock/` and exercised by this fork's own suite, including the abort path and its control.

**Answered by contact with this fork's content, and the answer was no.** Both sequences needed changes to survive it, and the play tests are what found them: console locks holding a grid uid as a string, a lathe stored mid-print coming back stuck, atmos devices switched off by an engine startup message, generators returning dark, magnets asleep, gas crossing between a device's ports, and appearance state that no save had ever carried. Each was fixed at its source rather than as a revive step. The general lesson is on [Drydock State Fidelity Design](Drydock-State-Fidelity-Design): the classes of state that break are round-scoped absolute times and state nothing declares at all, and neither class has a detector that the probe can provide, which is why testers found them first. Ship combat damage, named here as the first thing to check, was in fact handled by the typed damage sidecar and was not a source of failures.

**Measured, on this fork, 2026-09-06 @ `c7847936649`.** The two gun findings, each by a round-trip test that reads the failing gate off the entity: the zero fire rate one tick after a shot through the real fire-control path, and the unlinked console with the console raised thirty ticks before its server. The faction, voucher and docking gates, each proven in both directions from the console tier against a harness that docks the ship airlock to airlock. The drydock suite was 57 of 57 across two runs, with one run of the roster sweep failing on a map-atmosphere resolve during map tear-down and passing alone; that flake is unexplained and unrelated to these changes by reading, not by proof.

**Read in full, 2026-08-19 and completed 2026-08-25.** The fidelity system, the reflective capture, and the retrieve path were read line by line on the 19th; the occupant-eject partial, the station-AI partial, the freeze-marker system, and the console tier's client control were read on the 25th, closing the reading debt entirely. Nothing in the reference implementation's storage surface remains unread. Three implementation details from that last pass worth carrying into the port: the occupant eject classifies the whole grid before moving anyone and its landing-spot ladder falls back to the nearest offset rather than ever leaving someone aboard; the AI sanitize deletes with `Del`, never `QueueDel`, because serialize runs later the same tick and a queued brain would still be a grid child when the serializer walks; and the freeze marker's insertion guard is a broadcast subscription on purpose, because the engine raises the attempt event on the crate rather than the marked grid. The client control is a 23-line row (name, size class, id), which confirms the player-facing surface is essentially unbuilt.

**Measured, on this fork, 2026-08-25.** The map-init boundary: the per-entity lifestage restoration read from the engine deserializer at 287, the 305-subscription census from the structural index, and both confirmed Revive gaps established by single-caller proof (the wire layout builder and the device connect path each have exactly the callers named above, cross-checked between the index and the source). Every class-four subscriber is read to a verdict and the indirect tail is searched; the class one-to-three assignments for the remaining subscribers rest on handler names and known component homes, which is adequate because those classes are harmless by construction whether or not the handler re-fires.

## Open questions

1. Answered by doing the port, and the pin has since moved again to `289.0.2`. The drift that mattered was never a compile error: a ported oracle can run green while measuring nothing, so every one needs a control it must trip.
2. Answered: yes. It needed a fourth carrier for appearance, which is not a typed sidecar for one component but a whole class of state nothing declares. See [Drydock State Fidelity Design](Drydock-State-Fidelity-Design).
3. Answered 2026-09-08, and the world-wide scans were not the cost. The dominant cost was the fidelity probe rebuilding its field list per component per entity, which memoizing took from 2,994 ms to 857 ms on a capital hull. `DrydockPhaseTimer` now attributes a store or retrieve to a phase instead of guessing, so the next answer to this question is a measurement rather than an argument.
4. Answered 2026-08-25: one-ship-per-card is inherited at launch. The row state owns duplication prevention, so the rule is capacity and UX only; it gets revisited when the transfer terminal ships.
5. Answered since first writing, fully: all four class-four suspects are resolved in the map-init boundary section, and the indirect tail (systems polling lifestage rather than subscribing) was searched structurally and found clean. Nothing on the map-init boundary remains unread.

## Upstream surface

The dependency inventory above is read-only: the drydock calls these systems and does not modify them. The console tier is the exception and is listed on [Drydock System Design](Drydock-System-Design), because store and retrieve messages have to join a Frontier component's message set.

## Related pages

- [Drydock System Design](Drydock-System-Design), the hub
- [Drydock Durability Design](Drydock-Durability-Design), what a stored ship is guaranteed and where that guarantee stops
- [Drydock State Fidelity Design](Drydock-State-Fidelity-Design), the capture and strip layer
- [Ship Save Retirement Design](Ship-Save-Retirement-Design), the order the current system comes out in
