# Storage access migration

Use this workflow when a user asks to protect sensitive files on an existing Webdev project or migrate an existing project from `legacy_all` to `strict_public_only`. For baseline V2 storage rules, see [Storage](storage.md).

## Config-plane operations

Invoke these project-scoped operations with `webdev.config` (no project segment in `path`):

| Method and path | Purpose |
| --- | --- |
| `GET storage/gateway` | Returns current `mode` (`legacy_all` or `strict_public_only`), object counts (`public_object_count`, `private_object_count`, `legacy_root_object_count`), up to 50 `sample_legacy_root_keys`, and `truncated` (`true` when the bucket exceeds the 10,000-object preflight scan cap). |
| `POST storage/move` | Moves up to 100 V2 objects within the same project (`{ "items": [{ "from_key": "...", "to_key": "..." }], "overwrite": false }`). Performs S3 copy, size verification, source deletion, and best-effort CloudFront invalidation. Moving any `private/*` object out of `private/` returns `409 confirmation_required` with an interactive user confirmation card (`agent_pause`); yield and wait for `storage_move_confirmation_completed` without repeating the request. |
| `PUT storage/gateway` | One-way upgrade to `strict_public_only` (`{ "mode": "strict_public_only", "force": false }`). Downgrading from `strict_public_only` to `legacy_all` is forbidden. Upgrading without `force: true` is blocked with `storage_gateway_preflight_blocked` while any unclassified root objects remain or when `truncated` is `true`. |

## Choose the right path

**Preserve compatibility and never widen access silently:** On an existing `legacy_all` project, default to **Path A** (move only the requested sensitive categories into exact top-level `private/` and keep `storage_gateway_mode` unchanged) so existing public assets stay intact. Use **Path B** (`strict_public_only`) only when the user explicitly requests whole-site default-deny enforcement and approves the asset inventory. Never move existing `private/*` objects out of `private/` merely to troubleshoot a `404` without first explaining which files would become publicly addressable and obtaining explicit owner confirmation (`strict_public_only` is a one-way upgrade and cannot be downgraded back to `legacy_all`).

### Path A: Low-friction protection of specific private files (stay in `legacy_all`)

Use this when the user wants to lock down sensitive files immediately without auditing every legacy public asset (also prefer Path A if platform-managed writes such as `generate_image`, GameDev releases, or `manus-upload-file --webdev` in the current environment still emit paths outside `public/`):

1. Identify sensitive keys in the codebase, database, and `GET storage/gateway`. If many objects are affected or any file's sensitivity is ambiguous, present the inventory and confirm with the user before moving objects or updating the database.
2. Move retained sensitive objects into the **exact top-level** `private/<subpath>` prefix via `POST storage/move` (deletes the source key and triggers best-effort CloudFront invalidation). For retired objects that no longer need to be kept, do not overwrite them via `presign/put`; direct the owner to delete them in **Dashboard → File Storage** (which deletes the object and invalidates CDN cache).
3. Update the database records to store the new `private/...` keys (never expose `/manus-storage/private/...` URLs).
4. Add or update an authenticated backend endpoint (never `/manus-storage/*` middleware) that checks both sign-in and per-record ownership/role permissions before returning a short-lived signed URL from `GET $MANUS_API_URL/v1/storage/presign/get?path=private/...&expires=300` with `Cache-Control: no-store` (or streaming the bytes). Upgrade the project's existing storage helper first if it does not yet pass `expires`.
5. Update upload routes for those sensitive categories so new uploads write directly under top-level `private/`.
6. Verify through the stable Preview gateway (not just a direct development port):
   - Unauthenticated or unauthorized requests to the backend endpoint return `401`/`403`.
   - Direct requests to `/manus-storage/private/<key>` and the old `/manus-storage/<old-key>` return `404`.
   - Authorized requests through the backend endpoint download the file successfully.

Because `/manus-storage/private/*` is permanently blocked even in `legacy_all`, those files are immediately protected while existing public assets remain untouched.

### Path B: Full migration to `strict_public_only`

Use this when the user wants default-deny gateway enforcement so only `public/*` can ever be served via `/manus-storage/*`:

