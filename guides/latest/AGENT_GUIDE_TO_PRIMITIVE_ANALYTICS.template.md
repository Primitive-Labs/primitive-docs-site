# Agent Guide to Primitive Analytics

Primitive records user activity and resource events automatically. Log custom events for app-specific actions, then query activity through the CLI, REST API, or `ctx.api.analytics` in a server function.

## Logging Custom Events

### Basic Event

Set `action` to the event name. Use `feature` to group related events; it defaults to `"unspecified"`.

{{ example: analytics/log-event }}

{{#lang ts}}
Pass `action` and `user_ulid` explicitly. Use `ANALYTICS_UNAUTHENTICATED_USER` on pre-auth screens.
{{/lang}}
{{#lang swift}}
`analytics.logEventAsync` takes an `AnalyticsEventInput`. `user_ulid` is optional on the struct: when omitted it is back-filled from the client's current user, or set to `AnalyticsEventInput.unauthenticatedUser` when no user is signed in.

### Gotchas when ordering events

Await analytics calls, including `logEventAsync` and `flushAsync`, when order matters. Awaiting the flush ensures the preceding event is included in that batch. `AnalyticsContext.logEventAsync` follows the same ordering; a custom context without an async callback uses its synchronous callback once.
{{/lang}}
{{#lang kotlin}}
`client.analytics.logEvent` is a `suspend` function taking an `AnalyticsEventInput`, or a `JsonObject` with the event's snake_case keys; it returns once the event is buffered. `userUlid` is optional: when null it is filled from the client's current user, or set to `AnalyticsEventInput.UNAUTHENTICATED_USER` when no user is signed in.
{{/lang}}

### Event with Context

Pass a `context_json` object for per-event debug data. The serialized payload is bounded at **1 KiB**, so keep it small — don't dump request bodies or full reports.

{{ example: analytics/log-event-context }}

{{#lang ts}}
`context_json` accepts a `Record<string, unknown>` or a JSON string. It is serialized then truncated to 1 KiB of UTF-8 (truncation respects code-point boundaries). If you pass an object and don't override defaults, the queue auto-includes `ua`, `language`, and `screen` dimensions.
{{/lang}}
{{#lang swift}}
`context_json` is a `JSONValue` — construct it with object/array/scalar literals. If its serialized size exceeds 1 KiB, the field is dropped from the event before sending.
{{/lang}}
{{#lang kotlin}}
`contextJson` is a `JsonElement` — build it with `buildJsonObject { … }`. An object over 1 KiB of UTF-8 JSON is dropped from the event before sending.
{{/lang}}

{{#lang ts}}
### AnalyticsEventInput Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `action` | `string` | Yes | Event name (verb_noun: `"login"`, `"photo_uploaded"`) |
| `user_ulid` | `string` | Yes | User ULID, or `ANALYTICS_UNAUTHENTICATED_USER` |
| `feature` | `string` | No | Feature/module name (defaults to `"unspecified"`) |
| `route` | `string` | No | Page path (defaults to `window.location.pathname`) |
| `plan` | `string` | No | Plan name (auto-resolved, defaults to `"unknown"`) |
| `tenant_id` | `string` | No | App ULID (auto-populated from `client.appId`) |
| `device_type` | `string` | No | `"desktop"`, `"mobile"`, etc. (auto-detected) |
| `os_name` | `string` | No | OS name (auto-detected) |
| `os_version` | `string` | No | OS version (auto-detected) |
| `browser_name` | `string` | No | Browser name (auto-detected) |
| `browser_version` | `string` | No | Browser version (auto-detected) |
| `app_version` | `string` | No | Your app's version (or set via `setAppVersionOverride`) |
| `context_json` | `string \| Record<string, unknown> \| null` | No | Debug context (truncated to 1 KiB) |

### Gotchas when logging

- Supply `user_ulid` explicitly so the event has an identity.
- Keep `context_json` below 1 KiB; oversized context loses data.
- Log meaningful actions rather than mouse movement or other high-frequency activity. Excess events are dropped.
{{/lang}}

{{#lang swift}}
### AnalyticsEventInput Fields

`AnalyticsEventInput` carries the same fields as the event row (`action`, `feature`, `route`, `plan`, `tenant_id`, `user_ulid`, `device_type`, `os_name`, `os_version`, `browser_name`, `browser_version`, `app_version`, `context_json`). Only `action` is required at the initializer: `user_ulid` is back-filled from the signed-in user (or the unauthenticated-user constant), and `context_json` is a `JSONValue`.
{{/lang}}

{{#lang kotlin}}
### AnalyticsEventInput Fields

`AnalyticsEventInput` carries the event row's fields as camelCase properties, each sent under its snake_case name (`action`, `feature`, `route`, `plan`, `tenantId`, `userUlid`, `deviceType`, `osName`, `osVersion`, `browserName`, `browserVersion`, `appVersion`, `contextJson`); a null property is left out. Only `action` is required: `userUlid` is back-filled from the signed-in user (or `UNAUTHENTICATED_USER`), `appVersion` from the client's version, and `contextJson` is a `JsonElement`.
{{/lang}}

---

## What's Tracked Automatically

The client and server record active users, sessions, database and permission changes, and function, prompt, and integration activity.

{{#lang ts}}
### Client-Side Auto Events

All enabled by default. The client automatically emits these lifecycle events:

| Action | Feature | Default | When it fires |
|--------|---------|---------|---------------|
| `user_active_daily` | `session` | on | First authenticated activity on a UTC day |
| `user_returned` | `session` | on | Tab becomes visible (suppressed if a previous `user_returned` fired less than `minResumeMs` ago — default 5 min) |
| `session_end` | `session` | on | `beforeunload` or `client.destroy()` (records `duration_ms`) |
| `sync_error` | `sync` | on | Outbound sync fails (rate-limited, default min 30s between events) |
| `blob_upload_started` | `blobs` | on | Blob upload begins |
| `blob_upload_succeeded` | `blobs` | on | Blob upload completes |
| `blob_upload_failed` | `blobs` | on | Blob upload fails |
{{/lang}}
{{#lang swift}}
### Client-Side Auto Events

All enabled by default. The client automatically emits these lifecycle events:

| Action | Feature | Default | When it fires |
|--------|---------|---------|---------------|
| `user_active_daily` | `session` | on | First authenticated activity on a UTC day |
| `user_returned` | `session` | on | The app becomes active (suppressed if a previous `user_returned` fired less than `minResume` ago — default 5 min) |
| `session_end` | `session` | on | The app moves to the background or terminates, or `destroy()` (records `duration_ms`) |
| `sync_error` | `sync` | on | Outbound sync fails (rate-limited, default min 30s between events) |
| `blob_upload_started` | `blobs` | on | Blob upload begins |
| `blob_upload_succeeded` | `blobs` | on | Blob upload completes |
| `blob_upload_failed` | `blobs` | on | Blob upload fails |
{{/lang}}
{{#lang kotlin}}
### Client-Side Auto Events

All enabled by default. The client automatically emits these lifecycle events:

| Action | Feature | Default | When it fires |
|--------|---------|---------|---------------|
| `user_active_daily` | `session` | on | First sign-in on a UTC day, per user |
| `user_returned` | `session` | on | The app comes back to the foreground (suppressed if a previous `user_returned` fired less than `minResume` ago — default 5 min) |
| `session_end` | `session` | on | The app first moves to the background, or `destroy()` (records `duration_ms`) |
| `sync_error` | `sync` | on | A sync or commit fails (rate-limited, default min 30s between events) |
| `blob_upload_started` | `blobs` | on | Blob upload begins |
| `blob_upload_succeeded` | `blobs` | on | Blob upload completes |
| `blob_upload_failed` | `blobs` | on | Blob upload fails |
{{/lang}}

### Server-Side Events

The platform emits these from the server. No client code at all.

| Action | Feature | When |
|--------|---------|------|
| `session.refreshed` | `auth` | JWT refresh succeeds |
| `document.created` | `documents` | Database created |
| `document.deleted` | `documents` | Database deleted (db3 views are not recorded, and record writes are not individually evented) |
| `document.tag_added` | `documents` | Tag added |
| `document.tag_removed` | `documents` | Tag removed |
| `access_request.created` | `documents` | User requested access to a database |
| `access_request.approved` | `documents` | Access request approved |
| `access_request.denied` | `documents` | Access request denied |
| `permission.granted` | `permissions` | Permission granted |
| `permission.revoked` | `permissions` | Permission revoked |
| `permission.pending.cancelled` | `permissions` | Pending invite-permission cancelled |
| `ownership.transferred` | `permissions` / `ownership` | Database ownership transferred |
| `invitation.sent` | `invitations` | Invitation sent |
| `invitation.cancelled` | `invitations` | Invitation cancelled |
| `invitation.declined` | `invitations` | Invitation declined |
| `user.removed` | `users` | User removed from app |
| `user.role_changed` | `users` | User role changed |
| `prompt.executed` | `prompts` | Prompt execution completes |
| `function.invoke` | `functions` | A server function's HTTP invoke or task start, attributed to the caller. Context: `functionKey`, `functionId`, `configId`, `contentHash`, `status` (the terminal status of an invoke; `started` for a task start, plus `runtime: "task"`). A trigger fire (webhook, cron) has no caller and emits none |
| `integration.invoke` | _(integration key)_ | Integration call |
| `created` | `token` | API token created |
| `revoked` | `token` | API token revoked |

Function and prompt events include `duration_ms`. Prompt events also include token counts and provider-reported cost when available. A missing cost is unknown, not zero.

`device_type` (`desktop` or `mobile`), `os_name` and `browser_name` come from the `User-Agent` of the request an event was made on; each is `unknown` when that names none (a script, a scheduled run), and `os_version` and `browser_version` are always empty. `integration.invoke` is the exception: its `device_type` is `runtime`, or `admin-ui` for a call an admin made, and its `os_name` and `browser_name` are always `unknown`.

{{#lang ts}}
### Auto-Populated Fields

Every event (auto or custom) gets these populated automatically:

`tenant_id` (from `client.appId`), `route` (from `window.location.pathname`), `device_type`, `os_name`, `os_version`, `browser_name`, `browser_version`, `plan` (default `"unknown"`), `connection_id`.
{{/lang}}

### Offline Persistence and Rate Limiting

Events are buffered on the device and persisted locally, per signed-in user, while offline; persisted events are flushed automatically when the WebSocket reconnects. `logout()` sends the signed-out user's pending events while the socket is up and empties the queue; the rest stay stored for that user, or are deleted by a logout with `wipeLocal`. No event goes out under the next user to sign in, with or without a logout. Don't flush before `logout()`.
{{#lang ts}}
A rate limiter caps emission at **300 events/minute with a 60-token burst** — events over the cap are dropped silently. No special code needed.
{{/lang}}
{{#lang swift}}
A rate limiter caps emission at **300 events per 60-second window, with no more than 60 events in the first 10 seconds** — events over the cap are dropped silently. No special code needed.
{{/lang}}
{{#lang kotlin}}
A rate limiter caps emission at **300 events a minute, with no more than 60 in the first 10 seconds of a minute** — events over the cap are dropped silently. No special code needed.
{{/lang}}

The offline buffer is persisted with a **~1 MiB** cap; when it exceeds the cap the **oldest** events are dropped.

---

## Logging Snapshots

`logSnapshot` records a state snapshot event. It auto-resolves the user; if no user is authenticated, the call is a no-op (no error).

{{ example: analytics/log-snapshot }}

This logs an event with `action: "_snapshot"`, `feature: "_state"`, and your context as `context_json`.

---

## Pre-Auth Events

For pre-auth screens, pass the unauthenticated-user constant as `user_ulid`. Its value is `"UNAUTHENTICATED"`. Use an identified user for signed-in activity.

{{ example: analytics/log-event-preauth }}

---

## Manual Flush

Events are buffered and flushed automatically — including when the WebSocket reconnects — so you rarely need to flush manually. Call `flush` to force a send (e.g. before an explicit teardown).

{{ example: analytics/manual-flush }}

{{#lang ts}}
The queue flushes every **100ms** or at **25 KiB**, and on reconnect, page hide, and page unload. Do not add a duplicate unload listener; the client also records `session_end`.
{{/lang}}
{{#lang swift}}
The queue auto-flushes every **100ms** (or earlier when batched). `await client.destroy()` cancels the flush timer and triggers a final flush before storage closes, so you don't need a manual flush on teardown.

`flushAsync()` returns once the batch has actually reached the socket, so awaiting it is how you know an event went out before whatever follows.
{{/lang}}
{{#lang kotlin}}
Logged events gather for **100ms** and go out as one batch. Moving to the background, and `client.destroy()`, log `session_end` (unless turned off) and send what is buffered while the socket is up, keeping the rest on the device, so you don't need a manual flush on teardown.

`flush()` returns once the buffered events were handed to the socket, or buffered again and kept on the device when that failed; with no connection it sends nothing. A normal return does not mean the server received them.
{{/lang}}

---

## Plan and App Version Overrides

If your app reports its plan/version dynamically (e.g. after an in-app upgrade), set them on the client. They flow into every subsequent event automatically. Pass `null`/`nil` to clear an override.

{{ example: analytics/analytics-overrides }}

---

## Writing Events from a Server Function

Use `ctx.api.analytics.writeForUser` to attribute an event to an app member. Scheduled and webhook-triggered functions can use it without a caller. No capability declaration is required.

```ts
await ctx.api.analytics.writeForUser({
  body: { userId: input.userId, action: "order_placed", feature: "orders" },
});
```

| Body field | Required | Notes |
|---|---|---|
| `userId` | Yes | App member whose activity to record. |
| `action` | Yes | verb_noun, as on the client. |
| `feature` | No | Always pass one, so per-feature queries find the event. |
| `route` | No | |
| `context` | No | Additional data; cannot override reserved `appId` or `userId`. |
| `durationMs` | No | Recorded in the event's context as `timings.totalMs`. |
| `metrics` | No | Recorded in the event's context as `metrics`. |

- Function-only route: `POST /app/{appId}/api/analytics/write-for-user`. Any direct API call gets `403 FUNCTION_ROUTE_FUNCTION_ONLY`.
- A refused write is a `400` carrying `code`: `ANALYTICS_SUBJECT_REQUIRED` (no `userId`), `ANALYTICS_ACTION_REQUIRED` (no `action`), `ANALYTICS_SUBJECT_UNKNOWN` (the subject is not a member of this app).

---

## Configuring Auto Events

Pass `analyticsAutoEvents` to the constructor. All sub-options default to enabled.

{{ example: analytics/auto-events-config }}

{{#lang ts}}
Accepted shapes:
- `dailyAuth`, `returnActive`, `sessionEnd`: `boolean`
- `minResumeMs`: `number` (ms before another `user_returned` will fire)
- `syncErrors`: `boolean | { enabled?: boolean; minIntervalMs?: number }`
- `blobUploads`: `{ start?: boolean; success?: boolean; failure?: boolean }`
{{/lang}}
{{#lang swift}}
`AnalyticsAutoEventsConfig` exposes each toggle as a flat field: `dailyAuth`, `returnActive`, `minResume` (a `TimeInterval` — seconds before another `user_returned` will fire), `syncErrorsEnabled` + `syncErrorsMinInterval` (also seconds), `blobUploadsStart` / `blobUploadsSuccess` / `blobUploadsFailure`, and `sessionEnd`.
{{/lang}}
{{#lang kotlin}}
`AnalyticsAutoEventsConfig` exposes each toggle as a flat field: `dailyAuth`, `returnActive`, `minResume` (a `Duration` before another `user_returned` will fire), `syncErrorsEnabled` + `syncErrorsMinInterval` (also a `Duration`), `blobUploadsStart` / `blobUploadsSuccess` / `blobUploadsFailure`, and `sessionEnd`. The flags gate only the automatic events, never an event the app logs.
{{/lang}}

---

## Querying Analytics (CLI)

The `primitive` CLI provides commands for querying analytics. All accept `--json` for machine-readable output, and `--fresh` to bypass the server's short-lived answer cache (it sends `_bust=1`).

```bash
# DAU / WAU / MAU + growth (default --window-days 28)
primitive analytics overview
primitive analytics overview --window-days 28 --json
primitive analytics overview --fresh   # recompute instead of reading the cache

# Active users time series
primitive analytics daily-active --window-days 28
primitive analytics rolling-active --window-days 7   # default 7

# Cohort retention (no window flag — returns full matrix)
primitive analytics cohort-retention

# Top users (default --window-days 30, --limit 10)
primitive analytics top-users --window-days 7 --limit 20

# Search users (give --query, a signup filter, or --test-users)
primitive analytics user-search --query user@example.com

# +primitivetest test users: exclude | include | only. Summary commands default
# to exclude; events, events-grouped and user-search --query to include.
primitive analytics overview --test-users include
primitive analytics top-users --test-users only

# Who joined the app on a given UTC day, or across a range of up to 90 days
primitive analytics user-search --signup-day 2026-09-06
primitive analytics user-search --signup-start-day 2026-09-01 --signup-end-day 2026-09-06

# A busy day holds more matches than one page: keep paging while the answer
# says it was truncated.
primitive analytics user-search --signup-day 2026-09-06 --limit 100 --json
primitive analytics user-search --signup-day 2026-09-06 --limit 100 --offset 100 --json

# Per-user breakdown; --anonymous reads events with no signed-in user
# (its one optional argument is then the app ID)
primitive analytics user-detail <user-ulid>
primitive analytics user-detail --anonymous
primitive analytics user-snapshot <user-ulid>

# Raw event feed, paged by cursor (default --window-days 7, --limit 50); the
# output ends with the --cursor of the next page when there is one
primitive analytics events --window-days 7
primitive analytics events --window-days 7 --limit 20 --cursor <next-cursor>

# Filter: --where <field><op><value>, repeatable, ANDed (see below)
primitive analytics events --where action=login --where country!=US --where route^=/api

# Group by: action | feature | route | country | deviceType | plan | day
primitive analytics events-grouped --group-by feature --window-days 14
primitive analytics events-grouped --group-by country --where feature~chat

# Error groups: failures grouped by fingerprint with per-day counts
# (default --window-days 7, --limit 50). Filter: --status-class 4xx|5xx|transport,
# --source integration|function_invocation|function_run|analytics_relay
primitive analytics errors-groups --window-days 7 --status-class 5xx
primitive analytics errors-groups --where source!=integration --where statusClass!=4xx
# --verbose adds each group's exemplar; a function's group also prints its
# function (name and id, or "deleted") and the failed invocation's id
primitive analytics errors-groups --source function_invocation --verbose

# Integration / prompt analytics (default --window-days 30)
primitive analytics integrations
primitive analytics prompts --limit 5
```

Use `analytics prompts` and `analytics integrations` for their respective services. Query `function.invoke` events to count or inspect function invocations.

`--test-users` is accepted by `overview`, `daily-active`, `rolling-active`, `cohort-retention`, `top-users`, `user-search`, `events` and `events-grouped`; omitted, the server default applies.

`--where <field><op><value>` filters `events`, `events-grouped` and `errors-groups`; each one becomes a `filter[<field>][<operator>]` query entry and all must match. Operators: `=` (is), `!=` (is not), `~` (contains), `^=` (starts with). Fields and the operators each takes:

| Command | Field | Operators |
| --- | --- | --- |
| `events`, `events-grouped` | `user`, `route` | `=`, `~`, `^=` |
| | `action`, `feature`, `os`, `browser`, `appVersion` | `=`, `!=`, `~` |
| | `country`, `plan`, `deviceType` | `=`, `!=` |
| | `region`, `city` | `=`, `~` |
| `errors-groups` | `fingerprint` | `=`, `~`, `^=` |
| | `source`, `statusClass` | `=`, `!=` |

### Gotchas when filtering with `--where`

- The CLI refuses an operator a field does not take, an unknown field, an empty `~`/`^=` value and two `=` filters on one field before sending anything. Use one `=` per field.
- More than 10 filters (`--user-id`, `--source` and `--status-class` count) is a `400` from the server.
- A filter the server refuses (`FILTER_UNSUPPORTED`, `FILTER_VALUE_INVALID`) is printed as `message [code] (status)` and the command exits 1.

`--json` prints the endpoint's own payload ([Response shapes](#response-shapes)) for every command except two, which are shaped for the terminal: `analytics events --json` prints the shared inspection envelope `{ items, page, pageSize, totalRows, testUsers, hasMore, nextCursor }` with each row projected through the operator-facing allowlist, and `analytics overview --json` calls the four separate DAU/WAU/MAU/growth endpoints and prints them as one `{ dau, wau, mau, growth }` object.

---

## Querying Analytics (REST API)

All endpoints require a console admin.

```text
# DAU / WAU / MAU / growth — separate endpoints (no combined `/overview`)
GET /app/{appId}/api/analytics/overview/dau?windowDays=28
GET /app/{appId}/api/analytics/overview/wau?windowDays=28
GET /app/{appId}/api/analytics/overview/mau?windowDays=28
GET /app/{appId}/api/analytics/overview/growth?windowDays=28

# Active-user series
GET /app/{appId}/api/analytics/daily-active?windowDays=28
GET /app/{appId}/api/analytics/rolling-active?windowDays=7
GET /app/{appId}/api/analytics/cohort-retention

# Users
GET /app/{appId}/api/analytics/users/top?windowDays=30&limit=10
GET /app/{appId}/api/analytics/users/search?q=...&limit=25
GET /app/{appId}/api/analytics/users/search?signupDay=2026-09-06&limit=100&offset=0
GET /app/{appId}/api/analytics/users/search?signupStartDay=2026-09-01&signupEndDay=2026-09-06
GET /app/{appId}/api/analytics/users/{userUlid}/detail
GET /app/{appId}/api/analytics/users/{userUlid}/snapshot

# Events — the feed pages by cursor (see Paging the event feed)
GET /app/{appId}/api/analytics/events?windowDays=7&limit=50
GET /app/{appId}/api/analytics/events?windowDays=7&limit=50&cursor=<nextCursor>
GET /app/{appId}/api/analytics/events/grouped?windowDays=7&groupBy=action

# Error groups — failures grouped by fingerprint, per-day count buckets
GET /app/{appId}/api/analytics/errors/groups?windowDays=7&limit=50

# Integrations / prompts (admin-only top lists)
GET /app/{appId}/api/analytics/integrations?windowDays=30
GET /app/{appId}/api/analytics/prompts/top?windowDays=30&limit=10

# Test users: exclude | include | only on every overview, series, cohort,
# users.top, users.search, events and events.grouped query
GET /app/{appId}/api/analytics/overview/dau?testUsers=include
GET /app/{appId}/api/analytics/events?windowDays=7&testUsers=only
```

`testUsers` selects `+primitivetest` test users:

| Query | Default |
| --- | --- |
| `overview.*`, `daily-active`, `rolling-active`, `cohort-retention`, `users.top`, `users.search` without `q` or with a signup filter | `exclude` |
| `events`, `events.grouped`, `users.search` with `q` | `include` |

The response echoes the mode in `testUsers`. A blank value is the default; any other value returns `400`.

### Response shapes

Every endpoint returns a JSON object, and `ctx.api.analytics` in a server function answers the same body. The first column names each query.

| Query type — endpoint | Payload |
| --- | --- |
| `overview.dau` / `overview.wau` / `overview.mau` — `/overview/{dau,wau,mau}` | `{ value, previous, deltaPct, testUsers }` |
| `overview.growth` — `/overview/growth` | `{ window_days, retained_users, new_users, reactivated_users, churned_users, current_active, previous_active, deltaPct, testUsers }` |
| `daily-active` — `/daily-active` | `{ window_days, rows: [{ day_ts, day_label, active_users }], testUsers }` |
| `rolling-active` — `/rolling-active` | same `{ window_days, rows: [{ day_ts, day_label, active_users }], testUsers }` shape |
| `cohort-retention` — `/cohort-retention` | `{ weeks, rows: [{ signup_week, signup_week_label, cohort_size, retention }], averages, testUsers }` |
| `users.top` — `/users/top` | `{ windowDays, limit, testUsers, results: [{ userUlid, email, name, firstSeen, firstSeenInWindow, lastSeen, eventCount }] }` |
| `users.search` — `/users/search` | `{ query, limit, offset, truncated, signupStartDay, signupEndDay, testUsers, results }` — rows have the `users.top` shape minus `firstSeenInWindow` (it searches the full retained range, so its `firstSeen` is already the all-time value) plus `signedUpAt` / `signupDay`. Optional params: `signupDay`, or `signupStartDay` + `signupEndDay` (≤ 90 days), and `offset` |
| `users.detail` — `/users/{userUlid}/detail` | `{ user: { user_ulid, email, name }, stats: { first_seen, last_active, total_events, days_active }, events_by_action: [{ action, event_count, last_occurred }], events_by_feature: [{ feature, event_count, pct }] }` |
| `users.snapshot` — `/users/{userUlid}/snapshot` | `{ snapshot: { timestamp, values } }`, or `{ snapshot: null }` when the user has none |
| `events` — `/events` | `{ items, hasMore, nextCursor?, testUsers }` — row fields under [Event row shape](#event-row-shape); also the deprecated `rows`, `page`, `page_size`, `total_rows` and `_timing` (see [Paging the event feed](#paging-the-event-feed)) |
| `events.grouped` — `/events/grouped` | `{ group_by, testUsers, rows: [{ group_value, raw_group_value, events, unique_users }] }` |
| `errors.groups` — `/errors/groups` | `{ window_days, rows: [{ fingerprint, normalized_title, source, status_class, total, daily: [{ day, count }], first_seen, last_seen, exemplar: { message, action, scope_key, step_id, run_id, at } \| null }] }` |
| `prompts.top` — `/prompts/top` | `{ windowDays, limit, prompts: [{ promptKey, executions, medianDurationMs, p95DurationMs, p10, p50, p95, avgInputTokens, avgOutputTokens, totalTokens, executionsWithCost, totalCost, avgCost }] }` — `totalCost` / `avgCost` are `null` when no execution in the window reported a cost |
| `integrations` — `/integrations` | `{ windowDays, integrations: [{ integrationKey, invocations, errorRate, medianDurationMs, p10DurationMs, p50DurationMs, p95DurationMs }] }` |

### Gotchas when calculating metrics

- **Current windows include a partial day.** `previous` covers complete preceding days. Avoid interpreting an early-day decline as a complete-day comparison.
- **`deltaPct` is fractional.** `0.25` means 25%. When `previous` is zero, render “no baseline”; the returned `1` or `0` is a sentinel.
- **Overview windows are fixed.** DAU, WAU, and MAU use 1, 7, and 28 days. Growth accepts `windowDays` from 1–90, default 28.
- **Activity is not a signup date.** `firstSeen` is the first retained event; `firstSeenInWindow` is the first event in the selected window. Use `signedUpAt` or `signupDay` for when the user joined the app.
- **Series have different windows.** `daily-active` returns one row per day, including zeros (7–90 days, default 28). `rolling-active` returns 28 points; its `windowDays` sets each point's trailing window (1–28, default 7).
- **Costs may be incomplete.** `totalCost` and `avgCost` cover `executionsWithCost`, not all executions. They are `null` when no price was reported. Label partial coverage and do not divide by all executions.
- **Older events can count test users as real.** An event is classified when it is recorded; one recorded without the classification counts under `exclude` and never under `only`, until it leaves the 90-day retention window.
- **System activity is excluded from user metrics.** Query `sys:<appId>` explicitly through user search or events when inspecting system work.
- **Signup searches use activity records.** They omit users without activity in the retained 90 days; `signedUpAt` can be `null`. A signup range spans at most 90 days.
- **Page signup searches.** While `truncated` is true, increment `offset` by the returned `limit` (1–100). Re-read a completed day if new signups could have shifted pages during the search.
- **Retention uses percentages.** Values range from 0–100; `null` means the cohort has not reached that week. A rejoining member belongs to their latest cohort.
- **Error day buckets are sparse.** Divide totals by `window_days`, not by the number of returned buckets.

### Paging the event feed

`/analytics/events` answers the standard list envelope, newest first: rows in `items`, the next page by `nextCursor`, the end at `hasMore: false`. `limit` defaults to 50 and is capped at 100. A server function pages it the same way:

```ts
let cursor: string | undefined;
do {
  const page = await ctx.api.analytics.listEvents({ windowDays: 1, limit: 100, cursor });
  for (const event of page.items) handle(event);
  cursor = page.nextCursor;
} while (cursor);
```

Send each `nextCursor` with the same `windowDays`, filters and `testUsers` as the page that returned it; a cursor sent with any other returns `400`. A walk covers the window as it stood at its first page, so events recorded after the first page are not returned by that walk.

### Gotchas when paging events

- **A page can be shorter than `limit` while `hasMore` is true.** A page ends on a whole second. Stop on `hasMore: false`, not on a short page.
- **A busy second can repeat one event.** Paging returns each event at most once, except within a single second that holds more than `limit` events, where an event that arrives during the walk can repeat. Events have no id and one-second timestamps. Raise `limit` to 100 to make this rarer, and deduplicate if a repeat matters.
- **`page` is deprecated**, and so are the `rows`, `page`, `page_size`, `total_rows` and `_timing` keys. Read `items` and page with `cursor`. `page` cannot be combined with `limit` or `cursor` (`400`).

### Filtering events / events-grouped

Both `/analytics/events` and `/analytics/events/grouped` accept up to 10 filter clauses via repeated query parameters of the form `filter[FIELD][OPERATOR]=value`. Values are capped at 200 chars and rejected if they contain control or binary characters (printable Unicode only).

Supported `FIELD`s and the `OPERATOR`s each accepts:

| Field | Operators |
| --- | --- |
| `user` | `is`, `contains`, `starts with` |
| `action` | `is`, `is not`, `contains` |
| `feature` | `is`, `is not`, `contains` |
| `route` | `is`, `contains`, `starts with` |
| `country` | `is`, `is not` |
| `region` | `is`, `contains` |
| `city` | `is`, `contains` |
| `plan` | `is`, `is not` |
| `deviceType` | `is`, `is not` |
| `os` | `is`, `is not`, `contains` |
| `browser` | `is`, `is not`, `contains` |
| `appVersion` | `is`, `is not`, `contains` |

Example: `?windowDays=7&filter[feature][is]=billing&filter[action][contains]=upgrade`.

On the admin API (`/admin/api/apps/{appId}/analytics/events` and `…/events/grouped`) a filter the route cannot apply is refused with `400`, after the count check:

| Code | Sent |
| --- | --- |
| `FILTER_UNSUPPORTED` | an unknown field, an operator the field does not take, or a `filter[…` key not of the form `filter[<field>][<operator>]` |
| `FILTER_VALUE_INVALID` | a value with a control character, or a blank `contains` / `starts with` value |

A blank `is` / `is not` value is the blank match. The `/app/{appId}/api/analytics/…` copies drop such a filter and answer unfiltered rows.

### Gotchas when filtering

Event, grouped-event, and error-group queries accept at most **10 filters**. More returns `400 FILTER_LIMIT_EXCEEDED`; match the code, not the message. Each supplied parameter counts, including repeated or invalid filters. Repeated parameters are ANDed.

### Error groups

`/analytics/errors/groups` groups similar failures by `fingerprint`. Use the returned title for a summary and `exemplar` for one concrete failure.

| Field | Use |
|---|---|
| `normalized_title` | Message with request-specific values removed |
| `source` | Kind of operation that failed |
| `total` | Failures in the selected window |
| `daily` | Per-day counts; days without failures are omitted |
| `first_seen` / `last_seen` | First and latest occurrence, as ISO-8601 timestamps |
| `exemplar` | Sample with message, scope, and run identifiers, or `null` |

For a function failure, the exemplar's `scope_key` names the function and `run_id` identifies its task run. On the admin API (`/admin/api/apps/{appId}/analytics/errors/groups`) each row also carries `function_name` (the function's key) and `function_id`, and the exemplar carries `invocation_id`; open the failed call with `GET /admin/api/apps/{appId}/functions/{function_id}/logs/{invocation_id}`. Both fields are `null` for a source other than `function_invocation` and `function_run`.

Integration failures are grouped by call. On the admin API an `integration` group's `call` is `{ method, path, function_key, upstream_error_code }`: `path` has `:id` in place of ids, `function_key` is the function that made the call, and `upstream_error_code` is the error code from the external API's JSON response (such as `card_declined`), or `null` when it sent none. `call` is `null` for other sources. When the platform cannot check the path for secrets (the integration is not active, or a secret the function declares cannot be read), `path` is the integration's allowed path that covers the call, such as `/orders/*`, and `upstream_error_code` is `null`.

An `analytics_relay` group records tracked events the platform could not store; its exemplar message gives the number dropped.

#### Gotchas when handling error groups

- `exemplar` may be `null`. Fall back to `normalized_title`; a function group's `function_name` and `function_id` are still set.
- `function_id` is `null` once the function is deleted or its key belongs to another function. Show the name without a link.
- `exemplar.invocation_id` is `null` for a failure recorded before the id was stored.
- HTTP status class is reliable for integration failures. Other sources may have no HTTP status, so filtering by it can omit failures.
- An empty window returns `rows: []`. Sparse daily buckets do not imply missing data.

Only a bounded set of dimensions is filterable (the exact error code is inside the fingerprint, never a filter):

| Field | Operators | Values |
| --- | --- | --- |
| `fingerprint` | `is`, `contains`, `starts with` | any |
| `source` | `is`, `is not` | `integration`, `function_invocation`, `function_run`, `analytics_relay` |
| `statusClass` | `is`, `is not` | `4xx`, `5xx`, `transport` (bounded enum; other values → 400) |

Query params: `windowDays` (1–90, default 7), `limit` (1–200 groups, default 50). Also available as the CLI `primitive analytics errors-groups` (add `--verbose` to print each group's exemplar and provenance).

### Event row shape

Each row from `/analytics/events` includes geographic and per-event metric fields beyond the basic `timestamp` / `user` / `action` / `feature`:

- `region_code`, `region`, `city`, `colo` — derived from the request edge
- `entity_key` — caller-provided correlation handle (e.g. a prompt id)
- `duration_ms` — for server events that record latency (`function.invoke`, `prompt.executed`)
- `input_tokens`, `output_tokens`, `total_tokens` — populated for `prompt.executed` events

These fields are absent (or zero) when the event type doesn't produce them.

---

## Finding Expensive Database Queries

Every database read the server answers (record `query`, `count` and `aggregate`, and `ctx.db3(...)` reads in server functions) is recorded with its rows read. The reader ranks them per app and needs a console admin.

```bash
# Query shapes by rows read (default --window-days 7, --limit 50, --order-by rows-read)
primitive analytics db3-queries
primitive analytics db3-queries --window-days 30 --order-by rows-per-returned --json
```

```text
GET /app/{appId}/api/analytics/db3/queries?windowDays=7&limit=50&orderBy=rowsRead
```

`windowDays` 1–90, `limit` 1–200, `orderBy` `rowsRead` | `rowsPerReturned`; anything else returns `400`. `fresh=1` (the CLI's `--fresh`) skips the five-minute cache. The console shows the table on the Analytics section's **Database Queries** tab.

A row is one query shape from one caller (`endpoint` and `function_id`). The shape names the type, model, `op` and the fields and operators of `filter`, `sort` and `include`, never values: `{ status: "open", total: { $gte: 10 } }` → `status:$eq,total:$gte`; sort `{ createdAt: -1 }` → `createdAt:desc`; an include leg → `Line:hasMany:orderId{status:$eq;}`. Reads differing only in values share a `shape_id`.

| `db3/queries` field | Meaning |
|---|---|
| `calls`, `rows_read`, `rows_returned` | Totals over the window |
| `rows_read_per_call` | `rows_read / calls` |
| `rows_read_per_returned` | `rows_read / rows_returned`; `null` when nothing was returned |
| `scanned_calls` | Calls that read rows an index on a filtered field (or sort, or include leg) would have skipped |
| `function_key` | The function's key, `null` for a direct read or a deleted function |

### Gotchas when reading query costs

- Index the shape with the most `scanned_calls` and the highest `rows_read_per_returned` first; compare `cost.rowsRead` on one read before and after registering the index.
- Rows appear a few minutes after the reads. Poll with `fresh=1`; don't expect a read made a second ago.
- Device reads of a synced database cost the server nothing and are not recorded. A local development server records nothing, so read the figures on a deployed environment.

---

## Request Performance

`GET analytics/requests` (CLI `primitive analytics requests`, console admin) reports request count, p10/p50/p90/p95/p99 wall time, status classes, error rate and the time per bucket, per endpoint and server function, plus the whole app, each server function's runs and wall time by continent.

```bash
primitive analytics requests                                # routes view, last 7 days
primitive analytics requests --show buckets --window-days 30
primitive analytics requests --show functions --json
primitive analytics requests --show tasks                   # durable, scheduled and triggered runs
primitive analytics requests --show steps                   # durable steps
primitive analytics requests --user 01J8Z9Q4M6N2P3R5S7T9V1W3X5
```

```text
GET /app/{appId}/api/analytics/requests?windowDays=7&limit=50&user=01J8Z9Q4M6N2P3R5S7T9V1W3X5
```

`windowDays` 1–90, `limit` 1–200 (bounds `rows` and `functions` each), `fresh=1` skips the five-minute cache, `user` (optional) is an app user id. `--show` is `routes` (default), `status`, `buckets`, `functions`, `continents`, `tasks` or `steps`.

| Field | Meaning |
|---|---|
| `rows[]` | One per `method`, `path` (route template) and `function_id`: `requests`, `wall_ms_avg`, `wall_ms_p10`…`wall_ms_p99`, `status_2xx`…`status_5xx`, `status_other`, `error_rate` (5xx / `covered_requests`), `dynamo_calls_per_request`, `dynamo_ms_per_request`, `cold_starts` |
| `<bucket>_ms_avg`, `_p50`, `_p95` | On rows, `app` and `functions`, for `platform`, `app_code`, `app_data` (app data and rules), `external`, `other` (time no bucket covered) |
| `app` | The same figures for the whole app |
| `functions[]` | `function_id`, `function_key`, `runs`, wall percentiles, `completed`, `failed`, `denied`, `error_rate` (failed / runs), `ctx_calls_per_run`, `ctx_ms_per_run`, `cold_starts`, record figures, buckets; most runs first |
| Record figures | On `functions` and `tasks`: `rows_handled_avg`, `rows_handled_p50`, `rows_handled_p95` (records the run's database calls returned or applied), `rows_read_avg` (stored rows they read), `wall_ms_per_row_handled` (over runs that handled a record; `null` when none did) |
| `continents` | `{ min_users: 20, hidden, rows: [{ continent, requests, users, wall_ms_p10…p99 }] }` |
| `coverage` | `{ layout, requests, covered_requests, covered_from }` |
| `tasks[]` | Task runs (every durable run; inline runs started by a webhook, tool call or hook) per function: `function_key`, `runs`, wall percentiles, `completed`, `failed`, `error_rate`, `queue_delay_ms_avg`/`_p50`/`_p95`, `retries_avg`, `slices_avg`, `slices_max`, record figures, buckets |
| `steps[]` | The same, without record figures, per durable `step_name` (ids shown as `:id`) and `step_type` (`function.step`, `function.sleep`, `function.event`) |
| `user`, `user_resolved` | The filter echoed; `user_resolved` is `false` when the user has no records, `null` without `user` |

### Gotchas when reading request performance

- p10, p90, p99, status classes, `error_rate`, buckets and `continents` count only covered requests (`covered_requests`, recorded with the current record format). They are `null` when there are none; never treat `null` as 0. `wall_ms_avg`, `wall_ms_p50`, `wall_ms_p95` and `requests` on `rows` count every request.
- `user` that is not a member of the app answers `404` `USER_NOT_FOUND`; blank answers `400`. A member who has not signed in since recording began answers `200` with `user_resolved: false` and empty blocks.
- A continent with fewer than 20 distinct users is omitted and counted in `continents.hidden`; with `user` set every continent is hidden.
- To tell a slow function from a busy one, compare `wall_ms_p95` with `wall_ms_per_row_handled`: a steady value per record means the slow runs handled more. Runs recorded before the counts existed read 0 and lower `rows_handled_avg`; shorten `windowDays` to leave them out.
- A task's wall time excludes time it was hibernated (a long `step.sleep`); `slices` counts the times it ran. A `functions` item counts only `http` and `manual` runs; every other run is in `tasks`.

## Timing Requests on the Client

The client times each request it sends and emits a `requestTiming` event per request; the `performanceReporting` client option sends slow calls and a sample of the rest to the app's performance records, which [Performance Reports](#performance-reports) reads. Fields, options and gotchas: [Performance guide, "Timing calls on the client"](AGENT_GUIDE_TO_PRIMITIVE_PERFORMANCE.md#timing-calls-on-the-client).

## Slow Requests

{{ area-status: perf }}

The admin API's `GET apps/{appId}/analytics/slow-requests` (CLI `primitive analytics slow`) lists sampled examples of requests and server function runs slower than their threshold, each with its request id (the response's `cf-ray` header without the `-<colo>` suffix), buckets and causes. Thresholds are 500 ms unless set with `primitive perf threshold set` (`PUT perf/thresholds`, console admin).

```bash
primitive analytics slow --order-by wall-ms --window-days 30
primitive analytics slow --user 01J8Z9Q4M6N2P3R5S7T9V1W3X5 --json
primitive analytics slow --kind task                       # request | function | task | step
primitive perf threshold set /users/:userId/basic 800      # route template
primitive perf threshold set nightly-report 5000           # function key
primitive perf threshold set nightly/fetch 30000           # <functionKey>/<stepName> (durable step)
primitive perf threshold set nightly/sync-:id 30000        # a step named sync-<id>, as recorded
primitive perf threshold unset nightly-report
primitive perf threshold list
```

```text
GET /admin/api/apps/{appId}/analytics/slow-requests?windowDays=7&limit=50&orderBy=time|wallMs&user=<userId>&kind=task
GET /app/{appId}/api/perf/thresholds        → { default_ms: 500, routes, functions, steps }
PUT /app/{appId}/api/perf/thresholds        { routes?, functions?, steps? }  (value ms, or null to remove)
```

| Field | Meaning |
|---|---|
| `rows[]` | `request_id`, `at`, `kind` (`request`, `function`, `task`, `step`), `method`, `path`, `function_id`, `function_key`, `trigger`, `status` (requests) or `run_status` (runs), `wall_ms`, `buckets` (`platform_ms`, `app_code_ms`, `app_data_ms`, `external_ms`, `other_ms`), `slowest_cause`, `causes[]` (`{ cause, ms }`, up to five), `location`, `cold_start`, `psn_id`, `sample_interval` |
| Task and step rows | Also `slow_reason` (`threshold`, `queue_delay` or `baseline`), `queue_delay_ms`, `retries`, `slice_count`, `baseline_p95_ms`, and on steps `step_name`, `step_type`; `null` on request and function rows. `request_id` is the run id |
| Function and task rows | Also `rows_read` and `rows_handled`; `null` on request and step rows |
| `baseline` | `{ from, to, judged_from, min_runs: 20, margin: 0.5 }`: runs after `judged_from` (the last `min(windowDays, 7)` days) are judged against the p95 from `from` to `to`; `baseline_groups_truncated` is `true` past 100 judged functions or steps |
| `examples_only`, `notice` | Always `true`, and the server's statement that the rows are sampled examples |
| `user`, `user_resolved` | As on `analytics/requests`; under `user` every row's `psn_id` is `null` |

`PUT` merges: named entries are set, `null` removes, unnamed entries stay. Values are whole ms from 1 to 86,400,000; at most 200 entries. Refusals are `400` with `PERF_THRESHOLD_INVALID`, `PERF_THRESHOLD_UNKNOWN_ROUTE` (not a route template), `PERF_THRESHOLD_UNKNOWN_FUNCTION` or `PERF_THRESHOLD_LIMIT`; `409` `PERF_THRESHOLDS_CONFLICT` asks you to send the change again.

### Gotchas when listing slow requests

- The rows are a sample, never a complete list: do not count slow requests from them, and do not conclude a request was fast because it is missing. `analytics/requests` gives counts and latency percentiles per route; it does not count slow requests.
- A threshold change is used at once by the server that took it and, normally, within about a minute by servers handling the app's traffic; an idle server may judge one more request by the old value.
- A function call is one `function` row judged by the function's threshold; its invoke request is not listed. A route threshold applies to every method of the template.
- A function run's cause is the operation and the call's target: `db3.records.query orders/LineItem` (`(untyped)/LineItem` with no type), `integrations.call stripe`. A cause is at most 96 bytes and shows 6 or more digits in a row as `:id`, so two long names with the same start, or two models that differ only in such digits, can share one. `timing.calls[].target` in the function log keeps the names as they are.
- `causes` is `[]` when the companion record was not kept; `slowest_cause` is still set. Task and step rows have no causes.
- Tasks and steps are never judged by the 500 ms default: only by their own override, a queue delay over 60 s, or (with no override) over 1.5× their baseline p95 with at least 20 baseline runs. A sleep or event wait is never listed.
- Step names are recorded with ULIDs and UUIDs as `:id`, emails as `:email` and declared secret values redacted; key a step override by that form. Other identifiers are recorded as written: keep personal data out of step names.

## Performance Reports

`primitive perf report` (`GET perf/reports`, console admin) prints the app's stored performance reports: a daily one built at 06:00 UTC for the day before, a weekly one on Mondays and a monthly one on the 1st, each named by its period's UTC start date and kept for the life of the app.

```bash
primitive perf report                                      # the newest daily report, Markdown
primitive perf report --period week --date 2026-12-07      # one report; --date is the period's start
primitive perf report --period month --list --limit 12     # stored dates, newest first
primitive perf report --json                               # the report's JSON
```

```text
GET /app/{appId}/api/perf/reports?period=day|week|month&before=YYYY-MM-DD&limit=1..100
    → { period, reports: [{ period, date, bytes, generated_at }], next_before }
GET /app/{appId}/api/perf/reports/{period}/{date}[?format=md]
```

| Field | Meaning |
|---|---|
| `headline` | `requests`, `error_rate` (5xx over all), `client_error_rate` (4xx), `wall_ms_p50` to `wall_ms_p99`, and `previous` and `change` against the previous report (`null` when none is stored) |
| `slowest_routes`, `slowest_functions` | The five highest by p95, with each bucket's `_ms_avg` and `_ms_p95`, `cold_starts` and `low_volume` (under 20 requests or runs); functions carry `kind` (`function` or `task`) and `function_key` |
| `regressions[]` | `subject`, `wall_ms_p95`, `previous_wall_ms_p95`, `change_ms`, `change_ratio`, `bucket_moved`, `bucket_change_ms`: p95 up by more than 20% and 50 ms |
| `slow_examples[]` | Up to four sampled examples from the period: `request_id`, `kind`, `time`, `subject`, `wall_ms`, `buckets`, `causes`, `slow_reason` |
| `actions[]` | `rule`, `kind` (`action` or `explanation`), `subject`, `message`, `evidence`. Rules: `db3_scan`, `serial_ctx_calls`, `external_host`, `document_load`, `rule_evaluation` (actions); `placement`, `cold_start`, `platform_regression` (explanations; `evidence.issue` is the tracking issue number or `null`) |
| `coverage`, `comparison` | Covered request counts, as on `analytics/requests`; `previous_date` and whether that report was `found` |

Refusals: `400` `PERF_REPORT_INVALID` (unknown period or format, or a date that is not the period's start; the answer names the start), `404` `PERF_REPORT_NOT_FOUND`.

### Gotchas when reading reports

- `next_before` pages the listing back by date; it is `null` once the page reaches the oldest stored report. A page can be empty while `next_before` is set.
- A period with no request or function run has no report: an app's first report arrives the day after its first traffic.
- Deleting an app deletes its reports; when they cannot be deleted the delete answers `500` `APP_PERF_REPORTS_DELETE_FAILED` and keeps the app, so send it again.

---

## Complete Example: Feature Usage Tracking

Configure auto events on the client, set the app-version override once, then log a per-feature action and a pre-auth landing event.

{{ example: analytics/feature-usage-tracking }}
