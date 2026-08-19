**Status:** published
**Verified:** 2026-08-19 against `feat/triad-drydock-system` @ `3c19023442` for this fork's side; the sequences themselves are read from the reference implementation, see Verification status
**Scope:** the ordered store and retrieve paths, every gate, and the abort behaviour of each. The storage schema is on [Drydock System Design](Drydock-System-Design) and the fidelity mechanism is on [Drydock State Fidelity Design](Drydock-State-Fidelity-Design). The console and player-facing surface is not designed yet and is out of scope.

Both directions are long ordered sequences where the order is the design. This page walks each one in the order the code runs it, and calls out the steps whose placement is load-bearing rather than incidental.

> **Read this page for direction.** [Ship Save System Pipeline](Ship-Save-System-Pipeline) is the equivalent walk for the system that runs today.

## Why the order matters more than the steps

Three constraints fix most of the sequence, and every one of them was learned by something going wrong.

**Gates that do not mutate come before gates that do.** A refused store must leave the ship exactly as it found it. Checking for hazards before moving occupants means a hazard refusal never relocates anybody.

**Anything that mutates live state before serialization needs a matching abort path.** The fidelity capture clears live fields, the strip list cuts components, and station membership is torn down. If serialization then fails, all of it has to go back, from an in-memory snapshot rather than from the blob that just failed to write.

**An `await` is a window.** The database write yields the game thread, and the world keeps running underneath it. Anything checked before that await has to be re-checked after it, which is why organics are gated twice.

## The store path

```mermaid
flowchart TD
    A[Hazard gate] --> B[Eject loose occupants]
    B --> C[Stamp identity on deed]
    C --> D[Reserve in active registry]
    D --> E[Inject sidecars: gas, damage]
    E --> F[Capture vessel prototype]
    F --> G[Cut strip list]
    G --> H[Fidelity capture or strip]
    H --> I[Sanitize station AI cores]
    I --> J[Undock and scrub FTL]
    J --> K[Mark store in progress]
    K --> L[Serialize in memory]
    L --> M[Validation backstop]
    M --> N[Checksum, then compress]
    N --> O[Write revision, recheck organics]
    O --> P[Despawn grid]
    L -.failure.-> Z[Restore everything, grid intact]
    M -.mismatch.-> Z
```

| Step | What it does | Why here |
|---|---|---|
| Hazard gate | refuses on armed nuke, active countdown, singularity aboard | mutates nothing, so a refusal is free |
| Occupant eject | moves every living mob off, loose or caged | after the free gate, before anything expensive |
| Identity stamp | writes the ship id onto the grid-side deed | before serialize, so the id rides inside the blob |
| Registry reservation | claims the ship id synchronously | at the synchronous gate, before any await opens a race |
| Gas and damage sidecars | copy live state onto per-entity components | before serialize, so they are inside the document |
| Vessel prototype capture | reads the vessel id from the grid's station membership | before station membership is torn down |
| Strip list | cuts derived and transient components, held as deep copies | copies, not references, so the abort path can put them back |
| Fidelity capture | captures or strips every unserializable populated field | last of the content passes, immediately before serialize |
| Station AI sanitization | deletes unoccupied AI cores immediately, leaves occupied ones | an occupied core holds a player's mind |
| Undock and FTL scrub | detaches docks, removes transient FTL state | a stored ship must be self-contained and not mid-jump |
| In-progress marker | flags the grid | blocks insertion while the synchronous serialize runs |
| Serialize | in memory, ignoring external and null-space references | a ship blob must be self-contained |
| Validation backstop | reloads the fresh blob and diffs it against the live grid | before anything is filed, so a mismatch costs nothing |
| Checksum then compress | SHA-256 over the uncompressed document, then zstd | the checksum must describe the document, not its packaging |
| Commit | writes the revision, re-checks organics | the await above yielded; someone may have walked aboard |

Three details on that table are worth stating in full.

**The identity stamp goes on before serialization deliberately.** The ship id ends up inside the blob as well as in the index row, so a retrieved ship knows its own identity without the database having to tell it.

**The validation backstop is a two-tier diff.** The cheap tier is a whole-entity drop or duplicate guard by child prototype counts. The deeper tier is a per-entity comparison. Both run before any revision is filed, and either one failing aborts the store with the live grid untouched.

**Station AI cores are deleted immediately rather than queued.** Serialization runs synchronously later in the same tick, so a queued deletion would still be present in the document.

> **Important:** the abort path is not an afterthought here, it is most of the complexity. Restoring the strip list also has to re-book station membership, because cutting the membership component fires a shutdown handler that removes the grid from its station's grid set, and putting the component back is what restores the reference.

## The retrieve path

