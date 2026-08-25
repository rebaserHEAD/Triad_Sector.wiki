**Status:** committed
**Verified:** 2026-08-03 against `upstream/main` and the upstream PR history. Branch and PR facts below were verified, not copied from notes.
**Scope:** work that was designed, measured, or partly built, then stopped. Active work lives in fork issues, not here.

Work that was designed, measured, or partly built, then parked. Nothing here is abandoned on purpose. It is parked because attention moved elsewhere, and each entry is written so someone can pick it up cold.

## How to read this

Every entry answers the same four questions: what it is, why it mattered, what already exists, and what is left. Where real code exists, the branch name and its drift from `main` are given, because most of these branches need a rebase before anything else.

**Note:** Triad's PRs live on the upstream repo `Triad-Sector/Triad_Sector`, not on the personal fork. Branch pushes go to the fork. A branch that looks "ahead of main" is often just squash-merged, so check for a merged PR before assuming work is unshipped.

**Tracked elsewhere, deliberately not duplicated here:** autopilot follow-ups are fork issue #4, the wild Tesla energy economy is fork issue #3 with PR #437 open, and active worldgen work is fork issues #12, #18, #21, and #22.

## Summary

Rows are in page order.

| Project | Code exists | Drift from main | Next step |
|---|---|---|---|
| Console radar performance | No | n/a | Capture a profiling baseline |
| NPC and tiered HTN AI rewrite | No | n/a | Finish the three remaining Phase 0 fixes |
| Engine physics modernization | Possibly lost | n/a | Find `physics/p4-broadphase-v3` on another machine |
| SuitSensorSystem cost | No | n/a | Cache the per-grid matrix inverse |
| Radiator overhaul | `feat/radiator-overhaul` | 56 behind | Visual check, then draft the PR |
| ShitMed Classic tier 1 | `feat/shitmed-classic-tier1` | 589 behind | Rebase, then the three deferred items |
| Server exception sweep round 2 | `fix/server-exception-sweep` | 568 behind | Diagnose why it was reverted |
| Melee and ore silo deleted-entity guards | No | n/a | Two small patches, already diagnosed |
| Previous-round clock audit | No | n/a | Census timestamp DataFields lacking the offset serializer |

## Console radar performance

Opening the shuttle nav console or the FireControl gunnery console causes a client hitch of hundreds of milliseconds and a sustained FPS drain while the console stays open.

**Why it matters.** Four suspects were identified by static analysis: a grid-outline edge merge that rebuilds wholesale on any tile change (so every wall destroyed in combat triggers a full rebuild), a blip overlay drawn once per visible grid instead of once total, per-frame allocation churn in the IFF loop, and a server-side sweep of every dock in the sector on each console refresh.

**What exists.** A 13-task plan across three phases, plus a blast-radius audit from 2026-06-11. The audit was re-verified on 2026-08-03 and still holds: `SetUiState` dedupes by reference equality so any cache must be copy-on-invalidate, `MapChunk.LastTileModifiedTick` is available as a chunk-level cache key, `BaseShuttleControl.GridData` has no external readers so it can move behind a shared system, and `DetectionRangeMultiplierComponent` is unnetworked with plain field-initializer defaults. All seven files the plan proposes modifying still exist at their recorded paths.

**What is left.** Everything. No branch was created and no code was written.

**Start here.** Capture a profiling baseline first. The four-cause ranking is unverified static analysis, and the plan itself says to measure before committing to the ordering.

## NPC and tiered HTN AI rewrite

A clean-sheet rewrite of the content-side HTN AI, replacing the inherited string-keyed boxed-blackboard planner, plus a tiered Director, Commander, Squad, and Agent orchestration layer for sector PvE.

The full design is already on this wiki: [NPC and Drone AI Rewrite Design](NPC-and-Drone-AI-Rewrite-Design).

**What exists.** Design only. `Content.Server/_Triad/AI/` does not exist. However, three of the six Phase 0 "no regrets" fixes shipped independently and the design doc does not reflect that:

- HTN planning-job exceptions are now contained to the failing NPC (`c816e2a8a8`)
- The HTN blackboard `Owner` is set on `ComponentStartup` (`40a7241884`)
- Ship NPC targeting is faction-aware through `NpcFactionSystem.GetNearbyHostiles` (`a2156632d4`)

**What is left.** The three remaining Phase 0 items: the AllBad keep-moving fix, hoisting the player enumeration out of the sleep loop, and the upstream Inventory/FreeHands copy-paste fix in `NPCBlackboard`. Phases 1 and 2 are untouched.

**Start here.** The remaining Phase 0 fixes are small and independent of the rewrite. They are worth landing on their own merit whether or not the larger design is ever revived.

