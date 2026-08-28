**Status:** published
**Verified:** 2026-08-28 against `fix/rpd-placement-parity` (base `upstream/main` @ `28a22a6c`, parity change not yet committed; re-stamp with its commit)
**Scope:** closing every row on [Pipe Placement Rules](Pipe-Placement-Rules) where the RPD diverges from hand placement, and the two client-side bugs (rotation desync, layer read after commit) that make placements land wrong. Deconstruction behaviour and the colour feature are out of scope; both stay as they are.

The RPD is a construction-menu accelerator, not a different rule book. Its value is speed, compressed-matter cost, placement under floors without lifting tiles, a limited t-ray, and pre-coloured pipe. Everything else should be indistinguishable from building the same thing from the menu. **The construction menu is the canon** (user, 2026-08-28): if the menu lets you place it, the RPD lets you place it, and where the wrench path is stricter than the menu, the RPD follows the menu.

## Why

Every divergence is a way to build something by RPD that a wrench cannot, or to build something other than what the ghost showed. Both erode trust in the tool, and the second one is the class of bug players report as "the RPD is broken" without being able to say why.

## Gaps

| Gap | Rule | What happens | Root cause |
|---|---|---|---|
| G1 | P10 | RPD stacks two `Unstackable` devices on one tile when their pipe nodes do not overlap (a pump beside a vent, a filter on a scrubber) | `RCDSystem.IsConstructionLocationValid` has no `Unstackable` check; device fixtures have no collision layer so the mask loop never sees them; the identity guard is bypassed for layer-capable recipes |
| G2 | P9 | RPD refuses `PipeTJunction`, `PipeHalf`, `ManifoldGas` under walls; hand allows them | `collisionMask: Impassable` on those three rows of `rpd.yml`; the other three pipe rows have none |
| G3 | P3 | A freshly held RPD (or one held after using the construction menu or another RCD) spawns South-facing while the ghost shows the previous direction, until the player rotates once | `RCDConstructionGhostSystem._placementDirection` is a single client-side cache across all tools, and the rotation event is only sent when that cache changes; the server's `RCDComponent.ConstructionDirection` is per-tool and defaults South. `PlacementManager.Clear()` does not reset `Direction` either |
| G4 | P11 | Moving the cursor during a delayed placement changes the layer the pipe lands on | `RPDComponent.CurrentLayer` is streamed live and read at spawn; `RCDDoAfterEvent` carries no layer |
| G5 | P16 | RPD places an air alarm in open floor, facing any direction; hand requires a wall behind it and the user in front | `Alarm` recipe has no rule for it and `RCDSystem` has no wall-mount check; `WallmountCondition` lives on the construction side only |

Five things broke that: two data gaps in the recipe file, one missing server check, one client cache that lied, and one wall-mount nobody was checking the wall for. All five are closed on `fix/rpd-placement-parity`; the gaps table is kept as the record of what was wrong.

## Decisions

Ranked by what fixes the most for the least. All five are small; the point of ranking is the order of the PR commits.

**D1, G3 first, it is the one players hit every time.** Send the rotation on tool swap: in `RCDConstructionGhostSystem.Update`, when `_lastHeldRcd` changes, also reset `_placementDirection` to a sentinel so the next frame re-sends, or compare against `rcd.ConstructionDirection` (it is networked) instead of the local cache. The second is the honest fix: the networked field is the truth, the cache is a guess. Locked: compare against the networked field, keep the cache only as a rate limiter.

**D2, G4.** Add `Layer` to `RCDDoAfterEvent` (a `[DataField]`, `AtmosPipeLayer`, default Primary), populate it in `OnAfterInteract` from `RPDComponent.CurrentLayer` via the existing `RCDConstructionAttemptEvent` or a new by-ref event, and have `RPDConflictSystem` and `RPDSystem.OnObjectSpawnAttempt` read the captured value instead of the live one. `RCDDoAfterEvent` is engine-serialized; a new field with a default is wire-compatible within one build. Open: whether to route the captured layer through `RCDObjectSpawnAttemptEvent` (add a field) or keep a parallel `RPDComponent.CommittedLayer`. The event field is cleaner; the component field avoids touching `RCDEvents.cs` again.

**D3, G1 and the general mechanism.** Give every `rcd` recipe a `constructionRecipe` naming its menu twin, and have `IsConstructionLocationValid` run the twin's own `conditions` (`NoUnstackableInTile`, `WallmountCondition`, whatever the menu declares) with the RCD's placement direction, plus add the `Impassable` mask when the twin is not `canBuildInImpassable`. One data field, one loop, and the RCD cannot drift from the menu because it evaluates the menu's rules. Plain RCD recipes name no twin and are untouched. Locked. A first cut keyed on the entity's `Unstackable` tag instead; that matched the wrench, not the menu, and the manifold showed the difference (tagged, but stackable from the menu).