| Step | What it does | Why here |
|---|---|---|
| Station validation | checks the requesting station is real | before the registry gate and before any await |
| Registry gate | refuses if this ship id is already live in the world | the anti-duplication rule; a sentinel value marks an in-flight reservation |
| Reservation | claims the id synchronously in the same block as the gate | gate and claim must not be separated by an await |
| Fetch and verify | pulls the index row and the blob, checks the checksum | distinguishes a storage fault from a serializer fault |
| Load grid | materializes the blob | a blob with no shuttle component can neither dock nor fly, and is refused |
| Rehydration | applies captured state, then damage, then the repair baseline | ordered: general state before the typed sidecars that depend on it |
| Transient scrubs | removes stale FTL and in-progress markers | for blobs written before those store-side strips existed |
| Charged machine re-fire | re-triggers activation for things like gravity generators | fields come back already full, so the charge loop never sees an edge |
| NPC re-wake | wakes HTN brains | their wake is gated on map init, which a loaded grid does not re-fire |
| Identity rebind | deed first, then station and shuttle record | the deed is what the rest keys off |
| Presentation | places the ship at the requesting station | last, so a failure before this point never leaves a grid on the map |
| Reservation overwrite | replaces the sentinel with the real grid id | success only |

The recurring theme in the second half of that list is **derived state that no longer derives**. A loaded grid does not re-fire map initialization, so anything whose setup hangs off map init has to be re-run by hand: NPC brains, charged machines, the repair baseline. Each one is a separate explicit pass, and each is a place a future feature will need to add itself.

> **Note:** the failure path releases the reservation on every exit, and a success replaces it rather than releasing it. Getting that backwards leaks a ship id that can never be retrieved again.

## What the port lands on

The implementation binds to a specific set of this fork's systems. All but one are present here, which is the useful result of checking.

| Dependency | Origin | Present in this fork |
|---|---|---|
| Shuttle records | Frontier | yes |
| Sector services | Frontier | yes |
| Extra station information | Frontier | yes |
| Market data | Frontier | yes |
| Shipyard system | Frontier | yes |
| Ship repair data | Monolith | yes |
| Vending machine inventory entry, lathe recipe batch | Wizards' Den | yes |
| Station AI, nuke, singularity, HTN, node container | Wizards' Den | yes |
| Ship size classification | the reference implementation | yes, ported 2026-08-19 |

**Ship size classification was the one gap and it is now closed.** It is an enum of six hull classes plus one system that classifies a grid by its filled tile count against five inclusive breakpoints: Cutter to 96 tiles, Corvette to 192, Frigate to 384, Cruiser to 768, Capital to 1536, and SuperCapital above that. The drydock uses exactly one call from it, to populate the size class column on the index row. It lives at `Content.Shared/_Triad/ShipSize/`, and its 13 breakpoint cases pass.

## Engine drift

The reference implementation was written against engine `278.0.0`. This fork is pinned to `287.0.0`, nine major versions ahead, so the port is not a straight copy and API drift should be assumed until each call is checked.

Two checks have been run and both came back clean.

**The engine it was written against is a fork, and its divergence is irrelevant here.** That engine sits three commits past its own tag, and all three are physics performance work: box2d-v3 parallelism, constraint solver graph colouring, and broadphase decomposition. None of it touches serialization, maps, or entities, so nothing the drydock depends on lives in a custom engine we cannot reproduce.

**The serialization surface the drydock leans on hardest exists in our engine.** Both save and load entry points are present at `287.0.0`, including the reader and writer overloads that make the in-memory path possible without a temporary file, and both options structs are present.

That is not a clearance for the whole port, only for its riskiest single dependency. The remaining drift surface is every other engine call in roughly 2,500 lines, and the honest expectation is that some of it moved.

**Drift is not hypothetical, and the first ported file hit it.** Ship size classification came across with its integration test, which reached for a map manager property on the server test instance and for map and grid creation on the map manager itself. None of the three exist at `287.0.0`: the property is gone, and both creation calls now live on the shared map system. That is a two-line fix on a 67-line port, which is the encouraging reading, but it is also the first file out of the gate. Budget for this on every file rather than treating it as a surprise.

## Verification status

**Measured, on this fork, 2026-08-19 against `feat/triad-drydock-system` @ `3c19023442`.** The dependency inventory above, each entry resolved by symbol search against this tree. The absence of ship size classification, with three passing controls in the same batch. The presence of both engine serialization entry points and their overload shapes. The engine pin difference and the content of the three custom engine commits.

**Read from the reference implementation, not present in this fork.** Both sequences and every ordering rationale on this page. These were read from source and its comments rather than observed running, so they describe intent faithfully and behaviour only as far as the code matches its own comments. Nothing here has been executed against this fork's content.

**Not verified.** Whether the two sequences survive contact with this fork's content unchanged. Monolith-derived content that this fork carries and the reference implementation does not is the obvious risk, and ship combat damage state is the specific thing to check first, since damage already needs a typed sidecar to survive at all.

**Open.** Everything past the serialization entry points on the engine drift question.

## Open questions

1. Which engine calls outside the serialization entry points moved between `278.0.0` and `287.0.0`?
2. Does this fork carry content whose state needs a typed sidecar that the reference implementation never needed?
3. The store path runs several world-wide entity scans; what does that cost on a populated sector, and does it need amortizing before it ships?
4. Should ship size classification land as its own small subsystem, or fold into the drydock as an implementation detail?

## Upstream surface

Nothing on this page adds upstream surface beyond what [Drydock System Design](Drydock-System-Design) already lists. The dependency inventory is read-only: the drydock calls these systems, and does not modify them.

## Related pages

- [Drydock System Design](Drydock-System-Design), the hub
- [Drydock State Fidelity Design](Drydock-State-Fidelity-Design), the capture and strip layer
- [Ship Save Retirement Design](Ship-Save-Retirement-Design), the order the current system comes out in
