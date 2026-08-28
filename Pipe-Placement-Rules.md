**Status:** committed
**Verified:** 2026-08-28 against `feat/triad-drydock-system` @ `05f71e99`
**Scope:** every rule that decides whether an atmos pipe or pipe-bearing device may be placed on a tile, where it lands, how it faces, and which layer it takes, across the three hand paths and the RPD path. Removal, layer changes after placement, and pipe networking are out of scope. What the RPD should do about the rows where it differs is on [RPD Placement Parity Design](RPD-Placement-Parity-Design).

Hand placement is the contract. Every rule below is stated as the hand path enforces it, with the code that enforces it, and then the RPD column records what the RPD does today. Where the RPD column says **diverges**, the divergence is a fact about the current code, not a decision; the design page holds the decisions. Tests under `Content.IntegrationTests/Tests/RPD/` cite rules by the `P` number in the first column.

## The four placement paths

| Path | Trigger | Commit point | Anchors via |
|---|---|---|---|
| Construction menu | crafting UI, `AlignAtmosPipeLayers` or `SnapgridCenter` ghost, click | `TryStartStructureConstruction` then `Construct` then `SpawnAttachedTo` | `Transform.anchored: true` on the prototype; no `AnchorAttemptEvent` |
| Wrench a loose pipe | wrench on an unanchored pipe item | `AnchorableSystem.TryAnchor`, do-after, `OnAnchorComplete` | `AnchorEntity` after `AnchorAttemptEvent` |
| Screwdriver layer change | screwdriver on an anchored pipe | `AtmosPipeLayersSystem.SetPipeLayer` | already anchored; unanchors itself on conflict |
| RPD | click with an RPD recipe selected, `AlignRPDAtmosPipeLayers` ghost | `RCDSystem.OnAfterInteract`, do-after, `FinalizeRCDOperation` then `SpawnAttachedTo` | `Transform.anchored: true` on the prototype; no `AnchorAttemptEvent` |

Only the wrench path raises `AnchorAttemptEvent`, so only the wrench path gets the pre-anchor checks other systems hang on it (`SubFloorHide`, `PipeRestrictOverlap`, `GasPortable`, `AnchorableStorage`, `Defusable`). The construction menu and the RPD both rely on the `AnchorStateChangedEvent` backstops instead. That asymmetry is upstream's, not ours, and it is why the RPD can place under an intact floor (P8).

## Rules

Each rule is one row. "Hand" is the construction-menu path unless a rule names the wrench path explicitly.