**D4, G2.** Drop `collisionMask` from every row of `rpd.yml`; the twin's `canBuildInImpassable` supplies it. Locked.

**D5, G5.** Keep `Alarm` on the roster and point it at `AirAlarmFixture` as its twin, so D3 runs the menu's `WallmountCondition` for it: wall behind, operator in front, not facing an adjacent wall. Locked. A first cut removed the recipe instead; the canon says the menu can build an alarm, so the RPD can.

## Rejected

- **Routing RPD placement through `AnchorableSystem.TryAnchor` to get every `AnchorAttemptEvent` check for free.** Rejected 2026-08-03: it would also pick up `SubFloorHide.OnAnchorAttempt` and kill under-floor placement, which is the feature.
- **Making the identity guard layer-aware instead of bypassing it.** The guard compares prototype ids, and the alternative prototypes have different ids per layer, so it would pass two Primary straights of different id families and fail nothing useful. P5 already covers pipes; G1 is about devices and is a tag question, not an id question.

## Verification status

The gaps were found by reading and the fixes are held by integration tests (18 of 18 in `Content.IntegrationTests/Tests/RPD/` green on 2026-08-28, 7 of them new). None of it has been reproduced in a running client yet. G3 still needs the in-game check, before and after: hold a construction-menu ghost, rotate, swap to a fresh RPD and place without touching R. G4 gets the in-game check on `Alarm` (the one delayed recipe): click, then drag the cursor across the tile during the one-second delay; the alarm must land on the layer aimed at the click. G5 gets one too: an alarm placed by RPD must refuse open floor and accept a wall behind it.

Tests, each named for the rule it holds:

| Test | Rule | Asserts |
|---|---|---|
| `RPDPlacementRulesTest.P10_RejectsSecondUnstackableOnTile` | P10 | pump on a tile holding a vent, perpendicular, different layers: `IsConstructionLocationValid` is false, via the pump twin's `NoUnstackableInTile` |
| `RPDPlacementRulesTest.P9_P10_EveryRecipeNamesItsHandTwin` | P9, P10 | every `rcd` recipe on the RPD names a `constructionRecipe` that resolves, and carries no hand-written `collisionMask` |
| `RPDPlacementRulesTest.P10_ManifoldStacksLikeTheMenu` | P10 | manifold on a tile holding an East-facing Secondary vent: `IsConstructionLocationValid` is true, because the menu recipe has no `NoUnstackableInTile` |
| `RPDPlacementRulesTest.P11_CommittedLayerSurvivesCursorMove` | P11 | commit at Secondary (`RCDPlacementCommitEvent` stamps it), move `CurrentLayer` to Tertiary, then `RCDObjectSpawnAttemptEvent` with the committed layer resolves `GasPipeStraightAlt1`. Tests the event plumbing, not a live do-after |
| `RPDPlacementRulesTest.P6_LayerMathMatchesHandPlacement` | P6 | `RPDLayerMath.PickLayer` against a table of offsets and rotations that the hand mode's inline math was evaluated on |
| `RPDPlacementRulesTest.P4_RefusesEmptyTile` | P4 | space tile: `IsConstructionLocationValid` is false |
| `RPDPlacementRulesTest.P16_WallMountTwinsCarryWallmountCondition` | P16 | every `rcd` recipe whose entity carries `WallMount` names a twin that declares `WallmountCondition` |

G3 has no integration-test surface (it is client input state); it gets the in-game check and a comment on the field. `WallmountCondition` under the RPD has no test either: it raycasts against live physics from the user's position, which the pooled test map does not stage cheaply, so G5 is held by the twin-declares-the-condition test plus the in-game check.

## Open questions

- Does the hand path's behaviour on a space tile (P4: spawns a loose pipe) want a `TileNotBlocked` condition upstream-style, or is that upstream's problem? Not ours to fix in this PR; noted so nobody "fixes" the RPD to match it.
- Same question for the four recipes upstream forgot `NoUnstackableInTile` on (P10: `GasDualPortVentPump`, `HeatExchanger`, `HeatExchangerBend`, `GasPipeManifold`). The RPD follows the menu, so it stacks those four too. If we decide the menu is wrong, the fix is four YAML lines on the menu recipes and the RPD inherits it for free; nothing in `rpd.yml` needs to change.
- With `Alarm` gone (D5), every remaining RPD recipe is `delay: 0` and G4 has no live surface. D2 still lands: the next delayed recipe anyone adds would reopen it silently.

## Upstream surface

`RCDSystem.cs` and `RCDEvents.cs` are upstream files with `// Triad:` seams already; D2 and D3 add to those seams. `rpd.yml` and everything under `Content.Shared/RPD/`, `Content.Server/RPD/`, `Content.Client/RPD/` is ours. `RCDConstructionGhostSystem.cs` is upstream with Triad seams; D1 lands inside the existing tool-swap block.
