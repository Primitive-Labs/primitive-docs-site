# Agent Guide to Primitive User Properties

Typed, app-declared fields on the platform user: `userId`/`email`/`name`/`avatarUrl`/`role`/`status` plus whatever your `user-properties.toml` adds. Declare once, read and write from server functions and the CLI, and optionally expose a field to clients.

## Declare the schema

```toml
# primitive/dev/user-properties.toml
[fields.plan]
type = "string"
enum = ["free", "pro", "team"]
default = "free"
client = "self"

[fields.theme]
type = "string"
default = "system"
client = "self-write"

[fields.stripeCustomerId]
type = "string"
unique = true
```

```bash
primitive config create user-properties   # scaffolds the file (no key — one per app)
primitive config push --only user-properties
primitive user-properties get             # active version, fields, unique constraints
```

Same field grammar as a [database type](AGENT_GUIDE_TO_PRIMITIVE_DATABASES.md#types), no `[models.*]` level, plus `client` (see [The client table](#the-client-table)). Never on a property: `required` (absence is the unset state), `auto_assign`, `auto_stamp`, `vector`. A unique field never carries a `default` and a push refusing it a writable `client` (`self-write`/`self-write-members`). A field's **type is fixed at declaration, and `unique` can't be added later** — either change is refused at push, naming the field; declare a new field and [copy the values into it](#copy-a-property-into-a-new-one) instead. Removing a field keeps stored values but stops serving them; redeclaring the same name with its original type picks them back up.

Caps (per app, raise with `primitive users index limits --max-fields/--max-unique/--max-indexed/--max-bytes`): 100 fields, 10 unique fields+constraints combined, 10 indexed fields, 16 KB stored per user.

## Read and write from a function

```ts
const member = await ctx.users.get(userId);          // null if not a member
member?.properties.plan;

await ctx.users.setProperties(userId, { plan: "pro", title: null });  // merge-patch; null clears to default
await ctx.users.addToSet(userId, "cohorts", "beta-2026");
await ctx.users.removeFromSet(userId, "cohorts", "beta-2026");

// Only write if the stored row still matches — same grammar a records query filter uses,
// over properties.* and userId/email/name/avatarUrl (role/status are refused: re-read membership instead).
await ctx.users.setProperties(userId, { plan: "pro" }, { condition: { "properties.plan": "free" } });
```

Two calls patching different fields of the same user both land, concurrently. A refused write throws `PrimitivePlatformError`; branch on its `errorCode`:

| Code | When |
|---|---|
| `USER_PROPERTY_UNKNOWN` | Name not declared |
| `USER_PROPERTY_INVALID` | Wrong type/`enum`/`max_length`/`max_count`, or `maxBytes` exceeded |
| `USER_PROPERTY_UNIQUE_CONFLICT` | Another user holds this value already |
| `USER_PROPERTY_CONDITION_FAILED` | `condition` false, or the row kept moving under repeated attempts |
| `USER_PROPERTY_NOT_CLIENT_WRITABLE` | A client session named a field not `self-write`/`self-write-members` |

`auth.userProperties()` and `auth.users.get`/`getBy` read the same way inside `authorize` — see the [Access Control guide](AGENT_GUIDE_TO_PRIMITIVE_ACCESS_CONTROL.md#auth-context-read-only).

## Copy a property into a new one

A field's type is fixed at declaration, and `unique` can't be added later (see above). To change either, declare a new field, push it, and copy every user's value into it with a batch function run as a [walk](AGENT_GUIDE_TO_PRIMITIVE_SERVER_FUNCTIONS.md#walking-every-user). The function declares no `inputSchema` — it reads the batch's ids from `ctx.trigger.userIds` and the walk's `input` from `ctx.trigger.input`:

```ts
// functions/copy-user-property.ts — authorize: allowCallers({ usersBatch: true })
// input: { from: string, to: string } — the old field, the new one
for (const userId of ctx.trigger.userIds) {
  const row = (await ctx.users.get(userId))?.properties ?? {}; // the user's own properties, no metadata category involved
  if (!Object.hasOwn(row, from)) { skipped++; continue; }
  try {
    await ctx.users.setProperties(userId, { [to]: valueFor(to, row[from]) }); // valueFor returns raw unchanged
    copied++;
  } catch (error) {
    const code = (error as PrimitivePlatformError).errorCode;
    if (code === "USER_PROPERTY_UNIQUE_CONFLICT" || code === "USER_PROPERTY_INVALID") refused.push({ userId, code });
    else throw code ? new Error(`${code}: ${(error as Error).message}`) : error; // fails the batch
  }
}
// the batch returns { copied, skipped, refused }
```

```bash
primitive users walk start --function copy-user-property --key copy-seat-count-1 --input '{"from":"seatCountText","to":"seatCount"}' --wait
```

- Convert in `valueFor`, because a field keeps its type and a copy without conversion refuses every user whose value doesn't already fit it. For example, `Number(raw)` for text into a number when `Number.isFinite` holds for the result (a non-finite number is sent as `null` and clears the field instead), or `[raw]` for a scalar into a stringset. Return what you can't convert unchanged, so the write refuses it into `refused`.
- A unique target lists each conflicting user under `refused`; the walk itself still completes.
- A completed walk copied everyone not under `refused`. Sum the `refused` lists from the batch runs (`primitive functions runs <function-id> --json`) before treating the copy as done.
- Every write is a merge-patch of the user's current properties, so a rerun under a new `key` is safe and picks up changed rows.

## Lookup by a unique value

```ts
const byField = await ctx.users.getBy("stripeCustomerId", "cus_123");
const byConstraint = await ctx.users.getBy("org_employeeNo", { orgId: "org-1", employeeNo: "E-42" }); // or [orgId, employeeNo] in declared order
```

`null` when nobody holds it; `409 USER_PROPERTY_UNIQUE_CONFLICT` (naming the field/constraint, never the holder) when a write collides with a live claim. CLI: `primitive users get-by <name> <value...>`.

**Watch out for claim timing:** a value's previous holder may have moved on (changed the value, left the app) without their old claim being released yet — that claim stays for up to ten minutes before anyone else can collide with it, so two users racing the same value in that window are still refused correctly. A collision past the ten minutes releases and takes the claim over right then, not before. A per-user background check also files a missing claim for each unique value a user holds, and logs (not refuses) a conflict when another claim already names the value. Removing `unique` from a field — or a path that was unique and no longer is — releases every one of its claims in one pass.

## The client table

| `client` | A client reads it | A client writes it (`me.update`) |
|---|---|---|
| `none` (default) | nobody | no |
| `self` | own row only | no |
| `self-write` | own row only | own row only |
| `members` | any user's row | no |
| `self-write-members` | any user's row | own row only |

Applies to every app-API route that returns a user (`me.get`/`update`, `users.getBasic`, `getProfiles`, `lookup`), console-admin tokens included — `client` governs every session caller the same way. A function dispatch always sees every declared property; `client` doesn't apply there.

{{ example: user-properties/read-properties }}

{{ example: user-properties/update-my-properties }}

Writing a field whose `client` isn't `self-write`/`self-write-members` refuses the **whole** call, `403 USER_PROPERTY_NOT_CLIENT_WRITABLE` — nothing in the request is written, not even the fields that would have been fine.

{{#lang ts}}
`primitive functions codegen` writes `ClientUserProperties` (client-readable subset) and `UserProperties` (every field) into `user-properties.generated.ts` for your own client code, with a `UserProperties<Field>Values` (and `ClientUserProperties<Field>Values`) `as const` list for each enum field; cast to these instead of treating `properties` as a bare `Record<string, unknown>`.
{{/lang}}
{{#lang swift}}
`primitive functions codegen --lang swift` writes the structs `UserProperties` (every field) and `ClientUserProperties` (client-readable subset) into `UserProperties.generated.swift` beside the function invokers: every member is optional and an enum field is a nested `String` enum. Decode `properties` into them instead of reading the dictionary by hand.
{{/lang}}
{{#lang kotlin}}
`primitive functions codegen --lang kotlin` writes the classes `UserProperties` (every field) and `ClientUserProperties` (client-readable subset) into `UserProperties.generated.kt`: every property is `T? = null` and an enum field is a nested enum class. Decode `properties` into them instead of reading the map by hand.
{{/lang}}

## Invitations

```bash
primitive users invite ada@example.com --initial-properties '{"plan":"pro"}'
primitive users create ada@example.com --initial-properties '{"plan":"pro"}'
```

```ts
await ctx.api.invitations.create({ body: { email, initialProperties: { plan: "pro" } } }); // functions only
const invited = await ctx.invitations.getBy("stripeCustomerId", "cus_123"); // pending only; null once accepted
```

`initialProperties` is admin-API/CLI/function-only — a client session sending it is refused `USER_PROPERTY_NOT_CLIENT_WRITABLE`. At acceptance, only properties the user has not already set are filled; a unique value someone else took meanwhile is dropped (logged `USER_PROPERTY_UNIQUE_CONFLICT`), not a failed signup. `primitive users create` fills the same way when it attaches an existing `User`.

## Reporting which metadata categories hold rows

`primitive metadata report user` {{ status: cli:metadata report | replaced-by: user properties, or a db3 database keyed by the group or collection id }} starts a report over the app's current members and polls it to a table of each resource metadata category still holding rows on them, its exact row count, and whether its config still exists; `report group` and `report collection` do the same over the app's groups and collections. The report is admin-only (the admin API's `apps/{appId}/users/metadata-report`, with `resourceType` `user`, `group` or `collection` in the start body; `write` to start and `read` to read).

```bash
primitive metadata report user --json             # { status, report: { members, membersWithRows, rows, categories: [{ category, rows, configured }] }, note }
primitive metadata report user --no-wait          # prints the run id
primitive metadata report user --run <run-id>     # read that run
```

- Rows held by users who are no longer members of the app, or by deleted groups or collections, are not counted.
- `configured: false` marks a category whose config was deleted; its rows still exist.
- To move a user category's values into typed properties, declare the fields and copy the values with a [walk](AGENT_GUIDE_TO_PRIMITIVE_SERVER_FUNCTIONS.md#walking-every-user), on a platform build from before resource metadata was removed.
- Exit codes: `0` with a report, `1` for a failed run or a report whose totals could not be read back whole (`reportUnavailable` names why), `124` when `--timeout` (default 600 s) passes first.

## Consistency contract

| Reads | Freshness |
|---|---|
| `ctx.users.get`/`getBy`, a write's own `condition`, `me.get`/`update`, `users.getBasic`/`getProfiles`/`lookup` | Live — current the instant the call lands |
| `ctx.users.query`/`count`/`aggregate`, the admin search, `primitive users query`/`count`/`aggregate` | A user index, seconds behind a write |

See the [Server Functions guide](AGENT_GUIDE_TO_PRIMITIVE_SERVER_FUNCTIONS.md#querying-users) for `ctx.users.query`'s filter grammar, paging and scan signals.

## Existing apps

An app whose user index has not been built yet starts with no index: `primitive users index status` answers a `null` generation and no shards. The index fills itself in the background — the first property write opens it holding only that one user, and revalidation adds the rest over time; `primitive users index rebuild` (after the step-up) builds a complete index now — so a non-`null` generation doesn't by itself mean the index is complete. Until it is, `query`/`count`/`aggregate` can answer an empty or a partial page, count or aggregate rather than erroring — a real filter can silently look like it matches none or only some of the real members. A [walk](AGENT_GUIDE_TO_PRIMITIVE_SERVER_FUNCTIONS.md#walking-every-user) is stricter: `forEachBatch` refuses to start with `409 USER_INDEX_NOT_READY`.

```bash
primitive users index status            # Generation: none yet → no index
primitive login --step-up --scope admin # a plain login lacks the admin scope; run this first
primitive users index rebuild           # builds a complete index now, needs the admin scope
primitive users index reconcile --wait  # checks every member against the live record
```

See [Admin access](AGENT_GUIDE_TO_PRIMITIVE_CONFIGURATION.md#admin-access-scopes-step-ups-and-ci-sessions) for the step-up prompt.

## Gotchas

- **A patch and null are different things.** `setProperties`/`me.update` merge: an omitted field is untouched, an explicit `null` clears it back to its default. Don't send `{}` meaning "no change" if you actually meant to clear something — name it with `null`.
- **A unique field's write refusal is a push-time rule, not a runtime check.** You cannot declare `unique = true` with `client = "self-write"` in the first place; the push itself is refused.
- **Changing a field's type, or making it unique, isn't an edit.** Declare a new field under a new name and [copy the values](#copy-a-property-into-a-new-one). Removing `unique` is an edit, but it can't be put back on that name.
- **A condition can't see membership.** `role`, `status`, `addedAt` and friends live on the membership row, not `properties`; read them in the function instead of putting them in `condition`.
- **`getBy`/`get` are not what `query` reads.** A property you just wrote is visible immediately to `get`/`getBy`, but `query`/`count`/`aggregate` can lag by seconds — don't poll `query` right after a write expecting it there instantly.
