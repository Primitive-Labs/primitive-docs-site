# Agent Guide to Primitive Inspection

Use the CLI to read function logs, inspect runs, and query app state. Start with the failing invocation or run, then use its IDs to find related records.

## Triaging a failing function

1. `primitive functions logs <function-id>` — find the failed invocation; add `--json` for the full error and captured output.
2. `primitive functions logs <function-id> --invocation <id>` — inspect one invocation.
3. `primitive functions logs <function-id> --run <run-id>` — inspect a task's step trace and logs.
4. `primitive functions runs <function-id>` — check task, cron, and webhook run status.
5. `primitive functions get <function-id>` — check the function's trigger configuration.

## The inspection surface

```bash
# Server functions
primitive functions list                                  # functions + status + each one's webhook and crons (app-scoped)
primitive functions get <function-id>                     # active version, capabilities, manifest, triggers
primitive functions configs <function-id>                 # every pushed version, newest first
primitive functions runs <function-id>                    # run rows: task starts, cron fires, webhook deliveries
primitive functions runs steps <function-id> <run-id>     # one task run's step trace
primitive functions runs wait <function-id> <run-id>      # poll a run until it settles
primitive functions logs <function-id>                    # invocation records: output, error, stack
primitive functions logs <function-id> --run <run-id>     # one run: step trace, then its records oldest first
primitive functions logs <function-id> --invocation <id>  # one record, by the id an invoke answered with
primitive functions logs <function-id> --follow           # tail new invocations

# `runs steps` works on an in-flight run: finished steps so far plus a
# `running` row for the step executing now (a sleeping run's sleep step
# stays `running` until it wakes).

# The other log views
primitive integrations logs <integration-id>           # outbound calls: status, timing, actor
primitive integrations logs <integration-id> --run <run-id>   # just the calls one run made
primitive integrations logs <integration-id> --run <run-id> --step <name>   # one step of that run
primitive analytics events                             # app activity events

# Blob storage
primitive blob-buckets list                            # buckets in the app (app-scoped)
primitive blob-buckets head <bucket> <blob-id>         # object metadata without downloading

# Live connections and sessions
primitive connections list --user-id <id>              # active WebSocket connections
primitive sessions list --user-id <id>                 # auth sessions

# Databases and their records
primitive db3 list --custodian user:<user-id>          # databases one user holds
primitive db3 list --user-id <user-id> [--via held,shared,app]  # every database a user can open, sync-off included
primitive db3 list --custodian app --tag <tag>         # the databases carrying a tag (also with --user-id)
primitive db3 get <db3-id>                             # title, type, sync, tags, who holds it and whether they hold the owner row
primitive db3 aliases list <db3-id>                    # the aliases bound to the database
primitive db3 blobs get <db3-id> <blob-id>             # one blob's metadata; blobs download writes its bytes
primitive db3 records query <db3-id> <model-name> [--filter '{...}'] [--sort '{"field":-1}']
primitive db3 records count <db3-id> <model-name> [--filter '{...}']
primitive db3 records aggregate <db3-id> <model-name> --op <count|sum|avg|min|max> [--field <f>] [--group-by <f>]
primitive db3 records query <db3-id> <model-name> --filter '{...}' --explain  # the indexes a read used and the rows it read; --index <name|none> forces one
primitive db3 schema <db3-id>                          # models and fields, declared and observed
primitive db3 type get <db3-id>                        # the type the database has
primitive db3 indexes list <db3-id>                    # its indexes
primitive db3 stats <db3-id>                           # record counts, size, last record write (lastModifiedAt) and metadata time
primitive db3 inspect <db3-id>                         # sync diagnostics for one database

# Rate limits
primitive rate-counters get <key>                      # a rate counter: limit, window, held and remaining
```

## Uniform flags

| Option | Meaning |
|---|---|
| `--app <id>` | Target app; defaults to the environment's app |
| `--json` | JSON on stdout; status, warnings, and progress on stderr |
| `--limit <n>` / `--cursor <c>` | Pagination where the command supports it |

Every `list --json` result contains `items`, `hasMore`, and an optional `nextCursor`. Some listings also include resource-specific metadata. Follow the cursor while `hasMore` is true; a single call does not fetch every page. A non-paginated list returns `hasMore: false`.

Use `primitive help --json` to discover flags. Most listings need a user, owner, or resource selector; app-wide functions and buckets can be listed directly.

## The log views and their shared item shape

Three views read "what happened" in the shared shape: `functions logs`, `integrations logs`, `analytics events`. Under `--json` they emit the same item shape inside the view's envelope — never a bare array:

```json
{
  "items": [
    {
      "source": "function-log",
      "timestamp": "2026-07-24T18:03:11.204Z",
      "outcome": "error",
      "nativeStatus": "failed",
      "durationMs": 412,
      "correlation": { "eventId": "01J…", "runId": "01J…", "userId": "01J…" },
      "detail": { "functionKey": "summarize", "triggerKind": "cron", "runtime": "task", "failure": { "kind": "failed", "code": "…", "message": "…" }, "errorStack": "…" }
    }
  ],
  "hasMore": false
}
```

