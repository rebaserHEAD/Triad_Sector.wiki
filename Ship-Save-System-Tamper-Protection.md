**Status:** committed
**Verified:** 2026-08-07 against `fix/prod-error-sweep-2` @ `21089c15`, except the admin panel page size, re-checked 2026-08-19 against `feat/triad-drydock-system` @ `3c19023442`
**Scope:** the signing envelope, the key store, the load decision, permits, and the audit trail. What goes into the signed payload is on [Ship Save System Filtering](Ship-Save-System-Filtering); where signing sits in the flow is on [Ship Save System Pipeline](Ship-Save-System-Pipeline).

Saved ships live on the player's disk, so the server cannot assume the file it gets back is the file it sent. Tamper protection signs every save with a server-held RSA key and, in enforce mode, refuses to load anything that key did not sign. The authority is the server's own key, active or retired, not an admin trust flag.

## The envelope

A saved ship file is a YAML mapping wrapping the base64 ship data. The engine grid YAML is never written to a player's disk unwrapped.

| Key | Type | Signed | Contents |
|---|---|---|---|
| `version` | string | Marker | Always `1.0` |
| `signature` | base64 | n/a | PKCS#1 v1.5 signature over the SHA-256 hash of the ship bytes |
| `signaturePublicKey` | base64 | n/a | X.509 `SubjectPublicKeyInfo` of the signing key |
| `signatureOid` | string | Marker | Fixed constant, from `CryptoConfig.MapNameToOID("SHA256")` with a hardcoded fallback |
| `shipData` | base64 | Yes | UTF-8 engine grid YAML. The signed payload is exactly these bytes |
| `appraisal` | int | **No** | Save-time load price. Optional, display only |

The three signature keys are written only when the file is actually signed. `version` and `signatureOid` are equality markers: if either fails to match on read, the signature fields are not even parsed and the file is treated as unsigned.

Parsing is deliberately forgiving. `AuthenticatedShipFile.FromShipFile` falls back to treating the whole file as raw unsigned ship data when the document does not parse, when the root is not a mapping, or when `shipData` is absent. An old bare grid YAML therefore reads as an unsigned ship rather than an error.

## Signing

| Property | Value |
|---|---|
| Algorithm | RSA, 2048-bit, `RSA.Create()` |
| Signature | `SignHash` with `HashAlgorithmName.SHA256` and `RSASignaturePadding.Pkcs1` |
| Digest | SHA-256 over the ship bytes, computed lazily and cached |
| Key lifetime | Process-static, guarded by a lock, swapped on rotation with the old instance disposed |

Verification imports the envelope's own public key and checks the signature against it, which proves internal consistency and nothing else. Whether that key is trusted is a separate question answered by the key store.

> **Important:** `RSA.Create()` is used rather than `RSACryptoServiceProvider`. The latter is the Windows CAPI type and its key-size validation differs on Linux, which broke the CI runner.

The signer refuses to fabricate a key. If no key is installed, `SignShip` and the static key getters throw `InvalidOperationException` rather than generating an ephemeral keypair whose public half would never appear in the key table.

## The key store

The database holds the public half; the private half lives on the filesystem. A database compromise on its own yields no usable signing material.

| Artifact | Location |
|---|---|
| Key rows | `TriadShipyardSigningKeys`: `PublicKey`, `KeyId`, `CreatedAt`, `RetiredAt`, `Notes` |
| Private keys | `<triad.tamper_signing_keys_dir>/<KeyId>.pem`, PKCS#1 PEM |
| Key id format | `tamper-{yyyyMMddTHHmmssZ}-{guid}` |
| Permissions | Directory `0700`, file `0600` on Unix. Windows inherits the default ACL |

At bootstrap `GetOrCreateActivePrivateKeyAsync` resolves the newest non-retired row and handles three cases.

| Case | Behavior |
|---|---|
| Row with a `KeyId` and a file on disk | Loaded |
| Row with a null `KeyId` (pre-file-backing) | Auto-retired with a note, then a fresh key is generated |
| Row with a `KeyId` and no file | Throws. The server refuses to start |

> **Important:** a missing key file is fatal by design. Silently generating a replacement would orphan every ship signed by the lost key, so the operator has to either restore the file from backup or retire the row and rotate deliberately.

Rotation retires every active row, writes the new PEM before the database row so a failed disk write leaves no half-committed state, installs the new key into the running process, and adds it to the own-key set. The old key file stays on disk, and the retired row stays in the table, so ships signed by it still verify.

The own-key set is the load authority: hex SHA-256 of the `SubjectPublicKeyInfo` of every row, active and retired, held in memory. It is seeded by `PopulateOwnKeysAsync` at startup. A lookup before that completes falls back to one blocking database read that seeds the set and answers from it, so a ship signed during the boot window is never falsely rejected.

## Modes

`triad.tamper_mode` is a string. Unrecognised values fall back to `notify`.

