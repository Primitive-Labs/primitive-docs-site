# Agent Guide to Primitive Blob Buckets

Guidelines for AI agents implementing bucket storage in Primitive apps. **Blob buckets** are general-purpose binary storage that isn't tied to a database — use them for avatars, public assets, server-generated files, short-lived exports, and anywhere you need a signed URL. Files stored with a specific database are database blobs — see the [Blobs guide](AGENT_GUIDE_TO_PRIMITIVE_BLOBS.md).

## Bucket operations

Blob calls go through the bucket object, `client.blobBuckets.blobs(bucketIdOrKey)`, which has the methods of a database's `client.db3.blobs(db3Id)`: `upload` (queued while offline), `list`, `get`, `read` (local copy first), `prefetch`, `delete`, `deleteBatch`, `getSignedUrls` and the upload queue. Bucket administration stays on `client.blobBuckets`. An upload takes `tags` — there is no arbitrary `metadata` field.

### Upload

```swift
  let avatars = client.blobBuckets.blobs("avatars")
  let result = try await avatars.upload(
    data: data,
    options: BucketBlobUploadOptions(filename: "alice.jpg", contentType: "image/jpeg", tags: ["profile"])
  )
  let blobId = result.blobId
  // Offline, the upload is queued (bytesTransferred == 0) and sent once the
  // client is back online, by this launch or the next.

  // Name the id (a ULID) to make a retry safe. While an upload of that id is
  // queued here, the same bytes answer it again; other bytes throw
  // `.invalidArgument`.
  let retried = try await avatars.upload(data: data, options: BucketBlobUploadOptions(blobId: blobId))
```

A blob's id is a ULID: the client mints one, or pass `blobId` to choose it. The same bytes uploaded under an id again store nothing and answer `bytesTransferred: 0`, so a retry under the same id is safe; other bytes under the id are refused with `409`, and an id that is not a ULID with `400`.

The filename, content type, uploader and tags are stored as object metadata, at most 2,048 bytes (UTF-8) together; an upload over that is refused with `400` `BLOB_METADATA_TOO_LARGE` and stores nothing, with `details.field` naming `tags` (or `filename` when it has none). A signed upload URL is held to the same limit.

An upload made offline, or one that cannot reach the server, is stored and queued and answers `bytesTransferred == 0`; the queue is kept in the client's storage and sent after reconnecting, by this launch or the next. A refusal (`400`, `403`, `404`, `409`, `413`) throws and queues nothing.

A `blobId` you name is checked on the device first: one that is not a ULID throws `JsBaoError` `.invalidArgument` with nothing sent. The upload then waits until this user's queued uploads from an earlier launch are restored; if they cannot be read, it throws `.unavailable` and stores nothing. While an upload of the id is queued or in flight here, the same bytes for the same bucket by the same user answer the queued result again; another bucket, other bytes or another user throw `.invalidArgument` and leave the queued upload as it is.

### Read

```swift
  // The bytes: the copy on this device first, else the server's (kept locally).
  // A copy older than 30 minutes is checked with the server when online.
  let blobs = client.blobBuckets.blobs("avatars")
  let bytes = try await blobs.read(blobId: blobId)
```

