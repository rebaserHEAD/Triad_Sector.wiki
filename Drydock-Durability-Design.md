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

### There are two drift classes, and the fingerprint only sees one

Prototype drift is what the stored fingerprint describes: the set of prototype ids a blob references, against the content that exists at retrieve. The second class is **captured-state drift**: the sidecar state the fidelity layer carries is keyed by C# component and field names, matched by string at restore, and silently skipped on a miss. A refactor that renames a component touches no prototype, moves the fingerprint not at all, and erases that state from every stored ship that carries it. Details and the port-time fixes are on [Drydock State Fidelity Design](Drydock-State-Fidelity-Design); the policy consequence here is that the drift verdict must eventually take both classes as input, not just the prototype set.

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

1. **Compare the drift key at store, and warn the owner then**, while the ship is still in front of them and re-storing costs nothing. Advisory, never blocking. Checking only at retrieve tells somebody their ship is gone at precisely the moment they wanted it back.
2. **Refuse at retrieve on detected drift**, with a reason that distinguishes "this references content that no longer exists" from a generic load failure, in the log and in what the player is told. Re-baking a drifted blob is the aspiration; refusing clearly is the launch behaviour.
3. **Persist a per-revision manifest** from a recursive walk, retained longer than blobs, as the substrate for the administrative diff.
4. **Add a floor rather than a pin**: never prune a ship's only remaining revision, and never prune below two. A pin on "proven to load" promises less than it sounds, because proven-then only implies loadable-now if content has not moved since.

## Decisions

**Locked.**

| Decision | Why |
|---|---|
| Retrieve never deletes | a failed retrieve must never be able to cost somebody their ship |
| Validation runs before anything is filed | a refusal is cheap, a bad revision is not |
| Blob integrity is checked per revision, over the uncompressed document | distinguishes a storage fault from a serializer fault |
| Pruning shares a transaction with the write | a torn prune could otherwise delete the old blob without landing the new one |
| **Retrieve refuses on detected drift** | a refusal with a clear reason beats loading something we know references content that no longer exists. Re-baking a drifted blob is the aspiration, not the launch behaviour |
| **The store-time drift warning is advisory, never blocking** | a blocking store leaves a player unable to put their ship away through no fault of their own. Warn while the ship is still in front of them; refuse later only if it actually cannot be rebuilt |
| **Deletion lands as part of an admin tooling surface**, not a bare command | see below |
| **Whether a ship is lost is a human call, never a programmatic one** | the same shape as the tamper-protection workflow this fork already runs: the system records, an administrator adjudicates, the decision is audited |
| **A row is never returned to retrievable automatically**, including on the death of its grid | when the system cannot tell what happened, the safe answer is to wait for a person rather than hand out a second copy |
| **A restore abandons the previous deed and mints a fresh one against the ship id** | the old deed was abandoned when its grid died; the restore should not have to find it, and losing a card must never cost somebody their ship |

**Open.**

| Decision | What it blocks |
|---|---|
| Blob retention depth, and what the forensic record is separated into | see the retention section below |
| How long a forensic manifest is kept | settled in principle: it belongs to the hull and spans every owner. What remains is the horizon, and whether any player-facing view exists at all |
| Whether players are ever offered a rollback to a previous revision | changes retention from a safety knob into a feature |

## Admin tooling

Deletion is not a standalone command, it is one action inside an administrative surface over ship storage. That surface reads state straight from the database and shows what an administrator needs when a player says something is missing.

The anchor feature is a **diff between two stored revisions**: what was added, removed or changed. That is what turns "my stuff is gone" from an argument into a question with an answer, and it is worth designing the storage around rather than bolting on later.

> **Important:** the diff is what should drive the retention design, not the other way round. See below.

## Restoring a lost ship is a human decision

Whether a ship counts as lost is **not** determined programmatically. A person looks at the situation and makes the call, in the same shape as the tamper-protection workflow this fork already runs: the system records state and evidence, an administrator adjudicates, and the decision is written down.

That choice is what lets the state model stay small.

| State | Meaning | Retrieve? |
|---|---|---|
| `Stored` | sitting in the drydock | yes |
| `CheckedOut` | handed to the world at some point and not stored since | no |