| Mode | Signing | Auditing | Blocking |
|---|---|---|---|
| `off` | Still signs every save | `SaveSigned` rows only. Load and reject rows are suppressed | Never |
| `notify` | Yes | Everything | Never. Each state gets a descriptive event type |
| `enforce` | Yes | Everything | Rejects anything not signed by an own key, unless the player holds a permit |

Saving is unconditional: `SignSave` and `RecordSaveAsync` run regardless of mode, so a server can run at `off` during a rollout and still accumulate a signed population to switch over to.

## The load decision

`EvaluateLoad` returns whether to allow, the event type to log, and the popup string to show. Rows are evaluated in this order.

| Order | Condition | Allow | Event | Popup |
|---|---|---|---|---|
| 1 | Mode is `off` | Yes | `LoadVerifiedTrusted` | none |
| 2 | Signature valid and key is one of ours | Yes | `LoadVerifiedTrusted` | none |
| 3 | Mode is `notify`, no signature | Yes | `LoadUnsigned` | none |
| 4 | Mode is `notify`, signature invalid | Yes | `LoadInvalidSignature` | none |
| 5 | Mode is `notify`, valid but foreign key | Yes | `LoadVerifiedUntrusted` | none |
| 6 | Mode is `enforce`, player holds a permit | Yes | `LoadMigrated` | none |
| 7 | Mode is `enforce`, no signature | No | `LoadRejectedUnsigned` | `shipyard-tamper-blocked-unsigned` |
| 8 | Mode is `enforce`, signature invalid | No | `LoadRejectedInvalidSignature` | `shipyard-tamper-blocked-invalid-signature` |
| 9 | Mode is `enforce`, valid but foreign key | No | `LoadRejectedForeignKey` | `shipyard-tamper-blocked-untrusted-key` |

Row 9 is the forged-keypair case: a player who generates their own RSA key and re-signs an edited ship produces a file that verifies against itself. Under notify it is flagged as `LoadVerifiedUntrusted` and never treated as trusted; under enforce it is rejected.

Any exception escaping `EvaluateLoad` is caught at the call site and downgraded to the row 8 decision, so a malformed envelope cannot crash the network handler. `IsShipSigned` also returns false rather than throwing on a null or malformed public key, which closes a client-triggered denial of service.

## Migration permits

A permit is the rollout exception: a per-player bypass letting stragglers who never got a ship signed during the notify window load their old files once.

| Property | Value |
|---|---|
| Granted by | An admin, through the audit panel |
| Scope | One player. Not scoped to a specific ship or hash |
| Ends on | Admin revoke, or the player's session disconnecting |
| Effect | Under enforce, a non-our-key load is allowed and the load path re-signs the file with the active key |
| Storage | `TriadShipyardMigrationPermits`, upsert on player id, mirrored in an in-memory cache |

The re-signed envelope is pushed back to the client only after the load has succeeded, so a failed load leaves the player holding their original file. The cache is authoritative on the hot path; if it has not populated, `HasPermitFor` answers false, which rejects a legitimately permitted player until it does rather than admitting an unpermitted one.

## Audit events

Every decision writes a row to `TriadShipyardAuditEvents`.

| Value | Event | Written when |
|---|---|---|
| 0 | `SaveSigned` | Every save, in every mode |
| 1 | `LoadVerifiedTrusted` | Own-key load, or any load in `off` mode |
| 2 | `LoadVerifiedUntrusted` | Notify mode, valid signature from a foreign key |
| 3 | `LoadUnsigned` | Notify mode, no signature |
| 4 | `LoadInvalidSignature` | Notify mode, signature does not verify |
| 5 | `LoadMigrated` | Enforce mode, permitted player, file re-signed |
| 6 | `LoadRejected` | Empty payload, and pre-split rejections |
| 7 | `PermitGranted` | Admin grant |
| 8 | `PermitRevoked` | Admin revoke |
| 9 | `LoadRejectedUnsigned` | Enforce mode reject, no signature |
| 10 | `LoadRejectedInvalidSignature` | Enforce mode reject, bad signature |
| 11 | `LoadRejectedForeignKey` | Enforce mode reject, foreign key |

Values 9 to 11 were split out of `LoadRejected` so the admin feed can name the reason. They are new integers on an integer-backed column and needed no migration. Value 6 is kept for the empty-payload case and for back-compatibility with older rows.

Row fields worth knowing: `At` is always UTC, `ShipHash` is the SHA-256 of the ship bytes and defaults to empty rather than null so a hashless row cannot fail the insert and roll back its whole batch, `SigningKeyId` is a loose reference and deliberately not a foreign key so audit history outlives key rotation, and `AdminUserId` is set only on permit rows.

## Audit plumbing

Audit writes never block the game thread. Events go into a bounded channel and a background consumer drains them.

