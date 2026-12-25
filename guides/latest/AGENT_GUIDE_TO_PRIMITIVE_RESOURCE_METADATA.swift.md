# Agent Guide to Primitive Resource Metadata

> **Status: experimental, deprecated.** Experimental. Production does not serve this; every other environment does. Deprecated. Use user properties, or a db3 database keyed by the group or collection id instead.

Resource metadata stores typed values about a database, organized into categories, each with a schema and `readRule`/`writeRule`.

For users, groups and collections it was removed. Store per-user data as user properties (`user-properties.toml`, `ctx.users`), group or collection data in a db3 database keyed by the group or collection id, and put rule logic that read metadata in a server function's `authorize`.

## What an app sees for users, groups and collections

- Every type-generic metadata and metadata-category route answers `404`; the clients have no `resourceMetadata.get|set|list|delete|getBatch|resolve`, the CLI no `metadata get|set|list|delete|get-batch|resolve` and no `metadata-category-configs get|list`, and a function no `ctx.api.resourceMetadata`.
- `initialMetadata` on a group or collection create answers `400 RESOURCE_METADATA_REMOVED` (`details.field: "initialMetadata"`), for any value but absent or `null`.
- A rule push using `md.*`, `[metadata.self]`, `[metadata.paths]`, a rule's `loads.paths`, the `attrs` projection (`resource.attrs`) or `memberGroupsOf` answers `400 RESOURCE_METADATA_REMOVED` with `details.rule` and `details.forms`, on database types, rule sets, category configs and `cel/validate`. Exception: a database type's auto-populated values and triggers may read database metadata (below).
- A stored rule using one of those forms denies without being evaluated; a database trigger whose `when` uses one does not fire, and a `set` entry or auto-populated value using one is not written.
- `primitive config push` refuses a tree whose `metadata-category-configs/` directory holds a file. Delete the directory.
- No row is deleted. `primitive metadata report user|group|collection` counts what is left.

## Database metadata

Define a category over the app API (admin), read it with the CLI:

```bash
curl -X PUT "$API/app/$APP_ID/api/metadata-categories/database/settings" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"schema":{"fields":{"schoolId":{"type":"string"}}},"readRule":"true","writeRule":"false"}'
primitive metadata-category-configs database list
primitive metadata-category-configs database get settings
```

| Setting | Meaning |
|---|---|
| Field type | `string`, `number`, `boolean`, `date`, `id`, or `stringset` |
| Limits | 100 keys and 16 KB per category |
| Rules | CEL over `user.*` and `resource.*` (`resourceType`, `resourceId`, `category`); a console admin bypasses; an omitted rule denies |

Values, by database id; `setForDatabase` is a full replace, `deleteForDatabase` is idempotent:

```swift
  _ = try await client.resourceMetadata.setForDatabase(
    databaseId: databaseId, category: "settings", data: ["schoolId": "school-A"]
  )

  let settings = try await client.resourceMetadata.getForDatabase(databaseId: databaseId, category: "settings")
  if settings.exists { print(settings.data["schoolId"]?.stringValue ?? "none") }

  let listed = try await client.resourceMetadata.listForDatabase(databaseId: databaseId)
  let removed = try await client.resourceMetadata.deleteForDatabase(databaseId: databaseId, category: "settings")
```

```bash
primitive metadata database set <database-id> settings --data '{"schoolId":"school-A"}'
primitive metadata database get <database-id> settings --json
primitive metadata database list <database-id>
primitive metadata database delete <database-id> settings
```

A database create still takes `initialMetadata`.

A database type's auto-populated values and triggers read the database's own categories as `md.self.<category>.<key>` (declare them under `[metadata.self]`), for example `when = "md.self.settings.tier == 'pro'"`, and another database's through a `[metadata.paths]` entry with `type = "database"`.

Gotcha: a path of any other type, or `md` of a node that isn't a database, is refused with `RESOURCE_METADATA_REMOVED`.

## Copy a metadata category into properties

Runs only on a platform build from before resource metadata was removed: run it before upgrading. Where resource metadata is removed its `getBatch` read is refused, and `primitive metadata report user` shows what is left.

Declare and push the target [user properties](AGENT_GUIDE_TO_PRIMITIVE_USER_PROPERTIES.md) fields, add a batch function (`[function]` with `key = "copy-user-metadata"`, `entry = "functions/copy-user-metadata.ts"`), and run it as a [walk](AGENT_GUIDE_TO_PRIMITIVE_SERVER_FUNCTIONS.md#walking-every-user). `primitive metadata report user` lists the categories holding rows (see the user-properties guide). The core of the function, per user in the batch:

```ts
// row: the user's category data, from ctx.api.resourceMetadata.getBatch (50 users per call)
const patch: Record<string, unknown> = {};
for (const [key, property] of Object.entries(input.fields)) {
  if (Object.hasOwn(row, key)) patch[property] = valueFor(key, row[key]); // valueFor returns raw unchanged
}
if (Object.keys(patch).length === 0) skipped++;
else {
  try {
    await ctx.users.setProperties(userId, patch);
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
primitive users walk start --function copy-user-metadata --key copy-billing-1 --input '{"category":"billing","fields":{"customerId":"stripeCustomerId","plan":"plan"}}' --wait
```

- `authorize: allowCallers({ usersBatch: true })` — only a walk runs it, never a client with its own list of users.
- The walk's `input` is `{ category, fields: { <metadata key>: <property name> } }`. Throw at once when it's missing or malformed, so the walk fails with nothing written. From a function, start it with `ctx.users.forEachBatch({ function: "copy-user-metadata", key, input })`.
- A batch of up to 100 users costs one `getBatch` per 50 users plus one write per user with a row. A per-category answer with `ok: false` (for example, a deleted config) must throw `<code>: <message>`. Treating it as "no row" copies nothing silently.
- A unique conflict or a value that doesn't fit is one user's data problem: record it under `refused` and carry on. Any other error (for example `USER_PROPERTY_UNKNOWN`, an undeclared target) fails the batch, so the walk retries it and then fails `USER_WALK_BATCHES_FAILED`. Put the code in the thrown message, because the walk records only the message.
- A completed walk copied everyone not under `refused`. Sum the `refused` lists from the batch runs (`primitive functions runs <function-id> --json`) before treating the copy as done.
- Every write is a merge-patch of the row's current values, so a rerun under a new `key` is safe and picks up changed rows.

To change a property's own type, or make it unique, see [Copy a property into a new one](AGENT_GUIDE_TO_PRIMITIVE_USER_PROPERTIES.md#copy-a-property-into-a-new-one) in the user-properties guide — that copy reads `ctx.users.get`, not a metadata category.

## Gotchas

- A database category config is written over `PUT metadata-categories/database/<category>`; `config push` refuses the `metadata-category-configs/` directory, a database file included.
- `setForDatabase` is a full replace, not a merge.
- Deleting a database does not delete its metadata, and deleting a category config orphans its values: delete values first, in the flow that deletes the database.
- Metadata changes are never pushed to other clients; read again for freshness.

## Related guides

- **user-properties** — typed per-user values, the metadata report, and where the copy above lands
- **databases** — group and collection data keyed by their id
- **access-control** — the `authorize` method and the shared CEL identity context
