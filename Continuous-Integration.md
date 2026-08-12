**Status:** committed
**Verified:** 2026-08-11 against `upstream/main` @ `e8d1ab56bb`
**Scope:** the 28 GitHub Actions workflows on `Triad-Sector/Triad_Sector`, from a pull request opening to a build landing on Robust.Cdn. The deploy chain past that handoff (watchdog notification, round-end restart) and the prod host itself are out of scope.

Every check that can gate a pull request, everything that runs on a push to `main`, and which workflows are inherited scaffolding that never fire here. Read this before requiring a status check or editing a trigger.

## How a change reaches players

```mermaid
flowchart LR
    PR[Pull request] --> Checks[PR checks]
    Checks --> Merge[Merge to main]
    Merge --> Push[Push-triggered workflows]
    Merge --> Bot[PR Changelogs bot]
    Bot --> Entry[Triad.yml commit]
    Cron["Daily cron: 21:00 / 22:00 UTC"] --> Pub[Publish]
    Dispatch[workflow_dispatch] --> Pub
    Pub --> Season[DST guard: right cron entry?]
    Season --> Pre[Preflight: SHA on CDN?]
    Pre --> CDN[Robust.Cdn]
    CDN --> Out[Out of scope: watchdog, round end]
```

The bot's commit is filtered out of every push-triggered workflow, so it does not start a second wave. That filter is the subject of [Known edges](#known-edges). `Publish` is not push-triggered at all as of PR #500 (below), so the bot's commit reaching `main` cannot queue a second `Publish` run the way it once could.

## Named checks

A check appears in the pull request UI under the job's `name`, or under the job id when the job has no `name`. Only the named ones are stable enough to require.

| Check name | Workflow | Reporting job | Events | `pull_request` path filter |
|---|---|---|---|---|
| `Build & Test Debug` | `build-test-debug.yml` | `ci-success` | push, PR, merge_group | none |
| `Build & Test Map Renderer` | `build-map-renderer.yml` | `ci-success` | push, PR, merge_group | none |
| `Build & Run Shipyard Tests` | `nf-shipyard-tests.yml` | `ci-success` | PR | yes |
| `Test Packaging` | `test-packaging.yml` | `build` | push, PR, merge_group | yes |
| `YAML Linter` | `yaml-linter.yml` | `build` | push, PR, merge_group | none |
| `YAML RGA schema validator` | `validate-rgas.yml` | `yaml-schema-validation` | push, PR, merge_group | none |
| `YAML map schema validator` | `validate_mapfiles.yml` | `yaml-schema-validation` | push, PR, merge_group | none |
| `Validate RSIs` | `validate-rsis.yml` | `validate_rsis` | push, PR, merge_group | `**.rsi/**` |
| `CRLF Check` | `check-crlf.yml` | `build` | PR | none |
| `Submodule update in pr found` | `no-submodule-update.yml` | `this_aint_right` | PR | `RobustToolbox` |
| `Diff` | `rsi-diff.yml` | `diff` | pull_request_target | none |

> **Important:** `build (ubuntu-latest)` is reported by two different workflows, `build-test-debug.yml` and `build-map-renderer.yml`, because both run an unnamed matrix job. It is ambiguous by construction and must never be required. The `ci-success` aggregator jobs exist to give each of those workflows one unambiguous name.

Unnamed jobs elsewhere report under their job id: `build` (`nf-mapchecker.yml`), `Label`, `add_label`, `labeler`, `size-label`, `prtitlecase`, `run`, and `changelog`.

## Path filters on pull requests

Three named checks only run when a pull request touches certain paths.

| Check | Runs only when the PR touches |
|---|---|
| `Test Packaging` | `**.cs`, `**.csproj`, `**.sln`, `**.git**`, `**.yml`, `RobustToolbox`, `RobustToolbox/**` |
| `Validate RSIs` | `**.rsi/**` |
| `Build & Run Shipyard Tests` | `Resources/Maps/_Mono/Shuttles/**/*.yml`, `Resources/Prototypes/_Mono/Shipyard/**/*.yml`, `Content.IntegrationTests/Tests/_NF/ShipyardTests.cs`, `Resources/Prototypes/Entities/**/*.yml` |