| Property | Value |
|---|---|
| Channel capacity | 10,000, `DropNewest` on overflow |
| Batch size | 64 per transaction |
| Retry | 4 attempts, backoff 200 ms, 400 ms, 800 ms, then the batch is dropped with an error log |
| Shutdown | The tick thread waits up to 5 seconds for the consumer to drain, then cancels |
| Live feed | The consumer sets a flag, the main-thread `Update` reads and clears it, then fans out to every open panel |

The flag is deliberately coalescing: many committed batches between ticks collapse into one panel refresh, and marshaling through `Update` keeps every UI state update on the main thread.

## Admin surface

| Surface | Access | Notes |
|---|---|---|
| `tamperaudit` | `AdminFlags.Admin` | Opens the audit EUI. Player-only, not runnable from the server console |
| Audit feed | Same panel | Scoped to one round, with round-time bounds, player, event type, and ship name filters |
| Permit grant and revoke | Same panel | Writes a permit row and a `PermitGranted` or `PermitRevoked` audit row |

Page size is requested by the client in each audit page message and clamped server-side to 1-500. The server field it lands in starts at `50`, so that is the effective default until the panel asks for something else. The panel resolves player and admin names from live sessions first and the database second, falling back to a short guid in the render layer.

> **Note:** this page previously described the default as coming from a `triad.tamper_admin_page_size` cvar. Nothing ever read that cvar and it was removed on 2026-08-19; the clamp was real, the cvar was not.

## Client-side guards

The client trusts the server less than the file layout suggests. Two server-to-client messages touch the player's disk, and both are gated by an allow-list the client itself populates.

| Guard | Mechanism |
|---|---|
| Delete allow-list | A path is only actionable if the client vouched for it via `MarkShipPathAsDeletable` when sending a load request |
| Consumption | `DeleteLocalShipFileMessage` consumes the entry; `MigrateShipFileMessage` checks it without consuming, so migrate-then-delete works |
| Traversal | Every path segment is checked for `..` explicitly rather than trusting `ResPath` normalization |
| Cache | Both the raw and normalized path keys are dropped from the in-memory cache after a migrate, so the next load reads the new envelope |

Without the allow-list a hostile or compromised server could name any `UserData` path in a migrate message and overwrite it.

## Known edges

**Several audit columns are wired but never populated.** Both call sites pass `null` for `serverName`, `vesselId`, `mapId`, `deedHolderEntity`, and `signingKeyId`, and both load call sites pass `null` for `loadTimeAppraisal`. The columns exist and the panel reads them; the write sites do not fill them.

**The appraisal is outside the signature by design.** It can be edited on disk without breaking verification. It changes the price shown in the load list and nothing else, because the charge is recomputed from the loaded grid.

**Off mode still signs and still writes save rows.** Only load and reject rows are suppressed. A server sitting at `off` accumulates signed ships, which is what makes a later switch to `enforce` survivable.

**A permit is per-player, not per-ship.** While it is held, that player can load any non-our-key ship, not only the one an admin was looking at when they granted it. It clears on disconnect, which bounds the exposure to one session.

**The server refuses to start without its key.** If the signing key cannot be loaded, `BootstrapKeyAsync` calls `IBaseServer.Shutdown`. Running without a key would make every save throw and would make the whole model meaningless, so the failure is loud.

## Where the code lives

| Piece | Path |
|---|---|
| Envelope format, signing, verification | `Content.Server/_Triad/Shipyard/AuthenticatedShipFile.cs` |
| Policy, decisions, audit queue | `Content.Server/_Triad/Shipyard/TriadTamperPolicyService.cs` |
| Key store | `Content.Server/_Triad/Shipyard/Persistence/TriadShipyardKeyStore.cs` |
| Permit store | `Content.Server/_Triad/Shipyard/Persistence/TriadShipyardPermitStore.cs` |
| Audit log store | `Content.Server/_Triad/Shipyard/Persistence/TriadShipyardAuditLogStore.cs` |
| Store interfaces and filters | `Content.Server/_Triad/Shipyard/Persistence/` |
| Admin panel, server side | `Content.Server/_Triad/Shipyard/Admin/TriadTamperAdminEui.cs` |
| Admin panel, client side | `Content.Client/_Triad/Shipyard/Admin/` |
| Panel registry and live feed | `Content.Server/_Triad/Shipyard/Admin/TriadTamperAdminEuiRegistry.cs` |
| `tamperaudit` command | `Content.Server/_Triad/Shipyard/Admin/TamperAuditCommand.cs` |
| Panel messages and DTOs | `Content.Shared/_Triad/Shipyard/Admin/TriadTamperAdminMessages.cs` |
| Database models and event enum | `Content.Server.Database/Model.cs` |
| Migrations | `Content.Server.Database/Migrations/Postgres/20260531222138_AddTriadTamperProtection.cs`, `Content.Server.Database/Migrations/Sqlite/20260531222152_AddTriadTamperProtection.cs` |
| Tests | `Content.IntegrationTests/Tests/_Triad/Shipyard/TamperProtection/` |
