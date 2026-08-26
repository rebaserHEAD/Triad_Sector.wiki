**Status:** published
**Verified:** 2026-08-19 against `feat/triad-drydock-system` @ `3c19023442`
**Scope:** the order in which the ship save system and its tamper protection come out, what has to exist before each piece can go, and what was deliberately left in place for now. What replaces them is on [Drydock System Design](Drydock-System-Design). The economics of ship purchase and sale are out of scope.

Removing the ship save system is not one change, it is a sequence with a hard ordering constraint in the middle: tamper protection cannot be removed until every ship saved under the old system has either been imported or written off. This page is the order, and the reasoning for the parts of it that are not obvious.

> **Read this page for direction.** [Ship Save System](Ship-Save-System) describes the system that runs today and stays accurate until this retirement completes.

## The whole idea

Bring the drydock up alongside the current system without wiring it to anything, migrate what needs migrating, then take the old system out in one pass at the end. Nothing lands on `main` until the whole thing is ready, so the intermediate states never have to be shippable, only buildable.

## Why it is phased rather than a single change

The two systems overlap on exactly one resource, the shipyard console, and on nothing else. That makes it possible to build the replacement to completion before touching the incumbent, which is worth doing because the incumbent is load-bearing in production. A ship a player saved is a ship they expect back.

The ordering constraint that actually forces the shape is narrower than the whole system: verifying an existing saved ship requires the tamper key store, because the server signed it with a key only that store holds. So the import path and the tamper retirement are coupled, and everything else is free to move independently.

## The phases

| Phase | What | State |
|---|---|---|
| 0 | Remove inert configuration and dead surface | done |
| 1 | Land the drydock systems and their tests, gated off, console not wired | in progress |
| 2 | Database migration for this fork's schema, both providers together | folded into phase 1, see below |
| 3 | Wire the console: store and retrieve alongside the existing save and load | |
| 4 | Import bridge: read a legacy saved ship, file it as a drydock record | |
| 5 | Remove the purge, the sanitizer, the tamper apparatus, and the tamper tables | |

Phase 0 is complete. It removed thirteen configuration variables that no code read and no server preset set, across four files. The full census, including the two independent verification methods and their controls, is on the branch commit rather than restated here.

**Phase 2 turned out not to be separable, and that is settled** (2026-08-26). The EF context runs `Migrate()` at server startup and refuses to boot with pending model changes, so the moment the entity classes existed, every integration test failed on a server that would not start. There is no buildable state in which the model exists and its migration does not. Model and migration land in the same commit, both providers and both snapshots together, which is the rule this fork already follows for any other schema change.

The persistence half of phase 1 landed on 2026-08-26: four tables, both providers, verified by scripting the model per provider rather than by trusting the compiler. The systems half is next.

> **Note:** the six phases are the plumbing, not the finish line. The console and player-facing surface for the drydock is not designed yet, and is expected to be a substantial share of the remaining work.

## What comes out, and what has to exist first

**The purge and the sanitizer** can go as soon as nothing calls the save path. They are the two hand-curated filter layers, and the drydock's fidelity layer replaces the job both were doing.

**The import bridge** (phase 4) carries two requirements settled 2026-08-25 by the golden-corpus plan on [Drydock Durability Design](Drydock-Durability-Design). Signature verification is a **separable policy step**, not part of parsing: development has no production keys, and building fixtures from donated saves needs to read a file without verifying it. And the bridge takes an **anonymize option** that strips deed owner, character names and, if wanted, the ship name on the way in, so a donated save becomes a committable fixture without hand editing.

**The tamper apparatus** cannot go until phase 4 has read the last legacy save. It is the signing envelope, the key store, the permit store, the audit log, the policy service, the admin panel across client and server, and a console command. Three database tables go with it.

**The marker components** are swept last, deliberately. The keep-marker is carried by 544 prototypes and the contraband marker by 469, with inheritance folded in. That is a change touching upstream-inherited YAML across most of the content tree, and it is a merge-conflict generator on every subsequent upstream pull. Leaving it to the end means carrying it for days rather than months.

## Why tamper protection retires rather than being carried forward

Tamper protection answers one question: did the player edit the ship file they are handing back to us. Every part of it follows from the artifact being client-held, which is a property the drydock does not have. A stored ship lives in the server database and is never sent to a client, so there is no artifact to forge, no signature to check, and no permit to grant.

This is worth stating explicitly because the apparatus is good work and removing good work needs a better reason than tidiness. The reason is that its threat model stops existing. Carrying it forward would mean maintaining an RSA signing path, a key store on disk, an audit feed, and an admin panel, all of it guarding a file nobody holds.

**The adjudication pattern outlives the cryptography, and that is now decided.** What retires is the signing: RSA envelopes, the key store, and the checks that decide whether a file was forged. What survives is the shape around it, an administrator in the loop making a judgement call that gets written down, because the drydock needs exactly that for approving a restore of a lost ship. See [Drydock Durability Design](Drydock-Durability-Design).

So the audit trail is rebuilt rather than removed. It has to be re-established against drydock operations instead of salvaged, because it is currently wired to the signature adjudication it outlives, but the requirement for it does not go away. Neither does the admin panel it feeds, in shape if not in code.

## Deliberately left in place

Three things looked like dead surface during the phase 0 census and were held back on inspection. They are recorded here so nobody re-proposes them as an easy sweep.

