**Status:** committed
**Verified:** 2026-08-08 against the 27 issues in the fork tracker
**Scope:** how to write an issue on this fork's GitHub tracker. PR bodies, commit messages, and wiki pages are out of scope; the wiki is covered by [Documentation Standards](Documentation-Standards).

Most issues here are not bug reports in the usual sense. They are findings: something noticed while reading code, reviewing a branch, or triaging production logs, written up so the next person can act on it without re-deriving it. That changes what an issue needs to contain, and it is why we do not use the industry-standard reproduce-expected-actual template.

## Why not a standard template

The common templates, from Chromium, Mozilla, Rust, and Kubernetes, are built around steps to reproduce, expected result, and actual result. They assume the filer watched something break. For us that assumption usually fails: the finding came from reading a function, and "steps to reproduce" is exactly the field we cannot fill.

Worse, leaving it blank reads as sloppiness rather than as the real signal, which is *how much runtime evidence exists*. That signal is the single most useful thing an issue here can carry, so it gets its own place in the opening line instead of being implied by an empty field.

There is no `.github/ISSUE_TEMPLATE` in the repo, deliberately. The tracker is ours, the fork tree goes upstream in pull requests, and template files would be one more thing to carry through a merge for no benefit at this size.

## Issues and the wiki

The boundary runs both ways, and it is worth stating from this side.

| The thing you have | Where it goes |
|---|---|
| A defect, a decision to make, or work someone should do | An issue |
| How a system works, or why it is shaped that way | The wiki |
| A known edge that is working as intended | The wiki, in a Known edges section |
| A known edge that should be fixed | Both: the wiki describes it, the issue tracks fixing it |

An issue links to the wiki page describing the system. **The wiki never restates an issue's state**, because that copy is wrong within a week. If a wiki page and an issue disagree about what the code does, the wiki page is the one that needs re-verifying.

## The title

The title states the mechanism, in a sentence, in sentence case.

- "A failed ship save leaves the grid stripped of everything the purge deleted"
- "Debris populator walks a live chunk enumerator while RoomFill writes tiles into it"

Not "Ship save bug", not "Bug: purge runs too early", not a bare component name. The reader scanning the list should be able to decide whether it concerns them without opening it.

Two conventions on top:

- No `Bug:`, `Fix:`, or component prefixes. The label carries the kind.
- A decision rather than a defect opens with `Decide:`, as in "Decide: radar outline is a convex hull of a reliably concave rock".

## The opening line

Before any heading, one or two sentences giving **provenance** and **confidence**. Where the finding came from, and how much runtime evidence backs it.

```
Found while documenting the ship save system for the wiki. Mechanism established by
code reading; frequency confirmed against production Loki.
```

```
Found while scoping issue #10 on `feat/worldgen-sensed-tier`, but this is upstream
code and pre-existing. Established by code reading only; see the caveat at the bottom.
```

Confidence uses a fixed vocabulary so it can be scanned and, when it is weak, trusted anyway.

| Phrase | Means |
|---|---|
| Reproduced on `<branch>` | Someone made it happen and can do it again |
| Confirmed against production logs | Existence or frequency measured, mechanism may still be inferred |
| Established by code reading only | No runtime evidence at all |
| Not adversarially verified | One pass, no second opinion sought |
| Hypothesis, unprofiled | A performance claim with no measurement behind it |

An unlabelled guess is the only thing actually forbidden here. A labelled one is useful.

## The body

Add sections freely; do not drop these.

| Section | Contents |
|---|---|
| Mechanism | What the code does, with the few lines that matter quoted |
| Consequence | What that causes, in terms a player or an admin would recognise |
| Exposure | How often, how reachable, how many are affected |
| Fix | Options, with a stated preference and the cost of each |
| Caveat | What was not verified, and what would verify it |

Three rules about the quoted code. Quote the lines that carry the mechanism and nothing else, never a whole method unless the whole method is three lines. Mark the load-bearing line with a trailing `// <--` comment when the surrounding lines are only context. Cite paths as repo-relative and backticked, matching the wiki.

Exposure is the section people skip and the one that decides priority. A defect reachable by one prototype in one game mode is not the same issue as one reachable by every ship save, and saying so is not padding.

> **Important:** state the expensive correct fix even when proposing a cheap one. An issue that only offers the patch quietly forecloses the rewrite, and the next person will not know it was considered.

## Labels

Nine exist; four get used.

| Label | For |
|---|---|
| `bug` | Behaviour is wrong, including data loss and crashes |
| `enhancement` | Cleanup, dead code, missing plumbing, anything correct but unfinished |
| `question` | A decision is needed before code changes |
| `documentation` | The docs are wrong, not the code |

Dead code is `enhancement`, not `bug`: nothing misbehaves, it just lies to the reader. A finding that needs a call from someone else before it can be worked is `question` even when a defect is involved.

Leave an issue unlabelled rather than guessing. Several of the older ones are, and it has cost nobody anything.

## Cross-linking

When two issues share a root cause, or one is the cause of the other, say so in a comment on both rather than only on one. GitHub renders the backreference automatically, but a reader arriving at the other issue gets no explanation without the comment.

State the ordering when it matters: "fixing this downgrades the other from data loss to an error popup, which is why it should go first" is worth more than a bare link.

Split by root cause, not by symptom. Two dead branches in the same file with different causes are two issues that mention each other, because the fix for one does not teach you anything about the other. Two symptoms of one broken assumption are one issue.

## House style

Inherited from [Documentation Standards](Documentation-Standards). Only the deltas are worth restating:

- **No em dashes.** Same rule, same reasons.
- Backtick every path, type, member, cvar, and prototype id. Paths repo-relative.
- ISO dates, always. A log window is `30 days to 2026-08-08`, never "the last month".
- Every number says where it came from. `106 failures` is worth nothing without the query that produced it.
- Tables for anything with three or more parallel rows, especially exception breakdowns and fix options.
- Fenced blocks get a language tag.
- Short paragraphs. An issue nobody finishes reading is an issue nobody acts on.

Issues may hold opinion and should. Unlike reference documentation, the whole point is a recommendation.

## Before you file

1. Title states the mechanism, sentence case, no kind prefix.
2. Opening line gives provenance and a confidence phrase from the table.
3. Mechanism quotes only the lines that matter.
4. Exposure is stated, even if the answer is "unknown, here is how to find out".
5. Fix names the expensive correct option, not only the cheap one.
6. Anything unverified is labelled as such, and the caveat says what would verify it.
7. Related issues cross-linked in both directions, with the ordering stated.
8. Linked to the wiki page describing the system, if one exists.

## Worked examples

These are the shape, and they are the ones to copy from.

- [A failed ship save leaves the grid stripped](https://github.com/rebaserHEAD/Triad_Sector/issues/23), for a defect with production evidence and a costly correct fix.
- [Ship save serialization throws on seven distinct types](https://github.com/rebaserHEAD/Triad_Sector/issues/24), for a measured breakdown where the mechanism is still partly guesswork, and says so.
- [Debris populator walks a live chunk enumerator](https://github.com/rebaserHEAD/Triad_Sector/issues/21), for a code-reading finding with an honest caveat about what could not be checked.
- [ShipSavedEvent and ShipyardShuttleLoadEvent are raised with no subscribers](https://github.com/rebaserHEAD/Triad_Sector/issues/28), for a decision framed as one, with a weak preference stated.