1. **Precondition — check active platform asset writers**: Confirm whether the project relies on platform-managed writers (`generate_image`, GameDev asset publishing, or `manus-upload-file --webdev`) and whether those writers already target `public/...` in this environment (note: GameDev writer cutover applies to **newly uploaded bytes**; unchanged existing GameDev assets/engine artifacts retain their legacy `/manus-storage/game/sha256/...` references in `assets.lock.json` and the gitignored `.manus-artifacts.json` cache until updated in step 6). If any platform writer still lands objects outside `public/`, prefer **Path A** until platform writers are upgraded (otherwise newly produced assets must be moved into `public/` via `POST storage/move` before they can be served via `/manus-storage/*`).
2. **Inspect current state**: Call `GET storage/gateway`. Record `mode`, `legacy_root_object_count`, `sample_legacy_root_keys`, and `truncated`.
3. **Inventory references**: Search the codebase and inspect database tables for `/manus-storage/` paths and stored V2 object keys.
4. **Classify every legacy key**:
   - Public assets (site images, public media, public avatars, legacy `async-images/...` or `game/sha256/...` if any): target `public/<key>`.
   - Private/sensitive files (user documents, invoices, medical/financial records, paid content, non-public uploads): target `private/<key>`.
   - Platform-internal non-gateway prefixes (such as `blueprint-styles/...` and `threejs/sha256/...`): **do not move** — platform management/history views resolve them by exact original key via presigned URLs rather than `/manus-storage/*`, so they continue working under `strict_public_only` even though preflight still counts them under `legacy_root_object_count`.
   - For any ambiguous file whose public readability is uncertain, default to `private/` (fail closed); if it later turns out to be a public asset (e.g., hits a `404` and the user confirms it should be public), move it to `public/` via `POST storage/move` and update references.
5. **Update application code first (or in lockstep)**:
   - Public upload paths write to `public/...` and render `/manus-storage/public/...`.
   - Private upload paths write to `private/...` and download only via authenticated backend endpoints using `presign/get?...&expires=300` (`Cache-Control: no-store`).
6. **Move objects and update DB references**:
   - Call `POST storage/move` in batches of up to 100 items with `overwrite: false`. Inspect per-item `status` (`moved`, `skipped_exists`, `not_found`, `error`).
   - Update database rows referencing moved keys/URLs to their new `public/...` or `private/...` values.
   - **GameDev projects**: Because `POST storage/move` deletes source objects and `.manus-artifacts.json` is gitignored, moving legacy `game/sha256/*` objects requires updating every moved `/manus-storage/game/sha256/...` path in `assets.lock.json` to `/manus-storage/public/game/sha256/...` **and** deleting `.manus-artifacts.json` (so the next checkpoint/publish re-exports and writes `public/game/sha256/...` URLs rather than reusing deleted legacy `wasm_url`/`pck_url` entries).
   - Re-run `GET storage/gateway` until `truncated === false` and no unclassified application objects remain outside known platform-internal prefixes (`blueprint-styles/...`, `threejs/sha256/...`). If only such platform-internal prefixes remain, or if `truncated === true` (bucket exceeds 10,000 objects), verify active asset keys against the codebase and database inventory, explain the remaining keys to the user, and obtain explicit confirmation before proceeding with `"force": true`.
7. **Switch gateway mode**:
   - Call `PUT storage/gateway` with `{ "mode": "strict_public_only" }`.
   - Only pass `"force": true` after verifying and confirming with the user that every remaining unclassified object (including anything beyond the preflight cap when `truncated === true`) is a platform-internal non-gateway prefix, unused, or intentionally inaccessible.
   - Switching mode immediately updates runtime environment projection (`MANUS_STORAGE_GATEWAY_MODE`) and Preview gateway enforcement.
8. **Verify before publishing**:
   - Verify public pages and assets under `/manus-storage/public/...` render (`307` -> `200`).
   - Verify `/manus-storage/private/...` and legacy root paths return `404`.
   - Verify authenticated downloads work for authorized users and return `401`/`403` for unauthorized users.
   - Save a checkpoint and publish when requested.

## Recovery

- **Missed a legacy public asset after cutover**: Because `strict_public_only` is a one-way upgrade, fix missed public assets forward by calling `POST storage/move` from `<old-key>` into `public/<old-key>` and updating its DB/code reference.
- **Accidentally placed a public asset under `private/`**: Call `POST storage/move` from `private/<key>` to `public/<key>` and wait for the user to approve the `storage-move-confirmation-card` (`storage_move_confirmation_completed`), then update references once confirmed.
