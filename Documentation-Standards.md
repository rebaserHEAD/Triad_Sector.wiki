**Status:** committed
**Verified:** 2026-08-10 against every page on this wiki
**Scope:** every page on this wiki. The in-game guidebook is a separate surface with its own style and is out of scope.

This page is the contract for writing here. It exists so that nobody has to second-guess how a page should be written, formatted, or placed. Every page on this wiki answers two questions before its first sentence: what **kind** of page it is, and how much you should **trust** it.

## The two frameworks

This wiki holds two different things at once: documentation of systems that exist, and thinking about systems we intend to build. Those need different rules, so we borrow one framework for each.

**[Diátaxis](https://diataxis.fr/) decides what kind of page you are writing.** It splits documentation on two axes, action versus cognition and acquisition versus application, and argues the resulting four quarters are a complete map of what documentation can be. Its core claim is that mixing modes on one page degrades all of them, because each mode serves a reader in a different state. We use it for everything that describes a system that exists.

**[The RFD process](https://rfd.shared.oxide.computer/rfd/0001) decides how much a page can be trusted.** Oxide's spin on Rust RFCs and [Nygard's ADRs](https://adr.github.io/madr/) attaches an explicit state to each document, from rough idea through to implemented. It exists because a written design doc reads as authoritative whether or not anyone agreed to it or built it. We use its state ladder for everything that describes intent.

Diátaxis has no slot for a design document, because a design is not documentation of a product; it is a record of a decision. That gap is where the RFD half lives. The two are orthogonal: kind governs the shape of a page, status governs its authority.

## Page kinds

Five kinds. Every page is exactly one of them.

| Kind | Answers | Reader is | Voice | Example |
|---|---|---|---|---|
| **Guide** | "How do I…?" | at work, doing | second person, imperative | [Running the Edison Supermatter](Running-the-Edison-Supermatter) |
| **Reference** | "What is…?" | at work, checking a fact | neutral, declarative | [Continuous Integration](Continuous-Integration) |
| **Explanation** | "Why…?" | away from the keyboard | discursive, may hold opinion | [Ship Save System](Ship-Save-System) |
| **Design** | "What should we build?" | deciding | first person plural, argued | [NPC and Drone AI Rewrite Design](NPC-and-Drone-AI-Rewrite-Design) |
| **Index** | "Where is…?" | navigating | terse | [Home](Home), [Potential Future Projects](Potential-Future-Projects) |

### Guide

A guide takes a reader who already knows what they want and walks them to it. It is a sequence of actions, not a tour of the machinery.

- Title it after the goal, as a gerund: "Running the Edison Supermatter", "Setting up a mining loop". Not "Supermatter" and not "The supermatter system".
- Steps go in the order the reader performs them, including waiting.
- Handle real conditions with conditional imperatives: "If the chamber is above 1,800 moles, vent before you continue."
- Do not teach and do not enumerate. If a step needs a number, state the number and link to the reference page that owns it.
- A guide may state opinions about practice ("hold it at 3 MW until you trust the loop"), because operating advice is the product.

### Reference

Reference describes the machinery. It is led by the thing it documents, not by what a reader wants to do.

- **Its structure mirrors the system's structure.** One H2 per phase, subsystem, or component, in the order the code runs them. If the code is reorganized, the page is reorganized.
- It is austere. State the fact, not the reason and not the recipe: "`describe_range` defaults to 3072 m." Link out for both.
- Tables are the default shape for anything enumerable: fields, knobs, states, ranges.
- **Every reference page ends with a "Where the code lives" table.** Two columns, piece and path, paths in backticks and repo-relative. Mark upstream files carrying our edits as `(Triad-marked)`.
- No instructions. If you find yourself writing "you should", you are writing a guide.

### Explanation

Explanation is the only kind that may argue. It carries the why: history, constraints, alternatives, and the shape of the thing.

- Title it as a topic, not a task. The implicit framing is "about X".
- It is where connections between subsystems belong, and where a vocabulary section belongs.
- It may hold opinion and may name what was rejected, as long as it is describing something that exists.
- Keep its boundary honest. The moment it starts listing fields, that content belongs on a reference page.

### Design

A design page is a proposal, a decision, or a record of one. It is the only kind allowed to describe something that does not exist.

- **If it is not built, it is a Design page.** This is the rule that resolves most placement doubt. An explanation of a system nobody has written is a design.
- Title it after the system plus "Design": "NPC and Drone AI Rewrite Design".
- It states decisions as locked or open, and it records what was rejected **with the measurement that killed it**. Negative results are the most valuable content on this wiki, because they stop the next person spending a week re-deriving them.
- It carries a status from the ladder below and it is expected to move.

### Index

Home, this page, and [Potential Future Projects](Potential-Future-Projects). An index holds pointers and the rules for reading them, and holds no content of its own that could go stale independently.

A **tombstone** is a special index page: a renamed page reduced to a single sentence pointing at its replacement. Tombstones are never deleted, because external links and old PR comments still point at them, and they are never listed on Home.

### Tutorials, deliberately absent

Diátaxis's fourth mode, the learning-by-doing tutorial, is not used here. Teaching a new player happens in the in-game guidebook, where the reader already is. A tutorial on this wiki would be read by nobody and would rot. If you want to teach, write a guidebook entry.

## Choosing a kind

Diátaxis's compass, applied to a paragraph or to a whole page:

| | **Practical**: steps, doing | **Theoretical**: facts, thinking |
|---|---|---|
| **At work**: applying a skill | Guide | Reference |
| **At study**: acquiring a skill | (in-game guidebook) | Explanation |

Then one more question, which sits outside the compass entirely: **does the thing exist?** If not, it is a Design page regardless of where the compass points.

If a draft resists the compass, it is almost always two pages. Split it. A shipped subsystem usually ends up as three: an Explanation hub carrying the why, the vocabulary, and how the pieces hook together; one Reference page per moving part; and the Design page it grew out of, kept as the record of the decision. None of the three restates another.

## Status

Seven values, borrowed from the RFD process and trimmed to what a wiki this size actually needs.

| Status | Meaning | What a reader should do |
|---|---|---|
| `ideation` | A topic and a paragraph. No design yet. | Read it as a prompt, not a plan. |
| `discussion` | Actively being shaped. | Expect it to change under you. Argue with it. |
| `published` | Agreed direction. Not built. | Build to it, but nothing on disk matches it yet. |
| `committed` | Describes what runs today. | Trust it, subject to its verification stamp. |
| `parked` | Designed or partly built, then stopped. | Check the backlog entry before restarting. |
| `abandoned` | Deliberately not doing this. | Read the reasoning before proposing it again. |
| `superseded` | Replaced by another page. | Follow the banner. |

Which kinds may carry which:

| Kind | Allowed statuses |
|---|---|
| Guide, Reference, Explanation, Index | `committed`, `superseded` |
| Design | all seven |

Guides, reference, and explanation describe reality, so they are either current or replaced. There is no third option, and a stale one is a bug to fix, not a state to record.

## The header block

The first lines of every page, before the opening paragraph, in this order. No blank lines between them.

```
**Status:** committed
**Verified:** 2026-08-07 against `upstream/main` @ `fc4951a`
**Scope:** the Edison plant loop, from crystal to the three outputs. General atmospherics is out of scope.
**Supersedes:** [Page Title](Page-File-Name)
```

| Field | Required on | Content |
|---|---|---|
| `Status` | every page | one value from the ladder, lowercase, no decoration |
| `Verified` | every page stating a number, path, or behavior | an ISO date and what it was checked against |
| `Scope` | Design pages; any page whose boundary is not obvious from the title | one sentence, including what is explicitly out |
| `Supersedes` / `Superseded by` | any page in a supersession pair | a wiki link, both directions |

Then a blank line, then the opening paragraph, then any banner.

A **banner** is a blockquote directly under the opening paragraph, used only for direction and supersession. It opens with a bold sentence:

```
> **Read this page for direction.** [Page Title](Page-File-Name) describes the system that runs today.
```

## Verification

Every factual claim on this wiki is checkable, and the stamp says how to check it.

- A page stating numbers carries `**Verified:** <ISO date> against <ref>`, where the ref is a branch, a commit, or a named source. "`upstream/main` @ `fc4951a`" and "the 2026-08-03 upstream PR history" are both valid refs. "the code" is not.
- **Numbers come from the source, never from a note or a memory of a note.** The Edison guide's contract, "numbers are taken from the live code", is now the wiki-wide default.
- When you cannot verify a claim, keep it and mark it: "unverified static analysis", "hypothesis, unprofiled". A labelled guess is useful. An unlabelled one is a trap.
- Re-stamp a page whenever you touch the subsystem it describes. A stamp older than six months should be treated as unverified until someone re-checks it.
- Design pages carry a **Verification status** section instead of relying on the stamp alone, listing which claims were measured, which were reasoned, and which are still open.

## Placement

Where a thing goes, in the order the questions should be asked.

| The thing you have | Where it goes |
|---|---|
| How to operate something that exists | Guide |
| Fields, knobs, paths, states of something that exists | Reference |
| Why an existing system is shaped the way it is | Explanation |
| Anything not built yet, including a rejected proposal | Design |
| A work item with an owner and a state | a GitHub issue, not this wiki |
| Work that was designed or partly built and then stopped | `parked` status plus an entry on [Potential Future Projects](Potential-Future-Projects) |
| A measurement from a one-off experiment | the Verification status section of the design page it supports, or the backlog entry |
| Teaching a player how to play | the in-game guidebook |
| A per-branch review, a PR body, or session working notes | out of tree, not here |

**Issues track work. The wiki tracks thinking.** An issue says who is doing what and whether it is done. The wiki says what the thing is, why it is shaped that way, and what we measured. When both exist, the issue links to the wiki page and the wiki page does not restate the issue's state, because that copy will be wrong within a week. How to write the issue itself is covered by [Issue Standards](Issue-Standards).

A parked project needs a backlog entry even if it also has a design page. The entry is what makes it findable; the design page is what makes it resumable.

### What does not belong here

Changelogs, PR descriptions, session notes, scratch working files, credentials or server addresses, tooling output, and player-facing lore. If a page would be read once and never again, it is not a wiki page.

## Page skeletons

Required sections per kind. Add more freely; do not drop these.

**Guide**
1. Header block, opening paragraph.
2. What the thing provides, or what you will have at the end.
3. How it works, briefly, only as far as the reader needs to operate it.
4. The procedure, in performance order, one H2 per phase.
5. Troubleshooting.
6. Quick reference table.

**Reference**
1. Header block, opening paragraph.
2. One H2 per subsystem or phase, in code order.
3. Tables for every enumerable set.
4. Known edges, if the machinery has them.
5. Where the code lives.

**Explanation**
1. Header block, opening paragraph.
2. The shape of the machine, and how the pieces hook together.
3. Vocabulary, if the system introduces terms.
4. The knobs, at a level that survives a refactor.
5. Where the code lives, or the page family it indexes.

**Design**
1. Header block, opening paragraph, banner if superseding or superseded.
2. The whole idea, compressed. If it does not fit in three sentences, the design is not ready.
3. Why, including what is wrong with what we have.
4. The decisions, marked locked or open.
5. Rejected, with the measurement or argument that killed each one.
6. Verification status.
7. Open questions.
8. Upstream surface: what this touches that we do not own, and what a future merge will fight.

**Backlog entry** (an H2 on [Potential Future Projects](Potential-Future-Projects), not its own page)
1. One paragraph: what it is.
2. **Why it matters.**
3. **What exists**, including the branch name and its drift from `main`.
4. **What is left.**
5. **Start here.** The single next action.

## House style

### File names

`Title-Case-Words-Hyphenated.md`. GitHub renders the file name as the page title, converting hyphens to spaces.

- Capitalize the first word and every principal word. Leave articles, prepositions, and conjunctions lowercase: `Running-the-Edison-Supermatter`.
- **ASCII only, and never a colon.** A colon cannot exist in a Windows filename, so a page named with one makes the whole wiki impossible to clone on Windows; worse, the failed checkout leaves every existing page staged as a deletion, so a careless `git commit -a` wipes the wiki. A Unicode hyphen (U+2010) is legal but looks identical to `-` while breaking every link written with the ASCII one. Both were hit on the upstream wiki on 2026-08-10.
- Subpages carry the parent as a prefix: a subpage of `Foo-Records` is `Foo-Records-Describe`.
- No dates, no numbers, no underscores, no abbreviations that are not already used in the code.

### Headings

- **No H1.** The wiki already renders the file name as the title; an H1 duplicates it. This is the single most common mistake on this wiki.
- H2 for sections, H3 for subsections. **Never H4.** If you need one, the page should be split.
- Sentence case: "Where the code lives", not "Where The Code Lives".
- One concept per heading. No numbered headings; ordered procedures use numbered lists inside a heading.
- Headings that need a separator use a colon: "Phase 0: no-regrets fixes". Never a dash.

### The opening paragraph

One to three sentences between the header block and the first H2. It states what the page covers and, if it is not obvious, who it is for. Never a heading called "Introduction" or "Overview".

### Callouts

Exactly two, and no others:

```
> **Note:** the crystal is inert at round start.
> **Important:** turn Auto Mode off on the chamber's own air alarm.
```

`Note` is for something true and surprising. `Important` is for something that breaks if you get it wrong. Roughly one per H2 at most. If a section needs three, the section is under-written and the content belongs in prose or a table.

### Tables

The default shape for three or more parallel items.

- Header row always, `|---|` separators, no alignment colons.
- Cells are fragments, not paragraphs. If a cell needs a sentence with a comma in it, it probably wants prose.
- Bold the key column only when the table is a lookup and the key is what the reader scans for.

### Code, paths, and identifiers

- Backtick every path, type, member, cvar, prototype id, component name, and YAML key.
- Paths are repo-relative from the repo root: `Content.Server/_EE/Systems/SupermatterSystem.Processing.cs`.
- Fenced blocks get a language tag. Keep them short; a fenced block is an illustration, not an appendix.
- Never paste a whole file. Cite the path and quote the three lines that matter.

### Links

- Internal links use the page file name, no extension, no URL: `[Running the Edison Supermatter](Running-the-Edison-Supermatter)`.
- Link text is the page's real title or a natural noun phrase. Never "here", never "this page", never a bare URL.
- Link on first mention in a section, not on every mention.
- External links use the full https URL and are only used for sources, upstream repos, and specifications.
- Anchor links within a page use the generated slug: `[Pushing it harder](#pushing-it-harder-co2-and-the-power-ladder)`.

### Numbers and units

- A space between value and unit: `3072 m`, `20 seconds`, `6 GJ`. No space before `%`.
- Ranges use a hyphen: `256-640 m`.
- Every tunable number names the knob that sets it: "3072 m (`describe_range`)".
- Thousands separators on four digits and up: `1,800 moles`.
- Percentages as digits: `15%`.

### Punctuation and voice

- **No em dashes.** Use a comma, a colon, parentheses, or two sentences. This applies in headings too.
- Short paragraphs, two to four sentences. A paragraph that runs past six lines is hiding a list.
- Guides use "you". Reference is impersonal. Explanation and Design use "we" for choices we made.
- Direct verbs. "Cache the inverse matrix", not "the inverse matrix should be cached".
- State the mechanism, not the adjective. "It rebuilds the whole edge set on any tile change" beats "it is inefficient".
- No marketing, no filler openers, no decorative emoji.

### Diagrams

Mermaid renders natively on the wiki. Use one when the topology is genuinely a graph and prose would need three paragraphs to say it.

- One diagram per page unless the page is explicitly about a pipeline.
- `flowchart LR` for signal paths, `sequenceDiagram` for protocol exchanges.
- Node labels stay under about five words. A diagram that needs sentences in its boxes is a table.

### Images

Commit them to this repo under `images/` and reference them relatively. Name them `<page-file-name>-<subject>.png`. Screenshots of UI need a one-line caption saying what to look at.

### Dates

ISO `YYYY-MM-DD`, always, everywhere: stamps, prose, and section titles. Never "last Tuesday" and never a bare year.

## Lifecycle

### Creating a page

1. Pick the kind with the compass, then check the "does it exist" question.
2. Pick the status.
3. Write the header block first, including the verification ref you are about to check against.
4. Follow the skeleton for that kind.
5. Add it to Home under the matching section with a one-line hook.

### Shipping a design

When the code lands, the truth moves off the design page and onto Reference and Explanation pages. Then either:

- the design still describes what shipped, so mark it `committed` and add a pointer to the reference set; or
- it drifted, so mark it `superseded` by the pages that now describe reality.

**A shipped design must never be left at `published`.** That is how a wiki starts lying about what the game does.

### Parking work

Set the design page to `parked`, then add or update its entry on [Potential Future Projects](Potential-Future-Projects) with the branch name, its drift from `main`, and the single next action. A page marked `parked` with no backlog entry is incomplete.

### Superseding and renaming

1. Add a banner to the old page and set its status to `superseded`.
2. Add `Supersedes` to the new page and `Superseded by` to the old one.
3. On a rename, reduce the old page to a one-sentence tombstone pointing at the new name, and remove it from Home. Do not delete it.

### Re-verification

When you touch a subsystem, re-stamp the pages that describe it in the same change. Wiki edits are not a separate task from the work; they are part of it.

## Home is the index

Home lists every live page exactly once, grouped by kind, each with a one-line hook after a dash. Tombstones are not listed. A page that is not on Home does not exist as far as a reader is concerned, so adding the link is part of creating the page, not a follow-up.

## Commits

The wiki repo uses lowercase scope prefixes and an imperative mood, matching the fork's convention:

```
edison: re-verify the payout curve against main
npc: split Phase 0 into shipped and remaining
backlog: fold the radiator entry, shipped as #441
meta: add the documentation standard
```

Scope is the page family (`edison`, `npc`, `backlog`, `meta`). One logical change per commit. Pull before you write: other sessions edit this wiki.

## Before you publish

1. Header block present, status correct, verification stamp dated and pointed at a real ref.
2. Exactly one kind. No reference tables inside a guide, no instructions inside reference.
3. No H1. No H4. Sentence-case headings.
4. Every number carries its knob and came from the source you stamped.
5. Every path, id, and cvar is backticked and repo-relative.
6. No em dashes.
7. Internal links use page names; external links are real URLs; no bare URLs.
8. "Where the code lives" table present, if this is a reference or explanation page.
9. Linked from Home, under the right section, with a hook.
10. If this page replaces or is replaced by another, both directions are stated.

## Sources

- [Diátaxis](https://diataxis.fr/), Daniele Procida. The four modes, the compass, and the incremental working method.
- [Oxide RFD 1: Requests for Discussion](https://rfd.shared.oxide.computer/rfd/0001). The state ladder and the argument for stamping authority on a document.
- [MADR](https://adr.github.io/madr/) and Nygard's architecture decision records. Context, decision, consequences, and the rule that a decision is superseded rather than edited away.
