# Agent Guide to Primitive Blob Buckets

Guidelines for AI agents implementing bucket storage in Primitive apps. **Blob buckets** are general-purpose binary storage that isn't tied to a database — use them for avatars, public assets, server-generated files, short-lived exports, and anywhere you need a signed URL. Files stored with a specific database are database blobs — see the [Blobs guide](AGENT_GUIDE_TO_PRIMITIVE_BLOBS.md).

## Bucket operations

A bucket's blobs are `client.blobBuckets.blobs(bucketIdOrKey)`: one object with `upload`, `read`, `prefetch`, `list`, `get`, `delete`, `deleteBatch`, `getSignedUrls`, `downloadUrl`, `uploads` and the pause/resume controls, the set a database's `client.db3.blobs(db3Id)` has. Uploads queue on the device and survive a restart, and reads are served from the device's copy first (see **Offline queue and device copies**). Bucket administration stays on `client.blobBuckets`. Upload accepts `tags: string[]` — there is no arbitrary `metadata` field.

### Upload

```typescript
  const blobs = client.blobBuckets.blobs("avatars");
  const { blobId } = await blobs.upload(data, {
    filename: "alice.jpg",
    contentType: "image/jpeg",
    tags: ["profile"],
  });
```

A blob's id is a ULID: the client mints one, or pass `blobId` to choose it. The same bytes uploaded under an id again store nothing and answer `bytesTransferred: 0`, so a retry under the same id is safe; other bytes under the id are refused with `409`, and an id that is not a ULID with `400`.

The filename, content type, uploader and tags are stored as object metadata, at most 2,048 bytes (UTF-8) together; an upload over that is refused with `400` `BLOB_METADATA_TOO_LARGE` and stores nothing, with `details.field` naming `tags` (or `filename` when it has none). A signed upload URL is held to the same limit.


### Read

```typescript
  const blobs = client.blobBuckets.blobs("avatars");

  // The bytes: from the device's copy when there is one, else downloaded and kept
  const image = (await blobs.read(blobId, { as: "blob" })) as Blob;
  const src = URL.createObjectURL(image); // for an <img> tag
```

`read(blobId, { as })` returns the device's copy when there is one, else downloads the bytes and keeps them; offline with no copy it rejects without a request.

To read a blob without keeping a copy, pass `retainLocal: false` to `read`; to remove copies already on the device, call `evict` with the blob ids (no request, works offline, answers `evicted`). Both work as on a database's blobs; see "Read without keeping a copy, and evict copies" in the [Blobs guide](AGENT_GUIDE_TO_PRIMITIVE_BLOBS.md). A blob whose upload is queued keeps its copy.

A download, direct or signed, is `inline` only for `image/*` other than SVG, `audio/*` and `video/*`; every other type is an `attachment`, and every answer carries `nosniff`. A signed URL minted with `disposition: "attachment"` always downloads. Over HTTP the bytes are `GET …/blobs/{blobId}/download` (`304` on `If-None-Match`, `206` on `Range`, and a `HEAD` form) and the metadata is `GET …/blobs/{blobId}`; a signed URL answers `304` and `206` the same way.

### List / metadata / delete

```typescript
  const blobs = client.blobBuckets.blobs("avatars");

  // List blobs in the bucket
  const { items, nextCursor } = await blobs.list({ limit: 50 });

  // One blob's metadata
  const meta = await blobs.get(blobId);

  // Delete a blob
  await blobs.delete(blobId);

  // Delete a batch of blobs (up to 500 ids) in one call
  const batchResult = await blobs.deleteBatch(expiredIds);
  // batchResult: { deleted, blobIds, bucketId }
```

`delete(id)` removes one blob. `deleteBatch(ids)` removes up to 500 blobs and returns `{ deleted, blobIds, bucketId }`; an empty array does nothing. The batch checks every ID before deleting anything. Once the server accepts, the device drops its copy of each id and any upload of it queued for this bucket; a refused delete changes nothing on the device.

**Gotcha when retrying deletion:** a missing blob still undergoes the preset's access check with `record.blobCreatedBy == null`. Under `personal-uploads`, whose fixed `delete` access is uploader-only (`record.blobCreatedBy == user.userId`), that compares `null` to the caller's id and refuses — so a member retrying a delete that already succeeded gets refused rather than a no-op. There's no rule to loosen for it; a function (acting on the app's own authority, bypassing the preset) is the way to make such a retry succeed.

