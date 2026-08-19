**Status:** committed
**Verified:** 2026-08-07 against `fix/prod-error-sweep-2` @ `21089c15`, except the knobs table, re-checked 2026-08-19 against `feat/triad-drydock-system` @ `3c19023442`
**Scope:** how a deeded ship grid becomes a file and comes back, and why the pipeline is shaped the way it is. Ship purchase, ship sale, the shipyard economy, and the offline-owner ship reaper are out of scope.

Ship saving lets a player store their deeded ship at a shipyard console, keep the resulting file on their own machine, and call the same ship back in a later round. This page is the hub: what the pieces are, how they hook together, and which design choices explain the behavior people hit in play. The three reference pages below carry the tables.

- [Ship Save System Pipeline](Ship-Save-System-Pipeline) is the ordered walk through both directions.
- [Ship Save System Filtering](Ship-Save-System-Filtering) is every rule that decides what survives.
- [Ship Save System Tamper Protection](Ship-Save-System-Tamper-Protection) is the signing envelope and its audit trail.

This system is being replaced. [Drydock System Design](Drydock-System-Design) is what replaces it and [Ship Save Retirement Design](Ship-Save-Retirement-Design) is the order it comes out in. Everything on this page describes what runs today and stays accurate until that retirement completes.

> **Note:** on `origin/main` @ `ec7d1b0` the shipyard files differ from the verified branch only in `[Dependency]` field modifiers, so every behavior described here holds on both.

## The shape of the machine

The save path is server-authoritative and the storage is client-side. The server serializes the live grid, signs the result, and pushes it down the network to the player, who writes it into their own `UserData`. The server keeps no copy of the ship. On load the player pushes the file back up and the server decides whether to trust it.

```mermaid
flowchart LR
    A[Console save press] --> B[Gates: deed, organics, limits]
    B --> C[Purge live grid]
    C --> D[SerializeEntitiesRecursive]
    D --> E[YAML sanitizer]
    E --> F[Sign envelope]
    F --> G[Client writes /Exports]
    G -.player keeps file.-> H[Console load press]
    H --> I[Evaluate signature]
    I --> J[Temp file, TryLoadGrid]
    J --> K[Post-load fixups]
    K --> L[Charge, deed, dock]
```

Four systems own the moving parts. `ShipyardGridSaveSystem` runs the save side, `ShipSaveYamlSanitizer` rewrites the serialized document, `TriadTamperPolicyService` signs and adjudicates, and `ShipFileManagementSystem` is the client-side file store. The load side re-enters the ordinary shipyard purchase machinery in `ShipyardSystem`, which is why a loaded ship arrives docked at the console's grid exactly like a bought one.

## What actually gets written

The save is an engine grid file, the same format `savegrid` produces. The engine writes each entity as a delta against its prototype: only fields that differ from the prototype are serialized, and everything else is reconstituted at load from the prototype as it exists in that server build. Nothing about that is Triad-specific, and it is the single fact that explains most of the system's behavior.

The consequence is that a saved ship is not a snapshot of state, it is a set of edits layered over whatever the prototypes say tomorrow. A prototype change between save and load silently rewrites the loaded ship. That is usually what you want, because it lets a saved ship pick up balance and sprite changes, and it is occasionally exactly not what you want, because a player's carefully restocked vending machine comes back at prototype defaults.

## Two filter layers, and why there are two

Neither the engine serializer nor the prototype delta drops anything on its own. Everything that goes missing from a saved ship is dropped by one of two hand-maintained layers we own.

The **purge** runs first, on live entities, before serialization. It is deny-by-default: every loose entity on the grid is deleted unless a rule keeps it. It operates on components and transform state, so it can ask questions like "is this anchored" and "is this inside a machine" that the serialized document no longer answers cleanly.

The **sanitizer** runs second, on the serialized YAML tree, after the engine has written it. It drops whole entity nodes, strips component nodes, and blanks individual fields. It works on the document because some of what it removes only exists once serialized, and because rewriting a `MappingDataNode` is cheaper and safer than mutating a live grid you are about to delete.

