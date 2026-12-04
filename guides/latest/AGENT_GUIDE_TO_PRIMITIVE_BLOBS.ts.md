# Agent Guide to Primitive Blobs

Database blobs are files stored with a database (`db3` in code) and follow its access. Each blob can hold up to 10 MB. Use [blob buckets](AGENT_GUIDE_TO_PRIMITIVE_BLOB_BUCKETS.md) for files independent of any database. Store a blob's `blobId` in a record field to attach the file to a record.

## Database blob operations

A database's blobs are reached through its blob accessor. The database does not need to be subscribed on the device.

```typescript
const blobs = client.db3.blobs(db3Id);
```

### Upload

```typescript
  const blobs = client.db3.blobs(db3Id);
  const { blobId } = await blobs.upload(data, {
    filename: "notes.txt",
    contentType: "text/plain",
  });
```

### Upload with disposition

`disposition` is stored on the blob (sent as `X-Blob-Disposition`).

```typescript
  const data = new TextEncoder().encode("hello blob");
  const { blobId, numBytes, contentType } = await blobs.upload(data, {
    filename: "hello.txt",
    contentType: "text/plain",
    disposition: "attachment", // or "inline"
    // retainLocal defaults to true; set false to drop local bytes once the
    // server confirms the upload.
  });
```

### List / URL / read

```typescript
  const blobs = client.db3.blobs(db3Id);

  const list = await blobs.list();
  const url = blobs.downloadUrl(blobId);              // synchronous
  const bytes = await blobs.read(blobId, { as: "arrayBuffer" });
```

### List / metadata / delete

```typescript
  const blobs = client.db3.blobs(db3Id);

  const { items, nextCursor } = await blobs.list({ limit: 50 });
  const meta = await blobs.get(blobId);
  console.log(meta.filename, meta.numBytes, meta.createdBy, meta.etag);
  await blobs.delete(blobId);
```