| Field | Meaning |
|---|---|
| `source` | Discriminator: `function-log`, `integration`, `activity`. |
| `timestamp` | ISO-8601 event time, or `null` when the record carries none. |
| `outcome` | Normalized verdict: `ok`, `error`, `pending`, `neutral`. |
| `nativeStatus` | The source's own status, verbatim — HTTP integer (integration), `completed`/`failed`/`timeout`/`running` or a platform refusal code (function log), `null` for an activity row other than `function.invoke`. |
| `correlation` | IDs for looking up related records; only recorded keys are present. |
| `detail` | Fields specific to the source. |

Outcome mapping, by source:

| Source | `ok` | `error` | `pending` | `neutral` |
|---|---|---|---|---|
| Integration | HTTP < 400 with no `errorCode` | HTTP ≥ 400, or any `detail.errorCode` — a call refused before sending (`REQUEST_BODY_CONFLICT`, `DISALLOWED_PATH`, …) or that got no response (`UPSTREAM_TIMEOUT`) has `nativeStatus: 0` | — | — |
| Function log | `completed` | `failed`, `timeout`, a platform refusal code (`FUNCTION_BUNDLE_MISSING`, …) | `running` (a task slice that has printed and settled nothing) | anything else, and an absent status |
| Activity | `function.invoke` with `status: "completed"` | `function.invoke` with `status: "failed"` or `"timeout"` | `function.invoke` with `status: "started"` | every other action, always |

### Gotchas when interpreting logs

- Logs are retained for seven days. Output printed before a task pauses is not recoverable; use step results to track progress.
- `--invocation` cannot be combined with `--run`, `--follow`, `--cursor`, or `--limit`.
- A filtered run query may return a continuation cursor with no matching rows. Follow it before concluding that no records exist.

- Activity events normally have outcome `neutral`. `function.invoke` uses its recorded status; a task start is `pending`, so check the run for completion.
- Missing or unparseable event context stays `neutral`.
- Authorization, schema, and rate-limit refusals happen before execution and write no invocation log. Inspect the HTTP response.

The `function-log` source is a server function's invocation records. Its `detail` carries `functionKey`, `configId`, `contentHash`, `triggerKind` (`http`, `webhook`, `cron`, `function`, `manual`), `runtime` (`request` or `task`), `failure`, `errorStack`, `stdout`, `stderr`, `truncated`, `logsUnavailable` and `contentSuppressed`; `stdout` and `stderr` are arrays of `{ t, s, line }` entries, where `t` is milliseconds after the capture began and `s` is `out` or `err`. `failure` is the record's `{ kind, code?, message? }` object (`kind` is `failed`, `timeout` or `denied`), absent for a record that did not fail; a record whose text was withheld carries `{ kind }` alone. Its `correlation` carries the record's own `eventId` (the invocation id), the `runId` of a trigger fire or task run, and the attributed `userId`. Records are kept seven days and outlive an archived function.

The `integration` source is one outbound call. Its `detail` carries `method`, `path`, `callSource` (`user`, `admin`, `test` or `function`), `requestBytes`, `responseBytes`, `errorCode` (the platform's: `UPSTREAM_ERROR` for any 4xx or 5xx answer), `upstreamErrorCode` (the external API's own code from its JSON error body, such as `card_declined`; absent when it sent none), `actorType`, `actorEmail` and — for a call a server function made — `functionKey`, plus `stepAttempt` for a call made inside a function's `step.do` (which run of the body, from 1; it restarts after the task pauses, exactly as the function log's attempt does). Its `correlation` carries the `traceId`, the `integrationKey`, the attributed `userId`, and the keys that say where the call came from: `stepId` for a function step, `functionId` for a server function, and `runId` for its run. A function step also carries `correlation.stepOccurrence`, which use of the step name it was (from 0), so `runId`, `stepId` and `stepOccurrence` together identify one step of the run. A call made from a request invocation has no `runId`, because a request invocation writes no run row.

Pagination per view: `functions logs` returns `{ items, hasMore, nextCursor? }` and takes `--limit` (default 25, max 100) / `--cursor`; `integrations logs` returns `{ items }` and takes `--limit` plus `--status`/`--from`/`--to`/`--run`/`--step` (it filters inside a bounded scan rather than paging); `analytics events` returns `{ items, page, pageSize, totalRows, hasMore, nextCursor }` and takes `--limit` (1–100, default 50) / `--cursor` plus `--window-days`/`--user-id`/`--where`; `--page` reads the deprecated numbered feed and is refused with `--limit` or `--cursor`.

Not in the shared shape: `functions runs --json` prints the run rows as `{ items, nextCursor }` (each row adds `runtime`), and `functions runs steps --json` prints one run's full trace under `items`, never paged.

The normalization is `--json`-only. The human tables stay per-view, because each carries columns the shared shape has no room for.