| Rule | Statement | Hand enforcement | RPD today |
|---|---|---|---|
| P1 | The placement resolves to a grid tile; the pipe is parented to that grid. | Ghost snaps to the nearest tile within 2 tiles (`SearchBoxSize` in `AlignAtmosPipeLayers`); server takes the ghost coordinates as sent | Same: `TryGetMapGridData` snaps within 1.75 tiles, then falls back to the grid the user stands on. **Conforms** |
| P2 | The pipe sits at the tile center. | `SnapgridCenter` sets `MouseCoords` to tile center plus `PlacementOffset`; the engine re-snaps on anchor (`AnchorEntity`) | `GridTileToLocal` at spawn. **Conforms** |
| P3 | Rotation is cardinal and grid-local. The ghost's direction is the direction that ships. | Server snaps `angle.GetCardinalDir().ToAngle()` when `canRotate` (default true); ghost stores grid-local `dir` | `direction.ToAngle()` from `RCDDoAfterEvent.Direction`, applied in the `SpawnAttachedTo` call so the anchor-time check sees it. **Conforms on the server; diverges on the client**, see G3 on the design page: the client only re-sends its direction when its own cached value changes, so a freshly held RPD can ship South while the ghost shows the previous tool's direction |
| P4 | The tile must hold a tile. An empty (space) tile cannot be anchored to; the engine refuses (`AddToSnapGridCell` returns false on `Tile.IsEmpty`). | No recipe condition on any pipe recipe, so the construction menu will spawn the pipe on a space tile and it lands **unanchored** as a loose item | Refuses before spawning: pipe recipes carry no `CanBuildOnEmptyTile` rule, so `IsConstructionLocationValid` rejects an empty tile with `rcd-component-cannot-build-on-empty-tile-message`. **Stricter than hand, and correct** |
| P5 | No two pipe nodes on one tile may share a pipe direction on the same layer. Different layer or perpendicular direction coexist. | `PipeRestrictOverlapSystem.OnAnchorStateChanged` unanchors on overlap after spawn (`PipeNodesOverlap`: `(dir & otherDir) != 0 && layer == otherLayer`). Wrench path additionally cancels in `OnAnchorAttempt` | Pre-checks with `WouldPlacementOverlap` in `RPDConflictSystem.OnConstructAttempt` using `RPDComponent.CurrentLayer`, then the same anchor-time backstop. **Conforms** |
| P6 | The layer is picked by cursor position inside the tile: within 0.25 tile of center (`MouseDeadzoneRadius`) is Primary; outside, the NE/E screen quadrant is Secondary and SW/W is Tertiary, corrected for eye and grid rotation. The layer is realised by spawning the alternative prototype for that layer, which carries `pipeLayer` as prototype data so it is live before the anchor-time check. | `AlignAtmosPipeLayers.AlignPlacementMode`, alternative from `ConstructionPrototype.AlternativePrototypes[(int)layer]` | Same math in `RPDLayerMath.PickLayer` (a copy; both files must agree), alternative from `AtmosPipeLayersComponent.AlternativePrototypes`, swapped in by `RPDSystem.OnObjectSpawnAttempt`. **Conforms on the math; diverges on when the layer is read**, see P11 |
| P7 | Recipes without layers (`noLayers` on the RPD side, no `alternativePrototypes` on the hand side) always place on Primary. Manifolds are `pipeLayersLocked` and span all three. | `SnapgridCenter` placement, no alternative lookup | `NoLayers` skips the alternative lookup and the overlap veto. **Conforms** |
| P8 | Placement under an intact floor tile is allowed; the pipe spawns covered (`SubFloorHide`). Wrenching a loose pipe onto a covered tile is refused (`SharedSubFloorHideSystem.OnAnchorAttempt`). | No recipe condition; `SpawnAttachedTo` with `anchored: true` never raises `AnchorAttemptEvent` | Same mechanism; the RPD's t-ray (`TrayScanner`, range 2) shows what is already there. **Conforms, and intentional** (user decision 2026-08-03) |
| P9 | Plain pipe segments (straight, bend, T, fourway, half, manifold) may be placed under walls and other dense structures. All 16 pipe recipes set `canBuildInImpassable: true`. | Range predicate ignores the target tile's blockers when `canBuildInImpassable` | `PipeStraight`, `PipeBend`, `PipeFourway` carry no `collisionMask`, so anything goes. `PipeTJunction`, `PipeHalf`, `ManifoldGas` carry `collisionMask: Impassable`, so the RPD **refuses those three under a wall while the hand allows them. Diverges** |
| P10 | Pipe-bearing devices (pumps, valves, vents, scrubbers, injectors, filters, mixers, ports, radiators, sensors) may not be placed under walls, and may not share a tile with another `Unstackable`-tagged entity. Every atmos device prototype carries `Tag: Unstackable`. | `canBuildInImpassable: false` so the wall blocks the range ray; `!type:NoUnstackableInTile` on the recipe; wrench path repeats it in `AnchorableSystem.AnyUnstackable` | `collisionMask: Impassable` covers the wall half. Nothing checks `Unstackable`: device fixtures have no collision layer, so the collision loop skips them, and the identity guard is bypassed for layer-capable recipes. **The RPD will stack a pump on a vent when their pipe nodes do not overlap. Diverges** |
| P11 | Position, rotation and layer are fixed at the commit click. Cursor movement after the click changes nothing. | Ghost is a static entity; `TryStartStructureConstruction` reads its transform once | `RCDDoAfterEvent` captures `Location` and `Direction`, but the layer is read live from `RPDComponent.CurrentLayer` at validation and at spawn, and the client streams that field on every cursor move. Any recipe with a non-zero delay (`Alarm` is `delay: 1`; every pipe recipe is `delay: 0`, which the do-after system fires instantly) can therefore land on a different layer than clicked. **Diverges** |
| P12 | The placement must be in interaction range and unobstructed from the user. | `InRangeUnobstructed(user, mapPos, predicate)` server-side; ghost allowed at 20 tiles | `AfterInteractEvent.CanReach`, then `InRangeUnobstructed` at click, every do-after tick, and completion. **Conforms** |
| P13 | Only one placement per tile per commit; the second click on the same tile with the same recipe and layer is rejected by P5. | Ghost dedupe (`GhostPresent`) then P5 | `CancelDuplicate: false, BlockDuplicate: false` on the do-after, so two clicks queue two do-afters; the second is rejected by P5 at completion. **Conforms** |
| P14 | Cost is paid once, at commit. | 1 steel per segment, 2 for a manifold, from the graph edge | `cost` charges from the recipe, consumed in `OnDoAfter` after a successful finalize. **Conforms** |
| P15 | Colour is prototype default. | No hand mechanism | `RPDPipeColorSystem` stains via `AtmosPipeColorComponent` after spawn, from the palette key the client picked. **RPD-only feature, by design** |