**Note:** this entry is stale as of 2026-08-09. The clean-sheet core was adopted as the agreed direction and its design page moved from `parked` to `published`, with mob archetypes now in scope alongside ships. Nothing new is built on the inherited planner. The separate question of what happens to inherited steering and pathfinding is on [NPC Mob Body Design](NPC-Mob-Body-Design). This entry should be folded once Phase 1 starts; until then the three remaining Phase 0 fixes above are still worth landing on their own merit.

## Engine physics modernization

Prod profiling identified `PhysicsSystem` as the single largest tick cost. An engine-side modernization was implemented and measured across several phases on a private RobustToolbox fork, then shelved.

**Why it matters.** This is the durable finding and it outlives the code. SS14's physics tick cost is dominated by per-moving-body ECS write-back, meaning transform `SetLocalPositionRotation` driving a broadphase proxy reinsert, plus broadphase tree churn. It is **not** dominated by constraint solving. That is a structural consequence of SS14 being top-down with no gravity or stacking, ECS-networked, and sparse: a ship is one dynamic body, projectiles are non-solid, interiors are anchored and static, and settled objects sleep. Box2D-v3-style solver optimizations therefore target the wrong half of the frame.

The one measured positive result was a parallel broadphase rebuild, worth roughly 16 percent on distributed-tree loads.

**What was ruled out, with measurements.** This is the most valuable part of the arc, because it stops anyone spending weeks re-deriving it:

- **Persistent islands (phase 2c): no-go.** The island build is only 5 to 15 percent of the physics step, roughly 1 to 4 percent of the tick. Even on a 24-ship ram storm the largest contact island is about 7 bodies, and non-lone bodies (~120/tick) are dwarfed by lone ones (~450/tick). SS14 structurally caps contact-island size: a ship is one dynamic body, projectiles are `hard:false`, interiors are anchored, and settled things sleep.
- **Graph coloring and an SoA/SIMD solver (phase 3): no-go, and it takes the whole solver-side modernization with it.** No realistic SS14 load spends more than about 3 percent of the tick in the constraint solver. A packed crowd of 1500 mobs produces roughly 0 to 1 contacts per tick because mob-mob collision does not feed the solver at all. Only artificial constructs (a 2000-box pile, a 2922-weld lattice) push it to 30 percent, and the game never generates those.
- **The simple fat-AABB skip: break-even.** The v3 tree's `InsertLeaf` is already cheap enough that avoiding a reinsert saves about what the skip check costs.

The decomposition that explains all of it: the solve bucket is 86 to 97 percent **write-back**, and that write-back is 98 percent the transform move itself, which fires the broadphase proxy reinsert synchronously.

**The one measured win.** Phase 4, a lean v3 move path behind a `BroadphaseV3Move` cvar (default off), measured **15 to 16 percent** on distributed-tree loads (2048 movers across 32 maps, stable across repetitions). Single-grid loads are break-even, because one tree cannot parallelize. The win is specifically the parallel per-step rebuild across independent trees, not `EnlargeProxy` versus reinsert.

**Warning: that work appears to be lost.** The memory records branch `physics/p4-broadphase-v3` as local-only and never pushed, with three commits: `e646ba3fd` (a real `Box2.EnlargeAabb` top-axis bug fix), `03720fe12` (the move path), and `6089a4454` (the parallel rebuild). As of 2026-08-03 none of those SHAs resolve in the pinned submodule, on `rebaserHEAD/RobustToolbox`, or on `Space-Wizards-Federation/RobustToolbox`. If they still exist, they are on whichever machine authored them. **Check that machine before assuming this needs redoing.**

**What is left.** Recover the branch if it survives anywhere. Then answer the one open question: prod's move-churn has to be spread across many grid trees for the parallel rebuild to pay, and a concentrated firefight on a single station grid would see nothing. That needs a prod-faithful grid-distributed rig or a canary.

**Start here.** Find out whether `physics/p4-broadphase-v3` survives on the other machine. Everything else on this entry is conditional on that answer, and re-deriving the work costs weeks.

**Note:** the `Box2.EnlargeAabb` top-axis fix is worth salvaging on its own merit regardless of the perf work. It is a genuine maths bug, its only caller is the currently-dead `EnlargeProxy` path, so the fix is behavior-neutral today but wrong-in-waiting for anyone who wires that path up later.

The content-side fixes from the same investigation did ship: the narrowed `HighPressureDelta` tile lookup (measured 20.86 ms to 2.21 ms on the broadphase walk, about 9.5x), the `IsWeightless` guard, and the ship-steering throttle.