Both layers are curated tables, not derived rules. A component that needs to be stripped and is not in the table stays in the save; an entity type that needs to survive and carries no keep-marker gets deleted. Every new important loose item type is a latent data-loss bug until someone marks it. This is the same fragility in both layers, and it is inherent to a baseline-plus-delta persistence model applied to a fork where players modify their ships heavily.

## The file lives on the client

There is no server-side ship library. `SendShipSaveDataClientMessage` hands the envelope to the player's client, which writes it under `/Exports` in `UserData`. Loading sends the whole file back up in `ShipyardConsoleLoadMessage`.

That design gives players durable ownership of their ships across server wipes, and it hands them a file they can edit. Tamper protection exists to close that hole: the server signs every save with its own RSA key and, in enforce mode, refuses to load anything that key did not sign. The authority is the server's own key, active or retired, not an admin trust flag, so a player who forges their own keypair and re-signs an edited ship is rejected rather than trusted.

## Vocabulary

| Term | Meaning |
|---|---|
| Envelope | The outer YAML document holding the signature, public key, and base64 ship data |
| Ship data | The inner engine grid YAML, base64 encoded inside the envelope |
| Purge | Deletion of live entities on the grid before serialization |
| Sanitizer | Rewriting of the serialized YAML document after serialization |
| Keep-marker | `HLPersistOnShipSave`, the per-prototype opt-in that survives the purge |
| Persistent storage root | A container whose contents survive the purge, such as a stash or a machine |
| Own key | A signing key this server generated, active or retired, and therefore trusts |
| Permit | A per-player bypass letting one player load non-our-key ships under enforce |
| Appraisal | Grid price times `triad.load_ship_price`, stored in the envelope for display and recomputed at load for the charge |

## The knobs

| Knob | Default | Effect |
|---|---|---|
| `shuttle.shipyard` | `true` | Master switch for the shipyard console, and therefore for save and load |
| `triad.load_ship_price` | `0.3` | Fraction of grid appraisal charged to call a ship back |
| `triad.tamper_mode` | `notify` | `off`, `notify`, or `enforce`. Unrecognised values fall back to `notify` |
| `triad.tamper_signing_keys_dir` | `./triad-signing-keys` | Directory holding the private-key PEM files |

Per-console gating is prototype-side rather than cvar-side: `ShipSaveWhitelist` and `ShipSaveBlacklist` on `ShipyardConsoleComponent` decide who may use save and load at all, and the client hides the whole save and load strip for a player who fails the check.

## Where the code lives

| Piece | Path |
|---|---|
| Save orchestration and purge | `Content.Server/_Triad/Shipyard/ShipyardGridSaveSystem.cs` |
| YAML sanitizer | `Content.Server/_HL/Shipyard/ShipSaveYamlSanitizer.cs` |
| Console save and load handlers | `Content.Server/_Triad/Shipyard/ShipyardSystem.Triad.Consoles.cs` |
| Load-from-YAML and post-load fixups | `Content.Server/_Triad/Shipyard/ShipyardSystem.Triad.cs` |
| Shipyard console subscriptions | `Content.Server/_NF/Shipyard/Systems/ShipyardSystem.cs` (Triad-marked) |
| Signing envelope | `Content.Server/_Triad/Shipyard/AuthenticatedShipFile.cs` |
| Tamper policy and audit queue | `Content.Server/_Triad/Shipyard/TriadTamperPolicyService.cs` |
| Client file store | `Content.Client/_Triad/Shipyard/Save/ShipFileManagementSystem.cs` |
| Console UI wiring | `Content.Client/_NF/Shipyard/BUI/ShipyardConsoleBoundUserInterface.cs` (Triad-marked) |
| Marker components | `Content.Shared/_Triad/Shipyard/Save/`, `Content.Shared/_HL/Shipyard/` |
| Cvars | `Content.Shared/_Triad/CCVar/CCVars.Triad.cs` |