Invalid filter values are rejected, not ignored: an unparseable `--from`/`--to`, a non-positive `--limit`, or a malformed `--cursor` fails with the server's validation message.

## Reading one user's activity

```bash
primitive analytics events --user-id <user-id>   # that user's activity events, function.invoke included
primitive analytics events --user-id <user-id> --where action=function.invoke   # only their invocations
```

An invocation's record carries the attributed user as `correlation.userId`, so a `function.invoke` row in the user's events pivots to `functions logs` by function and time. Work with no human behind it is recorded against the app's own principal `sys:<appId>`, which the analytics surfaces display as `System`; `analytics events --user-id sys:<appId>` reads exactly that activity.

### Resolving a pseudonymous user id

A user's `psnId` (`psn_` plus 26 characters, carried in their session token from their first sign-in) stands in for their user id where one must not be recorded. A console admin resolves it:

```bash
primitive users whois psn_0QSHABXJVG3Z0CJNN0N7M6T6Z2          # prints the user id, email and name
primitive users whois psn_0QSHABXJVG3Z0CJNN0N7M6T6Z2 --json   # { psnId, linked, user? }
```

`linked: false` (printed as `<psnId> is no longer linked to a user of this app.`) is the one answer for an unknown id, a deleted user, a removed member and another app's id. It is also the answer for the first id of a session whose first sign-in overlapped another first sign-in of the same user: that session's records up to its next token refresh carry an id that is not kept. The route is `GET /app/{appId}/api/users/whois/{psnId}`.

**Gotchas:** a console admin only (a member gets 403); a malformed id is 400 `PSN_ID_INVALID`.

## `--follow`

`functions logs <function-id> --follow` tails: it appends invocations as their records are written, like `tail -f`. Its first poll establishes a baseline and prints nothing for rows that predate the invocation ("show me what happens from now").

```bash
primitive functions logs <function-id> --follow
primitive functions logs <function-id> --follow --interval 5   # poll every 5s
```

Rules:

- `--interval <seconds>` — a positive number, default 2. There is no server push; the CLI polls.
- `--follow` cannot be combined with `--cursor` (a tail starts from now), `--run` (a run's records are a bounded set; a tail walks the whole index), or `--invocation`.
- `--json --follow` emits **NDJSON** — one shared-shape item per line. Pipe it to `jq -c` and read line by line.
- Ctrl-C stops a tail cleanly.

Slow invocations are included when their records become available. The command also reads additional pages when a poll finds more than one page of new records.

## Server Timing

Every REST response carries `Server-Timing: total;dur=<milliseconds>`, readable from any HTTP tooling (not just a browser's Network panel), to attribute slow requests to server-side handler work.

A request that reads or writes stored files (blob upload, download, delete) adds `r2` (milliseconds summed across its file storage calls), `r2Calls` (the call count) and `r2Max` (the slowest call, named in its `desc`). A download's `r2` ends when the file is found, before its bytes are sent. A request with no storage call carries none of the three.

A blob download, by a member or through a signed URL, adds `blobR2Ops` (storage calls after the access or token check: 1 read from storage, 0 served from the server's cache), `blobR2Ms` (their milliseconds) and `blobCacheHit` (1 from the cache). A blob another reader downloaded recently, by either kind of URL, is usually a cache hit, so the first download is the slow one. A `HEAD` of a download URL adds `blobR2Ops` and `blobR2Ms`.

`client.db3.create` / `getOrCreateWithAlias` and alias lookups add one entry per step that ran — `db3Lookup`, `db3Install`, `db3Begin`, `db3Row` — so a slow create shows which step took the time. A create also reports the new database's first request: `db3Room<Stage>` entries for the stages it timed (`db3RoomRead`, `db3RoomTables`, `db3RoomJudge`, ...) and `db3RoomResidual` for the part it could not time (startup and transport).

A server function call adds `fnRateSlot` (milliseconds waited for its `ratePerMinute` slot) and `fnRateLeaseCalls` (requests to the function's count for slots; 0 when the server already held some).

A signed-out call adds `signedOutIp` (milliseconds its per-address limit took) and `signedOutIpLeaseCalls` (requests to the address's count for slots; 0 when the server already held some). An instance asks for five slots at a time, and an address's calls spread over many instances, so expect a 1 on each instance's first call for the address, not one call in five. A signed-out call to a function with a `rate` adds `signedOutTier` and `signedOutTierLeaseCalls` for that limit. `primitive rate-counters get ip:<address>` reads an address's count this minute (IPv6 by /64: `ip:2001:db8:0:1::-64`).

## Response Caching

Authenticated app API responses carry `Cache-Control: no-store`, and every client request bypasses the HTTP cache, so concurrent reads of the same URL reach the server in parallel rather than queuing. A caller using its own `fetch` should pass `cache: "no-store"` for the same behavior. Avatar responses are publicly cacheable. Blob downloads support conditional requests with `ETag` / `If-None-Match`; keep the original body yourself to reuse it after a `304`.