**The saved-vessel prototype component** has no hand-written references anywhere and is marked obsolete upstream, so by static analysis it is dead. Its stated job was recording a vessel identity on saved ships, and saved ships are files on the production server that cannot be inspected from a development checkout. If any existing save carries the component, deleting the class turns those entries into unknown components at load. It goes in phase 5, after the import bridge has read them.

**The ship saving blacklist component** is not dead at all. It has one live reference gating the console: an entity carrying it cannot save or load, and the console refuses with an unauthorised-deed message. No prototype carries it, so the gate never fires today, which makes it an empty allow-list on a working administrative tool rather than dead code. A first pass misread "two references and no prototype carriage" as dead.

**Two events**, one raised on save and one on ship load, have no subscribers. Both raise sites sit in live code paths and one of the two is a Frontier type, so removing them means editing working code to delete an upstream extension point for no gain. They come out in phase 5 alongside the code that raises them.

## The upstream coupling that breaks the build

One piece of this is a compile-time dependency in a file this fork does not own. `Content.Server/Light/Components/PoweredLightComponent.cs`, a Wizards' Den file, carries a Triad-added access attribute naming the save system's type, so that the purge can reach powered light contents. Deleting the save system without editing that file is a build error, and editing it is another divergence in an upstream file.

It is called out here because it is the one part of the retirement that cannot be discovered by looking at the ship save code. Nothing in the save system points at it; the reference points inward, from a file nobody would think to check.

## Decisions

**Locked.**

| Decision | Why |
|---|---|
| The drydock is built to completion before the incumbent is touched | The incumbent holds ships players expect back |
| Everything lands as one pull request at the end | Intermediate states need to build, not to ship |
| Tamper retires after the import bridge, never before | Verifying a legacy save needs the key store |
| The marker sweep is last | It is a content-wide YAML change and a merge-conflict generator |
| Phase 0 removals comment out upstream declarations rather than deleting them | A future merge surfaces a conflict instead of silently reintroducing dead configuration |
| The admin-in-the-loop adjudication pattern is kept, only the cryptography retires | The drydock needs an administrator approving a restore and a record of that decision, which is the same workflow shape tamper protection runs today |

**Open.**

| Decision | What it blocks |
|---|---|
| What the drydock's own audit records | The table starts clean (decided 2026-08-25); which events and columns it carries is settled at implementation |

Two earlier open decisions closed 2026-08-25. **The drydock audit trail starts clean**: a new table shaped around drydock events (restores, transfers, deletions, adjudications), because the tamper tables model a signature verdict and retire in phase 5. And **legacy saved ships survive the cutover.** Phase 4 is a real feature, phases 4 and 5 stay separate, and the tamper key store lives until the bridge has read the last legacy save, exactly as the ordering constraint above already required. The "what are players told if saves are written off" question dissolves with it.

## Rejected

**Shipping phase 0 as its own pull request.** It is genuinely independent and provably safe, which is the argument for shipping it early. Rejected because the whole change lands as one pull request, and splitting one phase out means either a second branch to keep in sync or a merge that drags the rest of the line with it.

**Running both systems in parallel indefinitely with a switch.** Rejected because two systems that each decide what persists is the failure mode this whole effort exists to remove. A cvar gate during phases 1 to 4 is a build-ordering tool, not a supported configuration, and it goes away in phase 5.

**Removing tamper first, since it is the largest single chunk.** Rejected on the ordering constraint: it holds the only keys that can verify an existing save.

## Verification status

**Measured, on this repo, 2026-08-19 against `feat/triad-drydock-system` @ `3c19023442`.** The thirteen removed configuration variables, each confirmed to have no code read site and no server preset setting it, by two independent tools each checked against a passing live control. The marker carriage figures of 544 and 469, with inheritance folded in, re-measured after re-indexing on this branch. The upstream access attribute in the powered light component. The database migration baseline, 64 migrations on one provider and 63 on the other, with three pre-existing unpaired migrations, none of them ours.

**Reasoned, not measured.** That phase 5 is achievable in one pass once phases 1 to 4 are done. Nobody has yet enumerated every call site the save path has, only the entry points.

**Open, not yet examined.** Whether any legacy saved ship on the production server actually carries the obsolete vessel-prototype component. That question cannot be answered from a development checkout and is what makes the deferral above a judgement call rather than a measurement.

## Open questions

1. Answered 2026-08-25: yes, legacy saves survive; see the closed decision above.
2. Answered 2026-08-25: yes, as a clean drydock-shaped table rather than a reuse of the tamper tables.
3. Do any production saves carry the obsolete vessel-prototype component?
4. Does the empty administrative save-blocking gate survive into the drydock, or retire with the console strip it guards?

## Upstream surface

Phase 5 edits three upstream families. The Frontier shipyard system and its bound user interface lose the save and load message handling. The Wizards' Den powered light component loses a Triad-added access attribute. The shared database project loses three tables, which requires a migration generated for both providers in the same commit, or the snapshot desyncs and the next migration anyone in the fork chain writes is malformed.

Phase 0's removals in upstream files are commented rather than deleted, so a future merge that touches those declarations produces a conflict and a human decision instead of quietly restoring configuration nothing reads.

## Related pages

- [Drydock System Design](Drydock-System-Design), what replaces this
- [Drydock State Fidelity Design](Drydock-State-Fidelity-Design), the layer replacing the two filter layers
- [Ship Save System](Ship-Save-System), the system being retired