`read` serves the copy on the device first; with none, while offline, it throws `JsBaoError` `.offline`. See [Local copies](#local-copies).

To read a blob without keeping a copy, pass `retainLocal: false` to `read`; to remove copies already on the device, call `evict` with the blob ids (no request, works offline, answers `evicted`). Both work as on a database's blobs; see "Read without keeping a copy, and evict copies" in the [Blobs guide](AGENT_GUIDE_TO_PRIMITIVE_BLOBS.md). A blob whose upload is queued keeps its copy.

A download, direct or signed, is `inline` only for `image/*` other than SVG, `audio/*` and `video/*`; every other type is an `attachment`, and every answer carries `nosniff`. A signed URL minted with `disposition: "attachment"` always downloads. Over HTTP the bytes are `GET …/blobs/{blobId}/download` (`304` on `If-None-Match`, `206` on `Range`, and a `HEAD` form) and the metadata is `GET …/blobs/{blobId}`; a signed URL answers `304` and `206` the same way.

### List / metadata / delete

```swift
  let avatars = client.blobBuckets.blobs("avatars")

  // List blobs in the bucket
  let page = try await avatars.list(limit: 50)
  let items = page.items
  let nextCursor = page.nextCursor

  // One blob's metadata
  let meta = try await avatars.get(blobId: blobId)

  // Delete a blob
  _ = try await avatars.delete(blobId: blobId)

  // Delete a batch of blobs (up to 500 ids) in one call
  let batchResult = try await avatars.deleteBatch(blobIds: expiredIds)
  // batchResult: BatchBlobDeleteResult { deleted, blobIds, bucketId }
```

`delete(blobId:)` removes one blob. `deleteBatch(blobIds:)` removes up to 500 blobs and returns `BatchBlobDeleteResult` (`deleted`, `blobIds`, `bucketId`); an empty array does nothing. The batch checks every ID before deleting anything. Once the server accepts either, an upload of the id queued for this bucket is cancelled and this bucket's local copy goes; a refused delete changes nothing on the device.

**Gotcha when retrying deletion:** a missing blob still undergoes the preset's access check with `record.blobCreatedBy == null`. Under `personal-uploads`, whose fixed `delete` access is uploader-only (`record.blobCreatedBy == user.userId`), that compares `null` to the caller's id and refuses — so a member retrying a delete that already succeeded gets refused rather than a no-op. There's no rule to loosen for it; a function (acting on the app's own authority, bypassing the preset) is the way to make such a retry succeed.

From the CLI, `primitive blob-buckets head <bucket-id-or-key> <blob-id>` prints one blob's metadata (size, content type, sha256, tags, uploader, `createdAt`) without downloading the bytes — the `getMetadata` call as a command; add `--json` for the raw `BlobInfo`. `primitive blob-buckets metadata <bucket-id-or-key> <blob-id...>` prints up to 100 at once and the ids not found, and `list-blobs --signed-urls` prints each listed blob's signed URL. `primitive blob-buckets delete-blob <bucket-id-or-key> <blob-id...>` deletes one or many — multiple ids go through the batch endpoint as one all-or-nothing call, and `--batch` forces the batch endpoint even for a single id.

### Metadata batch

`getMetadataBatch` reads up to 100 blobs' metadata in one request and answers `{ items, missing }`: the `get` answer of each blob found, in order (a repeated id once per occurrence), and the ids with no blob. Every id must pass the preset's `read` rule, or the whole call is `403`. More than 100 ids is `400 METADATA_BATCH_OPTIONS_INVALID`; the client checks nothing first.

```swift
  let batch = try await client.blobBuckets.blobs("avatars").getMetadataBatch(blobIds: blobIds)

  // batch.items: each blob's metadata, as get(blobId:) answers it, in the order asked
  let sizes = Dictionary(batch.items.map { ($0.blobId, $0.numBytes) }, uniquingKeysWith: { first, _ in first })
  // batch.missing: the ids with no blob in the bucket, in the order asked
```

### List with signed URLs

`list` with `signedUrls: true` (optionally `expiresInSeconds` and `disposition`) answers each item with `signedUrl` and `signedUrlExpiresAt` (unix seconds). It needs a signed-in caller (`401` otherwise), `limit` is at most 100, and every item on the page must pass the preset's `share` rule, or the page is `403`. Each option is sent only when given; an option without `signedUrls: true` is `400 SIGNED_URL_OPTIONS_INVALID`.

```swift
  let page = try await client.blobBuckets.blobs("reports").list(
    limit: 50, cursor: cursor, signedUrls: true, expiresInSeconds: 3600, disposition: .attachment
  )

  // Each link is a bearer credential: hand it to the reader, never log it.
  let links = page.items.map { ($0.blobId, $0.signedUrl) }
  // page.nextCursor: pass it back as `cursor` for the next page
```

Both calls are one request each, are never answered from the device or queued offline, and keep nothing on the device.

### Bucket admin (create / list / get / delete)

Admin/owner only. Deleting a bucket cascades to every blob inside it.

