# Assets and file storage

The platform provides durable object storage backed by presigned S3 uploads. Runtime API authentication is needed only for an upload/API call and is defined in [service API](service-api.md). A returned stable asset address can be used without reading that API contract.

## Runtime contract

| Request | Response and transfer |
| --- | --- |
| `GET $MANUS_API_URL/v1/storage/presign/put?path=<key>` | `{ "url": "…" }`; the returned URL accepts HTTP `PUT` of the object bytes and content type |
| `GET $MANUS_API_URL/v1/storage/presign/get?path=<key>[&expires=<seconds>]` | `{ "url": "…" }`; a signed CDN download URL (default 1 hour; pass short `expires`, e.g. `300`, for private files) |

Both calls use the runtime Bearer credential. `path` is required and must be ASCII. Missing/invalid authorization returns 401; an empty or non-ASCII path returns 400. Failures use an `error` string instead of `url`. This endpoint pair is registered when the platform's presign service is configured.

The signed download URL supplies an absolute, externally fetchable address for APIs such as [LLM multimodal input](llm.md#message-shapes). The relative `/manus-storage/<key>` address used inside a website is not itself such an input URL, and merely prefixing a private Preview origin does not establish that a model provider can fetch it. The temporary download URL does not replace the stable address retained in application data. Issuing a download URL does not prove that the object's bytes are already ready.

The runtime API has no listing or deletion operation. Storage holds bytes, not an application's file index or ownership records. Hiding an application record does not erase the stored object.

Project operators have separate config-plane list, presign, and delete operations requiring an owner-issued key with storage scopes. Runtime credentials do not grant that operator surface.

## Stable asset addresses

`/manus-storage/<key>` is a platform-owned stable project asset address, not a local file or
browser `blob:` URL. Stable Cloud Preview intercepts this reserved path before the application
listener; published sites also resolve it through the platform. The application does not need
its own storage proxy. Never enforce access control or `404` rules on `/manus-storage/*` inside
application middleware (including local proxy helpers): published sites resolve that prefix at
the platform edge before the application runs.
A direct development-port request bypasses the stable Preview route and
cannot validate it. If an object
works after publication but Preview returns 502, inspect the platform's Preview storage
resolver; preserve the stable path instead of reuploading the object or substituting a temporary URL.

Served storage objects are aggressively cached at the CDN edge. Treat served object keys as
immutable (use random suffixes for updates); overwriting an existing key via `presign/put` does
not invalidate cached edge copies. To retire an object and invalidate CDN cache, delete it via
Dashboard → File Storage (or the operator delete API).

## Public vs private storage spaces

Every project's V2 storage bucket uses two explicit top-level spaces to separate public assets from access-controlled files:

- `public/<key>` — publicly deliverable assets (avatars, site media, product images, exported static assets). Render these with the stable `/manus-storage/public/<key>` path; the platform gateway redirects authorized site visitors to a signed CDN URL.
- `private/<key>` — sensitive or per-user files (invoices, private documents, paid downloads, user-only uploads). The `/manus-storage/*` gateway permanently returns `404` for `private/*` in **every** project mode (including legacy projects). Applications **must** store only the object key in their database, authorize each download request in their own backend, and issue a short-lived signed download URL via `GET $MANUS_API_URL/v1/storage/presign/get?path=private/...&expires=300` (with `Cache-Control: no-store`) or stream the bytes directly from the backend. Never render `/manus-storage/private/...` in HTML/JSON.

Classification and safety rules:

- **Exact first-segment matching**: Gateway matching checks only the exact, case-sensitive first path segment. Keys must start with `private/` (not nested or differently prefixed segments) to be blocked (`404`) in every mode, and with `public/` to be served in `strict_public_only`.
- **Classify by who may read, fail closed**: Choose `public/` vs `private/` solely by the **reader's authorization boundary**, never by uploader identity or site visibility. Anonymous uploads on public pages intended only for admins/staff, or files scoped by user, role, or record ownership (even on TeamOnly or Invited sites), belong under `private/`. When read visibility is ambiguous, default to `private/` or confirm with the user.
- **Promote from `private/` only with explicit confirmation**: Never silently move, re-upload, or rewrite `private/` paths to `public/` or bare keys merely to clear a `404` or display error. For access-controlled files, serve them through an authenticated backend route; if an object was conservatively placed under `private/` and is intended to be public (or the user explicitly requests making it public), confirm which paths will become publicly addressable before moving them to `public/` and updating references.

Projects enforce one of two gateway modes (`storage_gateway_mode`):

- `strict_public_only` — `/manus-storage/*` only serves `public/*` and returns `404` for everything else.
- `legacy_all` — existing projects keep serving legacy non-`private/` root keys for backward compatibility, while still permanently blocking `private/*` with `404`.

When hardening sensitive files on an existing project or migrating an existing project from `legacy_all` to `strict_public_only`, follow [Storage access migration](storage-migration.md).

## Static publishes

A static deployment has no server process for authenticated runtime uploads. It can reference existing stable storage addresses. Assets included in the declared build output are a separate delivery mechanism.

## Generated image assets

An asynchronous Agent image-generation result returned as `/manus-storage/...` is the authoritative managed asset. That asynchronous result does not create a local file at the requested project path; the returned URL does not imply a corresponding repository file. It needs no download or second upload.

The runtime [ImageService](images.md) has a different output contract: its returned URL or base64 bytes are not a durable application asset. A stored object and its stable address exist only after those bytes have been transferred to project storage. A runtime result and an already-managed Agent asset are not interchangeable.

## Application storage practice

For user uploads, receive the request on a trusted server and validate the requesting user's authorization and upload size before obtaining an upload URL or accepting the bytes. Keep the server API key out of browser code. Add a random suffix to object keys that must not collide.

Apply the reader-based classification above on every upload (defaulting ambiguous files to `private/`). Persist the object key and the application's ownership/product metadata in the database. Build file browsing, authorization, export and soft-delete behavior against that application index. Store and render `/manus-storage/public/<key>` for public assets; serve `private/<key>` exclusively through an authenticated backend endpoint that verifies caller authorization before issuing a short-lived signed download URL (`expires=300`, `Cache-Control: no-store`) or streaming the bytes. A soft-delete can hide an application record; do not promise physical removal through a runtime API that cannot perform it.

Keep large media out of Git; use durable object addresses. Small icons, manifests, robots and sitemap files may stay in the repository. Do not substitute local filesystem paths for browser assets.

For a runtime ImageService result that must become a durable application asset: decode `b64Json` or fetch its returned URL, upload the bytes under an application key, then persist the key/stable URL in the database and reference it from the application. This transfer procedure does not apply to an Agent result already returned as a managed `/manus-storage/...` asset.

Do not expose credentials or temporary signed URLs in the development agent's chat, reports, or logs. An application implementing the user's requested multimodal feature may send the signed download URL to the designated model service as that request's input. Keep that transfer scoped to the feature; do not replace it with a private Preview origin or relative path that the service cannot fetch. Temporary download addresses do not replace stable addresses in application records.