A blob's metadata is `blobId`, `filename`, `contentType`, `numBytes`, `sha256`, `createdBy` (the uploading member's user id; `null` for a signed upload), `createdAt`, `etag` (the download's tag) and `status`.

### Batch delete

Up to 500 ids in one request. An id that is not a blob of the database is skipped and counted; it answers `{ deleted, blobIds, db3Id }`. Once the server accepts, the client cancels a named upload queued for this database and drops its local copy of each id.

```typescript
  const { deleted } = await client.db3.blobs(db3Id).deleteBatch(blobIds);
```

### Signed URLs

`getSignedUrls` mints up to 100 URLs in one request. Each opens its blob with no credential until it expires: for a reader who holds no grant on the database, or an element that cannot send auth. Whoever can read the database can mint.

```typescript
  const { items, missing } = await client.db3
    .blobs(db3Id)
    .getSignedUrls(blobIds, { expiresInSeconds: 600, disposition: "attachment" });

  const links = items.map(({ blobId, url }) => ({ blobId, url }));
  // missing: the ids that are not an uploaded blob of the database
```

It answers `{ items: [{ blobId, url, token }], missing, expiresAt, expiresInSeconds }`: a URL for each uploaded blob, in order (a repeated id once per occurrence), and every other id in `missing`. `expiresInSeconds` is 30 to 86,400 (default 300) and `disposition` is `inline` or `attachment`; a value out of range is `400 SIGNED_URL_OPTIONS_INVALID`, never clamped. The call is one request and is never queued offline. Nothing it answers is kept on the device, and a file loaded through a URL is not cached by the client: use `read` or `prefetch` for an offline copy.

## Overview

Anyone who can read the database can list and download its blobs; anyone who can write it can upload or delete them. A database with sync turned off is read and written only by app admins and server functions, and the same holds for its blobs. Uploaded files queue when offline and downloaded files can be cached locally.

## Uploading

Repeated uploads can reuse the same file content. See **Upload with disposition** above for the full options form. The download endpoint chooses `Content-Disposition` from the `?disposition=` query param (default `attachment`), not from the upload-time value — pass `disposition` explicitly to the download URL when serving inline.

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

// DON'T: try to upload >10 MB to a database blob. The server returns 413.
// Use a blob bucket instead (100 MB cap).
```

### `uploadFile` vs `upload`

Both call the same code path. `uploadFile` returns a slightly trimmed result (`{ blobId, numBytes, bytesTransferred? }`). Prefer `upload`.

### Idempotent re-upload

Uploading the same `blobId` twice with **identical** `sha256` and `size` returns 200 with `bytesTransferred: 0` — the server keeps the existing object, so retries from a flaky network are free. Uploading the same `blobId` with **different** bytes (different sha256 or size) returns 409; pick a new `blobId` instead of overwriting. This dedup behavior is what makes retry-with-backoff upload loops safe.

---

## Listing

See **List / metadata / delete** above for the basic call. Each item carries `blobId`, `filename`, `contentType`, `numBytes`, `sha256`, and `createdAt`. `nextCursor` is an opaque pagination token, only present when more results exist — pass it back as the `cursor` option to page through results. `limit` accepts `1`–`100`; a larger value is clamped to `100`, and a zero, negative, or non-integer `limit` is rejected with a `400`. Page through `nextCursor` for more than 100 blobs rather than asking for a bigger page.

```typescript
  // `list<T>` types each item — declare the fields your app reads.
  interface BlobItem {
    blobId: string;
    filename: string;
    contentType: string;
    numBytes: number;
    sha256: string;
    createdAt: string;
  }

  const page1 = await blobs.list<BlobItem>({ limit: 50 });
  for (const b of page1.items) {
    console.log(b.blobId, b.filename, b.contentType, b.numBytes, b.sha256, b.createdAt);
  }

  // `nextCursor` is an opaque token; only present when more results remain.
  if (page1.nextCursor) {
    const page2 = await blobs.list<BlobItem>({ cursor: page1.nextCursor });
    return page2.items;
  }
```

---

## Get metadata

See **List / metadata / delete** above.

```typescript
const meta = await blobs.get(blobId);
// { blobId, filename, contentType, numBytes, sha256, createdAt, ... }
```

---

## Downloading

### Download URL

The basic call is shown in **List / URL / read** above. `downloadUrl` is synchronous and returns a string. The URL carries no credentials: in an app built from the Vue template, its service worker adds the user's auth (see [Displaying images](#displaying-images)).
```typescript
  const url = blobs.downloadUrl(blobId, {
    disposition: "attachment",        // or "inline"
    attachmentFilename: "report.pdf", // optional override (RFC 5987-encoded)
  });
```

### Read content into memory

`read` is shown in **List / URL / read** above. It checks the cache first; on a miss it fetches from the server and writes the response into the cache.

```typescript
  const text = await blobs.read(blobId, { as: "text" });
  const buf = await blobs.read(blobId, { as: "arrayBuffer" });
  const bytes = await blobs.read(blobId, { as: "uint8array" }); // default

  // Bypass the local cache and re-fetch from the server.
  const fresh = await blobs.read(blobId, { as: "text", forceRedownload: true });
```

`{ as: "blob" }` is also available and returns a `Blob`. When offline (`networkMode === "offline"`) and the cache is empty, `read` throws `"Blob cache unavailable while offline"`.

A local copy confirmed less than 30 minutes ago is served with no request. An older one is checked by the `read` or `prefetch` that finds it, while the client is online and has a session token: `304` keeps it and restarts the 30 minutes; `403` or `404` (access revoked, blob deleted) removes the copy and `read` rejects with that `status`; `200` replaces it. Offline, or when the check cannot decide (network error, `401`, `429`, `5xx`), the copy is served as it is. A copy whose upload is still queued is never checked or removed. A blob over 10 MB is returned and not kept, and `prefetch` skips it. A database's copies are removed when the client emits `db3:gone` or `db3:evicted` for it. The Vue template's service worker keeps the same rules over the same cache, so a copy either one confirmed is fresh for the other.

### Range requests and conditional GETs

The database blob download endpoint supports two HTTP behaviors useful when streaming media or revalidating cached bytes:

- **Range requests.** Send `Range: bytes=START-END` (or `bytes=START-`) and the server replies with `206 Partial Content` and the requested slice. A start at or past the end returns `416`; any other form (a suffix `bytes=-N`, several ranges) returns the whole blob with `200`. This is what media players use to seek; you usually don't issue these manually, but if you build a custom player it works as expected.
- **Conditional GET.** The server emits an `ETag` (the blob's sha256). Send `If-None-Match: <etag>` on subsequent requests and the server returns `304 Not Modified` with no body when the bytes are unchanged.

Signed URLs of both kinds (database and bucket blobs) answer `Range` and `If-None-Match` the same way, and `If-Range` other than the current tag gets the whole blob with `200`. A signed URL opens only the bytes it was minted for: once the blob is replaced it answers `403 SIGNED_URL_INVALID`, so a resumed download never mixes two files.

---

## Deleting

See **List / metadata / delete** above.

```typescript
const { deleted } = await blobs.delete(blobId); // { deleted: true }
```

Once the server accepts the delete, the client cancels an upload of that `blobId` queued for this database, in flight included, and clears this database's local bytes of it. An upload of the same id queued for another database stays queued, and a refused delete changes nothing on the device. `deleteBatch` cleans up the same way.

---

## Offline & the upload queue

The upload queue is keyed by user identity, retries with exponential backoff (2s base, 60s max), and persists across reloads and app restarts: a queued or in-flight upload resumes in the next client for the same app and user, and never for another user. While offline, bytes are written to the local cache immediately and queued; `upload()` resolves without waiting for the network (`bytesTransferred: 0`). Reads are served from the cache for blobs previously uploaded or downloaded on this device/user, and `prefetch` warms the cache — its per-blob errors are logged and swallowed, so it resolves once all attempts complete regardless of individual failures. Coming back online resumes queue processing automatically, draining the queue in the background.

```typescript
  await client.setNetworkMode("offline");

  // Bytes are written to the local cache immediately and queued. upload()
  // resolves without waiting for the network (bytesTransferred is 0).
  const { blobId } = await blobs.upload(data, {
    filename: "draft.txt",
    contentType: "text/plain",
  });

  // Reads served from cache for blobs uploaded or downloaded on this device.
  const text = await blobs.read(blobId, { as: "text" });

  // Warm the cache; per-blob errors are logged and swallowed.
  await blobs.prefetch(blobIds, { concurrency: 4 });

  // Queued uploads resume automatically once back online.
  await client.setNetworkMode("online");
```

An upload whose request fails for a retryable reason (no connection, a timeout, a `5xx`) is queued the same way and answers `bytesTransferred: 0`; a refusal such as a `403` throws and queues nothing.

In a web app open in several tabs, each queued upload is sent by one tab: a tab that signs in while another tab has the upload queued, paused or sending leaves it to that tab. If that tab closes first, the upload stays on the device and the next sign-in sends it.

A `409` (other bytes already stored under the `blobId`) is a refusal too, and is never retried, also when it answers a background attempt of an upload queued offline: the upload leaves `uploads()` with its local copy and `blobs:upload-failed` fires once with `willRetry: false`. Upload under a new `blobId`, or `read` the stored blob.


---

## Gotchas: upload queue management

Inspect and control a database's upload queue, and set the client-wide upload concurrency (applies to all databases). The `queueId` is the `blobId` for database blob uploads.

```typescript
  // Inspect what's queued for this database. Each task carries queueId, blobId,
  // filename, contentType, numBytes, status, attempts, nextAttemptAt, lastError.
  const tasks = blobs.uploads();

  // Pause/resume by blobId (the queueId is the blobId for database uploads).
  blobs.pauseUpload(blobId);
  blobs.resumeUpload(blobId);

  blobs.pauseAll();
  blobs.resumeAll();

  // Concurrency is set on the client (global, all databases).
  client.setBlobUploadConcurrency(5); // min 1; default 2
  const concurrency = client.getBlobUploadConcurrency();
```


---

## Events

The upload queue emits lifecycle events. `upload-progress` is *not* a byte-level progress event — it fires on status transitions. There is no per-byte progress callback. A `delete` the server accepts mid-upload cancels the in-flight transfer and evicts the cached bytes.

```typescript
  // status is one of: "queued" | "uploading" | "pending" | "paused"
  client.on("blobs:upload-progress", (e) => {
    console.log(e.queueId, e.blobId, e.status, e.numBytes, e.attempts);
  });

  client.on("blobs:upload-completed", (e) => {
    console.log("done", e.blobId, e.queueId);
  });

  client.on("blobs:upload-failed", (e) => {
    console.log("failed", e.blobId, e.lastError, "retry?", e.willRetry);
  });
```

---

## Displaying images

```typescript
  const imageUrl = blobs.downloadUrl(blobId, { disposition: "inline" });
```

The image shows for a signed-in user who can read the database.

Put the URL in an `<img>` or `<video>` source. In an app built from the Vue template, `public/sw.js` intercepts database and bucket blob downloads and adds the user's auth, and `main.ts` mounts the app once the worker controls the page (or after 3 s). An app not built from the template needs a service worker like the one in the `js-bao-wss-client` README.

Where no worker controls the page (`blobs.hasServiceWorkerControl()` is `false`, as after a hard reload), read the bytes with `blobs.read(blobId, { as: "blob" })` and use `URL.createObjectURL(blob)` as the source; revoke it with `URL.revokeObjectURL` when done.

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

To show a database's images to readers who hold no grant on it (a feed from a database the app holds), the function lists the blobs with `signedUrls: true` and the page puts each item's `signedUrl` in an `<img>`. The URL is the only credential.

```ts
const { items } = await ctx.api.db3.blobs.list({ db3Id, signedUrls: true, expiresInSeconds: 600 });
return { images: items.map(({ blobId, signedUrl }) => ({ blobId, url: signedUrl })) };
```

The app calls the function and shows each returned URL:

```typescript
  const result = await client.functions.invoke<{
    images: Array<{ blobId: string; url: string }>;
  }>("feed-signed-urls", { input: {} });

  if (result.status === "completed") {
    for (const { blobId, url } of result.output?.images ?? []) {
      const img = document.createElement("img");
      img.src = url;
      img.alt = blobId;
      container.append(img);
    }
  }
```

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

It answers `{ items: [{ blobId, url, token }], missing, expiresAt, expiresInSeconds }`; every id that is not an uploaded blob of the database gets no URL and is listed in `missing`. Whoever can download the database's blobs can mint: an app owner or admin, a member who can read the database, a server function. A loaded URL answers the stored `Content-Type`, the minted disposition, `Range` (`206`, `416` past the end), and `Cache-Control: private, max-age=<seconds until expiry>`. A stored type that is not exactly one media type always downloads.

`ctx.api.db3.blobs.getMetadataBatch({ db3Id, body: { blobIds } })` reads up to 100 blobs' metadata in one request and answers `{ items, missing }`: the `get` answer of each blob found, in order, and every other id.

For bucket blobs, `ctx.api.blobBuckets.getSignedUrls({ bucketId, body: { blobIds, expiresInSeconds, disposition } })` mints up to 100 of `getSignedUrl`'s URLs in one call; it answers `items` for the ids that have a blob and `missing` for those that do not. `list` and `getMetadataBatch` take the same options on buckets. Each call is one request, whatever the count.

**Gotchas**

- A URL works for anyone holding it until it expires. Deleting the blob or the database makes the server refuse it at once (`404`), but a browser that loaded it may show its cached copy until expiry. Mint a short `expiresInSeconds` when a deleted image must disappear quickly.
- Removing a member's grant does not void URLs already minted.
- A value outside its range is `SIGNED_URL_OPTIONS_INVALID` (`details.field` names it), never clamped. A loaded URL past its expiry is `403 SIGNED_URL_EXPIRED`; an altered one, one used for another blob, or one minted before the blob was deleted and uploaded again under its id, `403 SIGNED_URL_INVALID`. Mint again after a re-upload.
- The byte read is `ctx.api.db3.blobs.download` (likewise `ctx.api.agentSessions.attachments.download`). It returns bytes, not a URL; the clients' `downloadUrl` is what returns a URL.

---

## Signed upload URLs

A server function mints a URL that accepts one upload with no credential, so a page uploads a file straight to storage, signed out included. Each URL names the `blobId` the file will be stored under. `ctx.api.db3.blobs.signedUploadUrl` mints one for a database the app holds; the page uploads with `client.db3.uploadSigned(url, file)`, which sends no `Authorization` header.

```ts
// In the function: the database id comes from a config var, never from the caller.
const { url, blobId } = await ctx.api.db3.blobs.signedUploadUrl({
  db3Id: await ctx.configVar("UPLOADS_DB3_ID"),
  body: { maxBytes: 5 * 1024 * 1024, contentType: input.contentType, filename: input.filename },
});
```

```typescript
  const { output } = await client.functions.invoke<{ url: string }>("attachment-upload-url", {
    input: { contentType: file.type, filename: file.name },
  });
  const { blobId } = await client.db3.uploadSigned(output!.url, file);
```

`ctx.api.blobBuckets.signedUploadUrl({ bucketId, body })` mints one for a bucket (named by id or key); its body also takes `tags`. The page `PUT`s the file's bytes to `url` with the URL's `contentType` as `Content-Type`. `signedUploadUrls` on either namespace mints 1 to 100 at once: body `{ uploads: [{ maxBytes, contentType, filename?, tags? }], uploader?, expiresInSeconds? }`, answer `{ items: [{ blobId, url, token, tokenId, maxBytes, contentType, filename }], expiresAt, expiresInSeconds }` in input order (plus `bucketId` for a bucket).

| Body field | Values |
|---|---|
| `maxBytes` | integer, 1 to 10,485,760 |
| `contentType` | one lowercase media type, no parameters or wildcard |
| `expiresInSeconds` | integer, 30 to 3,600; default 300 |
| `filename` | 1 to 255 characters, no control characters, `/` or `\`; default `upload` |
| `uploader` | a member's user id: the blob is stored as theirs (`createdBy`, and a database blob's storage); absent, the app's |
| `tags` | bucket only: up to 20 tags of 1 to 64 characters |

The single mint answers `{ url, token, tokenId, blobId, maxBytes, contentType, filename, expiresAt, expiresInSeconds }` (plus `bucketId` for a bucket). A database upload answers `201 { blobId, tokenId, filename, contentType, numBytes, createdAt }`; a bucket upload adds `bucketId`.

**Gotchas**

- A signed-out page reaches the minting function only when the app sets `[app] signedOutAccess = true` in `app.toml` and the function's TOML declares `public = true` (with an `authorize`, such as `allowAnyone()`); otherwise its call answers `401` before the function runs. A function whose `input` list names keys declares them under `[function.inputSchema.properties]`, or push refuses it (`FUNCTION_INPUT_SCHEMA_REQUIRED`).
- Only a server function can mint (`FUNCTION_ROUTE_FUNCTION_ONLY`), and a database URL only for a database whose `custodian` is `"app"` (`DB3_NOT_APP_HELD`). A value outside its range is `SIGNED_UPLOAD_OPTIONS_INVALID`, never clamped. A signed-out run can mint but cannot name an `uploader` (`FUNCTION_SIGNED_OUT_REFUSED`).
- A URL is single use. A second upload (`SIGNED_UPLOAD_ALREADY_USED`, 409), another type (`SIGNED_UPLOAD_TYPE_MISMATCH`), a larger file (`SIGNED_UPLOAD_TOO_LARGE`) or an expired URL (`SIGNED_UPLOAD_EXPIRED`) is refused; an upload cut off part way also uses up the URL. Mint a new URL to retry.
- The `blobId` is not reserved: an upload to an id that already holds a blob is `409 SIGNED_UPLOAD_BLOB_EXISTS` and the stored blob is unchanged. Confirm the blob's `createdBy` and `sha256` with `get` or `getMetadataBatch` before trusting a `blobId` a page sends back.
- The target and the uploader are checked again at upload: a database or bucket deleted (or a database moved) since the mint is `404 SIGNED_UPLOAD_TARGET_GONE`; an `uploader` no longer a member is `403 SIGNED_UPLOAD_UPLOADER_NOT_MEMBER`. Neither uses up the URL.
- `primitive spent-tokens get <tokenId>` shows whether and when a URL was used.

---

## Public blob URLs

A blob in a public database (`level: "reader"`, set with `client.db3.permissions(db3Id).setPublicAccess`) has a stable URL anyone can load, signed in or not, while the app sets `[app] signedOutAccess = true`. `client.db3.publicBlobUrl(db3Id, blobId)` builds it with no request and no token; use it as an `<img>` source on a public page:

```typescript
  const { output } = await client.functions.invoke<{ db3Id: string; blobIds: string[] }>("gallery");
  for (const blobId of output!.blobIds) {
    const img = document.createElement("img");
    img.src = client.db3.publicBlobUrl(output!.db3Id, blobId);
    gallery.append(img);
  }
```

The URL is `<apiUrl>/app/<appId>/api/public/db3/<db3Id>/blobs/<blobId>`; `primitive db3 public-access blob-url <db3-id> <blob-id>` prints it. A `200` carries `Cache-Control: public, max-age=300` and the blob's `ETag`, and `If-None-Match` with it answers `304`. `Content-Disposition` is `inline` for `image/*` other than SVG, `audio/*` and `video/*`, and `attachment` for anything else.

**Gotchas**

- Every other request answers one `404` (`NOT_FOUND`): a private database, the setting off, another app's database, a blob of another database, an unknown or malformed id. Clearing public access or turning the setting off refuses the next request; a browser may show its copy for up to five minutes.
- Requests count against the signed-out limits shared with signed-out function calls: per address (`429 SIGNED_OUT_RATE_LIMITED`, `Retry-After: 60`) and the app's hourly `signedOutCeiling` (`429 SIGNED_OUT_CEILING_REACHED`; `503 SIGNED_OUT_CEILING_UNAVAILABLE` when it cannot be checked). A `200` or `304` is metered as `signedout.blob`.
- The URL ignores any credential and answers the app's allowed origins in CORS; an `<img>` needs neither.

---

## Permissions (database blobs)

| Operation                              | Required database permission     |
|----------------------------------------|----------------------------------|
| Upload, Delete                         | `read-write` or `owner`           |
| List, Get metadata, Download, Read     | `reader` or higher                |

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
  if (file.size > 10 * 1024 * 1024) {
    throw new Error("Database blobs are capped at 10 MB. Use a bucket instead.");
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
