**Status:** published
**Verified:** 2026-08-19 against `feat/triad-drydock-system` @ `0ce709055a` for this fork's side; the mechanisms are read from the reference implementation, see Verification status
**Scope:** what a stored ship is guaranteed, how the system behaves when something goes wrong, and the gaps that need closing before release. The ordered phases are on [Drydock Store and Retrieve Design](Drydock-Store-and-Retrieve-Design). Server backups, database administration and hosting are out of scope.

A ship is somebody's creation and they take it personally. Once this ships we are making a promise we cannot walk back, so this page states exactly what the promise is, what backs it, and where it currently stops short.

> **Read this page for direction.** Nothing here runs in this fork yet. It describes the guarantees the design provides and the ones it does not yet provide.

## The promise, in one line

A ship you store comes back as you left it, or it stays stored and you are told why. What must never happen is a ship that goes in and cannot come out, and never silently.

## What already backs that promise

Seven mechanisms, all present in the implementation being ported.

| Guarantee | Mechanism |
|---|---|
| A bad blob is never filed | before anything is written, the fresh blob is reloaded onto an inert scratch map and diffed against the live grid. A mismatch aborts the store |
| A refused store leaves the ship usable | reversible preparation is undone from an in-memory snapshot; irreversible steps are deliberately ordered after it |
| A failed retrieve never destroys the ship | the retrieve path holds no delete of any kind. Every failure exit leaves the record and its blobs intact |
| Corruption is survivable | retrieve walks revisions newest to oldest; a missing, undecompressable or checksum-failing blob falls through to the previous one, and the fallback is logged |
| Revision pruning cannot tear | keep-last-N pruning shares a single transaction with the index upsert and the blob insert |
| A crash mid-retrieve cannot duplicate a ship | a throw scraps the half-loaded grid and rethrows, closing the window the active-ship registry exists to guard |
| Total verification failure is safe | when no revision passes, retrieve logs, refuses, and the ship stays stored |

The scratch map used by the validation diff never map-initializes and never ticks, so it cannot interact with the live simulation. The diff is two-tier: a whole-grid entity count guard for drops and duplicates, then a per-prototype multiset comparison of direct grid children, which also catches a serializer bug that swaps one kind of entity for another while preserving the total. It is deliberately not a field-level diff.

> **Note:** the validation backstop and the revision ladder are load-bearing for each other. The ladder's depth is finite, so the backstop is what stops bad revisions being written often enough to push a good one out.

## Where the promise currently stops

Three gaps. None is a design flaw; each is a half that was designed and left unbuilt, which is a far better position than one nobody considered.

### Drift is detected and never acted on

Every stored ship carries two columns describing the world it was written in: a fingerprint hashing the sorted set of prototype ids the blob references, and the map format version. The code that computes them calls the fingerprint "the drift key, a changed set means re-bake territory."

Both are computed at store, persisted, indexed, and read back into the record at fetch. **Nothing compares them to anything.**

That matters more than it looks, because of how it interacts with the ladder. Fallback triggers on a missing blob, a failed decompress, or a checksum mismatch. A blob that **passes checksum and then fails to load** refuses immediately without trying an older revision. That is the right call in isolation: a checksum-valid blob that will not load means the world changed rather than the bytes rotting, and older revisions would fail identically.

The consequence is that **content drift is the one failure the ladder cannot absorb, and it is the failure nothing warns about**. Remove a prototype, or bump the map format, and a stored ship becomes unretrievable with a log line and no prior signal to its owner. A fork that renames and removes prototypes as a matter of course will hit this, and the removal of a prototype orphaning saved ships is already a known hazard here.

### There is no way to remove a stored ship

A delete exists in the database layer and **has no caller anywhere in the repository**. No admin command, no player action, nothing.

That means no way to clear a record that is corrupt past the ladder's reach, no way to act on a request to remove someone's data, and no bound on how many rows an owner accumulates. For a system holding things people care about, "an administrator cannot help you" turns a recoverable incident into a support problem.

### The safety net is three deep and nothing can be pinned

Retention defaults to keeping the last three revisions, pruned at store. Three consecutive stores therefore reclaim the last known-good blob. There is no way to mark a revision protected, and no record of which revisions have ever been proven to load.

## What to add before release

Ranked by how much regret each one prevents.

1. **Act on the drift key at store, not at retrieve.** Compare the fingerprint against the current prototype set when the ship is stored and warn the owner then, while the ship is still in front of them and re-storing costs nothing. Checking only at retrieve tells somebody their ship is gone at precisely the moment they wanted it back.
2. **Give retrieve a drift policy**, even a blunt one. At minimum distinguish "this blob references prototypes that no longer exist" from a generic load failure, in the log and in what the player is told, so support can tell a bug from a content change.
3. **Wire the delete to an admin command** with an audit line. Small, and it is the difference between an incident and a shrug.
4. **Pin the newest revision that has completed a successful retrieve**, so pruning can never reclaim a blob we have proven loads.

## Decisions

**Locked.**

| Decision | Why |
|---|---|
| Retrieve never deletes | a failed retrieve must never be able to cost somebody their ship |
| Validation runs before anything is filed | a refusal is cheap, a bad revision is not |
| Blob integrity is checked per revision, over the uncompressed document | distinguishes a storage fault from a serializer fault |
| Pruning shares a transaction with the write | a torn prune could otherwise delete the old blob without landing the new one |

**Open.**

| Decision | What it blocks |
|---|---|
| What retrieve does on detected drift: refuse, warn and load anyway, or attempt a re-bake | the drift policy above, and what players are told |
| Whether the drift warning at store is advisory or blocks the store | a blocking check protects the ship; an advisory one respects the player's time |
| Retention depth, and whether a proven-good revision is exempt from pruning | how deep the safety net is |
| Who may delete a stored ship, and whether the owner may | the admin surface, and the data-removal story |

## Verification status

**Measured, on this fork, 2026-08-19 against `feat/triad-drydock-system` @ `0ce709055a`.** That the delete path has no caller anywhere in the reference implementation's repository, and that the drift columns are written and read back but never compared, both established by full-repository search rather than by reading a single file.

**Read from the reference implementation, not present in this fork.** Every mechanism in the guarantees table, the ladder's exact fallback conditions, the two-tier validation diff, and the transaction boundary around pruning.

**Reasoned, not measured.** That three revisions is a thin net. Nobody has measured how often a store produces a revision that later fails to load, and the validation backstop exists specifically to make that rare. The concern is the interaction, not an observed failure rate.

**Open, not examined.** Database growth under revisioning at real player counts, and whether blob size makes retention depth a storage question rather than a safety one.

## Open questions

1. What is the drift policy, and does it differ between an added prototype, a removed one, and a map format bump?
2. Should an owner be told at store time that their ship references content that has since changed?
3. How deep should retention be, and does a proven-good revision become exempt from pruning?
4. Who can delete a stored ship, and what is written down when they do?
5. What does a player see when every revision fails verification? Today it is a refusal and a server log.

## Related pages

- [Drydock System Design](Drydock-System-Design), the hub
- [Drydock Store and Retrieve Design](Drydock-Store-and-Retrieve-Design), the ordered phases these guarantees sit inside
- [Drydock State Fidelity Design](Drydock-State-Fidelity-Design), what is preserved and what is deliberately dropped