> **Important:** P5 is the only structural conflict rule for pipes. A tile can hold up to three straights of one orientation (one per layer) plus three perpendicular ones, plus a manifold. That is upstream's layer model and it is what both paths implement.

## Where the code lives

| Concern | File |
|---|---|
| Hand ghost, layer pick, alternative swap | `Content.Client/Atmos/AlignAtmosPipeLayers.cs` |
| Hand ghost spawn and rotation convention | `Content.Client/Construction/ConstructionSystem.cs` |
| Hand server commit | `Content.Server/Construction/ConstructionSystem.Initial.cs` |
| Wrench path | `Content.Shared/Construction/EntitySystems/AnchorableSystem.cs`, `Content.Shared/_Triad/Construction/AnchorableSystem.Triad.cs` |
| Overlap predicate and both backstops | `Content.Server/Atmos/EntitySystems/PipeRestrictOverlapSystem.cs` |
| Layer model and screwdriver path | `Content.Shared/Atmos/Components/AtmosPipeLayersComponent.cs`, `Content.Shared/Atmos/EntitySystems/SharedAtmosPipeLayersSystem.cs`, `Content.Server/Atmos/EntitySystems/AtmosPipeLayersSystem.cs` |
| Under-floor gating | `Content.Shared/SubFloor/SharedSubFloorHideSystem.cs`, `Content.Shared/SubFloor/SubfloorReachComponent.cs` |
| Hand recipes and graph | `Resources/Prototypes/Recipes/Construction/utilities.yml`, `Resources/Prototypes/Recipes/Construction/Graphs/utilities/atmos_pipes.yml` |
| RCD pipeline the RPD rides on | `Content.Shared/RCD/Systems/RCDSystem.cs`, `Content.Shared/RCD/RCDPrototype.cs`, `Content.Shared/RCD/RCDEvents.cs`, `Content.Shared/RCD/Components/RCDComponent.cs` |
| RPD ghost and layer streaming | `Content.Client/RPD/AlignRPDAtmosPipeLayers.cs`, `Content.Client/RCD/RCDConstructionGhostSystem.cs`, `Content.Client/RPD/RPDLayerGuide.cs` |
| RPD server side | `Content.Shared/RPD/Systems/RPDSystem.cs`, `Content.Shared/RPD/RPDLayerMath.cs`, `Content.Server/RPD/RPDConflictSystem.cs`, `Content.Server/RPD/RPDPipeColorSystem.cs` |
| RPD recipes and tool | `Resources/Prototypes/_Triad/RPD/rpd.yml`, `entity/RPD` |
| Existing tests | `Content.IntegrationTests/Tests/RPD/RPDCoexistenceTest.cs`, `RPDVentLayerTest.cs`, `RPDDeconstructTargetTest.cs` |