From the CLI, `primitive blob-buckets head <bucket-id-or-key> <blob-id>` prints one blob's metadata (size, content type, sha256, tags, uploader, `createdAt`) without downloading the bytes — the `getMetadata` call as a command; add `--json` for the raw `BlobInfo`. `primitive blob-buckets metadata <bucket-id-or-key> <blob-id...>` prints up to 100 at once and the ids not found, and `list-blobs --signed-urls` prints each listed blob's signed URL. `primitive blob-buckets delete-blob <bucket-id-or-key> <blob-id...>` deletes one or many — multiple ids go through the batch endpoint as one all-or-nothing call, and `--batch` forces the batch endpoint even for a single id.

### Metadata batch

`getMetadataBatch` reads up to 100 blobs' metadata in one request and answers `{ items, missing }`: the `get` answer of each blob found, in order (a repeated id once per occurrence), and the ids with no blob. Every id must pass the preset's `read` rule, or the whole call is `403`. More than 100 ids is `400 METADATA_BATCH_OPTIONS_INVALID`; the client checks nothing first.

```typescript
  const { items, missing } = await client.blobBuckets.blobs("avatars").getMetadataBatch(blobIds);

  // items: each blob's metadata, as get answers it, in the order asked
  const sizes = new Map(items.map(({ blobId, numBytes }) => [blobId, numBytes]));
  // missing: the ids with no blob in the bucket, in the order asked
```

### List with signed URLs

`list` with `signedUrls: true` (optionally `expiresInSeconds` and `disposition`) answers each item with `signedUrl` and `signedUrlExpiresAt` (unix seconds). It needs a signed-in caller (`401` otherwise), `limit` is at most 100, and every item on the page must pass the preset's `share` rule, or the page is `403`. Each option is sent only when given; an option without `signedUrls: true` is `400 SIGNED_URL_OPTIONS_INVALID`.

```typescript
  const page = await client.blobBuckets.blobs("reports").list({
    limit: 50,
    cursor,
    signedUrls: true,
    expiresInSeconds: 3600,
    disposition: "attachment",
  });

  // Each link is a bearer credential: hand it to the reader, never log it.
  const links = page.items.map(({ blobId, filename, signedUrl }) => ({ blobId, filename, href: signedUrl }));
  // page.nextCursor: pass it back as `cursor` for the next page
```

Both calls are one request each, are never answered from the device or queued offline, and keep nothing on the device.

### Offline queue and device copies

```typescript
  const blobs = client.blobBuckets.blobs("avatars");

  // Bucket uploads carry bucketId on every upload event
  client.on("blobs:upload-completed", (event) => {
    if (event.bucketId === "avatars") console.log("stored", event.blobId);
  });

  await client.setNetworkMode("offline");
  const { blobId } = await blobs.upload(photo, { tags: ["profile"] }); // bytesTransferred: 0
  console.log(blobs.uploads()); // [{ blobId, bucketId: "avatars", status: "pending", … }]

  // Read from the device: an upload made here, a blob read or prefetched before
  const bytes = await blobs.read(blobId);

  // Keep blobs on the device ahead of going offline
  await client.setNetworkMode("online");
  await blobs.prefetch(blobIds);
```

- An upload made offline, or that hits a network error, resolves `bytesTransferred: 0` and stays queued; the queue sends it when the network returns, also after a restart. A refusal (`409` for other bytes under the id, `403`, `404`) rejects, is dropped, and fires `blobs:upload-failed` with `willRetry: false`.
- `uploads()` and the pause/resume controls cover this bucket's queued uploads only; each `blobs:upload-*` event of a bucket upload carries `bucketId`.
- Two tabs send each queued upload once: while one tab has it queued, paused or sending, a tab that signs in leaves it alone, and an identical call there (same bytes, same `blobId`) resolves `bytesTransferred: 0` and sends nothing. If that tab closes first, the upload stays stored; a later identical call or the next sign-in queues and sends it (a paused one stays paused until `resumeUpload`).
- Copies and queued uploads are the signed-in user's, filed under the bucket string the object was built with.

**Gotchas**

- `blobs(bucketKey)` and `blobs(bucketId)` keep separate copies and queues on the device. Pick one identifier per bucket and use it everywhere.
- A chosen `blobId` that is not a ULID rejects on the device with `code: "BLOB_ID_NOT_ULID"`; one already queued here for another target or with other bytes rejects with `code: "BLOB_ID_ALREADY_QUEUED"`. Nothing is stored or sent for either.