**Durable lesson worth carrying.** Two content candidates were killed by benchmarking before they could regress prod: merging two `GetEntitiesInRange` calls in NPC steering measured **2x slower**, because the broadphase traversal was never the cost, iterating a static-dense result set was. Narrowing lookup *flags* wins because it shrinks both the trees walked and the result set. Merely sharing or deduplicating a query while still touching the same entities is neutral to negative.

## SuitSensorSystem cost

The number two system cost in prod at 0.082 s/s, fully root-caused and still unfixed as of 2026-08-03.

**Why it matters.** PR #98 flipped `SuitSensorComponent` defaults, setting `RandomMode` false and `Mode` to `SensorCords`. `SensorCords` is the heaviest path in `GetSensorState`: a world position lookup, a **matrix inversion** via `GetInvWorldMatrix`, a grid name lookup, a salvage-expedition check, and coordinate conversion. That made the most expensive path the default for the entire crew, where it used to be a free early return. Roughly 40 crew times the full cords path every 2 seconds accounts for the cost.

**What exists.** Diagnosis only. Verified on 2026-08-03 that `SuitSensorSystem.cs` on `upstream/main` still calls `GetInvWorldMatrix` per sensor, so no caching was ever added.

**What is left.** Keep the QoL default and optimize the path instead. Cache the grid inverse-world matrix, grid name, and expedition check **per grid per update cycle**, since every crew member on a grid shares one inverse, which collapses N inversions down to the grid count. Then cache the static identity (name, job, icon, departments) on the sensor and recompute only on ID-card or equip change, which removes a `TryFindIdCard` plus a departments list allocation and loc-string loop from every update.

**Start here.** This is Triad-local content, low risk, and it is the second largest system cost on the server. It is arguably better value than anything in the engine arc above.

## Radiator overhaul

Replaces the old delta-P-gated cooling law with temperature-driven, body-as-hub cooling, and adds a seven-bucket thermal glow, a contact-burn hazard, an overheat cvar, and array coupling through body-to-body heat diffusion between linked fins.

**Why it matters.** Under the old law, zero flow meant zero cooling, so players stacked the Goob inline radiator to bypass the atmos skill curve entirely. This was called out as the one skill-eroding divergence from Frontier's atmos design.

Benchmarked results: a 100-snake array takes 1500 K plasma down to 286 K with a visible glow gradient. Equal-pressure-normalized rigs show that pump density buys chamber temperature rather than fin rejection, with gapped pumps giving a 1183 K chamber against 2275 K contiguous, while the radiator return moved only from 368 K to 392 K.

**What exists.** Branch `feat/radiator-overhaul`, currently 56 commits behind main and already carrying a merge from main, so it is in better shape than most entries here. Six of six behavioral tests pass in `Content.IntegrationTests/Tests/_Triad/RadiatorTest.cs`, and 12 of 12 upstream atmos regressions pass. The inline radiator long-walk is deprecated with recipes commented out and an automatic nerf to a static floor.

**What is left.** A glow and connection-sprite check on a live dev client, a contact-burn feel test on a live server, and the PR body. No PR has been opened.

**Start here.** Reset the local checkout to `origin`, then run the glow and connection-sprite check on a dev client. The PR body is the last step, not the first.

**Note:** the local checkout of this branch is 93 commits behind `origin`. Reset to origin before resuming.

## ShitMed Classic tier 1

A one-time harvest of ShitMed Classic surgery and medical features from Goob-Station-MRP, the frozen peak-Classic donor fork.

**Why it matters.** Triad's `autodoc.yml` was a dead placeholder whose own comment described it as existing only to resolve reference errors, even though the craftable circuitboard and lathe recipe already pointed at it. The port makes Autodoc a real machine and upgrades the surgery event contract so systems listening on the user actually receive DoAfter surgery steps and cancellations, which the base contract never exposed.

**What exists.** Branch `feat/shitmed-classic-tier1`, two commits from 2026-06-09, now 589 commits behind main. It rewrites `autodoc.yml` with functional components while keeping Triad's `scanner.rsi` sprite, adds `OmnimedToolAutodoc`, the `AutodocSafetyWireAction` wire layout and the `OperatingTableReceiver` sink port, extends `SurgeryStepEvent` with Step and Complete fields, adds `SurgeryStepFailedEvent`, and extracts a public `TryDoSurgeryStep` out of the BUI. Vascular, BodyCapacity, HeartAttack, and OrganStatus scaffolding came along inert.

**Start here.** Rebase onto `main` before judging anything else. At 589 commits of drift, no assessment of what still applies is trustworthy until the branch compiles against current code.