Retrieve moves a row to `CheckedOut`. A successful store moves it back to `Stored` with a new revision. **Nothing moves it back automatically**, including the death of its grid. An administrator moves it back by approving a restore against a chosen revision, and that approval is audited.

The important property is the failure direction. When the system cannot tell what happened, the row stays `CheckedOut`, the ship stays unretrievable, and a human decides. Nothing silently hands a second copy to anybody, and nothing silently writes a ship off.

That has a real cost worth stating: **every legitimate loss becomes an administrative decision.** In a fork where ships are shot at, the volume of those decisions is a live question, and it is a staffing question rather than a technical one.

> **Important:** this state model is also the only thing standing between the design and an item duplication loop. See the landmine below.

## Three things that are not the same thing

Most of the confusion in this area comes from one component being asked to do three jobs. Separating them is what makes a restore simple.

| Concept | Lives on | Job |
|---|---|---|
| **Authority** | the row's state | decides whether a retrieve or a restore may happen at all |
| **Identity** | the ship id, stamped on the grid-side deed before serialization | says which ship this is, and rides inside the blob |
| **Holder claim** | the deed minted onto a card | says who is currently carrying it, and is disposable |

A restore therefore **abandons the previous deed and mints a fresh one against the ship id**, onto whichever card the owner presents. It does not need to find the old card, and it does not need the old card to still exist. The previous deed was abandoned the moment its grid died.

The grid-side deed is not stripped at store, so the ship id rides the blob and comes back with the ship. Its holder reference points at a card outside the grid, which the store deliberately ignores as an external reference, so it returns blank and the rebind phase re-establishes it. That is the same rebind an ordinary retrieve performs; a restore is that phase with a different card presented and an approval in front of it.

Two consequences worth stating outright.

**Losing a card must never lose somebody their ship.** The row is the truth and the card is a convenience. Any design that makes the card authoritative gets this backwards.

**The one-ship-per-card rule is about card capacity, not about preventing duplication.** Once the row state exists, duplication prevention lives there entirely. Today the rule is accidentally doing both jobs, which is the landmine below.

## The stale deed landmine

Today the block on re-retrieving a destroyed ship exists **entirely by accident**, and the accident is load-bearing.

When a grid dies, the pipeline deliberately releases its entry from the in-memory active-ship registry, with the stated intent that "its owner could retrieve it again this round". Meanwhile the console tier mints a deed onto the player's card at retrieve and enforces one ship per card. **Nothing clears a card deed when its grid dies**: there is no termination handler in the shipyard or shuttle-records code, and deeds are only removed through explicit console paths such as selling or storing.

So the pipeline frees the ship and the console refuses anyway, because the card still carries a deed to a grid that no longer exists. The player is stuck, with no administrative path to unstick them.

That stale deed is the only thing preventing this: retrieve a ship, unload its cargo onto a station, let the ship die, retrieve again from the same stored revision, and the cargo exists twice. The active-ship registry prevents two grids existing at once; it does nothing about one after another.

> **Important:** clearing the dangling deed on grid death looks like an obvious one-line fix and would open an item duplication exploit. The block has to be **replaced** by the row state above, not removed. Clearing the stale deed is safe only once `CheckedOut` is what refuses the retrieve.

## Restore, and what it does to retention

Once an administrator can restore a destroyed ship from a previous revision, retention stops being only the corruption ladder's tolerance and becomes **how far back that mercy reaches**. Three stores is very little history for somebody who has flown the same ship for weeks.

This is where the manifest split earns its place twice over. Blobs are what a restore actually needs, and they are expensive. Manifests are what an administrator needs to *see* what a ship held at a given point, they are cheap, and they can be kept long after the blob they describe is gone. An administrator can then say "your ship held these things a month ago" even where the only restorable blobs are recent.

**History belongs to the hull, not to whoever currently owns it**, so a manifest series spans every owner a ship has had. That is deliberate: it is what lets an administrator answer a question about a ship a year and three owners later. It also means a transfer has to appear inside that series as an event, or a diff spanning a change of hands reads as though the cargo was stolen when the ship simply changed owner. See [Drydock System Design](Drydock-System-Design).

## Retention, and why depth is the wrong knob

Retention serves three consumers and only one of them is measured in revisions.