```swift
  _ = try await client.blobBuckets.createBucket(params: CreateBlobBucketParams(
    bucketKey: "uploads",
    name: "User uploads",
    ttlTier: .twentyEightDays,
    preset: .authenticated
  ))

  let buckets = try await client.blobBuckets.listBuckets()
  let bucket = try await client.blobBuckets.getBucket(bucketIdOrKey: "uploads")

  _ = try await client.blobBuckets.deleteBucket(bucketIdOrKey: "uploads")  // cascades to all blobs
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

```swift
  struct ReportRequest: Encodable, Sendable { let teamId: String; let blobIds: [String] }
  struct SignedBlob: Decodable, Sendable { let blobId: String; let url: String }
  struct ReportUrls: Decodable, Sendable { let urls: [SignedBlob]; let missing: [String] }

  let result: FunctionResult<ReportUrls> = try await client.functions.invoke(
    "report-urls",
    input: ReportRequest(teamId: teamId, blobIds: blobIds)
  )

  // Each URL downloads its report with no session until it expires.
  let links = result.status == "completed" ? (result.output?.urls ?? []).map { ($0.blobId, $0.url) } : []
```

### Update a bucket's access

Change a bucket's access at runtime without recreating it (admin/owner only) with `updateBucket` and a new `preset`.

```swift
  // Switch the bucket to a different preset.
  let bucket = try await client.blobBuckets.updateBucket(
    bucketIdOrKey: "uploads",
    params: UpdateBlobBucketParams(preset: .adminOnly)
  )
  print(bucket.preset) // .adminOnly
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

Bucket administration lives at `client.blobBuckets`; a bucket's blobs, signed URLs included, at `client.blobBuckets.blobs(bucketIdOrKey)`, a new object per call over the client's one queue and local copies. The core operations (upload, signed URL, read, list, metadata, delete) are shown in **Bucket operations** above; bucket admin in **Bucket admin**.

Notes on the surface:

- **Upload** `tags` is the only extra metadata — there is no arbitrary `metadata` field; `blobId` (a ULID) is optional. Accepts `data: Data`; answers `BlobUploadResult` (`blobId`, `numBytes`, `contentType`, `bytesTransferred`). `get(blobId:)` answers the stored `BucketBlobInfo`.
- **Signed URLs** (`getSignedUrls`) take 0 to 100 ids and an expiry of 30 to 86,400 seconds (default 300); a value out of range is refused, never clamped. Result: `{ items: [{ blobId, url, token }], missing, expiresAt (unix seconds), expiresInSeconds }`. A URL opens only the blob it was minted for: once that blob is deleted or replaced under its id, it is refused with `403`.
- **Read** answers the blob's bytes as `Data` (`read(blobId:as: String.self)` and `read(blobId:as: T.self)` decode them), from the local copy when there is one. `downloadRequest(blobId:)` is the authenticated `URLRequest`, for an image library.
- **List** is cursor-paginated; default limit 100, max 1000, and at most 100 with `signedUrls: true`.
- **Metadata batch** (`getMetadataBatch`) takes 0 to 100 ids and answers `{ items, missing }`.


### Signed URLs

The bucket object's `getSignedUrls` mints links for up to 100 blobs in one request, for something without a session: a reader the preset does not admit, a share or email link, another service. To show a blob in the app, read it through the client (see [Choosing a read path](#choosing-a-read-path)):

```swift
  let signed = try await client.blobBuckets.blobs("avatars")
    .getSignedUrls(blobIds: blobIds, expiresInSeconds: 3600, disposition: .inline)

  // Each URL is a bearer credential: hand it to the reader, never log it.
  let urls = Dictionary(signed.items.map { ($0.blobId, $0.url) }, uniquingKeysWith: { first, _ in first })
  // signed.missing: the ids with no blob in the bucket; signed.expiresAt: unix seconds
```

Each id with a blob gets a URL, in order; the others come back in `missing`. Every id must pass the preset's `share` rule, or the whole call is `403` with no URLs. A signed URL bypasses the bucket's preset entirely (anyone with the URL can read until it expires). Treat them as bearer tokens. Don't email or log them. The call is never queued offline, and a blob loaded through a URL is not kept on the device: use `read` or `prefetch` for an offline copy.

