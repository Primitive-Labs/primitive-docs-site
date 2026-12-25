# Agent Guide to Primitive Blobs

Database blobs are files stored with a database (`db3` in code) and follow its access. Each blob can hold up to 100 MB. Use [blob buckets](AGENT_GUIDE_TO_PRIMITIVE_BLOB_BUCKETS.md) for files independent of any database. Store a blob's `blobId` in a record field to attach the file to a record.

## Database blob operations

A database's blobs are reached through its blob accessor. The database does not need to be subscribed on the device.

{{#lang ts}}
```typescript
const blobs = client.db3.blobs(db3Id);
```
{{/lang}}
{{#lang swift}}
```swift
let blobs = client.db3.blobs(db3Id)
```
{{/lang}}
{{#lang kotlin}}
```kotlin
val blobs = client.db3.blobs(db3Id)
```
{{/lang}}

### Upload

{{ example: blobs/db3-blob-upload }}

### Upload with disposition

`disposition` is stored on the blob (sent as `X-Blob-Disposition`).

{{ example: blobs/db3-blob-upload-options }}

### List / URL / read

{{ example: blobs/db3-blob-read }}

### List / metadata / delete

{{ example: blobs/db3-blob-manage }}

A blob's metadata is `blobId`, `filename`, `contentType`, `numBytes`, `sha256`, `createdBy` (the uploading member's user id; `null` for a signed upload), `createdAt`, `etag` (the download's tag) and `status`.

### Batch delete

Up to 500 ids in one request. An id that is not a blob of the database is skipped and counted; it answers `{ deleted, blobIds, db3Id }`. Once the server accepts, the client cancels a named upload queued for this database and drops its local copy of each id.

{{ example: blobs/db3-blob-delete-batch }}

### Signed URLs

`getSignedUrls` mints up to 100 URLs in one request. Each opens its blob with no credential until it expires: a link for a reader who holds no grant on the database, another service, or a player that cannot send auth headers. To show a blob in the app, read it through the client (see [Choosing a read path](#choosing-a-read-path)). Whoever can read the database can mint.

{{ example: blobs/db3-blob-signed-urls }}

It answers `{ items: [{ blobId, url, token }], missing, expiresAt, expiresInSeconds }`: a URL for each uploaded blob, in order (a repeated id once per occurrence), and every other id in `missing`. `expiresInSeconds` is 30 to 86,400 (default 300) and `disposition` is `inline` or `attachment`; a value out of range is `400 SIGNED_URL_OPTIONS_INVALID`, never clamped. The call is one request and is never queued offline. Nothing it answers is kept on the device, and a file loaded through a URL is not cached by the client: use `read` or `prefetch` for an offline copy.

### Metadata batch

`getMetadataBatch` reads up to 100 blobs' metadata in one request and answers `{ items, missing }`: the `get` answer of each blob found, in order (a repeated id once per occurrence), and every id that is not an uploaded blob of the database. More than 100 ids is `400 METADATA_BATCH_OPTIONS_INVALID`; the client checks nothing first.

{{ example: blobs/db3-blob-metadata-batch }}

### List with signed URLs

`list` with `signedUrls: true` (optionally `expiresInSeconds` and `disposition`) answers each item it minted for with `signedUrl` and `signedUrlExpiresAt` (unix seconds). Each option is sent only when given; an option without `signedUrls: true` is `400 SIGNED_URL_OPTIONS_INVALID`.

{{ example: blobs/db3-blob-list-signed }}

Both calls are one request each, are never answered from the device or queued offline, and keep nothing on the device.

## Overview

Anyone who can read the database can list and download its blobs; anyone who can write it can upload or delete them. A database with sync turned off is read and written only by console admins and server functions, and the same holds for its blobs. Uploaded files queue when offline and downloaded files can be cached locally.

## Uploading

Repeated uploads can reuse the same file content. See **Upload with disposition** above for the full options form. The download endpoint chooses `Content-Disposition` from the `?disposition=` query param (default `attachment`), not from the upload-time value — pass `disposition` explicitly to the download URL when serving inline.

{{#lang ts}}
`upload` accepts `File | Blob | Uint8Array | ArrayBuffer`. `retainLocal` (default `true`; set `false` to drop local bytes once the server confirms) controls whether local bytes are kept after upload.

### From a file input

The upload call is the compiled [Upload](#upload) example — `client.db3.blobs(db3Id).upload(file)`. The only web-specific glue is pulling the `File` off an `<input>` (`File` objects are accepted directly; `filename`/`contentType` default to `file.name`/`file.type`):

```typescript
// web-DOM glue: get a File from an <input type="file">, then upload it.
const file = (document.querySelector('input[type="file"]') as HTMLInputElement).files![0];
const { blobId } = await client.db3.blobs(db3Id).upload(file);
```

### Don't do this

```typescript
// DON'T: manually convert File to ArrayBuffer just to upload it.
const buf = await file.arrayBuffer();
await blobs.upload(buf, { filename: file.name, contentType: file.type });

// DON'T: try to upload more than 100 MB to a database blob. The server returns 413.
```

### `uploadFile` vs `upload`

Both call the same code path. `uploadFile` returns a slightly trimmed result (`{ blobId, numBytes, bytesTransferred? }`). Prefer `upload`.
{{/lang}}
{{#lang swift}}
`upload` accepts `Data`. `retainLocal` (default `true`; set `false` to drop local bytes once the server confirms) controls whether local bytes are kept after upload.

Uploading more than 100 MB to a database blob returns `413`.
{{/lang}}
{{#lang kotlin}}
`upload` accepts a `ByteArray`. `retainLocal` on `BlobUploadSourceOptions` (default `true`; set `false` to drop local bytes once the server confirms) controls whether local bytes are kept after upload.

Uploading more than 100 MB to a database blob throws `HttpError` `413`.
{{/lang}}

### Idempotent re-upload

A retry sends the upload's `blobId` again. With **identical** `sha256` and `size` the server returns 200 with `bytesTransferred: 0` and keeps the existing object, so retries from a flaky network are free and retry-with-backoff loops are safe. **Different** bytes (different sha256 or size) under a stored `blobId` return 409. Where the caller chooses the id (a bucket upload, an upload slot, a function's `ctx.api.db3.blobs.uploadFile`), pick a new `blobId` instead of overwriting.

---

## Listing

See **List / metadata / delete** above for the basic call. Each item carries `blobId`, `filename`, `contentType`, `numBytes`, `sha256`, and `createdAt`. `nextCursor` is an opaque pagination token, only present when more results exist — pass it back as the `cursor` option to page through results. `limit` accepts `1`–`100`; a larger value is clamped to `100`, and a zero, negative, or non-integer `limit` is rejected with a `400`. Page through `nextCursor` for more than 100 blobs rather than asking for a bigger page.

{{ example: blobs/db3-blob-list-paginate }}

---

## Get metadata

See **List / metadata / delete** above.

{{#lang ts}}
```typescript
const meta = await blobs.get(blobId);
// { blobId, filename, contentType, numBytes, sha256, createdAt, ... }
```
{{/lang}}
{{#lang swift}}
```swift
let meta = try await blobs.get(blobId: blobId)
// blobId, filename, contentType, numBytes, sha256, createdAt, ...
```
{{/lang}}
{{#lang kotlin}}
```kotlin
val meta = blobs.get(blobId)
// blobId, filename, contentType, numBytes, sha256, createdAt, ...
```
{{/lang}}

---

## Downloading

### Download URL

The basic call is shown in **List / URL / read** above. `downloadUrl` is synchronous and returns a string{{#lang swift}}; it `throws`, so call it with `try`{{/lang}}. The URL carries no credentials{{#lang ts}}: in an app built from the Vue template, its service worker adds the user's auth (see [Displaying images](#displaying-images)).{{/lang}}{{#lang swift}}: `BlobImage` and `downloadRequest` add the user's auth (see [Displaying images](#displaying-images)).{{/lang}}{{#lang kotlin}}: `BlobImage` and `downloadRequest` add the user's auth (see [Displaying images](#displaying-images)).{{/lang}}

{{ example: blobs/db3-blob-download-url }}

### Read content into memory

`read` is shown in **List / URL / read** above. It checks the cache first; on a miss it fetches from the server and writes the response into the cache.

{{ example: blobs/db3-blob-read-formats }}

{{#lang ts}}
`{ as: "blob" }` is also available and returns a `Blob`. When offline (`networkMode === "offline"`) and the cache is empty, `read` throws `"Blob cache unavailable while offline"`.

A local copy confirmed less than 30 minutes ago is served with no request. An older one is checked by the `read` or `prefetch` that finds it, while the client is online and has a session token: `304` keeps it and restarts the 30 minutes; `403` or `404` (access revoked, blob deleted) removes the copy and `read` rejects with that `status`; `200` replaces it. Offline, or when the check cannot decide (network error, `401`, `429`, `5xx`), the copy is served as it is. A copy whose upload is still queued is never checked or removed. A blob over 10 MB is returned and not kept, and `prefetch` skips it. A database's copies are removed when the client emits `db3:gone` or `db3:evicted` for it. The Vue template's service worker keeps the same rules over the same cache, so a copy either one confirmed is fresh for the other.
{{/lang}}
{{#lang swift}}
A typed `read(blobId:as:)` overload also JSON-decodes a blob into any `Decodable` type. When the client is offline and the blob has no local copy, `read` throws `JsBaoError` with code `.offline` without sending a request.

A local copy confirmed less than 30 minutes ago is served with no request. An older one is checked by the `read` that finds it, while the client is online: `304` keeps it and restarts the 30 minutes; `403` or `404` (access revoked, blob deleted) removes every local copy of the blob and the read throws; `200` replaces it. Offline, or when the check cannot decide (network error, `401`, `429`, `5xx`), the copy is served as it is. A copy whose upload is still queued is never checked or removed. A copy is served only to the user it was kept under, a blob over 10 MB is not kept, and a database's copies are removed when the client learns it is gone or evicted (`Db3GoneEvent`, `Db3EvictedEvent`). Local copies live in memory; queued uploads survive a restart.

A `read` or `prefetch` belongs to the user signed in when it is called. Once another user is signed in, `read` sends nothing and throws `JsBaoError` `.blobReadIdentityChanged`, and `prefetch` stops; read again as the new user.

```swift
let payload = try await blobs.read(blobId: blobId, as: MyCodable.self)
```
{{/lang}}
{{#lang kotlin}}
`readJson<T>(blobId)` also decodes a JSON blob into a serializable type. When the client is offline and the blob has no local copy, `read` throws `JsBaoError` with `JsBaoErrorCode.OFFLINE`.

A local copy confirmed less than 30 minutes ago is served with no request. A read the server refuses throws `HttpError`, and a `403` or `404` (access revoked, blob deleted) also removes the blob's local copies. A copy is served only to the user it was kept under, and a blob over 10 MB is returned and not kept.
{{/lang}}

### Read without keeping a copy, and evict copies

For a blob read once (a full-size original the app scales down), pass `retainLocal: false`: the bytes are returned and no copy is kept. A copy already on the device is still used under the rules above and is never removed by the option.

{{ example: blobs/db3-blob-no-copy }}

`evict` removes the device's copies of the named blobs. It sends no request, works offline, leaves the blobs on the server, and answers `evicted`: how many of the ids had a copy removed (an id named twice counts once). It is on database and bucket blob contexts.

{{ example: blobs/db3-blob-evict }}

{{#lang ts}}
The download request of a `retainLocal: false` read is sent with fetch cache mode `no-store`, so the Vue template's service worker stores nothing. `downloadUrl(blobId, { retainLocal: false })` and `proxyUrl(blobId, { retainLocal: false })` add `retainLocal=false` to the URL; the worker serves it (a copy present is served) without storing one and never sends the parameter to the server. `evict` also removes the worker's copy, which shares the client's cache.
{{/lang}}

**Watch out when evicting**

- A blob whose upload is queued or being sent keeps its copy and is not counted.
- A download of the same blob still running when `evict` is called can store its copy afterwards: evict after the reads finish.
{{#lang ts}}
- The upload protection is exact within one client. An upload of the same blob that another tab starts in the instant between `evict`'s last check and its removal is not seen, and its copy can be removed.
- An app that copied an older README service worker stores every download, `retainLocal=false` URLs included, until it copies the current worker.
- The browser's own HTTP cache is outside both features.
{{/lang}}

### Range requests and conditional GETs

The database blob download endpoint supports two HTTP behaviors useful when streaming media or revalidating cached bytes:

- **Range requests.** Send `Range: bytes=START-END` (or `bytes=START-`) and the server replies with `206 Partial Content` and the requested slice. A start at or past the end returns `416`; any other form (a suffix `bytes=-N`, several ranges) returns the whole blob with `200`. This is what media players use to seek; you usually don't issue these manually, but if you build a custom player it works as expected.
- **Conditional GET.** The server emits an `ETag` (the blob's sha256). Send `If-None-Match: <etag>` on subsequent requests and the server returns `304 Not Modified` with no body when the bytes are unchanged.

Signed URLs of both kinds (database and bucket blobs) answer `Range` and `If-None-Match` the same way, and `If-Range` other than the current tag gets the whole blob with `200`. A signed URL opens only the bytes it was minted for: once the blob is replaced it answers `403 SIGNED_URL_INVALID`, so a resumed download never mixes two files.

---

## Deleting

See **List / metadata / delete** above.

{{#lang ts}}
```typescript
const { deleted } = await blobs.delete(blobId); // { deleted: true }
```
{{/lang}}
{{#lang swift}}
```swift
let result = try await blobs.delete(blobId: blobId) // result.deleted == true
```
{{/lang}}
{{#lang kotlin}}
```kotlin
val result = blobs.delete(blobId) // result.deleted == true
```
{{/lang}}

Once the server accepts the delete, the client cancels an upload of that `blobId` queued for this database, in flight included, and clears this database's local bytes of it. An upload of the same id queued for another database stays queued, and a refused delete changes nothing on the device. `deleteBatch` cleans up the same way.

---

## Offline & the upload queue

The upload queue is keyed by user identity, retries with exponential backoff (2s base, 60s max), and persists across reloads and app restarts: a queued or in-flight upload resumes in the next client for the same app and user, and never for another user. While offline, bytes are written to the local cache immediately and queued; `upload()` resolves without waiting for the network (`bytesTransferred: 0`). Reads are served from the cache for blobs previously uploaded or downloaded on this device/user, and `prefetch` warms the cache — its per-blob errors are logged and swallowed, so it resolves once all attempts complete regardless of individual failures. Coming back online resumes queue processing automatically, draining the queue in the background.

{{ example: blobs/db3-blob-offline }}

An upload whose request fails for a retryable reason (no connection, a timeout, a `5xx`) is queued the same way and answers `bytesTransferred: 0`; a refusal such as a `403` throws and queues nothing.

{{#lang ts}}
In a web app open in several tabs, each queued upload is sent by one tab: a tab that signs in while another tab has the upload queued, paused or sending leaves it to that tab. If that tab closes first, the upload stays on the device and the next sign-in sends it.

A `409` (other bytes already stored under the `blobId`) is a refusal too, and is never retried, also when it answers a background attempt of an upload queued offline: the upload leaves `uploads()` with its local copy and `blobs:upload-failed` fires once with `willRetry: false`. Upload the bytes again (the client mints a new `blobId`), or `read` the stored blob.

{{/lang}}
{{#lang swift}}
A `409` is a refusal too: other bytes are already stored under the id. The first attempt throws `HttpError` 409, and a queued attempt answered 409 is dropped with one `blobs:upload-failed` event, `willRetry: false`. Upload the bytes again (the client mints a new `blobId`), or `read` the stored blob.

The queue is kept in the client's SQLite database, so it survives a restart with `storageConfig: .sqlite(...)` (the default); with `.memory` it lasts only as long as the client. Restored uploads are listed once `waitForStorageReady()` returns.
{{/lang}}
{{#lang kotlin}}
A `409` is a refusal too: other bytes are already stored under the id. The first attempt throws `HttpError` 409, and a queued attempt answered 409 is dropped with one `JsBaoEvent.BlobUploadFailed`, `willRetry = false`. Upload the bytes again (the client mints a new `blobId`), or `read` the stored blob.
{{/lang}}

---

## Gotchas: upload queue management

Inspect and control a database's upload queue{{#lang ts}}, and set the client-wide upload concurrency (applies to all databases){{/lang}}{{#lang swift}}, and set the client-wide upload concurrency (applies to all databases){{/lang}}. The `queueId` is the `blobId` for database blob uploads.

{{ example: blobs/db3-blob-queue }}

{{#lang swift}}
Every queue verb is `async`: the upload queue lives behind an actor, so reading or changing it is an `await`. The queue members carry the `Async` suffix (`uploadsAsync()`, `pauseUploadAsync(blobId:)`, `pauseAllAsync()`, `setBlobUploadConcurrencyAsync(_:)`, …), and the concurrency reader is an `async` property: `await client.blobUploadConcurrency`. `downloadUrl(blobId:disposition:attachmentFilename:)` and `downloadRequest(blobId:disposition:attachmentFilename:)` stay synchronous (both `throws`), so a SwiftUI `body` can call them directly; `body` cannot throw, so call them with `try?` or inside a `do`/`catch`.
{{/lang}}
{{#lang kotlin}}
`blobUploadConcurrency` on `JsBaoClientOptions` sets how many uploads the client sends at once.
{{/lang}}

---

## Events

The upload queue emits lifecycle events. `upload-progress` is *not* a byte-level progress event — it fires on status transitions. There is no per-byte progress callback. A `delete` the server accepts mid-upload cancels the in-flight transfer and evicts the cached bytes.

{{ example: blobs/db3-blob-events }}

---

## Displaying images

{{ example: blobs/db3-blob-inline-url }}

The image shows for a signed-in user who can read the database.

{{#lang ts}}
Put the URL in an `<img>` or `<video>` source. In an app built from the Vue template, `public/sw.js` intercepts database and bucket blob downloads and adds the user's auth, and `main.ts` mounts the app once the worker controls the page (or after 3 s). An app not built from the template needs a service worker like the one in the `js-bao-wss-client` README.

Where no worker controls the page (`blobs.hasServiceWorkerControl()` is `false`, as after a hard reload), read the bytes with `blobs.read(blobId, { as: "blob" })` and use `URL.createObjectURL(blob)` as the source; revoke it with `URL.revokeObjectURL` when done.
{{/lang}}
{{#lang swift}}
`BlobImage` is in the `JsBaoClientUI` product (`import JsBaoClientUI`), which the Swift template links. It has the `AsyncImage` shapes: `BlobImage(blobs, blobId:)`, the `content:placeholder:` form above, and `BlobImage(blobs, blobId:) { phase in … }` over `BlobImagePhase` (`.empty`, `.success(Image)`, `.failure(Error)`). It loads through `read`: the user's auth, the copy already on the device, and `JsBaoError` `.offline` when the client is offline with no local copy. The load restarts when the client, the database or the blob changes. It shows a bucket's blob the same way: `BlobImage(client.blobBuckets.blobs(bucket), blobId:)`.

With an image library (Kingfisher, Nuke), send `blobs.downloadRequest(blobId:disposition:attachmentFilename:)`: a `URLRequest` for the download URL with the user's `Authorization` header, built from the token in force when it is called. A bare `downloadUrl` in `AsyncImage` is refused with `401`.
{{/lang}}
{{#lang kotlin}}
`BlobImage` is a composable in the `jsbao-client-ui` module (`dev.primitive.jsbao.ui.BlobImage`); its other parameters are those of Compose's `Image`. It loads through `read`: the user's auth, the copy already on the device, and an `OFFLINE` failure when the client is offline with no local copy. Until the image loads, and when it fails, `placeholder` is shown. The load restarts when the client, the database or the blob changes. It shows a bucket's blob the same way: `BlobImage(client.blobBuckets.blobs(bucket), blobId, contentDescription = null)`.

With an image library, send `blobs.downloadRequest(blobId)`: the download `url` and the `headers` it needs, the user's `Authorization` among them, built from the token in force when it is called. Build one per send.
{{/lang}}

---

## Choosing a read path

Read and show blobs through the client: it keeps a copy on the device, so the blob is there offline and the next read sends no request.

{{#lang ts}}
- `read(blobId, { as })` answers the device's copy, else downloads the bytes and keeps them.
- `downloadUrl` or `proxyUrl` works as an `<img>`, `<video>` or `<audio>` source on a page the service worker controls; the worker adds the user's auth and serves the same copies.

{{/lang}}
{{#lang swift}}
- `read(blobId:)` answers the device's copy, else downloads the bytes and keeps them.
- `BlobImage` shows an image through `read`.

`downloadRequest(blobId:)` builds an authenticated `URLRequest` for another library to send (an image or media library, a download task). It neither reads nor fills the client's copy; what is cached is whatever that library caches. Use it, not a signed URL, when the app has a session but needs its own loader.

{{/lang}}
{{#lang kotlin}}
- `read(blobId)` answers the device's copy, else downloads the bytes and keeps them.
- `BlobImage` shows an image through `read`.

`downloadRequest(blobId)` gives another library (an image or media loader) the URL and headers of an authenticated download. Use it, not a signed URL, when the app has a session but needs its own loader.

{{/lang}}
Mint a signed URL only to hand a blob to something that has no session: a share or email link, another service, a player that cannot send auth headers. A blob loaded through one is not kept on the device and is not available offline.

---

## From a server function

A server function stores a file with `ctx.api.db3.blobs.uploadFile({ db3Id, bytes, filename, contentType })`: it mints the `blobId` (a ULID) unless given one, computes the size and base64 SHA-256, and answers the blob's metadata (`blobId`, `filename`, `contentType`, `numBytes`, `sha256`, `createdBy`, `createdAt`, `etag`, `status`, `bytesTransferred`). `bytes` is a `Uint8Array`, an `ArrayBuffer` or a string. The same `blobId` and bytes again answer `bytesTransferred: 0`. `uploader` (a member's user id) stores the blob as that member's: their `createdBy`, their storage.

```ts
const blob = await ctx.api.db3.blobs.uploadFile({ db3Id, bytes, filename: "receipt.png", contentType: "image/png" });
```

`uploadFile` calls `ctx.api.db3.blobs.upload`, which takes `db3Id`, a `blobId`, `"X-Blob-Filename"`, `"X-Blob-Size"` (the byte length), `"X-Blob-Sha256"` (the base64 SHA-256 of the bytes), `body`, the media type in `"Content-Type"` and, optionally, `"X-Blob-Uploader"`. `ctx.api.db3.blobs.list` (one page; `limit` 1 to 100 and `cursor`, the previous page's `nextCursor`) and `get` read its metadata, `ctx.api.db3.blobs.download` returns its bytes as a `Uint8Array`, `ctx.api.db3.blobs.delete` removes it, and `ctx.api.db3.blobs.deleteBatch({ db3Id, body: { blobIds } })` removes up to 500 in one call. A function reaches the blobs of a database with sync turned off the same way.

Name the type: without `"Content-Type"` on `upload` the blob is stored as `application/octet-stream`, and an agent session message's `files` accepts only images and PDFs.

Only a server function names an uploader: any other caller sending `X-Blob-Uploader` is `403 UPLOADER_FUNCTION_ONLY`, a signed-out run `403 FUNCTION_SIGNED_OUT_REFUSED`, a run an agent drives naming anyone but its caller `403 SUBJECT_USER_FORBIDDEN`. A non-member is `404 SUBJECT_USER_NOT_FOUND`, a malformed id (the empty string included) `400 SUBJECT_USER_INVALID`.

### Signed URLs for readers without access

To share a database's files with readers who hold no grant on it (a download page from a database the app holds), the function lists the blobs with `signedUrls: true` and returns each item's `signedUrl`. The URL is the only credential.

```ts
const { items } = await ctx.api.db3.blobs.list({ db3Id, signedUrls: true, expiresInSeconds: 600, disposition: "attachment" });
return { links: items.map(({ blobId, filename, signedUrl }) => ({ blobId, filename, url: signedUrl })) };
```

The app calls the function and offers each returned URL as a link:

{{ example: blobs/share-links }}

Each item gains `signedUrl` and `signedUrlExpiresAt` (unix seconds); `expiresInSeconds` and `disposition` apply to the whole page. To sign ids you already hold, `ctx.api.db3.blobs.getSignedUrls` signs up to 100 per call:

```ts
const { items, expiresAt } = await ctx.api.db3.blobs.getSignedUrls({
  db3Id,
  body: { blobIds, expiresInSeconds: 600, disposition: "attachment" },
});
```

| Argument | Values |
|---|---|
| `body.blobIds` | 0 to 100 blob ids (ULIDs); one item per uploaded blob of the database, in order, duplicates included |
| `body.expiresInSeconds` | integer, 30 to 86,400; default 300; at most 3,600 in a run a signed-out caller started |
| `body.disposition` | optional: `attachment` always downloads; `inline` renders only `image/*` other than SVG, `audio/*` and `video/*`; absent, those render and the rest download |
| `userId` | optional: judge the call by this member's read access alone |

It answers `{ items: [{ blobId, url, token }], missing, expiresAt, expiresInSeconds }`; every id that is not an uploaded blob of the database gets no URL and is listed in `missing`. Whoever can download the database's blobs can mint: a console admin, a member who can read the database, a server function. A loaded URL answers the stored `Content-Type`, the minted disposition, `Range` (`206`, `416` past the end), and `Cache-Control: private, max-age=<seconds until expiry>`. A stored type that is not exactly one media type always downloads.

`ctx.api.db3.blobs.getMetadataBatch({ db3Id, body: { blobIds } })` reads up to 100 blobs' metadata in one request and answers `{ items, missing }`: the `get` answer of each blob found, in order, and every other id.

For bucket blobs, `ctx.api.blobBuckets.getSignedUrls({ bucketId, body: { blobIds, expiresInSeconds, disposition } })` mints up to 100 of `getSignedUrl`'s URLs in one call; it answers `items` for the ids that have a blob and `missing` for those that do not. `list` and `getMetadataBatch` take the same options on buckets. Each call is one request, whatever the count.

**Gotchas**

- A URL works for anyone holding it until it expires. Deleting the blob or the database makes the server refuse it at once (`404`), but a browser that loaded it may show its cached copy until expiry. Mint a short `expiresInSeconds` when a deleted file must disappear quickly.
- Removing a member's grant does not void URLs already minted.
- A value outside its range is `SIGNED_URL_OPTIONS_INVALID` (`details.field` names it), never clamped. A loaded URL past its expiry is `403 SIGNED_URL_EXPIRED`; an altered one, one used for another blob, or one minted before the blob was deleted and uploaded again under its id, `403 SIGNED_URL_INVALID`. Mint again after a re-upload.
- The byte read is `ctx.api.db3.blobs.download` (likewise `ctx.api.agentSessions.attachments.download`). It returns bytes, not a URL; the clients' `downloadUrl` is what returns a URL.

---

## Signed upload URLs

A server function mints a URL that accepts one upload with no credential, so a page or an app uploads a file straight to storage, signed out included. Each URL names the `blobId` the file will be stored under. `ctx.api.db3.blobs.signedUploadUrl` mints one for a database the app holds, or for one a member holds when the body names an `uploader`; the client uploads with `client.db3.uploadSigned`, which sends one request with no `Authorization` header.

```ts
// In the function: the database id comes from a config var, never from the caller.
const { url, blobId } = await ctx.api.db3.blobs.signedUploadUrl({
  db3Id: await ctx.configVar("UPLOADS_DB3_ID"),
  body: { maxBytes: 5 * 1024 * 1024, contentType: input.contentType, filename: input.filename },
});
```

{{ example: blobs/signed-upload }}

`ctx.api.blobBuckets.signedUploadUrl({ bucketId, body })` mints one for a bucket (named by id or key); its body also takes `tags`. The client uploads a bucket's URL with `client.blobBuckets.uploadSigned`, which resolves the bucket upload's answer:

{{ example: blobs/bucket-signed-upload }}

`signedUploadUrls` on either namespace mints 1 to 100 at once: body `{ uploads: [{ maxBytes, contentType, filename?, tags? }], uploader?, expiresInSeconds? }`, answer `{ items: [{ blobId, url, token, tokenId, maxBytes, contentType, filename }], expiresAt, expiresInSeconds }` in input order (plus `bucketId` for a bucket).

| Body field | Values |
|---|---|
| `maxBytes` | integer, 1 to 104,857,600 (100 MB) |
| `contentType` | one lowercase media type, no parameters or wildcard |
| `expiresInSeconds` | integer, 30 to 3,600; default 300 |
| `filename` | 1 to 255 characters, no control characters, `/` or `\`; default `upload` |
| `uploader` | a member's user id: the blob is stored as theirs (`createdBy`, and a database blob's storage); absent, the app's |
| `tags` | bucket only: up to 20 tags of 1 to 64 characters |

The single mint answers `{ url, token, tokenId, blobId, maxBytes, contentType, filename, expiresAt, expiresInSeconds }` (plus `bucketId` for a bucket). A database upload answers `201 { blobId, tokenId, filename, contentType, numBytes, createdAt }`; a bucket upload adds `bucketId`.

### A member's slot through the upload queue

A database slot minted with `uploader` naming the signed-in member can go through the upload queue instead: pass the mint's answer to the database blob object's `upload` as `signedUpload`. The member needs no write access, or any access, to the database. The upload is queued under the slot's `blobId`, sent with its token, and retried, restored after a restart and reported (`uploads()`, the upload events) like any database upload; the slot's `contentType` and `filename` replace the file's. Use `signedUpload` for a signed-in member who needs the queue, and `uploadSigned(url)` for a sender with no session (not queued). Either takes a file up to the slot's `maxBytes` (at most 100 MB; a larger one is `413 SIGNED_UPLOAD_TOO_LARGE`).

The function checks the caller, mints the slot and writes the record that points to its `blobId`:

```ts
// In the function, once authorize has checked the caller reads the database:
const slot = await ctx.api.db3.blobs.signedUploadUrl({
  db3Id: input.db3Id,
  body: { maxBytes: 8 * 1024 * 1024, contentType: input.contentType, filename: input.filename, uploader: ctx.auth.userId },
});
await ctx.db3(input.db3Id).model("photos").save({ id: slot.blobId, data: { addedBy: ctx.auth.userId } });
return { token: slot.token, blobId: slot.blobId, contentType: slot.contentType, filename: slot.filename };
```

The member's app uploads with the slot:

{{ example: blobs/db3-member-signed-upload }}

A slot missing its `token` or `blobId`, a `blobId` that is not a ULID, and a `blobId` already queued on the device for another target or other bytes are refused before anything is stored. The same slot and bytes queued twice is one upload.

**Gotchas**

- A signed-out page reaches the minting function only when the app sets `[app] signedOutAccess = true` in `app.toml` and the function's TOML declares `public = true` (with an `authorize`, such as `allowAnyone()`); otherwise its call answers `401` before the function runs. A function whose `input` list names keys declares them under `[function.inputSchema.properties]`, or push refuses it (`FUNCTION_INPUT_SCHEMA_REQUIRED`).
- Only a server function can mint (`FUNCTION_ROUTE_FUNCTION_ONLY`), and a database URL only for a database whose `custodian` is `"app"`, or a member when the body names an `uploader` (`DB3_NOT_APP_HELD` otherwise). A value outside its range is `SIGNED_UPLOAD_OPTIONS_INVALID`, never clamped. A signed-out run can mint but cannot name an `uploader` (`FUNCTION_SIGNED_OUT_REFUSED`).
- An upload over 10 MB carries the file's base64 SHA-256 in `X-Blob-Sha256`; `uploadSigned` sends it. Without it such an upload is `400 SIGNED_UPLOAD_HASH_REQUIRED` and the URL stays usable; bytes that do not match it are `422 SIGNED_UPLOAD_HASH_MISMATCH`.
- A URL is single use. A second upload (`SIGNED_UPLOAD_ALREADY_USED`, 409), another type (`SIGNED_UPLOAD_TYPE_MISMATCH`), a larger file (`SIGNED_UPLOAD_TOO_LARGE`) or an expired URL (`SIGNED_UPLOAD_EXPIRED`) is refused; an upload cut off part way also uses up the URL. Mint a new URL to retry.
- The `blobId` is not reserved: an upload to an id that already holds a blob is `409 SIGNED_UPLOAD_BLOB_EXISTS` and the stored blob is unchanged. Confirm the blob's `createdBy` and `sha256` with `get` or `getMetadataBatch` before trusting a `blobId` a page sends back.
- The target and the uploader are checked again at upload: a database or bucket deleted, or a database transferred (even away and back), since the mint is `404 SIGNED_UPLOAD_TARGET_GONE`; an `uploader` no longer a member is `403 SIGNED_UPLOAD_UPLOADER_NOT_MEMBER`. Neither uses up the URL.
- Each method takes its own kind's URL. `client.blobBuckets.uploadSigned` refuses a database's URL with `INVALID_ARGUMENT` before sending (the URL stays usable); `client.db3.uploadSigned` sends any URL it is given.
- `uploadSigned` sends at once and is never queued, retried or kept on the device. With the client offline, it throws `OFFLINE` and sends nothing; the URL is not used up, so upload again once online, before it expires. An upload with `signedUpload` is queued instead.
- A refused `signedUpload` (any `4xx` but `408` and `429`) is not retried: the upload leaves the queue and `blobs:upload-failed` fires with `willRetry: false` and the server's `lastErrorCode`. After `SIGNED_UPLOAD_EXPIRED` or `SIGNED_UPLOAD_ALREADY_USED`, have the function check the blob with `getMetadataBatch` before minting a new slot: an upload can be reported failed although it landed.
- A refusal the client can read throws the HTTP error with the server's status and `code`.
{{#lang ts}}
- In a browser on another origin, a missing or invalid token is refused without CORS headers, so the browser hides the answer: `uploadSigned` rejects as a network failure (`JsBaoNetworkError`) with no status or `code`. An expired URL still rejects with `403 SIGNED_UPLOAD_EXPIRED`. When an upload you believed valid fails as a network failure, ask the function for a new URL.
{{/lang}}
- `primitive spent-tokens get <tokenId>` shows whether and when a URL was used.
{{#lang ts}}

---

## Public blob URLs

A blob in a public database (`level: "reader"`, set with `client.db3.permissions(db3Id).setPublicAccess`) has a stable URL anyone can load, signed in or not, while the app sets `[app] signedOutAccess = true`. `client.db3.publicBlobUrl(db3Id, blobId)` builds it with no request and no token; use it as an `<img>` source on a public page:

{{ example: blobs/public-blob-url }}

The URL is `<apiUrl>/app/<appId>/api/public/db3/<db3Id>/blobs/<blobId>`; `primitive db3 public-access blob-url <db3-id> <blob-id>` prints it. A `200` carries `Cache-Control: public, max-age=300` and the blob's `ETag`, and `If-None-Match` with it answers `304`. `Content-Disposition` is `inline` for `image/*` other than SVG, `audio/*` and `video/*`, and `attachment` for anything else.

**Gotchas**

- Every other request answers one `404` (`NOT_FOUND`): a private database, the setting off, another app's database, a blob of another database, an unknown or malformed id. Clearing public access or turning the setting off refuses the next request; a browser may show its copy for up to five minutes.
- Requests count against the signed-out limits shared with signed-out function calls: per address (`429 SIGNED_OUT_RATE_LIMITED`, `Retry-After: 60`) and the app's hourly `signedOutCeiling` (`429 SIGNED_OUT_CEILING_REACHED`; `503 SIGNED_OUT_CEILING_UNAVAILABLE` when it cannot be checked). A `200` or `304` is metered as `signedout.blob`.
- The URL ignores any credential and answers the app's allowed origins in CORS; an `<img>` needs neither.
{{/lang}}

---

## Permissions (database blobs)

| Operation                              | Required database permission     |
|----------------------------------------|----------------------------------|
| Upload, Delete                         | `read-write` or `owner`           |
| List, Get metadata, Download, Read     | `reader` or higher                |

{{#lang ts}}
---

## Complete example: image upload with progress + display

A **web walkthrough** composing the neutral calls already shown — [Upload](#upload), the `blobs:upload-progress` event ([Events](#events)), and the download URL ([Displaying images](#displaying-images)) — into one DOM flow, in an app built from the Vue template. The `<img>` wiring is web-DOM glue:

```typescript
async function uploadAndDisplay(
  client: JsBaoClient,
  db3Id: string,
  file: File,
  imgEl: HTMLImageElement
) {
  if (file.size > 100 * 1024 * 1024) {
    throw new Error("Database blobs are capped at 100 MB.");
  }
  const blobs = client.db3.blobs(db3Id);

  const onProgress = (e: any) => {
    if (e.blobId) console.log(`[${e.blobId}] ${e.status} (attempt ${e.attempts})`);
  };
  client.on("blobs:upload-progress", onProgress);

  try {
    const { blobId } = await blobs.upload(file); // filename + contentType inferred
    imgEl.src = blobs.downloadUrl(blobId, { disposition: "inline" });
    return blobId;
  } finally {
    client.off("blobs:upload-progress", onProgress);
  }
}
```

## Complete example: offline-ready gallery

A **web walkthrough** composing [List](#listing), `prefetch` ([Offline & the upload queue](#offline--the-upload-queue)), and the download URL ([Displaying images](#displaying-images)) into a gallery loader. Only the URL-wiring is web-specific:

```typescript
async function loadGallery(client: JsBaoClient, db3Id: string) {
  const blobs = client.db3.blobs(db3Id);
  const { items } = await blobs.list({ limit: 100 });
  const images = items.filter((b: any) => b.contentType?.startsWith("image/"));

  await blobs.prefetch(images.map((b: any) => b.blobId), { concurrency: 4 });

  return images.map((b: any) => ({
    id: b.blobId,
    url: blobs.downloadUrl(b.blobId, { disposition: "inline" }), // an <img> src
    filename: b.filename,
  }));
}
```
{{/lang}}