| Consumer | Actually wants | Depth needed |
|---|---|---|
| The corruption ladder | any structurally sound blob | 2 to 3; corruption hits the newest write, so depth buys little |
| Administrative forensics | two comparable points, possibly weeks apart | depth in **time**, not count |
| Player rollback, if it is ever offered | the state before the last store | 2 |

Keep-last-N gives count-depth. Forensics needs time-depth. A player storing twice a round burns three revisions in a round and a half, so an administrator investigating a week-old claim has nothing left to compare. Raising the count moves that wall slightly and multiplies storage.

**Deeper retention does not help drift.** An older blob references older content, so it is more likely to name a removed prototype, not less. Drift protection comes from refusing on detection, not from keeping more revisions.

The proposal is therefore to **separate the forensic record from the retrievable blob**. Blobs stay at a small count, sized for the ladder. A small per-revision **manifest** is persisted alongside them and kept on a much longer horizon, and administrative diffs run on manifests rather than blobs. That buys arbitrary time-depth without hoarding multi-megabyte payloads.

Two facts make this cheap and one makes it not quite free.

The manifest is **already computed and discarded**: the validation backstop tallies grid children by prototype id at every store to run its tier-2 diff. Persisting that tally costs almost nothing.

That tally is **one level deep**. It walks the grid's direct children only, so a locker's contents, a bag's contents and anything inside a machine are invisible to it, which is exactly where lost-item claims live. The manifest needs a recursive walk to answer the question an administrator will actually ask. Same shape, deeper walk, still far cheaper than another blob.

**Blob size is unmeasured and should not be guessed.** The index row already records a size in bytes, and a roster sweep test stores every vessel prototype in turn, so instrumenting that run yields the real distribution across actual ships before any number is fixed.

### What the manifest records, first version

The full read of the fidelity layer settles what a manifest can record for almost nothing, because every ingredient is already in hand at store time on the store's own thread.

| Field | Source, already computed at store |
|---|---|
| prototype id | entity metadata, during the recursive walk the fidelity layer already performs |
| container parent | the transform tree the same walk descends |
| damage total | the damage sidecar injection reads the full damage dictionary per entity |
| captured-state keys | the sidecar keys the fidelity capture just wrote |
| stack count | the one round-trip invariant the tests care about that none of the above covers |

That answers **added** and **removed** exactly, per container, which is where lost-item claims live. It answers **changed** for the two kinds of change players actually dispute, damage and machine contents, without attempting a general field diff, which would be a second serializer and is the road this design explicitly refused. A transfer event row in the same series carries the ownership boundary, per the decision on [Drydock System Design](Drydock-System-Design).

## Verification status

**Measured, on this fork, 2026-08-19 against `feat/triad-drydock-system` @ `0ce709055a`.** That the delete path has no caller anywhere in the reference implementation's repository, and that the drift columns are written and read back but never compared, both established by full-repository search rather than by reading a single file.

**Read from the reference implementation, not present in this fork.** Every mechanism in the guarantees table, the ladder's exact fallback conditions, the two-tier validation diff, and the transaction boundary around pruning.

**Reasoned, not measured.** That three revisions is a thin net. Nobody has measured how often a store produces a revision that later fails to load, and the validation backstop exists specifically to make that rare. The concern is the interaction, not an observed failure rate.

**Open, not examined.** Database growth under revisioning at real player counts, and whether blob size makes retention depth a storage question rather than a safety one.

## Open questions

1. Does the drift verdict differ between an added prototype, a removed one, and a map format bump? An addition is harmless; a removal is not.
2. How long is a forensic manifest kept, given that it is a record of what a player owned?
3. What does the recursive manifest walk actually record per entity: prototype id alone, or enough to answer "changed" as well as "added" and "removed"?
4. What does a player see when every revision fails verification? Today it is a refusal and a server log.
5. Does re-baking a drifted blob ever become real, and what would it mean: substitute a replacement prototype, or drop the entity and tell the owner what was lost?

## Related pages

- [Drydock System Design](Drydock-System-Design), the hub
- [Drydock Store and Retrieve Design](Drydock-Store-and-Retrieve-Design), the ordered phases these guarantees sit inside
- [Drydock State Fidelity Design](Drydock-State-Fidelity-Design), what is preserved and what is deliberately dropped