> **Important:** a required status check that never runs sits as "expected" forever and blocks the merge. Requiring any of these three wedges every pull request that misses its paths. Observed on PR #494, which touched only `.github/workflows/`: `Validate RSIs` never reported.

## What runs on a push to main

Seven workflows trigger on `push` to `main`, exactly the validators above. `publish.yml` is **not** one of them; see [Publish and the CDN handoff](#publish-and-the-cdn-handoff).

| Workflow | Branches | `paths-ignore` |
|---|---|---|
| `build-test-debug.yml` | `main`, `staging`, `stable` | `Resources/Changelog/**` |
| `build-map-renderer.yml` | `main`, `staging`, `stable` | `Resources/Changelog/**` |
| `yaml-linter.yml` | `main`, `staging`, `stable` | `Resources/Changelog/**` |
| `validate-rgas.yml` | `main`, `staging`, `stable` | `Resources/Changelog/**` |
| `validate-rsis.yml` | `main`, `staging`, `stable` | `Resources/Changelog/**` |
| `validate_mapfiles.yml` | `main`, `staging`, `stable` | `Resources/Changelog/**` |
| `test-packaging.yml` | `main`, `staging`, `stable` | negated inside `paths` |

`test-packaging.yml` sets `paths` on push, and GitHub rejects `paths` and `paths-ignore` together for one event, so it carries `!Resources/Changelog/**` as the last entry in its `paths` list instead. Its `**.yml` include otherwise matches `Resources/Changelog/Triad.yml`.

## Concurrency and cancellation

| Workflows | Group | `cancel-in-progress` |
|---|---|---|
| the seven push-triggered validators | `<workflow>-<PR number or ref>` | `${{ github.event_name == 'pull_request' }}` |
| `nf-shipyard-tests.yml` | `<workflow>-<PR number or ref>` | `${{ github.event_name != 'merge_group' }}` |
| `publish.yml` | `publish` | unset, never cancels |
| labelers, `check-crlf.yml`, `rsi-diff.yml`, `no-submodule-update.yml` | per workflow and ref | `true` |
| `changelog.yml` | `commit_action-<base ref>` | unset |

Cancellation is restricted to pull request events on the validators so a push run on a release branch is never abandoned. `publish.yml` never cancels because cancelling between `publish/start` and `publish/finish` strands a half-open version on Robust.Cdn that answers 409 on every later attempt at that SHA.

## The changelog bot

`changelog.yml` runs on `pull_request_target` when a pull request closes, gated on `github.event.pull_request.merged == true`. It runs `Tools/changelog/changelog.js`, commits to `CHANGELOG_DIR`, and pushes to the pull request's base branch using `BOT_TOKEN`. The commit is authored from `CHANGELOG_USER` and `CHANGELOG_EMAIL`.

A pull request whose body carries no `:cl:` block produces no entry, so the commit step finds nothing to commit and fails. That failure is swallowed by `continue-on-error: true`, and no bot commit reaches `main`.

Because `BOT_TOKEN` is a personal access token rather than the built-in `GITHUB_TOKEN`, its pushes do trigger further workflow runs. This is why the bot's commit has to be filtered out at the trigger of every push-triggered workflow.

> **Note:** `BOT_TOKEN` has two consumers, `changelog.yml` and `prtitlecase.yml`. Any plan to retire it has to cover both.

## Publish and the CDN handoff

`publish.yml` runs on a daily cron and on manual dispatch, in two jobs. It was push-triggered from #489 (2026-08-10) until #500 (2026-08-11): per-merge builds bought nothing, because restart cadence is capped by round end regardless of publish frequency, and the changelog bot's trailing commit had to be path-ignored to stop it queuing a second publish per pull request. That path-ignore then meant a pull request whose only follow-up was a changelog-only commit sat unpublished until someone remembered to dispatch the workflow manually, which is what happened with #497 and #499. A daily cron removes the race: it picks up whatever landed on `main` since the last tick, atomically, with no debounce to reason about.

### The DST guard

GitHub Actions `schedule` is UTC-only with no timezone awareness, so a single cron entry cannot track "5PM Eastern" across the March/November transitions. `publish.yml` instead carries two entries and a runtime guard that picks the one matching today's actual offset:

```yaml
schedule:
  - cron: '0 21 * * *' # 5PM EDT (UTC-4)
  - cron: '0 22 * * *' # 5PM EST (UTC-5)
```

The `preflight` job's first step, `Skip if wrong DST cron entry`, reads `TZ="America/New_York" date +%z` at run time and compares it against `github.event.schedule`. A `workflow_dispatch` run always proceeds; a `schedule` run only proceeds when the firing cron entry matches today's real Eastern offset. The other entry sets `proceed=false` and the rest of `preflight`, gated on `steps.season.outputs.proceed == 'true'`, is skipped.

> **Note:** this means **two `Publish` runs appear every day, by design.** One matches and runs the full pipeline; the other exits in a few seconds with an explicit `::notice::` explaining why. That is not a double-fire and it does not double-publish: `build` only runs when `preflight` set `should_publish`, which itself sits behind the season gate. Verified on the design's first live fire, 2026-08-11: run [31539056881](https://github.com/Triad-Sector/Triad_Sector/actions/runs/31539056881) (cron `0 21`, fired 21:41 UTC) matched `-0400` and published in 11m; run [31542680746](https://github.com/Triad-Sector/Triad_Sector/actions/runs/31542680746) (cron `0 22`, fired 22:30 UTC) still read `-0400`, correctly did not match `0 22`'s `-0500` expectation, and no-opped in 7s.

`workflow_dispatch` stays available for anything that needs to ship same-day rather than waiting for the next tick.

`preflight` GETs `https://cdn.triad-sector.com/fork/Triad/version/<sha>/manifest` and sets `should_publish`:

| CDN status | Result |
|---|---|
| 404 | publish |
| 200 | skip cleanly, the SHA is already held |
| anything else | hard fail rather than guess |

`build` runs only when `should_publish` is `true`. It packages the server for `win-x64`, `linux-x64`, `osx-x64` and `linux-arm64`, packages the client, then runs `Tools/publish_multi_request.py`, which POSTs to `publish/start`, `publish/file` and `publish/finish` with `PUBLISH_TOKEN` as a bearer token. The version key is `GITHUB_SHA`.

The final step runs `Tools/actions_changelogs_since_last_run.py`, which posts new changelog entries to Discord. It diffs `CHANGELOG_DIR` against its state at the last successful run of the workflow it is running under, found through that run's `workflow_url`. Running from `publish.yml` means the reference point is the previous `Publish` run.

> **Important:** the workflow must never call the SS14.Watchdog API. Deploy timing belongs to the server, and a watchdog call here would cut a live round short. The constraint is restated in the `publish.yml` header comment.

## Secrets and variables

Four repository secrets exist on `Triad-Sector/Triad_Sector`.

| Secret | Consumers |
|---|---|
| `BOT_TOKEN` | `changelog.yml`, `prtitlecase.yml` |
| `PUBLISH_TOKEN` | `publish.yml`, `publish-testing.yml` |
| `CHANGELOG_DISCORD_WEBHOOK` | `publish.yml`, `publish-changelog.yml` |
| `ACTIONS_STEP_DEBUG` | none in YAML; GitHub reads it to enable step debug logging |

Three repository variables exist, all of them used.

| Variable | Holds | Consumers |
|---|---|---|
| `CHANGELOG_DIR` | `Resources/Changelog/Triad.yml` | `publish.yml`, `publish-changelog.yml` |
| `CHANGELOG_USER` | the bot's git author name | `changelog.yml` |
| `CHANGELOG_EMAIL` | the bot's git author email | `changelog.yml` |

Referenced but absent, all in workflows that never run here: `LABELER_PAT`, `BENCHMARKS_WRITE_ADDRESS`, `BENCHMARKS_WRITE_PASSWORD`, `BENCHMARKS_WRITE_PORT`, `BENCHMARKS_WRITE_USER`, `CENTCOMM_ROBUST_BENCHMARK_RUNNER_KEY`.

## Workflows that never run here

Inherited from the fork chain and either gated to another repository or pointed at infrastructure we do not own.

| Workflow | Why it does not run |
|---|---|
| `labeler-review.yml` | gated on `github.repository == 'new-frontiers-14/frontier-station-14'` |
| `update-credits.yml` | gated on `github.repository == 'Monolith-Station/Monolith'` |
| `benchmarks.yml` | dispatch only, clones Wizden and needs benchmark secrets we do not hold |
| `publish-testing.yml` | dispatch only, still targets fork id `wizards-testing` |
| `publish-changelog.yml` | dispatch only, its cron is commented out, and it duplicates the Discord step in `publish.yml` |

> **Note:** `publish-changelog.yml` is the trap on this page. It looks like the Discord changelog publisher and it is not; the live one is a step inside `publish.yml`. Its last run was 2026-05-15 and its cron was commented out twice by two different contributors, in `6554b7a808` and `de4d30e5cb`, neither of which recorded a reason. Re-enabling it would double-post every future changelog and, on its first run, post every entry accumulated since its last successful run.

## Known edges

- **Concurrency is evaluated per workflow run, before any job.** A job-level `if` cannot stop its own run from cancelling the predecessor in the same group. This is what made `main` briefly untested: the bot's run claimed the group, cancelled the merge commit's run, and only then skipped its own jobs. Filtering has to happen at the trigger.
- **`vars.GITHUB_REPOSITORY` can never be set.** GitHub reserves the `GITHUB_` prefix for variable names, so the reference resolved to empty and shadowed the built-in. Commented out in both `publish.yml` and `publish-testing.yml`.
- **The Discord step carries `continue-on-error: true`,** and `send_discord_webhook` has no rate-limit handling: it POSTs each chunk in a loop and calls `raise_for_status()`, so a 429 raises and the failure is then swallowed.
- **Re-publishing a SHA returns 409,** which is what the preflight exists to prevent. There is no rollback route through the pipeline, because an older build cannot be re-published under a key that already exists.
- **`ACTIONS_STEP_DEBUG` is enabled,** so run logs are large. One failed `Publish` job's log was 16,780 lines.
- **`Tools/publish_multi_request.py` is diverged but unmarked.** `ROBUST_CDN_URL` is `https://cdn.triad-sector.com/` and `FORK_ID` is `Triad`, both ours rather than upstream's, with no `# Triad:` comment on either. A merge that touches those lines will not surface a conflict the way a marked edit would.
- **The fork has no CI.** `rebaserHEAD/Triad_Sector` has Actions enabled but zero secrets, zero variables, and zero runs to date. Branches pushed there are not validated; validation happens when a pull request opens against upstream.
- **`schedule` fires late under GitHub's queue load, sometimes by tens of minutes.** The `0 21 * * *` and `0 22 * * *` entries fired at 21:41 and 22:30 UTC on their first live day, not 21:00/22:00. The DST guard reads the real offset at execution time regardless, so a delayed fire still resolves correctly; it just means "5PM Eastern" is approximate by design, not just by season.

## Where the code lives

| Piece | Path |
|---|---|
| All workflows | `.github/workflows/`, 10 of the 28 files Triad-marked |
| Changelog generator | `Tools/changelog/changelog.js` |
| Discord changelog poster | `Tools/actions_changelogs_since_last_run.py` |
| CDN publish client | `Tools/publish_multi_request.py`, diverged from upstream but carrying no marker |
| Changelog data | `Resources/Changelog/Triad.yml` |
| RGA schema | `.github/Schemas/rga.yml` |
| Map file schema | `RobustToolbox/Schemas/mapfile.yml` |
| RSI validator | `RobustToolbox/Schemas/validate_rsis.py` |
| Map prototype checker | `.github/mapchecker/` |
| YAML linter project | `Content.YAMLLinter/Content.YAMLLinter.csproj` |