The signed-URL request endpoint requires `member` permission on the app, so generation itself is restricted to authenticated app users — even for a `public` bucket. The resulting URL is then unauthenticated.

### Displaying images

```swift
    BlobImage(client.blobBuckets.blobs("avatars"), blobId: blobId) { image in
      image.resizable().scaledToFill()
    } placeholder: {
      ProgressView()
    }
```

`BlobImage` is in the `JsBaoClientUI` product and has the `AsyncImage` shapes: `BlobImage(blobs, blobId:)`, the `content:placeholder:` form above, and `BlobImage(blobs, blobId:) { phase in … }` over `BlobImagePhase`. It loads through the bucket object's `read`: the user's auth, the copy already on the device, and `JsBaoError` `.offline` when the client is offline with no copy. The load restarts when the client, the bucket or the blob changes.

## Local copies

A bucket object keeps a copy of each blob it uploads or reads, in memory, and the upload queue in the client's storage:

```swift
  client.setNetworkMode(.offline)

  // Stored and queued at once; nothing is sent (bytesTransferred == 0).
  let queued = try await avatars.upload(data: data, options: BucketBlobUploadOptions(contentType: "image/png"))
  let pending = await avatars.uploadsAsync()   // this bucket's queued uploads

  // Served from the copy kept by the upload.
  let bytes = try await avatars.read(blobId: queued.blobId)

  // Back online: the queue drains, and prefetch keeps copies for later.
  client.setNetworkMode(.online)
  await avatars.prefetch(blobIds: blobIds)
```

- A copy confirmed less than 30 minutes ago is served with no request.
- An older one is checked by the `read` that finds it, while the client is online: `304` keeps it and restarts the 30 minutes; `403` or `404` removes every local copy of the blob and the read throws; `200` replaces it. Offline, or when the check cannot decide (network error, `401`, `429`, `5xx`), the copy is served as it is.
- A copy whose upload is still queued is never checked or removed.
- A copy is served only to the user it was kept under: after a sign-in or a change of user, `read` downloads again.
- A `read` or `prefetch` belongs to the user signed in when it is called: once another user is signed in, `read` sends nothing and throws `JsBaoError` `.blobReadIdentityChanged`, and `prefetch` stops.
- A blob over 10 MB is returned and not kept, and `prefetch` skips it. `read(blobId:force: true)` always downloads.

---

## Choosing a read path

Read and show a bucket's blobs through the bucket object: it keeps a copy on the device, so the blob is there offline and the next read sends no request.

- `read(blobId:)` answers the device's copy, else downloads the bytes and keeps them.
- `BlobImage` shows an image through `read`.

`downloadRequest(blobId:)` builds an authenticated `URLRequest` for another library to send (an image or media library, a download task). It neither reads nor fills the client's copy; what is cached is whatever that library caches. Use it, not a signed URL, when the app has a session but needs its own loader.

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

```swift
  struct UploadRequest: Encodable, Sendable { let filename: String }
  struct UploadUrl: Decodable, Sendable { let url: String }

  let result: FunctionResult<UploadUrl> = try await client.functions.invoke(
    "screenshot-upload-url",
    input: UploadRequest(filename: filename)
  )
  guard let url = result.output?.url else { return nil }
  let uploaded = try await client.blobBuckets.uploadSigned(url: url, data: png)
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

```swift
struct SharedFile: Decodable, Sendable, Identifiable {
  let blobId: String
  let filename: String?
  let url: String
  var id: String { blobId }
}

struct SharedFiles: Decodable, Sendable {
  let links: [SharedFile]
}

struct SharedFilesView: View {
  let client: JsBaoClient
  @State private var files: [SharedFile] = []

  var body: some View {
    List(files) { file in
      if let url = URL(string: file.url) {
        ShareLink(file.filename ?? file.blobId, item: url)
      }
    }
    .task {
      do {
        let result: FunctionResult<SharedFiles> = try await client.functions.invoke(
          "shared-file-links", input: [String: String]()
        )
        if result.status == "completed" { files = result.output?.links ?? [] }
      } catch {
        files = []
      }
    }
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