**What is left.** A rebase first, given the drift. Then three explicitly deferred items: wiring body depth by merging the inert scaffolding into Triad's diverged organ prototypes (flagged as large, risky, and needing playtest), attaching the QoL components (`SurgeryIgnoreClothing`, `NoScream`, `GloveJacket`) to real tool and clothing prototypes, and the remaining integration work before it is PR-able.

## Server exception sweep round 2

Follow-on log-error triage after the round 1 crash rollup, covering melee invalid-user log spam, DeviceLink `InvokePort` spam, a Radiation `KeyNotFoundException`, and a stuck-FTL state warning.

**Why it matters.** Round 1 shipped as PR #203 and cut error volume from roughly 5 million per day to about 15 thousand, a 99.7 percent reduction verified 21 hours after deploy. Round 2 chased the next tier of offenders once the two dominant sources were gone. Every finding here surfaced through Loki frequency ranking rather than sampled log windows, so they are invisible to ordinary log reading.

**What exists.** Round 2 landed as PR #220 on 2026-06-14 and was reverted the same day by PR #223, with the stated reason being that it needed more testing and was causing problems. The fixes still live on `fix/server-exception-sweep`, now 568 commits behind main.

**What is left.** Work out what actually regressed, since the revert gives no specifics, then re-test and re-land. Separately, the EmbeddedContainer deserializer fix for dangling refs from embedded projectiles in ship saves was never started.

**Start here.** Work out what PR #223 was actually reverting. Nothing else on this entry is safe to act on until that is known, and the revert gives no specifics.

**Note:** this is the only entry here that was merged and then pulled. Treat the branch as suspect until the regression is understood.

## Melee and ore silo deleted-entity guards

Two small, fully diagnosed patches left over from the 2026-06-19 live triage. Both are the same root-cause pattern: resolving state on an entity that was deleted earlier in the same call.

**Why it matters.** The melee case was measured as the single largest recurring lag driver in prod, confirmed one-to-one against melee-hit volume in the admin database during a real player's mining-drill rampage. It resolves a StackTrace-heavy Transform and MetaData chain on an entity killed in the same call.

**What exists.** Diagnosis only, down to file and line. The third bug from that triage, expedition ships being deleted mid-FTL-cooldown, shipped as PR #236.

**What is left.**

- Filter `targets` for `!Deleted` before `DoDamageEffect` and `Transform(targets[0])` at both the light-attack site (`SharedMeleeWeaponSystem.cs`, around line 577) and the heavy-attack site (around line 746). The light-attack path already guards on entry but not at the post-damage effect call.
- Add `if (!Exists(client)) continue;` plus pruning to the client-iteration loop in `OreSiloSystem.cs` (around line 68), and harden `OnClientShutdown`.

**Start here.** These are the cheapest wins on this page. Both are small, scoped, already diagnosed, and no branch claims them.

## Previous-round clock audit

A recurring bug class the maintainer reports biting repeatedly in recent PRs: state that stores an absolute timestamp (`TimeSpan` against the game clock, or a `GameTick`) survives a round boundary or a grid save, and comes back carrying the previous round's clock. Timers that never fire, cooldowns that last hours, "just happened" state that reads as ancient.

**Why it matters.** The engine already owns the fix for the serialization half: fields marked with the time-offset serializer are corrected at load. The class exists because marking the field is opt-in and forgetting it is silent. The drydock design work (2026-08-25) named it as a fifth dimension of the map-init boundary and handles its own narrow slice by re-deriving the ownership timestamp at retrieve, but the class is fork-wide and predates the drydock: any grid save, round-persistent record, or cross-round component hits it.

**What exists.** The class is named, with mechanism, on [Drydock Store and Retrieve Design](Drydock-Store-and-Retrieve-Design) (the map-init boundary section). The methodology for closing it exists as a worked example: the drydock serializability audit test (`Content.IntegrationTests/Tests/_Triad/Drydock/DrydockSerializabilityAuditTest.cs`) walks every registered component's DataFields against a predicate and reports the gap set; the same walk with a "timestamp-typed field lacking the offset serializer" predicate is this audit. The structural index answers the static half in one query per type.

**What is left.** Everything. No census has been taken, so the size of the gap set is unknown, and the reported PR incidents were not catalogued as they happened.

**Start here.** Take the census: every `[DataField]` of type `TimeSpan` or `GameTick` not carrying `TimeOffsetSerializer`, filtered to components that can ride a grid save or survive a round. Classify each as mark-the-field, re-derive-on-load, or genuinely-absolute (wall-clock records are fine). The audit-test shape makes it a permanent gate rather than a one-off sweep. Deliberately out of scope for the drydock branch.