### Bucket admin (create / list / get / delete)

Admin/owner only. Deleting a bucket cascades to every blob inside it.

```typescript
  await client.blobBuckets.createBucket({
    bucketKey: "uploads",
    name: "User uploads",
    ttlTier: "28d",
    preset: "authenticated",
  });

  const buckets = await client.blobBuckets.listBuckets();
  const bucket = await client.blobBuckets.getBucket("uploads");

  await client.blobBuckets.deleteBucket("uploads"); // cascades to all blobs
```

## Overview

Buckets hold files independently of databases. Configure an access preset and a retention tier, then upload and read blobs. A blob can hold up to 100 MB.

## Bucket configuration

A bucket has a `ttlTier` and a `preset`. Configure via TOML sync (preferred), the CLI, or `createBucket` (see **Bucket admin** above).

```toml
# primitive/dev/blob-buckets/avatars.toml
[bucket]
key = "avatars"
name = "User avatars"
description = "Profile pictures"           # optional
ttlTier = "permanent"                       # 1d | 3d | 14d | 28d | 180d | 365d | permanent
preset = "authenticated"                    # public | authenticated | admin-only | personal-uploads
```

The TOML root table is `[bucket]` (not `[blobBucket]`). The CLI's `primitive config` reads from `primitive/<env>/blob-buckets/<key>.toml`. To change the preset later, edit the TOML and `primitive config push` again, or change it at runtime with `updateBucket` (see [Update a bucket's access](#update-a-buckets-access)).

Scaffold and apply it:

```bash
primitive config create blob-bucket avatars       # writes the file from the type's defaults
primitive config push --only blob-bucket/avatars  # applies just this bucket
```

### Access presets

Presets govern blob ops at the granularity of `read` (download/getMeta), `write` (upload), `list` (enumerate), `delete`, and `share` (mint a signed URL). Admin/owner always bypass.

| Preset             | Member access                                                                 |
|--------------------|-------------------------------------------------------------------------------|
| `public`           | Anyone, incl. anonymous, can `read`/`list`; no member `write`/`delete`/`share` |
| `authenticated`    | Any signed-in member: `read`/`write`/`list`/`delete`/`share` (`!isAnonymous()`) |
| `admin-only`       | Admin/owner only (every member op denied)                                      |
| `personal-uploads` | Any member `write`s; each member `read`/`delete`/`share`s only blobs where `record.blobCreatedBy == user.userId`; `list` is admin-only |

`public` is the only preset that serves **anonymous reads** — an unauthenticated request can `read`/`list` it directly (no signed URL needed).

### Access no preset expresses

Make the bucket `admin-only` and gate reads in a server function: its `authorize` decides who may read, and the handler returns signed URLs from `ctx.api.blobBuckets.getSignedUrls` (up to 100 ids per call). The function acts with the app's authority, so it reads the `admin-only` bucket — and so it signs any id it is handed. Pick the bucket (or check each id) from what `authorize` resolved in `ctx.auth`, never from the input alone; below, each team has its own bucket keyed `reports-<teamId>`, and an id from another team's bucket comes back in `missing`.

```ts
// functions/report-urls.ts — each team's `reports-<teamId>` bucket is admin-only.
import { defineFunction, requireMember } from "primitive-functions";

export default defineFunction({
  input: ["blobIds"],
  authorize: requireMember((input: { teamId: string; blobIds: string[] }) => input.teamId),
  handler: async (input: { blobIds: string[] }, ctx) => {
    const { items, missing } = await ctx.api.blobBuckets.getSignedUrls({
      bucketId: `reports-${ctx.auth.groupId}`, // the team authorize admitted
      body: { blobIds: input.blobIds, expiresInSeconds: 600 },
    });
    return { urls: items.map(({ blobId, url }) => ({ blobId, url })), missing };
  },
});
```

The client invokes the function and offers the URLs it returns as download links:

```typescript
  const result = await client.functions.invoke<{
    urls: Array<{ blobId: string; url: string }>;
    missing: string[];
  }>("report-urls", { input: { teamId, blobIds } });

  // Each URL downloads its report with no session until it expires.
  const links = result.status === "completed" ? (result.output?.urls ?? []) : [];
```

### Update a bucket's access

Change a bucket's access at runtime without recreating it (admin/owner only) with `updateBucket` and a new `preset`.

```typescript
  // Switch the bucket to a different preset.
  const bucket = await client.blobBuckets.updateBucket("uploads", { preset: "admin-only" });
  console.log(bucket.preset); // "admin-only"
```

From the CLI, a bucket's settings are TOML: `preset` switches the access, and `name`/`description` are plain fields.

```bash
primitive config set blob-bucket/avatars bucket.preset=admin-only
primitive config push --only blob-bucket/avatars
```

### TTL tiers

The storage layer automatically expires objects based on the bucket's `ttlTier`. Pick the shortest tier that fits.

| Tier        | Lifetime                          |
|-------------|-----------------------------------|
| `1d`        | ~1 day                            |
| `3d`        | ~3 days                           |
| `14d`       | ~14 days                          |
| `28d`       | ~28 days                          |
| `180d`      | ~180 days                         |
| `365d`      | ~365 days                         |
| `permanent` | No automatic expiry               |

Don't reach for `permanent` for short-lived content — pay only for what you need.

---

## Client API

Bucket administration lives at `client.blobBuckets`, taking `bucketIdOrKey` as its first argument; a bucket's blobs, signed URLs included, live at `client.blobBuckets.blobs(bucketIdOrKey)`. The core operations (upload, signed URL, read, list, metadata, delete) are shown in **Bucket operations** above; bucket admin in **Bucket admin**.

Notes on the surface:

- **Upload** `tags: string[]` is the only extra metadata — there is no arbitrary `metadata` field; `blobId` (a ULID) is optional. Accepts a `File`, `Blob`, `Uint8Array` or `ArrayBuffer` and resolves `{ blobId, numBytes, contentType, bytesTransferred }`; `get(blobId)` answers the stored metadata.
- **Signed URLs** (`getSignedUrls`) take 0 to 100 ids and an expiry of 30 to 86,400 seconds (default 300); a value out of range is refused, never clamped. Result: `{ items: [{ blobId, url, token }], missing, expiresAt (unix seconds), expiresInSeconds }`. A URL opens only the blob it was minted for: once that blob is deleted or replaced under its id, it is refused with `403`.
- **Read** answers a `Uint8Array` by default, or `as: "text" | "blob" | "arrayBuffer"`, from the device's copy when there is one.
- **List** is cursor-paginated; default limit 100, max 1000, and at most 100 with `signedUrls: true`.
- **Metadata batch** (`getMetadataBatch`) takes 0 to 100 ids and answers `{ items, missing }`.

### Gotchas when reading files

```typescript
// DON'T: invent a `.bucket(key)` builder — the bucket's blob object is blobs(key).
const bucket = client.blobBuckets.bucket("avatars"); // TypeError
// Correct:
const blobs = client.blobBuckets.blobs("avatars");

// DON'T: invent a `signedUrl` method — the object's mint is getSignedUrls, for one id or many.
await blobs.signedUrl(blobId, { expiresInSeconds: 3600 });
// Correct:
await blobs.getSignedUrls([blobId], { expiresInSeconds: 3600 });

// DON'T: attach `metadata: {...}` at upload time. The bucket upload API only
// accepts `tags: string[]`. There is no arbitrary metadata field, and even
// `tags` are stored as object metadata — they don't gate access on their own.
await blobs.upload(data, { filename, metadata: {} }); // does not compile

// DON'T: ask for a >24h signed URL — the server refuses it.
await blobs.getSignedUrls([id], { expiresInSeconds: 7 * 86400 }); // 400 SIGNED_URL_OPTIONS_INVALID

// DON'T: put a download URL in <img src> where no service worker adds auth. Use read(id, { as: "blob" }) + an object URL.
imgEl.src = `/app/${appId}/api/blob-buckets/${bucketId}/blobs/${blobId}/download`; // 403 without the worker
```

### Signed URLs

The bucket object's `getSignedUrls` mints links for up to 100 blobs in one request, for something without a session: a reader the preset does not admit, a share or email link, another service. To show a blob in the app, read it through the client (see [Choosing a read path](#choosing-a-read-path)):

```typescript
  const { items, missing, expiresAt } = await client.blobBuckets
    .blobs("avatars")
    .getSignedUrls(blobIds, { expiresInSeconds: 3600, disposition: "inline" });

  // Each URL is a bearer credential: hand it to the reader, never log it.
  const urls = new Map(items.map(({ blobId, url }) => [blobId, url]));
  // missing: the ids with no blob in the bucket; expiresAt: unix seconds
```

Each id with a blob gets a URL, in order; the others come back in `missing`. Every id must pass the preset's `share` rule, or the whole call is `403` with no URLs. A signed URL bypasses the bucket's preset entirely (anyone with the URL can read until it expires). Treat them as bearer tokens. Don't email or log them. The call is never queued offline, and a blob loaded through a URL is not kept on the device: use `read` or `prefetch` for an offline copy.

The signed-URL request endpoint requires `member` permission on the app, so generation itself is restricted to authenticated app users — even for a `public` bucket. The resulting URL is then unauthenticated.

### Displaying images

```typescript
  const avatars = client.blobBuckets.blobs("avatars");
  if (avatars.hasServiceWorkerControl()) {
    img.src = avatars.downloadUrl(blobId);
  } else {
    const bytes = (await avatars.read(blobId, { as: "blob" })) as Blob;
    img.src = URL.createObjectURL(bytes); // revoke it when the image goes
  }
```

In an app built from the Vue template, `blobs(bucket).downloadUrl(blobId)` works as an `<img>` source for a member the bucket's preset admits: `public/sw.js` adds the user's auth, and answers a blob inline only for images other than SVG, audio and video. Where no worker controls the page (`hasServiceWorkerControl()` is `false`), read the bytes and use an object URL, as above.

A bucket object's copies follow the database blob rules: a copy is checked with the server once it is 30 minutes old and the client is online (`304` keeps it, `403` or `404` removes it and `read` rejects, `200` replaces it), served as it is offline, and not kept over 10 MB.


---

## Choosing a read path

Read and show a bucket's blobs through the bucket object: it keeps a copy on the device, so the blob is there offline and the next read sends no request.

- `read(blobId, { as })` answers the device's copy, else downloads the bytes and keeps them.
- `downloadUrl` or `proxyUrl` works as an `<img>`, `<video>` or `<audio>` source on a page the service worker controls; the worker adds the member's auth and serves the same copies.

Mint a signed URL only to hand a blob to something that has no session: a reader the preset does not admit, a share or email link, another service, a player that cannot send auth headers. A blob loaded through one is not kept on the device and is not available offline.

---

## From a server function

A server function reaches buckets through `ctx.api.blobBuckets` — `uploadFile`, `upload`, `signedUploadUrl` / `signedUploadUrls`, `get` (metadata), `getMetadataBatch` (up to 100 ids), `download`, `downloadHeaders`, `getSignedUrl`, `getSignedUrls` (up to 100 ids), `list`, `delete`, `deleteBatch` (up to 500 ids), and bucket-level `getBucket` / `listBuckets` / `updateBucket`, plus `createBucket` / `deleteBucket`, which need the `blobBuckets:createBucket` / `blobBuckets:deleteBucket` capabilities. Function code acts as the system, so the bucket's preset — which governs client calls — is not evaluated; the function's own `authorize` method is the authorization.

`uploadFile` stores a file from its bytes, a filename and a content type, minting the `blobId` (a ULID) unless given one and computing the size and base64 SHA-256; it answers the blob's metadata plus `bytesTransferred`. `tags` are stored as given, any Unicode included.

```ts
const blob = await ctx.api.blobBuckets.uploadFile({ bucketId: "exports", bytes: csv, filename: "export.csv", contentType: "text/csv", tags: ["monthly"] });
```

`uploadFile` calls `upload`, which takes the blob's id and the bytes' size and base64 SHA-256, as a database blob's upload does: `ctx.api.blobBuckets.upload({ bucketId, blobId, "X-Blob-Filename": filename, "X-Blob-Size": size, "X-Blob-Sha256": sha256, body })`. A blob a function stores has `createdBy: null`. Pass `uploader` (or `"X-Blob-Uploader"` on `upload`) with a member's user id to store it as theirs: their `createdBy`, so in a `personal-uploads` bucket they read and delete it and other members cannot. Only a server function names an uploader (`403 UPLOADER_FUNCTION_ONLY` otherwise), never a signed-out run, and a non-member is `404 SUBJECT_USER_NOT_FOUND`.

To let a page upload a file straight to a bucket with no credential, mint a signed upload URL: `ctx.api.blobBuckets.signedUploadUrl({ bucketId, body: { maxBytes, contentType, filename?, tags?, uploader?, expiresInSeconds? } })` answers `{ url, blobId, bucketId, token, tokenId, maxBytes, contentType, filename, expiresAt, expiresInSeconds }`, and `signedUploadUrls` mints up to 100 at once. The client uploads the file with `client.blobBuckets.uploadSigned`, which sends one request with no `Authorization` header and resolves `{ blobId, bucketId, tokenId, filename, contentType, numBytes, createdAt }`; it refuses a database's URL with `INVALID_ARGUMENT` before sending. The URL takes one upload, and stores under `blobId` with no storage usage recorded. A signed upload is never queued: offline it throws `OFFLINE` and the URL stays usable. The rules, limits and refusals are those of a database's signed upload URL (see the blobs guide).

```typescript
  const { output } = await client.functions.invoke<{ url: string }>("screenshot-upload-url", {
    input: { filename: file.name },
  });
  const { blobId, bucketId } = await client.blobBuckets.uploadSigned(output!.url, file);
```

To sign many blobs, call `getSignedUrls` once rather than `getSignedUrl` per blob: one request whatever the count.

```ts
const { items, missing } = await ctx.api.blobBuckets.getSignedUrls({
  bucketId: "avatars",
  body: { blobIds, expiresInSeconds: 600 },
});
```

It answers `{ items: [{ blobId, url, token }], missing, expiresAt, expiresInSeconds }`: a URL (the same `getSignedUrl` mints) for each id that has a blob, in order, and the ids with none in `missing`. `expiresInSeconds` is 30 to 86,400 (default 300), and at most 3,600 in a signed-out run (where `getSignedUrl` refuses more too); a value outside it, more than 100 ids or an empty id is `400 SIGNED_URL_OPTIONS_INVALID`, never clamped. `disposition` (`inline` or `attachment`) is optional on both mints. A member calling it over the API has every id checked against the bucket's `share` rule first; one refusal fails the call with no URLs.

To sign a page you list, pass `signedUrls: true` to `list` (optionally `expiresInSeconds` and `disposition`); each item gains `signedUrl` and `signedUrlExpiresAt`, and `limit` is at most 100. A member must pass the `share` rule for every item on the page, or the call is `403`.

```ts
const page = await ctx.api.blobBuckets.list({ bucketId: "exports", signedUrls: true, limit: 50 });
```

The app offers each returned URL as a link, as for a database's files:

```typescript
  const result = await client.functions.invoke<{
    links: Array<{ blobId: string; filename: string | null; url: string }>;
  }>("shared-file-links", { input: {} });

  if (result.status === "completed") {
    for (const { blobId, filename, url } of result.output?.links ?? []) {
      const link = document.createElement("a");
      link.href = url;
      link.textContent = filename ?? blobId;
      link.download = filename ?? blobId;
      list.append(link);
    }
  }
```

`getMetadataBatch({ bucketId, body: { blobIds } })` answers `{ items, missing }`: the `get` metadata of each id found, in order, and the ids with no blob. A member has every id checked against the `read` rule first.

A blob a task run reads as input must outlive the run: a retried or replayed step re-reads the same `blobId`, and deleting the blob between attempts fails the step — and the run — with a not-found error. Don't delete such blobs from outside the run (a cancel path, another function) — put them in a bucket whose TTL tier matches their lifespan and let expiry clean them up.

## Gotchas

- Storing user-uploaded files in a bucket when they belong to one database's data and should be database blobs that follow its access.
- Leaving a bucket on `permanent` when blobs are only needed briefly. Object storage is billed; pick the shortest tier.
- Using `public` and then trying to enforce per-user access. `public` bypasses all per-user checks at read time. Use `authenticated` (or `personal-uploads` for owner-scoped blobs) and gate access in your own code before issuing signed URLs.
- A bucket whose info has `convertedFromRuleSet: true` is served as `admin-only` to members. Choose a preset with `updateBucket` (which clears the mark), and move any finer rule into a function's `authorize`.
- Showing a blob in your own app through a signed URL. It skips the device's copy and offline reads; read it through the bucket object instead (see [Choosing a read path](#choosing-a-read-path)).
- Writing to the underlying object store outside of Primitive. Side-channel objects don't appear in `list()` and won't be cleaned up by bucket deletion.
- Reusing a database id as a `bucketKey`. Different namespaces; offers no benefit and is confusing.
