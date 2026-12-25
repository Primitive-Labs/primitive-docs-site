# Agent Guide to Primitive Server Functions

Server functions run TypeScript with the app’s authority. Define the entry
point in `functions/<key>.toml` and an `authorize` method beside the handler,
then deploy with `primitive config push`.

Choose `functions.invoke` for a result in the request or `functions.start` for
a background task. Webhooks use requests; cron schedules start tasks. `invoke`
has a wall-clock budget — 5 000 ms by default, 30 000 ms at most — so work that
can exceed 30 000 ms has to be a task.

## The config file

```toml
# functions/greet.toml
[function]
key = "greet"
entry = "functions/greet/index.ts"

[function.inputSchema]
type = "object"

[function.inputSchema.properties.name]
type = "string"
```

`key` identifies the function; `entry` is relative to the configuration root.
`inputSchema` validates the input and declares the keys `input` may list; add
`outputSchema` to validate results.

## The handler

```ts
// functions/greet/index.ts
import { defineFunction, requireSignedIn } from "primitive-functions";

export default defineFunction("greet", {
  input: ["name"],
  authorize: requireSignedIn(),
  handler: async (input: { name?: string }) => {
    return { message: `Hello ${input.name ?? "world"}` };
  },
});
```

Every function must define `authorize` beside the handler — a tree holding one
with none does not push (see [Pushing](#pushing)). `input`
lists the keys the handler reads, and `input: []` says it reads none; with no
list, push refuses the function unless its TOML declares a trigger, and every
caller's call is refused `FUNCTION_INPUT_LIST_MISSING`. See
[Access Control](AGENT_GUIDE_TO_PRIMITIVE_ACCESS_CONTROL.md#declaring-input-keys).

```bash
primitive config push
primitive functions invoke greet --input '{"name":"Ada"}' --user ada@example.com
```

| Argument | Purpose |
| --- | --- |
| `input` | Caller input, webhook payload, or cron `rootInput`. |
| `ctx` | App services and caller/trigger context. |
| `step` | Named operations and waits, with saved results in task runs. |

Return JSON data. Read `ctx.runtime` for `request` or `task`, and
`ctx.trigger.kind` to identify what started the function. `ctx.user` is the
original caller, or `null` for a trigger or system invocation. Call
`assertTrigger(ctx, kind)` first to refuse every other trigger and narrow `ctx`
to that one — a tool function starts with `assertTrigger(ctx, "tool")`.

## Pushing

Push bundles dependencies, generates types, checks function code, and activates
a version. It preserves authored sources for `config pull`.

- Keep source imports inside the configuration directory, or list shared
  directories in `functionSources` in `primitive/config.json`
  (`["web/src/engine"]`, relative to the project root; `..` may climb up to the
  git repository root). Push bundles and typechecks shared files with each
  function that imports them and never stores them; `config pull` writes only
  the configuration directory.
- A shared file's imports resolve with its own nearest `tsconfig.json`
  `paths`/`baseUrl`, and must land in a listed directory: a `@/` alias or a
  linked workspace package outside every listed directory is refused at push.
  All other compiler options come from `functions/tsconfig.json` (no DOM); do
  not set `rootDir` there.
- Import npm packages by name. The built bundle is limited to 5 MB.
- Pushing a function or a `schemas/` file needs `primitive-admin` 1.3.0 or newer. An older CLI's push is refused
  with `CLI_VERSION_TOO_OLD`, or `COMPILED_PAYLOAD_REQUIRED` when it carries no compiled
  schemas; update the CLI with the package manager that installed it (`pnpm add -g primitive-admin@latest` or `npm install -g primitive-admin@latest`) and push again.
- Treat generated declarations as build output. Use `primitive functions
  codegen --check` in CI; it fails, with push's message, on a schema or a
  db3 type file push refuses. Function, prompt, `schemas/`, db3 and user property
  types are all in `functions/primitive.d.ts`; import them with
  `import type { Functions, Schemas } from "./primitive"` and write
  `Functions.<Key>Input`, `Schemas.<Def>`. Push, pull and codegen remove a
  declaration file push no longer writes, and push refuses a function source
  that imports one (also under `--dry-run` and `--no-typecheck`), naming
  `./primitive` and the namespace.
- A closed object schema with no properties types as `Record<string, never>`,
  and an agent with no client tools or events gets `Record<never, never>` maps,
  so generated files pass `@typescript-eslint/no-empty-object-type`.
- Push executes module-level code while collecting the manifest; only push a
  tree you trust to run locally.
- The server loads each new version once with no network and no credentials.
  Module-level code that throws, awaits I/O, or runs long refuses that
  function's push with `FUNCTION_PROBE_FAILED`; keep such work in the handler.
- A tree that holds a function gated by an `access` rule (an `access`
  line in its TOML, or an entry with no `authorize`) does not push, changed or
  not: push and `--dry-run` name each one, `config diff` shows it Invalid, and
  nothing in the tree is applied. The deployed version keeps running. Port it
  ([Access Control: Porting an `access` rule](AGENT_GUIDE_TO_PRIMITIVE_ACCESS_CONTROL.md#porting-an-access-rule));
  re-activate a version gated by an `access` rule with `functions activate`, not by pushing.
- A failed function build can leave other configuration changes applied.
- An agent whose tool names a function that failed to build or typecheck, and
  that the app does not hold (never pushed, or archived), is not pushed. Its
  failure row names that function as the cause; fix the function first.

## Invoking

```typescript
  const result = await client.functions.invoke<{ message: string }>("greet", {
    input: { name: "Ada" },   // travels as rootInput
    timeoutMs: 10_000,        // default 5 000, ceiling 30 000
  });

  if (result.status === "completed") {
    console.log(result.output?.message); // "hello Ada"
  } else {
    // "failed" — the handler threw or its output failed outputSchema — or "timeout"
    console.error(result.status, result.failure?.code, result.failure?.message);
  }
```

The result has `status: "completed" | "failed" | "timeout"`. Check status before
using `output`. A handler failure returns an envelope; a pre-execution refusal
uses an HTTP error. Use `invocationId` to locate its log.

### Reading a failure

A call that did not complete carries `failure: { kind, code?, message? }` on
both an invoke result and a run status, so one function reads either:

```typescript
  function describe(outcome: FunctionOutcome): string {
    const failure = outcome.failure;
    if (failure?.kind === "timeout") return "timed out";
    if (failure) return `${failure.kind}: ${failure.code ?? "no code"} ${failure.message ?? ""}`;
    // A handler that returns nothing completes with no output.
    if (outcome.status === "completed" && outcome.output == null) {
      return "completed with no output";
    }
    return outcome.status;
  }

  const invoked = await client.functions.invoke("order-sync", { input: { orderId } });
  console.log(describe(invoked));

  const run = await client.functions.start("order-sync", { input: { orderId } });
  const settled = await client.functions.waitFor(run.runId);
  console.log(describe(settled));
```

- `kind` is `failed`, `timeout`, `terminated` or `denied`. A completed call has
  no `failure`.
- `code` is a platform code (table below) or the code the handler passed to
  `fail`. A handler that returns nothing completes with no `output`.

| Option | Use |
| --- | --- |
| `rootInput` | REST input; client methods call this `input`. |
| `contextDocId` | What the invocation concerns, at most 100 characters — typically a database id. A task run is keyed under it. |
| `meta` | Caller metadata, up to 1 KB. |
| `timeoutMs` | Request deadline: 5 000 ms default, 30 000 ms maximum. |
| `runKey` | Deduplicates task starts; ignored by request invocations. A *failed* run keeps its key — retry with a new one. |

### Typed client invokers

Generate a client helper per function from its `inputSchema` and
`outputSchema`. It types the input and output of `invoke`, `start`,
`getStatus`, `waitFor` and `terminate`:

```typescript
import { greet } from "../primitive/dev/functions/generated/greet.generated";

const result = await greet(client).invoke({ input: { name: "Ada" } });
result.output?.greeting;
```

`config push` (or `primitive functions codegen`) writes
`functions/generated/<key>.generated.ts`. Each also exports the values of every
enum it types as `<Type><Field>Values = [...] as const`.

Add `--check` in CI to fail on stale files. Never edit a generated file.

### Callers who are not signed in

A call with no `Authorization` header is admitted only when the app sets
`[app] signedOutAccess = true` and the function declares `public = true` and
has an `authorize` method; any other such call is `401` before the code runs.
`start` always needs a signed-in caller.

```toml
# functions/landing-stats.toml
[function]
key = "landing-stats"
public = true
```

`authorize` then sees `auth.user = { userId: "", email: null, role: "anonymous" }`
and the handler `ctx.user = null`. `requireSignedIn()`, `requireRole()` and
the membership helpers deny that caller; `allowAnyone()` admits it.

The run reads the app's data and writes to app-held databases. These throw
`FUNCTION_SIGNED_OUT_REFUSED` (403): `ctx.functions.start`,
`ctx.users.forEachBatch`, any `ctx.agents` call,
creating a database, and changing one the app does not hold. A call about one user must pass `userId`, and naming a member
works only for reads in a function that declares `users:readAny`.

A client created without a token makes signed-out calls:

```typescript
  const client = await initializeClient({
    apiUrl: "https://primitiveapi.com",
    wsUrl: "wss://primitiveapi.com",
    appId: "YOUR_APP_ID",
  });

  // No sign-in: the call carries no token, so the function runs signed out.
  const { output } = await client.functions.invoke<{ visitors: number }>(
    "landing-stats",
    { input: {} },
  );
  console.log(output?.visitors);
```

#### Serving a database named by the caller

A public function that reads a database id from its input must check it in
`authorize`, or any caller can read any database of the app. Use a helper
(ACCESS_CONTROL guide, "Helpers"): `requirePublicDb3` admits anyone while the
database is public; `requireDb3Level(…, "reader", { orPublic: true })` admits a
signed-in caller by sharing level and anyone else while public, with
`ctx.auth.via` `"sharing"` or `"public"`. Both admit on public access only
while the database is public and `[app] signedOutAccess` is on.

```ts
import { defineFunction, requireDb3Level } from "primitive-functions";

export default defineFunction({
  input: [],
  authorize: requireDb3Level((input) => input.db3Id, "notes", "reader", { orPublic: true }),
  handler: async (input, ctx) => {
    const page = await ctx.api.db3.get({ db3Id: ctx.auth.db3Id });
    return { title: page.title, via: ctx.auth.via, canEdit: ctx.auth.via === "sharing" && ctx.auth.level !== "reader" };
  },
});
```

A caller a helper does not admit gets `404 NOT_FOUND` with one body for a
private, missing or other-app database and for the setting off; an input with
no id gets the uniform `403` (`INVALID`). Read `ctx.auth.db3Id`, not the input.
`config push` warns on a public function whose handler passes an input-read id
to `ctx.db3(…)` or `ctx.api.db3` while its HTTP `authorize` (for
`allowCallers`, the `users` rule) checks no database access; a fixed id needs
no check.

#### Signed action links

A link that works for whoever holds it (email confirmation, unsubscribe, order
status): one function signs a token bound to another function of the app and
some arguments; that function's `requireToken(tokenOf)` admits the holder,
signed in or not, with `ctx.auth = { args, tokenId }`. The signer declares
`capabilities = ["tokens:sign"]`; the opened function is usually `public`.
Deliver the link only where holding it proves something (an email
confirmation emails it to the address bound in `args`) and never return it to
the caller who asked for it.

```typescript
import { defineFunction, requireSignedIn } from "primitive-functions";

// Email a one-time link that confirms the caller's address. The link goes only
// to that inbox, and the caller is told nothing but that it was sent: a caller
// who got the link back could confirm an address they cannot read.
export default defineFunction({
  input: [],
  authorize: requireSignedIn(),
  handler: async (input, ctx) => {
    const email = ctx.user?.email;
    if (!email) throw new Error("This account has no email address to confirm");
    const { token, expiresAt } = await ctx.actionTokens.sign({
      functionKey: "confirm-email",
      args: { userId: ctx.auth.userId, email },
      expiresIn: 24 * 60 * 60,
      singleUse: true,
    });
    const link = `https://example.com/confirm?token=${encodeURIComponent(token)}`;
    await ctx.api.email.send({
      body: {
        to: email,
        subject: "Confirm your email address",
        htmlBody: '<p><a href="{{link}}">Confirm your email address</a></p>',
        textBody: "Confirm your email address: {{link}}",
        variables: { link, appName: "Example" },
      },
    });
    return { sent: true, expiresAt };
  },
});
```

```typescript
import { defineFunction, requireToken } from "primitive-functions";

// Open the emailed link: whoever holds it, signed in or not, confirms once the
// address the link was sent to.
export default defineFunction({
  input: [],
  authorize: requireToken((input) => input.token),
  handler: async (input, ctx) => {
    return { userId: ctx.auth.args.userId, confirmedEmail: ctx.auth.args.email };
  },
});
```

`ctx.actionTokens.sign({ functionKey, args, expiresIn, singleUse? })` answers
`{ token, tokenId, expiresAt }` and stores nothing: `args` a JSON object of at
most 2,048 bytes, `expiresIn` required, 1–31,536,000 seconds. Refusals:
`403 FUNCTION_TOKENS_GRANT_MISSING`, `400 ACTION_TOKEN_OPTIONS_INVALID`,
`404 ACTION_TOKEN_FUNCTION_NOT_FOUND`. A single-use token is spent before the
handler runs and stays spent if it fails.

A refused token answers `404 NOT_FOUND` with `error` "This link has expired",
"This link has already been used", "This link was signed with a key that is no
longer in use" (another app's token, or `JWT_SECRET` rotated) or "This link is
not valid" (altered, or for another function); no token in the input is the
uniform `403` (`INVALID`). `args` are signed, not encrypted.

#### Admitting the holder of an invitation

`requireInvitation(tokenOf)` (beta) admits any caller, signed in or signed out,
presenting the token of this app's unaccepted, unexpired invitation that still
shares something:

```ts
import { defineFunction, requireInvitation } from "primitive-functions";

export default defineFunction({
  input: [],
  authorize: requireInvitation((input: { inviteToken: string }) => input.inviteToken),
  handler: async (_input, ctx) => ({
    role: ctx.auth.role,
    databases: ctx.auth.shared.filter((item) => item.kind === "db3").map((item) => item.id),
  }),
});
```

`ctx.auth` is `{ invitationId, inviterId, role, shared, sharedTruncated }`.
`shared` lists at most 20 items still pending, oldest first:
`{ kind: "db3", id, title, level: "read-write" | "reader" }`,
`{ kind: "group", id, groupType, title, level: "owner" | "manager" | "member" }`
or `{ kind: "collection", id, title, level }`; deleted and already-granted
items are left out. Every other token (unknown, revoked, expired, accepted,
another app's, nothing left to share) gets `404 NOT_FOUND`; no token is the
uniform `403` (`INVALID`). Use the ids in `ctx.auth.shared`, not the input.
Its answers are never cached: push refuses `cacheSeconds` beside it
(`FUNCTION_PUBLIC_CACHE_TOKEN_ADMITTED`).

Two limits apply before the function runs, each answering
`{ error, errorCode, retryAfter }` with `Retry-After`:

| Limit | Default (provisional) | Past it |
|---|---|---|
| Calls per minute from one IP address to the app (IPv6 by /64) | 600 | `429 SIGNED_OUT_RATE_LIMITED` |
| Calls per hour to the app, `[app] signedOutCeiling` (0–10,000,000; 0 refuses all) | 10,000 | `429 SIGNED_OUT_CEILING_REACHED` |

An hourly ceiling that cannot be checked answers
`503 SIGNED_OUT_CEILING_UNAVAILABLE`. `primitive usage get --meter
signedout.invoke` (and `signedout.ceiling_refused`) reads the calls that
reached the ceiling by day; `primitive rate-counters get signed-out` reads
this hour's count, and `primitive rate-counters get ip:<address>` one
address's count this clock minute (IPv6 by /64: `ip:2001:db8:0:1::-64`).

`public` may be a table of options instead of `true`; it opens the function
the same way:

```toml
[function]
key = "landing-stats"
public = { cacheSeconds = 60, cors = "*" }
```

| Option | Value | Effect |
|---|---|---|
| `cacheSeconds` | integer 1–300 | A signed-out call with the same `rootInput`, `meta` and `contextDocId` is answered from the cache for that long, after the setting and both limits; no code runs and the answer has no `invocationId`. Header `X-Function-Cache: hit \| miss \| bypass`. |
| `cors` | `"*"` | Signed-out calls from any origin: the preflight answers `Access-Control-Allow-Origin: *` and allows `Content-Type`, never `Authorization`. |
| `rate` | `"low"` \| `"medium"` \| `"high"` | Signed-out calls per minute from one IP address to this function: 10, 60 or 300. Past it `429 SIGNED_OUT_FUNCTION_RATE_LIMITED`, `Retry-After: 60`, checked first, so it spends neither limit above. |
| `turnstile` | `true` | A signed-out call needs a body `turnstileToken` that Turnstile accepts, checked after `rate` (default `"high"` with `turnstile`) and before the limits above. |

Only `completed` answers are stored; signed-in calls always run; a new version
or a schema change runs again.

**Turnstile.** Set `[app] turnstileSiteKey` and store the secret as
`PRIMITIVE_TURNSTILE_SECRET` (`primitive secrets set PRIMITIVE_TURNSTILE_SECRET
--value …`). The Admin Console's app settings also edit the site key (the
**Signed-Out Access** card; saving it blank clears it); the secret stays the
app secret `PRIMITIVE_TURNSTILE_SECRET`. The token is verified and stripped
before `authorize`, the cache and the run; signed-in calls need none. Pushing a
`turnstile` function while either is missing succeeds with a warning per missing
item (prefix `turnstile not configured: `, in `config push` output and the
configs push's `warnings`); signed-out calls answer
`503 SIGNED_OUT_TURNSTILE_NOT_CONFIGURED` until both are set.

A page reads the site key with `getAuthConfig()` (`turnstileSiteKey`, null when
unset), renders the widget, and passes `turnstileToken` to `invoke`:

```typescript
// The page has <div id="turnstile"></div> and loads the widget script.
export async function sendFeedback(client: JsBaoClient, message: string) {
  const { turnstileSiteKey } = await client.getAuthConfig();
  if (!turnstileSiteKey) throw new Error("This app has no Turnstile site key");

  const turnstileToken = await new Promise<string>((resolve) => {
    turnstile.render("#turnstile", { sitekey: turnstileSiteKey, callback: resolve });
  });

  // A token is good for one call: render the widget again before the next one.
  return client.functions.invoke("send-feedback", {
    input: { message },
    turnstileToken,
  });
}
```

| Answer | When |
|---|---|
| `403 SIGNED_OUT_TURNSTILE_REQUIRED` | No `turnstileToken`, or not a string of 1–2,048 characters. |
| `403 SIGNED_OUT_TURNSTILE_FAILED` | Turnstile rejected the token; `turnstileErrors` carries its codes. |
| `503 SIGNED_OUT_TURNSTILE_NOT_CONFIGURED` | No site key, no secret, or the secret was rejected. |
| `503 SIGNED_OUT_TURNSTILE_UNAVAILABLE` | Turnstile could not be reached within 5 s; `Retry-After: 5`. The call fails closed. |

Gotchas:

- **Test the role, not `auth.user`.** `auth.user` is set for a signed-out
  caller, so `if (auth.user)` admits them; use `requireSignedIn()`.
- **A credential that does not validate is `401`**, never anonymous.
- **`public = true` without `authorize`** is refused at push with
  `FUNCTION_PUBLIC_REQUIRES_AUTHORIZE`.
- **One ceiling for the whole app.** Every public function spends the same
  hourly `signedOutCeiling`; size it for the app's total signed-out traffic.
- **Cache only read-only functions.** Push refuses `cacheSeconds` on a
  version that can write (`FUNCTION_PUBLIC_CACHE_WRITE_CAPABLE`) and any value
  outside the table (`FUNCTION_PUBLIC_OPTIONS_INVALID`).
- **Rotating `JWT_SECRET` voids every outstanding action link.**
- **Never cache a token function.** Push refuses `cacheSeconds` with
  `requireToken` (`FUNCTION_PUBLIC_CACHE_UNCACHEABLE_HELPER`) or `tokens:sign`.
- **`ctx.reauthorize()` throws** ("A single-use link cannot be reauthorized")
  in a run a single-use token admitted.
- **One token, one call.** A reused token answers
  `SIGNED_OUT_TURNSTILE_FAILED` (`timeout-or-duplicate`); render or reset the
  widget before each call.
- **`PRIMITIVE_TURNSTILE_SECRET` is reserved** for Turnstile; see the App
  Secrets guide.
- **Revocation waits for the cache.** An answer can be up to `cacheSeconds`
  old, after a data change, a database's public access is cleared, or an
  earlier version's activation. After the
  setting is turned off, the function is disabled or `cors` is removed, other
  servers can answer the preflight for up to 90 seconds and browsers reuse it
  for 10 minutes; the call itself is refused at once.

### Authorization

A function's `authorize` method is the authorization point — see [Access Control: The authorize method](AGENT_GUIDE_TO_PRIMITIVE_ACCESS_CONTROL.md#the-authorize-method) for the full contract: how it runs on every door (an HTTP call, an agent tool call, a trigger fire, a nested start), what it reads, and the helpers that cover most cases. It fails closed: a version with no `authorize` is refused at push, and a caller `authorize` denies gets a uniform `403` `FUNCTION_ACCESS_DENIED`, whatever the deny's code (only an exposed `NOT_FOUND` answers `404`).

Function operations use app authority, not the caller’s data permissions.
Check the caller's access explicitly when acting on a caller-supplied database ID.

### Input and output validation

Every invoke, task start, nested start, trigger and agent tool call is checked
against `inputSchema` before the handler runs. A failed call or start is `400`
`FUNCTION_INPUT_INVALID` with `details` naming each path and rule; a trigger
records a failed run with that code; a tool call gets
`AGENT_TOOL_ARGUMENTS_INVALID`. The handler's result is checked against
`outputSchema` with the same rules; a result that breaks it fails the call or
run with `FUNCTION_OUTPUT_INVALID`.

```toml
[function.inputSchema]
type = "object"
additionalProperties = false
required = ["householdId"]

[function.inputSchema.properties.householdId]
type = "string"
minLength = 1
maxLength = 64
```

| Class | Keywords |
|---|---|
| Enforced | `type`, `enum`, `const`, `properties`, `required`, `additionalProperties`, `items`, `minLength`, `maxLength`, `pattern`, `minimum`, `maximum`, `exclusiveMinimum`, `exclusiveMaximum`, `multipleOf`, `minItems`, `maxItems`, `uniqueItems`, `minProperties`, `maxProperties`, `anyOf`, `oneOf`, `nullable` |
| Annotation | `title`, `description`, `default`, `format`, `examples`, `$comment`, `deprecated`, and any other key (accepted, not checked) |
| Refused at push | `allOf`, `not`, `if`, `then`, `else`, `patternProperties`, `propertyNames`, `dependencies`, `dependentRequired`, `dependentSchemas`, `unevaluatedProperties`, `contains`, `minContains`, `maxContains`, `prefixItems`, `additionalItems`, `unevaluatedItems`, `$dynamicRef`, `$recursiveRef` |

In either schema, push also refuses a schema-valued `additionalProperties` and
a list-valued `items`.

Generated types carry every keyword a push keeps: shape keywords as the type,
the rest as doc comments on the member or type they describe.

| Generated as | Keywords |
|---|---|
| Type shape | `type`, `enum`, `const`, `properties`, `required`, `additionalProperties`, `items`, `anyOf`, `oneOf`, `nullable` |
| Doc comment | `minimum`, `maximum`, `exclusiveMinimum`, `exclusiveMaximum`, `multipleOf`, `minLength`, `maxLength`, `pattern`, `minItems`, `maxItems`, `uniqueItems`, `minProperties`, `maxProperties`, `title`, `description`, `default`, `format`, `examples`, `$comment`, `deprecated`, `$schema`, `$id`, `example`, `propertyOrdering`, `readOnly`, `writeOnly`, `contentMediaType`, `contentEncoding`, `$ref`, `ref`, `$defs`, `definitions`, `coerce`, and any other key |

#### Writing a schema as a field table

A schema can be written in the db3 field grammar under `[function.input]` or
`[function.output]` in place of `inputSchema` or `outputSchema`. Push compiles
it to the JSON Schema it describes and stores exactly what that `inputSchema`
would store:

```toml
[function.input.fields.taskId]
type = "string"
required = true

[function.input.fields.price]
ref = "Money"
required = true

[function.input.fields.lines]
type = "array"
max_items = 50

[function.input.fields.lines.item.fields.sku]
type = "string"
required = true
```

| You need | You write |
|---|---|
| a nested object (closed) | a `fields` subtable |
| an open object | `type = "object"` with no `fields`, or `open = true` |
| an array | `items = "string"` (or a shared shape's name), or an `item` table such as `item.fields` |
| a root that is not an object | `type` on the table itself |
| bounds | `min`, `max`, `min_length`, `max_length`, `pattern`, `min_items`, `max_items` |
| a union, or any other JSON Schema | `schema = { ... }` on that field |
| a shared shape or db3 model | `ref = "<name>"` (beside it only `description`, `required`, `nullable`, and for a db3 model `pick` or `omit`) |

A field table takes the keys `type`, `required`, `fields`, `open`, `items`, `item`, `nullable`, `enum`, `default`, `min`, `max`, `min_length`, `max_length`, `pattern`, `min_items`, `max_items`, `coerce`, `ref`, `description`, `schema`.

Push refuses any other key, naming the dotted path and the fix
(`function.input.fields.price.indexed: ... Remove it`). A field table refuses the db3 storage keys `indexed`, `unique`, `auto_assign`, `auto_stamp`, `dims`, `element`,
and the types `date`, `id`, `stringset`, `vector`.

Watch out when writing a field table:

- Push refuses `[function.input]` beside `[function.inputSchema]`. A
  field-table key such as `fields` under `inputSchema` stays an annotation, and
  push warns.
- `enum` holds strings; write a number enum, `oneOf` or `const` as
  `schema = { ... }` on the field.

#### Reusing a shape with `$defs`

Define a shape once under the schema's `$defs` and reference it with `$ref`.
Push inlines each local ref, so validation uses the definition. Quote the `$`
keys in TOML:

```toml
[function.inputSchema]
type = "object"

[function.inputSchema."$defs".Money]
type = "number"
minimum = 0

[function.inputSchema.properties.total]
"$ref" = "#/$defs/Money"
```

Watch out when using refs:

- Only `#/$defs/<Name>` refs with a matching definition, `schemas:` refs and
  `db3:` refs (below) resolve. Any other `$ref` (no matching definition, a
  self-reference, a URL, the `fn:` or `prompt:` prefix) is kept as written,
  checks nothing, and push prints a warning.
- Beside a `$ref`, only annotations and `nullable` are allowed; push refuses an
  enforced keyword there. Put the bound in the definition.
- After expansion a schema may hold at most 2,048 objects and arrays and
  160 KiB per schema, and a function at most 320 KiB for both schemas. Push
  refuses a larger one, naming the ref chain.

#### Shared shapes in `schemas/`

Put a shape several functions, prompts or agents use in
`primitive/<env>/schemas/<file>.toml`, one `[defs.<Name>]` table per shape. A
`#/$defs/<Other>` ref inside a def names another def of the file:

```toml
[defs.Currency]
type = "string"

[defs.Money]
type = "object"
[defs.Money.properties.currency]
"$ref" = "#/$defs/Currency"
```

A function schema, or a def in another file, uses a def in one of three forms;
push inlines the def's compiled form:

```toml
[function.inputSchema.properties.price]
"$ref" = "schemas:common#/$defs/Money"   # explicit
[function.inputSchema.properties.total]
ref = "schemas.common.Money"             # long
[function.inputSchema.properties.currency]
ref = "Currency"                         # short: <Name> or <file>.<Name>
```

- A bare name must be declared by exactly one file; the `<file>` of
  `<file>.<Name>` must not also be a function, prompt or db3-type key.
  Otherwise push refuses the ref and lists every long form.
- Beside `ref`, only `description`, `required` (the array) and `nullable` are
  allowed; each replaces the def's own. `pick` or `omit` is allowed too when
  the def is a db3 model ref (below).
- A db3 field can `ref` a def that is a plain string enum; push expands it to
  the def's `enum` (databases guide, **Shared enums**).
- `config push` stores each changed file as a new version, dependencies
  first, then the functions; `--only schema/<file>` pushes one file;
  `config pull` writes files back byte for byte;
  `primitive schemas list` and `primitive schemas get <file>` read them.
  `config push --only function/<key>` pushes the `schemas/` files the
  selection's refs reach first.
- Each pushed version records the defs it inlined, with an `h1:` hash of each.
  A function keeps the def it was pushed with until pushed again; `config diff`
  shows `pinned to schemas/<file>.toml#<Name> (older|removed|deleted)`.
- Delete a file by removing it and running `config push --prune`, which
  stores a tombstone version; functions already pushed keep their snapshot,
  and a new push that refs the file is refused.

A def can be a field table: one whose root carries `fields`, `item`, `open`,
`min`, `max`, `min_length`, `max_length`, `min_items`, `max_items` or a string
`items` (`[defs.Money.fields.amount]`).

Watch out when writing `schemas/` files:

- File names are lowercase letters, digits, `_` and `-`.
- Push refuses a def that mixes field-table and JSON-Schema keys (`fields`
  beside `properties`, `min` beside `minimum`, or `$ref`, `$defs`, `oneOf`,
  `anyOf`, `const`), naming both. Annotations (`title`, `description`,
  `examples`, `deprecated`, `format`, `default`, `$comment`, `readOnly`,
  `writeOnly`) may sit beside field-table keys; any other key in such a def is
  checked as a field table and refused with its correction.
- A def may not declare its own `$defs`; put shared shapes in the file's
  `[defs]`.
- Refused-at-push keywords are refused inside a def too.
- Push takes up to 256 defs per file and 1,024 KiB per file.
- Push refuses a ref it cannot resolve (a missing file or def, a deleted file,
  a ref below a def, the reserved `platform` prefix), naming it.
- Two files that use each other's defs cannot both be pushed; push names the
  chain. Move the shared def into one file or a third.
- A schema's record of inlined defs may take at most 160 KiB of provenance;
  push refuses more, naming the chain.

#### db3 models in schemas

A schema uses a model of a db3 type by name; push inlines one of two
projections:

```toml
[function.inputSchema.properties.task]
ref = "workspace.tasks"            # declared: the model's fields
[function.outputSchema.properties.task]
ref = "workspace.tasks"            # row: a stored record, with its id
```

| Projection | Shape |
| --- | --- |
| `declared` | The declared fields only (closed); storage keys `indexed`, `unique`, `auto_assign`, `auto_stamp`, `dims`, `element` are left out of the declared shape; auto-assigned, stamped and defaulted fields are optional |
| `row` | The declared fields plus `id` and the type's timestamps and auto-populated fields (open); auto-assigned and stamped fields are required, and so is a scalar field with a literal default (every read fills it); a string-set or generator default stays optional, so a record read with `ctx.db3` can be returned as is, and a hand-built row that omits a defaulted field fails `FUNCTION_OUTPUT_INVALID` |

- An `outputSchema` gets the `row`; every other schema gets the `declared`
  shape. `#row` or `#declared` chooses: `ref = "workspace.tasks#declared"`.
- Long form `db3.<type>.<model>`; explicit form
  `"$ref" = "db3:<type>#/$defs/<model>"`, with `/row` or `/declared` to choose.
  A db3 ref in a `schemas/` def must name its projection.
- Fields map as the generated db3 types render them (`string`/`id`/`date` →
  string, `stringset` → array of strings, `vector` → base64 string; `enum`,
  `max_length`, `max_count` and `default` carry over).
- Validation messages end `(validated against the row projection of db3 <type>.<model>)`,
  and the generated hover on the field names the projection.

`pick` or `omit` beside the ref keeps some of the model's fields, each with
the model's type; declare a subset used by several functions once as a
`schemas/` def and ref it by name:

```toml
[function.outputSchema.properties.post]
ref = "shop.posts"
pick = ["id", "title"]               # these fields only; closed

# schemas/catalog.toml — used as ref = "PostSummary", typed Schemas.PostSummary
[defs.PostSummary]
ref = "shop.posts#row"
omit = ["body"]                      # every other field; a row stays open
```

- `pick` closes the object; `omit` keeps the projection's openness (`row`
  open, `declared` closed). Fields come from the chosen projection, so
  `pick = ["id"]` on a `declared` ref needs a declared `id`.
- A ref to a subset def can take `pick` or `omit` again. The field-table
  spelling takes `pick` or `omit` beside `ref` too.
- `config push` pushes a db3 type before the `schemas/` files, functions and
  prompts that use it. `config diff` shows
  `pinned to db3-types/<type>.toml#<model>/<projection> (older|removed|deleted)`.

Watch out when using db3 models:

- Push refuses a ref to a type the app does not have, naming
  `db3-types/<type>.toml`; push the type first or in the same push.
- `config push --only` compiles a ref to an unselected type against the
  server's copy; select the type when the change depends on it.
- Push and `functions codegen` refuse a `pick`/`omit` name the projection lacks,
  listing its fields; when a model drops a picked field, the next push of the
  function is refused until the list is updated.
- `pick`/`omit` beside `"$ref"` are kept as annotations and select nothing;
  beside a `fn.`/`prompt.` ref or a def that is not a db3 model, push refuses them.

## Task runs

Start background work with `functions.start` and read its status or wait for
completion:

```typescript
  const run = await client.functions.start("order-sync", {
    input: { orderId },
    runKey: `order-${orderId}`, // a repeat replays the existing run (existing: true)
  });

  // Poll once…
  const now = await client.functions.getStatus(run.runId);
  console.log(now.status);

  // …or wait for a terminal state.
  const settled = await client.functions.waitFor<{ confirmedAt: number }>(run.runId, {
    timeoutMs: 60_000, // throws FUNCTION_WAIT_TIMEOUT past it
  });
  // A failed run RESOLVES — branch on the status, don't catch. `failure.code`
  // is the platform's code or your own `fail` code, and `failure.message` is
  // the reason.
  if (settled.status === "failed") {
    console.error("order-sync failed:", settled.failure?.code, settled.failure?.message);
  } else {
    console.log(settled.status, settled.output?.confirmedAt);
  }

  await client.functions.terminate({ functionKey: "order-sync", runKey: run.runKey });
```

### Starting and polling a run

Use `ctx.functions.start(key, input, { runKey })` to start a child task from
function code. A repeated key returns the existing run, including a failed
one. Retry failed work with a new key.

Child tasks inherit the original caller and usually the parent’s context id.
Starting a child is not itself an authorization decision — the parent's own
`authorize` was the gate, and its code chose the callee. A child's own
`authorize` runs all the same, at every level of the chain — naming the door
with `allowCallers({ functions: [parentKey] })` — see
[Doors at a glance](AGENT_GUIDE_TO_PRIMITIVE_ACCESS_CONTROL.md#doors-at-a-glance).

Use `assertRuntime("task")` for handlers that require background execution.
In request mode, `step.do` executes inline, sleeps must fit the request budget,
and `step.waitForEvent` is unavailable.

Check `status` before reading a result. Failed runs resolve with
`status: "failed"`; inspect `failure.code` and `failure.message`.

Do not build a staleness timeout around a run. One that shows no progress for
30 minutes is ended with `FUNCTION_STALLED`. The 30 minutes start once the open
step's own `timeout` and next retry delay have passed; sleeps, event waits and
retry delays never count.

### Finding a user's runs

List the signed-in user's task runs with `functions.listRuns`, and one run's
recorded steps, oldest first, with `functions.listRunSteps`:

```typescript
  // Every run this user started against the database, a page at a time.
  const page = await client.functions.listRuns({ contextDocId: db3Id, limit: 20 });
  for (const run of page.items) {
    console.log(run.functionKey, run.runId, run.status, run.startedAt);
  }
  if (page.nextCursor) {
    // Same filters, plus the cursor, for the next page.
    await client.functions.listRuns({ contextDocId: db3Id, cursor: page.nextCursor });
  }

  // One function's runs that are still in flight.
  const running = await client.functions.listRuns({
    functionKey: "order-sync",
    status: "running",
  });

  // What a run has done so far, oldest step first.
  if (running.items.length > 0) {
    const steps = await client.functions.listRunSteps(running.items[0].runId);
    for (const step of steps.items) console.log(step.stepId, step.status);
  }
```

| Option | Use |
| --- | --- |
| `contextDocId` | Runs keyed under this context id (a database id, say). |
| `functionKey` | One function's runs; matched exactly. |
| `status` | `queued`, `running`, `completed`, `failed`, `terminated` or `missing`. |
| `limit` | Page size: 50 by default, 200 at most. |
| `cursor` | The previous page's `nextCursor`, sent with the same filters. |
| `forward` | `true` reverses the order. |

The list holds only the caller's own runs, never trigger-started ones. It is in
storage order, not start order: most recently updated first, or, with
`contextDocId`, by status and then newest first. Sort by `startedAt` for start
order. Over REST, `GET functions/runs` answers `400` for an unknown query
parameter, `GET functions/runs/{runId}/status` reads one run, and
`GET|POST functions/{functionKey}/instances/{runKey}/status|terminate` read and
stop a run by its run key.

### Walking every user

`ctx.users.forEachBatch({ function, key, filter?, sort?, input?, batchSize?, concurrency?, snapshot? })` hands every user a filter matches to a batch function, a batch at a time — no hand-rolled paging loop. `key` scopes the walk to this app and batch function: a repeat call with the same `function`/`key` finds the existing walk (`existing: true`) instead of starting a second. `filter`/`sort` take the same grammar as [`ctx.users.query`](#querying-users); `sort` needs `snapshot: true`. `batchSize` (≤100, default 100) and `concurrency` (≤16, default 4) bound each batch and how many run at once, each over a disjoint partition of the matches. `snapshot` captures every matching id before the first batch, so membership is fixed as of that capture; without it the walk reads live and its match count is provisional until enumeration ends.

Each batch runs the named function under `ctx.trigger.kind === "users-batch"` with `ctx.trigger.userIds` (at most `batchSize` ids, the same on every attempt) and `ctx.trigger.input` (the walk's `input`, or `null`); the function's own input is `{}` — write `input: []` — and `ctx.user` is `null`. After `assertTrigger(ctx, "users-batch")` both read with no cast. Admit it with `authorize: allowCallers({ usersBatch: true })` (or a list of function keys, to admit only that function's own `forEachBatch` starts and refuse admin-started walks) — see [Doors at a glance](AGENT_GUIDE_TO_PRIMITIVE_ACCESS_CONTROL.md#doors-at-a-glance). A batch can run twice (a retried attempt, a platform restart): make it idempotent. A failed batch retries alone, same number and ids, 3 attempts, 5 s doubling, before the walk gives up on it. `ctx.trigger.walkRunId`/`batch`/`attempt`/`startedByFunctionKey` identify the attempt.

The walk's own run — not a batch's — fails with one of: `USER_WALK_DENIED` (the door refused it), `USER_WALK_INPUT_REFUSED` (the batch function's `inputSchema` refused the input `{}`), `USER_WALK_FUNCTION_UNAVAILABLE` (disabled, archived, missing, or no pushed version), `USER_WALK_BATCHES_FAILED` (a batch exhausted its retries), `USER_WALK_ORPHANED` (its coordinator held no state), or `USER_INDEX_SHARD_UNAVAILABLE` (a shard it reads was unreachable). The first three fail it before any batch runs.

A start on an app with no user index is refused before any of this: `forEachBatch` itself throws `409 USER_INDEX_NOT_READY`, and no run is created. Build the index with `primitive users index rebuild`, which needs an `admin` step-up (see [Admin access](AGENT_GUIDE_TO_PRIMITIVE_CONFIGURATION.md#admin-access-scopes-step-ups-and-ci-sessions)).

Read progress (`status.walk`: phase, match count, batches done/failed/in-flight/retrying/remaining; a failed or terminated walk also answers `status.failure` with its `kind`, `code` and `message`) and stop it (`terminate`: no new batch starts, in-flight ones finish) through `primitive users walk status|terminate <run-id>` or the admin API's `apps/{appId}/users/walks/{runId}` routes — there is no way to poll or stop a walk from inside a function. Batch starts never count against the batch function's own `ratePerMinute`.

### Step discipline

The engine re-executes your handler from the top on every resume and replays
each completed `step.do` from its **stored result** instead of running it again.
Two rules follow, and both matter:

- **Put every side effect inside `step.do`.** A charge, an email, a write made
  outside a step runs again on every resume. Completed step results are reused on resume. Interrupted or retried steps
  may run again, so make their side effects idempotent.
- **Do not branch on anything nondeterministic between steps.** `Date.now()`,
  `Math.random()` or a fresh read at the top level can take a different path
  after a resume, and the engine then looks for steps that are not there. Read
  such values inside a step, so the value is stored with it.

### Reporting back

Choose how the task exposes its result:

- **Return output.** Read it with `getStatus`, `waitFor`, or
  `primitive functions runs wait`. Results remain on the run for 45 days.
- **Save state.** Write records inside a step for results the
  app should retain. Return what the step wrote — `{ wrote: true, recordId }`
  or `{ wrote: false, reason }` — so the run's output states the outcome
  without a second lookup.
- **Send a live message.** Use `ctx.users.send` for connected clients. Pair it
  with saved state when offline clients need the result later.

Task completion does not automatically send a WebSocket message, and there is
no feature that pushes a run's settlement to the client — the three options
above are it.

- **For "the task's write landed":** don't poll run status for this. A client
  subscribed to the database the task writes receives the write as a live
  update, same as any other write to a
  [synced database](AGENT_GUIDE_TO_PRIMITIVE_DATABASES.md#synced-databases-on-a-device).
- **For "the run finished":** call `ctx.users.send(ctx.user.userId, …)` as the
  run's last step, after the work it reports on has committed — a connected
  starter gets it immediately. It never fires for a platform failure
  (`ENGINE_*`, `FUNCTION_STALLED`, a reset that exhausts retries), so keep
  `waitFor` as the fallback that still answers when the send doesn't happen.

### Run error codes

A failed run carries a **code** beside its message in `failure.code`; branch on
it rather than matching prose. For an outcome your own code expects, call
`fail(code, message)` — the run reads your code as an invoke does — or return a
typed result such as `{ ok: false, code, message }` and read it from `output`.
Throwing is for what the handler did not expect: an uncaught throw settles the
run `FUNCTION_THREW`. Inside `step.do`, throw only when the
failure should spend one of the step's retries; a returned failure result is
never retried.

For a terminal `ENGINE_*` failure, start a new run with a new `runKey` if the
work should be retried. Keep side effects idempotent because the failed run
may have completed some work. Report repeated platform failures.

| Code | What happened | What to do |
| --- | --- | --- |
| `FUNCTION_THREW` | Your handler threw, or called `fail` with a value that is not a code. | Read `failure.message` and the run's logs (`primitive functions logs <function-id> --run <run-id>`). |
| `FUNCTION_NO_HANDLER` | The entry file exported no callable default. | Export a default function from the file `entry` names. |
| `FUNCTION_TIMEOUT` | The invocation did not finish inside its budget; `failure.kind` is `timeout`. | Shorten the work, or run it as a task (`functions start`) where the budget is per slice. |
| `FUNCTION_INPUT_INVALID` | The input did not match the declared `inputSchema`. | Fix the caller's input, or the schema. |
| `FUNCTION_OUTPUT_INVALID` | The output did not match `outputSchema` — on an invoke, a webhook delivery's run or a task run. | Fix the returned value, or the schema. The message names the failing paths. |
| `OUTPUT_NOT_SERIALIZABLE` | The returned value is not JSON. | Return plain data — no functions, no cycles, no `undefined` where a value is required. |
| `OUTPUT_TOO_LARGE` | The output exceeds the 1 MiB platform ceiling. | Page the result, or write it to a database and return a handle. |
| `FUNCTION_DELETED` | The function was hard-deleted while the run was starting. | Nothing to retry: the stored bundle the run pinned is gone. |
| `FUNCTION_RUNTIME_REFUSED` | The code refused the runtime it was handed (`assertRuntime`), or a request invocation's `step` was asked for a wait its budget cannot cover. | Call it the other way — `invoke` for a request, `start` for a task. |
| `FUNCTION_STALLED` | The run showed no progress for 30 minutes past its open step's own `timeout` and retry delay, so the platform ended it. The message names the step. | Give the step's awaits a timeout of their own, or split the step. A step that needs longer sets its own `timeout` in `step.do`. Start a new run with a new `runKey` if the work still needs doing. |
| `ENGINE_ISOLATE_EVICTED` | The execution environment was reset. | Retry with a new run key and idempotent steps. |
| `ENGINE_CODE_UPDATED` | A platform update interrupted execution and retries were exhausted. | Retry with a new run key and idempotent steps. |
| `ENGINE_STORAGE_ERROR` | Storage failed under the run. When a database your step called failed, that step fails and retries under its own `retries`. When the task runtime's own storage failed, the run stays `running` and resumes, as in [What resets a running task](#what-resets-a-running-task): a step whose body never ran wrote nothing and is safe to retry; a body that ran may have written before the reset. | Keep step bodies idempotent. If the run ends `failed`, retry with a new run key. |
| `ENGINE_INTERNAL_ERROR` | The task runtime reported an internal error. | Retry with a new run key and idempotent steps. |
| `ENGINE_SLICE_DEADLINE` | A platform call was refused because the slice's token deadline had passed. | The slice outlived its token. Look for a step that runs longer than the slice ceiling and split it. |
| `ENGINE_INSTANCE_LOST` | The engine no longer reports the instance, and nothing recorded how the run ended. | `primitive functions logs <function-id> --run <run-id>` shows what the platform did record. Start a new run with a new `runKey` if the work still needs doing. |
| `ENGINE_START_FAILED` | The task runtime could not begin the run, so no step ran. The start answered `500` `INSTANCE_CREATE_FAILED`. | Start the run again with a new `runKey`. |

An engine failure's `failure.message` is the **engine's own text**, not a
code-leading sentence: for these the code is only in `failure.code`.

An attempt whose engine died before the platform could write its
invocation record leaves no record at all — the writer died with it. For such
an attempt the run row's code is the whole statement; there is nothing in
`functions logs` to read.

### Locks

Take a named lock with `ctx.locks.withLock(key, { ttlMs, timeoutMs, owner? }, fn)`, or `ctx.locks.acquire` and `ctx.locks.release`. The calls, `LOCK_TIMEOUT`, the owner rule and lease sizing are in the [Locks guide](AGENT_GUIDE_TO_PRIMITIVE_LOCKS.md#locking-in-a-function). What a wait costs depends on the runtime:

- **Cost.** Each attempt asks the platform to wait server-side for up to 30 seconds and answers the moment the key frees: no CPU, one platform call and one acquire attempt per half-minute of waiting. `timeoutMs` is capped at 1 hour (a `TypeError` above it); for longer coordination put a `step.sleep` between `acquire` calls. `ttlMs`, `timeoutMs` and the key are validated at the call (`TypeError` naming the option).
- **Task runtime:** each attempt is a step, so the wait survives a reset or a deploy and the slice clock is refreshed at every attempt. It does not hibernate: the engine suspends nothing shorter than five minutes.
- **Request runtime:** the whole `timeoutMs` must fit the invocation's remaining budget, or the call fails `FUNCTION_RUNTIME_REFUSED` before any attempt. A webhook delivery has 5 seconds in all; hand a longer wait to a task with `ctx.functions.start`.

Under the task runtime make the one-shot `ctx.api.locks` calls **live, outside `step.do`** — a memoized acquire hands a resumed slice the handle a previous slice was given, and that handle no longer works. `ctx.locks` does this itself.

### What resets a running task

A running task keeps the function version it started with. Pushing or
activating another version does not change that run.

The platform can interrupt a task during maintenance, a runtime reset or a
failure of the task runtime's storage. It resumes the handler from the
beginning, reusing completed step results. The interrupted step runs again as
its next attempt, charged to its `retries`; with no attempt left it rejects on
the resumed run, and your `catch` runs as it does for any failed step.

Until the run resumes, the interrupted step rejects with the reset's message
(`ENGINE_STORAGE_ERROR` for a storage failure), and every later `step.do`
rejects at once without running its body. So a failure step in a `catch`
writes nothing on that pass; it runs, and can write, when the resumed run
reaches it.

Make step bodies idempotent, and return values from steps instead of assigning
them to outer variables. Cleanup in a `catch` must also be safe to repeat:
an interruption does not necessarily mean the run has failed permanently.

Read the run’s final status to determine its outcome. Use `functions runs
steps` to see progress; `slice.resets`, `lastResetAt`, and `lastResetCause`
report interruptions.

### Budgets in a task run

A task executes in **slices**. After a pause, the handler resumes from the
beginning and reuses completed step results.

- A slice begins with 10 minutes of wall-clock time. The platform refreshes
  that budget at step boundaries so each step begins with at least 5 minutes.
  A sequence of steps can continue for up to 12 hours before a pause.
- If refresh is unavailable, the task pauses for a little over 5 minutes and
  resumes with a fresh slice.
- Each slice allows `subRequests` of up to 10 000 and 5 minutes of active CPU.
  These budgets do not refresh. The platform pauses at a step boundary after
  half the subrequest allowance is used; exceeding CPU fails the run.
- Keep individual steps within their budgets. A single long operation outside
  `step.do` receives no wall-clock refresh.

Use steps to divide work and `step.sleep` when the task needs to wait. For
CPU-heavy work, a sleep longer than five minutes starts a fresh slice after
hibernation. Output limits and `outputSchema` apply to the final result.

The run status includes a `slice` block with timing, refresh counts and
progress: `lastProgressAt` is when the run last did something, such as
starting or finishing a step; `openStep` and `openStepStartedAt` name the step
it is inside (`charge#0` is the first `step.do("charge", …)`); `parkedAt` is
set while it waits. `functions runs` shows `REFRESHES` and `LAST PROGRESS`.

### A function an agent uses

Archive, hard delete (including `config push --prune`) and a schema change an
agent cannot take are refused with `409 FUNCTION_USED_BY_AGENT` while a
non-archived agent names the function; `details.agents` lists each agent and
its uses. Change the agent in the same push (push applies it first), or retire
it. If the changed agent also names a function the push creates, run
`primitive config push --only function/<new-function-key>` first, then the push.

### Deleting a function with live runs

Hard deletion is refused while runs are active. Archive to stop new work while
existing runs finish. Wait for or terminate those runs before pruning.

## Execution identity

A function can access all data in its app. The caller’s identity provides
attribution; it does not limit the function’s authority. Filter records and
validate resource access in your code when the result must be caller-scoped.

### Checking a user's access

A database id in the input is a claim, not a permission: `ctx.db3` reaches
every database in the app (both reject `DB3_NOT_FOUND`, 404, for an id naming
none, or one that was deleted). Gate in `authorize` with the caller's effective
level, `auth.db3(id, type).permissions()` → `"reader" | "read-write" | "owner" | null`:

```ts
authorize: async (input: { db3Id: string }, auth) => {
  if (!auth.user) return deny("FORBIDDEN");
  const level = await auth.db3(input.db3Id, "project").permissions();
  return level === "read-write" || level === "owner" ? allow() : deny("FORBIDDEN");
},
```

`auth.db3(id, type).publicAccess()` → `"reader" | null`: `"reader"` while the database is public and
`signedOutAccess` is on, the same for every caller (signed out included); one read. The helpers
`requireDb3Level` and `requirePublicDb3` wrap both reads (see "Serving a database named by the caller").

For another user, or from the handler: `ctx.api.db3.validateAccess({ db3Id, body: { userId } })` →
`{ hasAccess, permission?, accessSource?, accessSourceId? }` (`accessSource`: `owner`, `grant`, `collection`, `group`, `link`, `app`, or `resource` when a platform resource such as an agent session holds the database and its members read it; `accessSourceId` is the collection's or group's id).
Omitting `body.userId` describes the function's own app authority, not the caller — always pass it.
Both resolve grants, groups, collections, link and app access exactly as the database enforces them; an app role
is not a content grant. A sync-off database answers no access for every member — gate those on
records your app keeps (a roster row read through `auth.db3(...).model(...)`).

### Which user a call is about

A call about one user takes `userId`. Omitted, it means the caller
(`ctx.user`). Only an absent `userId` means the caller: an empty, `null` or
non-string `userId` throws `SUBJECT_USER_INVALID` (400), so omit it rather than pass `""`. A run with no caller — cron, a webhook, `--as system`, or a task
started from one — must name the user, or the call throws
`FUNCTION_SUBJECT_REQUIRED` (400):

```ts
// A cron fire has no caller: name the member.
const page = await ctx.api.collections.list({ userId: member.userId });
```

| Calls | `userId` |
| --- | --- |
| `collections.list`; `db3.aliases.set` (in `body`), `resolve`, `delete`; `ctx.agents.*` | Optional; defaults to the caller |
| `collections.listForUser`, `groups.listUserMemberships`, `db3.listHeldByUser`, `db3.listSharedWithUser`, `ctx.usage.forUser` | Required |
| App-wide reads (`groups.list`, `users.list`) | None |
| Calls that hand something to a user (`users.setProfile`, `ctx.channels.authorize`) | Names the recipient; not restricted below |

Naming a user other than the caller, with an optional or a required `userId`. No app user has app authority, so a member's stored role is never read here, whatever it is:

| Run | `userId` omitted | Another member |
| --- | --- | --- |
| No caller | `FUNCTION_SUBJECT_REQUIRED` | Allowed |
| Invoked by a member | The caller | `SUBJECT_USER_FORBIDDEN` (403) |
| Invoked by a member, function declares `users:readAny` / `users:actAsAny` | The caller | Allowed on reads / on calls acting as them |
| A tool, context or history run, and anything it starts | The initiator | `SUBJECT_USER_FORBIDDEN` (403) |
| A signed-out caller's run | `FUNCTION_SUBJECT_REQUIRED` | Allowed on reads with `users:readAny`; otherwise `SUBJECT_USER_FORBIDDEN` (403) |

A task keeps the capabilities, subject grants included, of the config version it
started on; a new version's grants apply only to new runs — see [Versions and rollback](#versions-and-rollback).
A named user who is not a member throws `SUBJECT_USER_NOT_FOUND` (404)
on the optional-`userId` calls and on `ctx.usage.forUser`. Of the other
required-`userId` reads, `groups.listUserMemberships` answers an empty list and
the rest a plain 404 with no code.

Gotchas:

- **A subject grant reaches any member the code names.** A function holding
  `users:readAny` or `users:actAsAny` lets every member who may invoke it name
  anyone; take the user id from your own data, not from input.
- **Writes toward a named user are not restricted.** `users.setProfile` and
  `ctx.channels.authorize` accept any member, so a
  tool that passes a model-supplied user id to them changes that user's data.
  Check the id before passing it.
- **`ctx.channels.authorize` keeps its own code.** With no caller and no
  `userId` it throws `FUNCTION_CHANNEL_GRANTEE_REQUIRED`.

## Reading and writing user properties

`ctx.users.get(userId)`, `getBy(name, value)`, `setProperties(userId, patch, options?)`, and `addToSet`/`removeFromSet` read and write a member's [declared properties](AGENT_GUIDE_TO_PRIMITIVE_USER_PROPERTIES.md#read-and-write-from-a-function) — the merge-patch semantics, the `condition` filter grammar and the full `errorCode` table live there:

```ts
await ctx.users.setProperties(userId, { plan: "pro" }, { condition: { "properties.plan": "free" } });
```

`ctx.users.list(options?)`/`iterate(options?)` page the roster directly (`limit` ≤100, `cursor`; `iterate` is `list` as an `AsyncIterable`, for a request function or a single-slice loop only — a durable loop still takes its own pages inside `step.do` with an explicit cursor). Both take no filter and are deprecated: use `ctx.users.query` to filter/sort/page up to 1,000, and [`ctx.users.forEachBatch`](#walking-every-user) to run a function over every match instead of paging by hand.

`ctx.invitations.getBy(name, value)` finds a pending invitation by a unique value its `initialProperties` will give the invitee — see [Invitations](AGENT_GUIDE_TO_PRIMITIVE_USER_PROPERTIES.md#invitations).

### Querying users

Same filter grammar as [a records query](AGENT_GUIDE_TO_PRIMITIVE_DATABASES.md#querying), over base fields (`userId`, `email`, `name`, `avatarUrl`, `role`, `status`, `addedAt`, `testUser`) and `properties.<name>`, read from an index that trails a write by seconds — not the live record (see [The Consistency Contract](AGENT_GUIDE_TO_PRIMITIVE_USER_PROPERTIES.md#consistency-contract)):

```ts
const page = await ctx.users.query({ filter: { role: "member", "properties.plan": "pro" }, sort: { addedAt: -1 }, limit: 50 });
const { count } = await ctx.users.count({ filter: { "properties.plan": "pro" } });
const { result } = await ctx.users.aggregate({ operations: [{ type: "count" }], groupBy: ["properties.plan"] });
```

`include` is refused. Up to 1,000 per page. `meta.scans` names any filter/sort field the index served by scanning rather than indexing (undeclared, or not `indexed`).

## `ctx.api` — the platform from inside a function

Use typed `ctx.api` methods for app services. Methods take an options object
with path/query parameters and `body` where needed. Use `ctx.prompts.run` and
`ctx.integrations.call` for prompt and external-service calls.

Each method's `body` and answer are typed from the platform's API spec.
`config push` refuses a function that sends a body key or reads an answer field
the spec does not declare; `primitive config push --no-typecheck` ships it
unchecked.

Direct internet `fetch` calls are denied. Missing capabilities return
`FUNCTION_INTEGRATION_GRANT_MISSING`, `FUNCTION_SECRET_GRANT_MISSING`, or
`FUNCTION_HIGH_BLAST_GRANT_MISSING`.

A refused call rejects with a `PrimitivePlatformError` (`status`, `errorCode`,
`details`). A share past a sharing limit is a `ShareLimitError` with
`errorCode: "SHARE_LIMIT"` and `details: { limit, max, count }` — see the
[Databases guide](AGENT_GUIDE_TO_PRIMITIVE_DATABASES.md#sharing-limits).

A single `$in` or `$nin` list is limited to 1 000 values
(`QUERY_IN_LIST_TOO_LARGE`). How to split a longer list depends on the
operator — see the [Databases guide](AGENT_GUIDE_TO_PRIMITIVE_DATABASES.md#limits).

## Capabilities

`capabilities` is an array of exact strings. No wildcards, no case folding; a repeated string is the same string. Only five kinds exist:

| Kind | Strings | Unlocks |
|---|---|---|
| Integration | `integration:<key>` | `ctx.integrations.call(key, …)` — checked at push against an active integration |
| Secret | `secret:<NAME>` | `ctx.secret(NAME)` — grammar-checked at push; the value is provisioned per environment |
| High-blast | `users:setRole`, `blobBuckets:createBucket`, `blobBuckets:deleteBucket`, `db3:setSync`, `db3:transfer`, `db3:setOwnerRow`, `db3:setAppAccess`, `db3:setPublicAccess` | The operation of the same name on `ctx.api`, which is otherwise refused `FUNCTION_HIGH_BLAST_GRANT_MISSING` |
| Naming other members | `users:readAny`, `users:actAsAny` | In a run a plain member invoked, naming another member: `users:readAny` on the user-subject reads (memberships, a member's collections, their db3s (owned and shared), agent sessions, user aliases, holdings, usage); `users:actAsAny` on calls that act as them (`ctx.agents` session calls other than `listSessions`, `ctx.db3` `asUser`, setting or deleting their aliases). Never in an agent-driven run, never for `custodian: "app"`; a nested start uses its own version's grants |
| Action links | `tokens:sign` | `ctx.actionTokens.sign`, which is otherwise refused `FUNCTION_TOKENS_GRANT_MISSING` |

**Nothing else is declared.** Database records, prompts, config vars, channels, sends, email and analytics writes are admitted with no declaration, because the code acts as the system.

Push checks capability syntax and integration existence. Secret values are
provisioned separately; an unset value returns `FUNCTION_SECRET_NOT_FOUND`.

The platform reads capabilities from the TOML file you review in a pull request, so what a reviewer sees and what the platform enforces are one statement.

### What a function touches is documented, not declared

`functions get` shows the version’s manifest of used models, queries, and
services. It supports review and does not control access.

## Calling an integration

Declare `integration:<key>` in capabilities, then call
`ctx.integrations.call(key, { method, path, query, body })`. The integration
supplies credentials and restricts the destination, methods, and paths.

Check the response’s `errorCode` before using `body`. Calls are bounded by the
function’s remaining time. Each call is logged with its run and, inside
`step.do`, its step (`primitive integrations logs <integration-id> --run <run-id> --step <name>`).
See [Integrations](AGENT_GUIDE_TO_PRIMITIVE_INTEGRATIONS.md) for configuration
and examples.

## Running a prompt

Call `ctx.prompts.run(key, { variables })`; no capability is needed. Check
`success` before reading `output` or `parsed`. Declare `[prompt.outputSchema]`
for validated, typed `parsed` results. See
[Prompts](AGENT_GUIDE_TO_PRIMITIVE_PROMPTS.md#typed-output).

## Secrets and config vars

Use `ctx.secret("KEY")` with `secret:KEY` in capabilities. Use
`ctx.configVar("KEY")` for non-secret settings without a capability.

Secrets refresh through a short cache, usually within about a minute. A
running function version caches each config var it reads and keeps that
value until a new version is pushed (any change to its code or TOML) or its
running instance is recycled on its own — there's no fixed expiry, so one
test invocation after changing a var is not proof every invocation sees the
change. Never log credentials. See [App Secrets](AGENT_GUIDE_TO_PRIMITIVE_APP_SECRETS.md).

## Sending to a connected client

`ctx.users.send` and `ctx.connections.send` push a message to a client that is connected **right now**; no capability is declared. The recipient receives a `direct.message` frame carrying the payload verbatim plus the sending function's key.

```ts
const result = await ctx.users.send(input.userId, { kind: "order-ready", orderId: "o-1" });
return { delivered: result.connections, truncated: result.truncated };
```

- **Presence is not guaranteed and there is no durable record.** A user with no connected client answers `{ connections: 0, truncated: false }` — a success. A client that was offline never receives the frame later; write a record the client reads when the message must survive being missed.
- **One socket, one frame.** A client with several databases open is one connection, delivered once.
- **Fan-out is bounded** at 64 unique connections per user, and the lookup behind it is bounded too; past either, the send delivers what it found and answers `truncated: true` — "there may be more", not an error.
- **Payloads are capped at 64 KiB** serialized (`FUNCTION_SEND_PAYLOAD_TOO_LARGE`; nothing delivered).
- `ctx.connections.send(connectionId, payload)` addresses one connection. An id from another app answers exactly as an id that never existed (`FUNCTION_SEND_TARGET_NOT_FOUND`). A browser tab keeps its connection id across reloads, and each tab has its own.

Read `client.getConnectionId()` after `initializeClient` resolves: until the tab's id is settled it is empty.

On the client, listen for the `directMessage` event:

```typescript
  client.on("directMessage", (event) => {
    // event.payload is what the function passed; event.functionKey is who sent it
    console.log(event.functionKey, event.payload, event.sentAt);
  });
```


## Channels

Authorize a user with `ctx.channels.authorize(channel)` and return its `grant`
and `expiresAt`. The caller subscribes using that grant:

```typescript
  // 1. Ask the authorizing function for a grant; it names this caller and one channel.
  const result = await client.functions.invoke<{ grant: string; expiresAt: number }>(
    "order-room",
    { input: { orderId } }
  );
  if (result.status !== "completed" || !result.output) return;

  // 2. Present the grant on the socket the client already has.
  const subscription = await client.subscribeToChannel(
    `orders:${orderId}`,
    result.output.grant
  );

  client.on("channelMessage", (event) => {
    // event.channel, event.payload, event.functionKey, event.sentAt
    console.log(event.channel, event.payload);
  });

  // A grant that expired while the socket was down is refused on reconnect with
  // nothing waiting on it — invoke the function again and re-subscribe.
  client.on("channelSubscribeFailed", (event) => {
    console.warn("renew", event.channel, event.message);
  });

  // Later: leave. Idempotent — the same as client.unsubscribeFromChannel(channel).
  subscription.unsubscribe();
```

Publish with `ctx.channels.publish(channel, payload)`. Any function in the app
can publish; no capability is required.

- Grants belong to a specific user. Triggered functions must pass `{ userId }`
  because they have no caller.
- A grant expires after 300 seconds by default, up to 900. Renew by invoking
  the authorizing function and subscribing with the new grant before expiry.
- Expiry stops delivery even on an open connection. On reconnect, handle
  `channelSubscribeFailed` by obtaining a fresh grant.
- Channel names contain letters, digits, `_`, and `-`, separated by `:`;
  the maximum length is 200 characters.
- Publish returns `{ connections, truncated }`, with a limit of 500 recipient
  connections. Zero recipients is a successful send.

Check the caller’s access to the resource before authorizing its channel.

## Inviting someone with no account

`ctx.api.invitations` creates an app invitation with no grant attached; the
invitee passes an invite-only app's gate and becomes a member at sign-up.
Branch on `ctx.api.users.lookup` (`{ exists, user? }` for a member of THIS
app), then deliver the returned `inviteToken` yourself:

```ts
const found = await ctx.api.users.lookup({ email });
if (!found.exists) {
  const inv = await ctx.api.invitations.create({ body: { email } });
  const url = `https://myapp.example/invite/accept?inviteToken=${inv.inviteToken}`;
  await ctx.api.email.send({ body: { to: email, subject: "You're invited", htmlBody: `<a href="${url}">Join</a>` } });
}
```

- `get({ invitationId })` (with `inviteToken` and `status`), `list({ limit, cursor })` and `delete({ invitationId })` reach every invitation in the app; member invitation settings and quotas do not apply.
- `role` is `"member"` only: `admin`/`owner` answers `403 FUNCTION_INVITE_MEMBER_ONLY`. `ctx.api.users.setRole` cannot promote anyone (app users have no app roles) — add the person to a group after sign-up instead. A function declaring the `users:setRole` capability gets `400 APP_ROLES_REMOVED`; one that doesn't is refused `403 FUNCTION_HIGH_BLAST_GRANT_MISSING` first. Either way, no role is granted.
- Duplicates answer `400 USER_ALREADY_MEMBER` or `400 INVITATION_PENDING` (`error.errorCode`). The email is stored lowercased; a case variant is a duplicate.
- `ctx.api.invitations.accept` is refused (`403 FUNCTION_ROUTE_NOT_ALLOWED`); the invitee accepts in the client.
- With no caller, `invitedBy` is `sys:<appId>` and `sendEmail: true` sends nothing.

## Sending email

No capability — a cron-fired function sending a digest is the point of it:

```ts
await ctx.api.email.send({
  body: {
    toUserId: input.userId,
    subject: "Your receipt",
    htmlBody: `<p>Thanks, ${input.name}.</p>`,
    textBody: `Thanks, ${input.name}.`,
    variables: { appName: "Acme" },
  },
});
```

- Template mode and inline mode are exclusive, as are `to` and `toUserId`; a `toUserId` must be a member of this app.
- `variables` fill each `{{name}}`: `htmlBody` HTML-escapes the value, `textBody` inserts it as written (a link arrives intact).
- The route, `POST /app/{appId}/api/emails/send`, is reachable **only from a function** (`403 FUNCTION_ROUTE_FUNCTION_ONLY` otherwise) — sending as the app is the function's declared authority, not a member role.
- The app has **one hourly email budget**; passing it answers `429 EMAIL_RATE_LIMITED`.

## Writing analytics for a user

`ctx.api.analytics.writeForUser({ body: { userId, action, feature, … } })` records an event attributed to a **subject** user rather than to whoever is running. Function-only route (`POST /app/{appId}/api/analytics/write-for-user`; `403 FUNCTION_ROUTE_FUNCTION_ONLY` otherwise). The subject must be a member of this app; `appId` and `userId` are reserved — a `context` object of your own cannot rewrite whose activity the event is. Fields and refusal codes: [Analytics — Writing Events from a Server Function](AGENT_GUIDE_TO_PRIMITIVE_ANALYTICS.md#writing-events-from-a-server-function).

## Reading a member's usage

`ctx.usage.forUser(userId, { since?, until? })` (beta) answers one member's usage in this app: `meters` (`meter`, `unit`, `quantity`, `bytes`, `points`, costliest first) over the window, and `storage` (bytes they own now per storage meter). No cost field. The window is UTC and half-open, ISO 8601 strings or `Date`s, default the 30 days before now; the raw operation is `ctx.api.usage.forUser({ userId, since, until })`.

```ts
const usage = await ctx.usage.forUser(member.userId, { since: new Date(Date.now() - 86_400_000) });
const tokens = usage.meters.find((line) => line.meter === "llm.tokens.in")?.quantity ?? 0;
```

- Naming follows [Which user a call is about](#which-user-a-call-is-about): another member needs a run with no caller, or a function declaring `users:readAny`; an agent-driven run reads only its initiator.
- `SUBJECT_USER_NOT_FOUND` (404) for anyone who is not a member of this app; `USAGE_WINDOW_INVALID` (400) for a bound that is not ISO 8601 or `since` not before `until`; `USAGE_WINDOW_TOO_OLD` (400) for `since` more than 90 days ago.

## Helpers: `pMap`, `ulid`, `stepPolicy`

```ts
import { pMap, ulid, stepPolicy } from "primitive-functions";

// Bounded concurrency. Results in input order; the first rejection wins and
// nothing new starts after it. An unbounded Promise.all over a page of rows
// spends the sandbox's whole subrequest budget in one line.
const results = await pMap(rows, (row) => handle(row), { concurrency: 4 });

// Mint ids INSIDE step.do in a task run (see Step discipline).
const id = await step.do("mint-id", async () => ulid());

// The platform's timeout/retry policy for the non-idempotent families:
// email, llm, gemini, database. `retries: 0` on email and the AI families is
// deliberate — a retried timeout would send twice or bill twice.
await step.do("send-receipt", stepPolicy.email, () =>
  ctx.api.email.send({ body: { to, subject, htmlBody } })
);
```

`stepPolicy.<family>` is `{ retries: { limit, delay, backoff }, timeout }` — a default you apply, never one the engine forces on your own `step.do` calls. `PMAP_DEFAULT_CONCURRENCY` (8) is the bound `pMap` applies when none is given.

`step.do`'s config parameter is a `StepConfig` — `{ retries?: { limit, delay, backoff? }, timeout? }`, the step configuration, which each `stepPolicy.<family>` is one of. The shape is closed: a key outside it, such as `retry` for `retries`, fails the `config push` typecheck rather than being carried along and ignored.

## Database records

`ctx.db3(db3Id, "<type>").model("<model>")` reads and writes one model of one database:

```ts
const orders = ctx.db3(input.db3Id, "orders").model("orders");
const open = await orders.query({ filter: { status: "open" }, sort: { createdAt: -1 }, limit: 50 });
await orders.patch(open.items[0].id, { data: { status: "picked" }, condition: { status: "open" } });
```

The handle's contract:

- **App authority.** Any database in the app, synced or sync-off, whoever holds it. No grant, no capability. Check the caller in `authorize` when the caller chose the database (see [Checking a user's access](#checking-a-user-s-access)).
- **Typed from `db3-types/`.** `config push` (or `primitive functions codegen`) types the `Db3` namespace of `functions/primitive.d.ts`; the type argument accepts only declared types, `.model()` only that type's models, and rows come back typed with `id: string` and the type's timestamps as required numbers on the models it stamps (writes leave them out). A write's `data` takes `null` on any field the model leaves optional (`patch(id, { data: { note: null } })`), with no cast: it stores `null` and does not remove the field; on a string set it empties the set. A required field refuses `null`. The type argument is compile-time only; the server enforces the database's actual type (`DB3_MODEL_NOT_DECLARED`).
- **Helpers over any model.** A helper that pages any model takes the handle as `Db3ModelHandle<T>` (exported by `primitive-functions`), and `T` follows the model passed: `async function readAllRows<T>(model: Db3ModelHandle<T>, filter: Record<string, unknown>): Promise<T[]>`, looping `model.query({ filter, cursor })` on `hasMore`. A helper generic over the model name is written with the types `primitive-functions` exports keyed by the database type: `Db3TypeModelName<"orders">` bounds `M`, `Db3TypeRow<"orders", M>` is a row, `Db3TypeFilter<"orders", M>` and `Db3TypeSort<"orders", M>` type a filter and sort the caller passes, `Db3TypeBatchOp<"orders", M>` is one `batch` write (any model's when `M` is left out), its `data` checked against the model its `model` names, and `Db3TypeBatchReadOp<"orders", M>` is one `batchRead` or `batch` read, its filter and sort checked likewise: `async function readAll<M extends Db3TypeModelName<"orders">>(ctx: FunctionContext, id: string, model: M, filter: Db3TypeFilter<"orders", M>): Promise<Array<Db3TypeRow<"orders", M>>>` loops `ctx.db3(id, "orders").model(model).query({ filter, sort: { id: 1 }, cursor })`, and a chunked writer takes `ops: Array<Db3TypeBatchOp<"orders">>` and calls `ctx.db3(id, "orders").batch(ops.slice(at, at + 100))`. At the call site the rows and the filter are the named model's. Gotcha: a literal filter or sort inside the helper is checked against every model `M` may be, so a field another candidate types differently is a mismatch (take the filter as a `Db3TypeFilter` parameter instead), and a literal `upsertOn` there is refused (pass a `string`). `Db3TypeBatchOp<"orders", M>` with `M` a type parameter is refused by the database handle's `batch` (`ctx.db3(id, "orders").batch(ops)`): build the op with a literal model name, take already-built ops as a parameter typed `Db3TypeBatchOp<"orders">` with no model parameter, or pass the `M`-typed ops to `.model(model).batch(ops)` instead.
- **Untyped and as a member.** `ctx.db3(id)` with no type opens a database created without one (`.model("<key>")` over untyped rows); `ctx.db3(id, type, { asUser: userId })` judges every call by that member's grant instead of the app's authority (a sync-off database refuses them; naming anyone but the caller needs `users:actAsAny`).
- **Verbs:** `get`, `query`, `count`, `aggregate`, `save`, `patch`, `delete`, `increment`, `batch`, `batchRead`, `deleteWhere`, `patchWhere`. `deleteWhere({ filter, limit?, cursor?, requestId? })` and `patchWhere({ filter, data, ... })` change up to 1,000 records matching a filter per call as one write, answering `{ changed, hasMore, nextCursor?, cutBy?, lsn }`; loop passing `nextCursor` back as `cursor` until `hasMore` is false ([Databases guide](AGENT_GUIDE_TO_PRIMITIVE_DATABASES.md#changing-every-record-that-matches-a-filter)). `ctx.db3(id, type).batch([...])` spans models, each op naming its `model`, and may carry reads among its writes; `batchRead([...])` answers several reads from one state of the database. To read or write several databases in one request, build each one's request with `batchRequest` / `batchReadRequest` (same arguments as `batch` / `batchRead`; nothing is sent) and pass up to 10, each on a different database, to `ctx.db3.parallel([...])`: one `{ status, ok, body }` per request, in order, typed by its handle ([Databases guide](AGENT_GUIDE_TO_PRIMITIVE_DATABASES.md#several-databases-in-one-call)). Each result of `batchRead`, and of a batch's `reads` (in op order, writes skipped), is typed by the read at its position: after `if (r.ok)` a `query` read's `items` are that model's rows, a `count` read has `count`, an `aggregate` read `result`. Read rows without a cast; a field the model doesn't declare, or a cast to an unrelated row type, fails the push typecheck.
- **Only some fields.** `query({ projection: { title: 1, status: 1 } })` answers rows of `id`, `type`, `title` and `status`, typed to them; `{ notes: 0 }` answers every field but `notes`. A field the model doesn't declare, a mix of `1` and `0`, or `id: 0` fails the push typecheck, and reading a field the projection left out does too. In a literal `batchRead`/`batch` list each `query` read takes its own `projection`, checked against its own model and narrowing its result; a `count`, `aggregate` or write op takes none. A projection whose keys aren't known at compile time (a `Db3Projection` variable, a list that isn't a literal) types rows with `id` and every other field optional. `auth.db3(id, type).model(m).query()` in `authorize` takes it too. Gotcha: a projected page can hold more records than a whole-record page (the 8 MiB page limit counts answered rows), so loop on `hasMore` rather than comparing page sizes.
- **Refusals reject:** `DB3_NOT_FOUND` (404, `db3Id` names no database in the app, or one that was deleted — `get` on a missing record answers `null` instead), `DB3_CONDITION_NOT_MET` (409, a failed condition, or a conditional patch or delete on a missing record), `DB3_RECORD_NOT_FOUND` (404, a patch without a condition, or any increment, on a missing record) — see [Databases guide](AGENT_GUIDE_TO_PRIMITIVE_DATABASES.md#writes) for the full refusal contract — `DB3_TRIGGER_REFUSED` (409, a type rule's `refuse`; its code in `details.reason`), `DB3_MODEL_NOT_DECLARED` (400, a model the type does not declare). Two refusals answer 409, so branch on `code`, never on status.
- **Retries:** a write that timed out may have applied; resend it with the same `requestId` and it applies once.
- **Paging:** `query` answers 100 records when `limit` is omitted and takes a `limit` up to 10,000 (larger is refused, never clamped); a page stops before 8 MiB of records. Loop on `hasMore`, passing `nextCursor` back as `cursor` with the same `sort`.
- **Includes:** `include` nests up to 3 levels; a `hasMany` include reads at most 1,000 related records per request (`DB3_PAGE_TOO_LARGE` past either budget).
- **Typed filters and sorts.** The `ctx.db3(id, "<type>").model("<Model>")` handle types the filter and sort of `query`, `count` and `aggregate` (`options.filter`, `options.sort.direction`) from the model's declared fields. Each read of `ctx.db3(id, "<type>").batchRead([...])` or `.batch([...])` is checked the same way against the model it names (a `query`/`count` read's `filter` and `sort`, an `aggregate` read's `options.filter`); type a reads list built elsewhere `Array<Db3TypeBatchReadOp<"<type>">>` to have it checked where it is written. A mismatch through the handle (`$startsWith` on a number) is a `config push` warning and the function still ships. `save`'s `upsertOn` and a batch `upsert`'s `constraint` are checked the same way: a literal must be one of the model's unique fields or named unique constraints; a `string` variable is not checked. Each model also gets `Db3.<Model>Filter`, `Db3.<Model>Sort` and `Db3.<Model>Unique` (those names) in `functions/primitive.d.ts`; a value annotated with them (`const filter: Db3.OrdersFilter = { total: { $gte: 10 } }`) is refused by the typecheck now. To make the handle's mismatches errors now, add `functions/db3-strict.d.ts` holding `export {};` and then `declare module "primitive-functions" { interface Db3FilterTyping { enforced: true } }`. A declared field takes the operators and values the web and Swift clients take for its kind (table below): a string for `string`, `id` and an enum, a date string for `date` (`.toISOString()`, never a `Date`), `null` for those kinds; a `stringset` takes no value (`$contains`/`$all` match members, `null` an absent set) and a `vector` only `$exists`; at most one of `$startsWith`, `$endsWith`, `$containsText` per field; `$and`/`$or` nest, `$search`/`$near` are top-level; a sort takes `1` or `-1`. Null and unset matching: [Databases guide](AGENT_GUIDE_TO_PRIMITIVE_DATABASES.md#records). Gotchas: a field the model doesn't declare is open, so a misspelled field name is not refused; a filter variable typed `Record<string, unknown>` is not checked, so type it `Db3.<Model>Filter`; the opt-in file must start with `export {};`, or it replaces the `primitive-functions` module and every function importing it fails to push. `--no-typecheck` skips the warning check too.

| Kind | Operators |
|---|---|
| `string` | `$eq`, `$ne`, `$in`, `$nin`, `$exists`, `$gt`, `$gte`, `$lt`, `$lte`, `$startsWith`, `$endsWith`, `$containsText` |
| `number` | `$eq`, `$ne`, `$in`, `$nin`, `$exists`, `$gt`, `$gte`, `$lt`, `$lte` |
| `boolean` | `$eq`, `$ne`, `$in`, `$nin`, `$exists` |
| `date` | `$eq`, `$ne`, `$in`, `$nin`, `$exists`, `$gt`, `$gte`, `$lt`, `$lte` |
| `id` | `$eq`, `$ne`, `$in`, `$nin`, `$exists`, `$gt`, `$gte`, `$lt`, `$lte` |
| `stringset` | `$exists`, `$startsWith`, `$endsWith`, `$containsText`, `$contains`, `$notContains`, `$all`, `$size` |
| `vector` | `$exists` |
| `geo` | `$exists`, `$geoWithin` |

Every operation's options and server-function examples are in the [Databases guide](AGENT_GUIDE_TO_PRIMITIVE_DATABASES.md#records). Creating a database, transferring it, and switching its sync or app access go through `ctx.api.db3` with the `db3:*` capabilities — see [Access](AGENT_GUIDE_TO_PRIMITIVE_DATABASES.md#access).

### Bulk loads: `load`

`ctx.db3(id, type).load(rows, options?)` writes any number of records in one call, as one bulk load: it cuts the rows into chunks, sends them, and waits for the database to apply them. Use it past what one `batch` carries.

```ts
const result = await ctx.db3(input.db3Id, "ledger").load(
  input.transactions.map((t) => ({ model: "transactions", id: t.id, patch: { amount: t.amount } }))
);
if (!result.done) return { pending: result.sessionId }; // read loadStatus(sessionId) later
```

- **Rows:** `{ model, id, patch }`, in any order, across models, each record once. `patch` is the model's fields (each optional; an optional field takes `null`) or exactly `{ _deleted: true }` to delete; a typed handle refuses a wrong model, a wrong field type or a delete mixed with fields at compile time. The untyped handle (`ctx.db3(id)`) takes open rows.
- **Options:** `mode` `"merge"` (default) or `"refresh"` (also removes the records of the rows' models, and of `models`, that no row names); `models`; `reserveEpoch` `"open"` (default) or `"commit"`; `waitMs`, the wait after sending: 20,000 ms by default, at most 600,000 ms, `0` returns at once.
- **Result:** `{ sessionId, state, done, mode, rows, chunks, applied, refusedRows, refused, failure }`. `state` is `uploading`, `committed`, `validating`, `staging`, `applying`, `finalizing`, `registering`, `complete`, `failed` or `aborted`; `done` is true for the last three. A `failed` load resolves with `failure`, it does not reject. `refused` is the first 20 refused rows (`{ model, id, code }`); `sessionId` is `null` only when there was nothing to send.
- **Later:** `loadStatus(sessionId)` answers the same result; `loadRefused(sessionId, { limit, cursor })` pages every refused row as `{ items, hasMore, nextCursor }`.

Gotchas:

- **The wait is bounded by the invocation.** It ends 1,000 ms before the request deadline (default timeout 5 s) or the task slice's, and answers `done: false` with the `sessionId` instead of timing out. Return the id and poll `loadStatus` from a later call, raise `timeoutMs`, or run a large load as a task.
- **One load per database at a time** ([Databases guide](AGENT_GUIDE_TO_PRIMITIVE_DATABASES.md#bulk-loading)). `load` while another load on the database is open or applying rejects with `DOCUMENT_INGEST_ACTIVE` (409). An invocation the platform ends while it is still sending rows leaves its load open until it expires, refusing other loads until then.
- **`DB3_LOAD_INVALID` rejects before any request:** a record named twice, an id that is empty or carries a tab, newline or carriage return, a model name outside letters, digits and `_`, a patch that is not an object or holds a non-finite number, rows past a load's limits, `waitMs` out of range, and any of the three methods on a handle opened with `asUser` (a load runs on the app's authority). Branch on `error.code`.
- **Rows the database refuses** (a type mismatch, a unique-key collision, a delete carrying a field) are skipped and counted in `refusedRows`; the load still completes.

### A member's collections, databases and profile

Triggered functions have no caller, so name the member (see
[Which user a call is about](#which-user-a-call-is-about)).
`ctx.api.collections.listForUser({ userId })` pages the collections a member
belongs to, with `permission`. `ctx.api.db3.listHeldByUser({ userId })` and
`ctx.api.db3.listSharedWithUser({ userId })` page the databases a member holds
and those shared with them, as `client.db3.listMine` entries (`via: "held"` or
`"shared"`); the held listing includes sync-off databases. Both take `tag` and
`type` filters. Loop on `hasMore`, since a page can be short or empty while
`hasMore` is `true`. A non-member throws 404. A run with no caller may list
any member's; one a member invoked needs `users:readAny` to list someone
else's — keep such a function behind a trigger, or declare the grant.

```ts
// A nightly sweep over what one member holds, typed databases only.
let cursor: string | undefined;
do {
  const page = await ctx.api.db3.listHeldByUser({ userId: member.userId, type: "journal", cursor });
  for (const db of page.items) await archive(db.id);
  cursor = page.hasMore ? page.nextCursor : undefined;
} while (cursor);
```

`ctx.api.db3.aliases.resolve({ scope: "user", aliasKey, userId })` returns the
database a member's alias names, with `alias`;
`ctx.api.db3.aliases.set({ scope: "user", aliasKey, body: { documentId, userId, mustNotExist } })`
binds one (`mustNotExist: true` throws 409 `alias_exists` instead of re-pointing
it) and `ctx.api.db3.aliases.delete({ scope: "user", aliasKey, userId })`
removes it. An alias on something that is not a database throws 409
`NOT_A_DB3`.

`ctx.api.users.setProfile({ userId, body: { name, avatarUrl } })` sets a
member's display name and avatar (`avatarUrl` is an `http:` or `https:` URL;
`null` clears it).

## Ceilings

Every function runs under fixed platform ceilings. `[function.limits]` may
**lower** any of them and can never raise one — a config asking for more simply
gets the platform value.

The two runtimes differ in what they are allowed to spend, which is most of
why the runtime matters at all:

| Limit | Request runtime | Task runtime | Key |
| --- | --- | --- | --- |
| CPU | 5 000 ms per invocation | 5 minutes per slice | `cpuMs` (see below) |
| Outbound subrequests | 128 | 10 000 per slice | `subRequests` |
| Wall clock | 5 000 ms default, 30 000 ms ceiling | continuous up to 12 hours; every step begins with at least 5 minutes | `timeoutMs` on the request (request only); see Budgets in a task run |
| — a `step.sleep` has to fit the budget | past it, the invocation fails `FUNCTION_RUNTIME_REFUSED` | hibernates; hours and days are fine | — (start the function as a task) |

And the ones that are the same under both:

| Limit | Platform value | Key |
| --- | --- | --- |
| Invocations per minute, per function | 1 200 | `ratePerMinute` |
| Response size | 1 MiB, kept on the run row | — |
| Values per `$in` / `$nin` list | 1 000 | — |

`ratePerMinute` is one count per app and function, shared by invoke, start,
nested starts, agent tool calls, webhook deliveries and trigger fires; past it
the call answers `429` `FUNCTION_RATE_LIMITED` with `Retry-After`. Read a
function's count with `primitive rate-counters get fn:<function-id>` (the id
`primitive functions list` shows).

**Gotchas**

- A `ratePerMinute` of 20 or more can refuse slightly before the limit when
  calls are spread across locations, never after it. Under 20 the count is
  exact; lower the limit below 20 if an exact count matters.
- When the count cannot be reached, an invoke or start answers `503`
  `FUNCTION_RATE_UNAVAILABLE` with `Retry-After` once slots already taken run
  out; cron and webhook fires still run. Retry after the header's delay.

The platform adds no cap of its own on how many task runs run at once; the
start rate above is its only control. The task runtime has its own
ceilings: at most 50 000 task runs running at once across the platform,
shared by every environment and app it hosts, and up to 100 new starts per second per
environment, shared by every app and function. A run only sleeping, waiting
on a retry, or waiting on an event does not count toward the running ceiling;
once it is reached, a waiting run that becomes ready waits for a free slot. Under this shared load a run waits longer
between steps. A start the runtime refuses is retried for about a second,
then answers `500` `INSTANCE_CREATE_FAILED` and the run settles `failed`
`ENGINE_START_FAILED`: start again with a new `runKey`, since the old one
replays the failed run.

Use request `timeoutMs` for a precise wall-clock bound. `cpuMs` includes a
runtime allowance of roughly two seconds. A timeout denies further platform
calls but does not undo completed side effects.

## Triggers

```toml
# functions/stripe-events.toml
[function]
key = "stripe-events"
entry = "functions/stripe-events/index.ts"
# authorize: allowCallers({ webhook: true, cron: true }) in the handler — trigger-only, no member calls it over HTTP

[function.triggers.webhook]           # one per function; answers on the function's own key
verificationScheme = "stripe"          # required; "none" is refused
signingSecret = "{{secrets.STRIPE_WEBHOOK_SECRET}}"

[[function.triggers.cron]]
name = "nightly"                       # required; half of the trigger's identity
cron = "0 3 * * *"                     # five-field expression
timezone = "UTC"                       # IANA; default UTC
                                       # No `mode`: every cron fire starts a task run.
rootInput = { scope = "full" }         # what the function receives as input

[[function.triggers.cron]]
name = "hourly-sweep"
cron = "0 * * * *"
overlapPolicy = "skip"                 # skip (default) | allow
```

Webhooks run in request mode after signature verification; cron schedules start
tasks. Both have `ctx.user = null`. Use `ctx.functions.start` to hand long
webhook work to a task, with an idempotent run key.

An app can have up to **50 webhooks**. A function can declare one webhook and
up to ten cron entries. `overlapPolicy = "skip"` skips a scheduled invocation
while the previous run remains active, including while it sleeps.

Operate triggers with `primitive functions triggers`, by function key (and a
cron entry's name):

| Verb | Does |
| --- | --- |
| `events <key>` | The webhook's delivery log. |
| `test <key> [--deliver]` | Signs a test delivery; `--deliver` posts it and runs the function. |
| `verify <key> --header … --body-file …` | Checks captured provider bytes without running code. |
| `rotate-secret <key> --secret "{{secrets.NEXT}}"` | Moves the signing secret, keeping the old one for the grace period. |
| `fire <key> <name>` | Starts a cron entry's task run now. |
| `disable <key> <name>` / `enable <key> <name>` | Takes an entry out of service and back. `enable` also resumes an entry a hard failure paused. |

### Database change triggers

```toml
[[function.triggers.db3]]
type = "orders"                        # the db3 type to watch; at most ten per function, each named once
models = ["Order"]                     # optional: a batch must change at least one listed model
writers = ["user", "function"]         # optional: the batch's writer kind must be listed
skip.self = true                       # optional: leave out what this function, and what its trigger runs start, wrote
```

Each batch of writes a database of that type accepts — a device's synced writes, a function's or the CLI's records call — starts one task run. A bulk load starts none. The batch is the `db3` arm of `ctx.trigger`: `{ kind: "db3", db3Id, type, triggerId, from, to, principal, writer, origin, changes: [{ l, model, id, kind, before?, beforeOmitted? }] }` (`principal` is the writer or `null`; `l` is that change's log number, within `from`..`to`; `kind` is `create`, `update` or `delete`). Read records through `ctx.db3(ctx.trigger.db3Id, ctx.trigger.type)`; a deleted record is gone by then, so a delete carries the fields its type flags as `before` (see [What a deleted record held](#what-a-deleted-record-held)).

`ctx.trigger.writer` is the batch's writer kind, `"user"`, `"function"` or `"system"`, as hook rules read `user.writer`, and `ctx.trigger.origin` is `{ function, db3TriggerId }`: the key of the function whose code made the write, and the db3 trigger whose run made it, directly or through a function it started with `ctx.functions.start` at any depth (`null` when none). `origin.db3TriggerId === ctx.trigger.triggerId` means this trigger's own run caused the batch. Every write operation (save, patch, delete, increment, delete or patch by filter, batch) reports the same values for its path:

| Write path | `writer` | `origin.function` | `origin.db3TriggerId` |
| --- | --- | --- | --- |
| A device's synced writes | `"user"` | `null` | `null` |
| A records call with a member's or admin's token | `"user"` | `null` | `null` |
| A function acting `asUser` | `"user"` | the function | as for the function's other writes |
| A function a signed-in user invoked, and its nested starts | `"function"` | the function | `null` |
| A cron fire, a webhook, `--as system` | `"system"` | the function | `null` |
| A db3 trigger run, and every function it starts | `"system"` | the function | that trigger |

`models`, `writers` and `skip` are optional. A batch starts a run when `models` accepts it (at least one change to a listed model; at most 50, names matched exactly), `writers` accepts it (its writer kind is listed), and no `skip` member matches it. With none of them every batch starts a run. A batch that passes starts one run with all of its changes; one an entry leaves out starts nothing — no run, no `trigger.fire` usage, no rate slot. `skip` leaves out by origin, and any one member is enough:

| Member | Leaves out a batch when |
| --- | --- |
| `skip.self = true` | this function's code wrote it, or it was written in a chain a run of one of this function's db3 triggers started, including an entry since removed |
| `skip.db3Triggers = true` | any db3 trigger's run, or a function such a run started, wrote it |
| `skip.functions = ["<key>"]` | a listed function's code wrote it (at most 20 keys); a function a listed one starts is not listed |

`config push` refuses an unknown writer kind, a malformed `skip`, and a model the type does not declare (`[type] models` shared models count; a model the same push adds to the type is accepted; a type the app does not hold is not checked). A `skip.functions` key no function has is accepted with a warning at push and in `functions get`, and matches once a function with it is pushed. `functions get` shows `models`, `writers` (`all` when absent) and `skip` (`-`). A changed filter takes effect within 30 seconds. The run's input is `{}`: write `input: []` and no `inputSchema`. The run is keyed under the database id and has no caller. Admit the door in `authorize` with `allowCallers({ db3: true })`; `auth.trigger` carries the same changes and origin.

```ts
import { allowCallers, assertTrigger, defineFunction } from "primitive-functions";

export default defineFunction("order-placed", {
  input: [],
  authorize: allowCallers({ db3: true }),
  handler: async (_input, ctx) => {
    assertTrigger(ctx, "db3");
    for (const change of ctx.trigger.changes) {
      if (change.model === "Order" && change.kind === "create") {
        await ctx.channels.publish(`orders:${change.id}`, { status: "placed" });
      }
    }
  },
});
```

In a keyed `defineFunction`, `change.model` is the watched types' model names (`Db3Trigger<K>`, `Db3Change`, `Db3ChangeKind`); with two watched types, check `ctx.trigger.type` first. A change to a type the active version no longer watches is dropped `DB3_TYPE_NOT_WATCHED`.

A trigger that derives rows into a model it also watches, while a webhook-started pipeline writes the source rows, skips only its own writes:

```toml
[[function.triggers.db3]]
type = "ledger"
models = ["Txn", "MonthSummary"]
skip.self = true                       # its own MonthSummary writes, and its helpers', start nothing
```

A function that removes rows in bulk is listed, so its batches start no run, while a member's edits still do:

```toml
[[function.triggers.db3]]
type = "ledger"
skip.functions = ["remove-account"]
```

- **A watcher that writes the database it watches re-triggers itself**, bounded only by `ratePerMinute`. Declare `skip.self = true`; `writers` cannot tell its writes from a cron's or a webhook's, which are `"system"` too.

#### What a deleted record held

Flag the fields a run needs from a deleted record with `triggerBefore = true` (a `string`, `number`, `boolean`, `date` or `id` field; at most 8 per model, their names totalling at most 192 bytes, or push refuses the type):

```toml
[models.transactions.fields.accountId]
type = "id"
triggerBefore = true
```

Each `delete` change of the model carries `before`: those fields as the record held them before the write that deleted it, under current names (`null` kept, a field it never had absent, `{}` for none). Creates, updates and deletes of unflagged models carry nothing. A records batch that patches then deletes a record reports the pre-batch value; separate writes in one batch report what the earlier ones left. At most 512 bytes of `before` and `beforeOmitted` per change: values are kept in name order while they fit, and the rest are named in `beforeOmitted`. In a keyed `defineFunction`, `change.before` is typed as the model's fields after `change.model` is checked.

```typescript
import { allowCallers, assertTrigger, defineFunction } from "primitive-functions";

// Keeps each account's total as transactions come and go. The type flags
// `accountId` and `amount` with `triggerBefore = true`, so a delete says
// which account it took how much from. One run can hold a create and then a
// delete of the same transaction: the total never counted it, so the pair
// adds nothing.
export default defineFunction("account-totals", {
  input: [],
  authorize: allowCallers({ db3: true }),
  handler: async (_input, ctx) => {
    assertTrigger(ctx, "db3");
    const ledger = ctx.db3(ctx.trigger.db3Id, "ledger");
    const transactions = ledger.model("transactions");
    const accounts = ledger.model("accounts");
    const created = new Set<string>();
    for (const change of ctx.trigger.changes) {
      if (change.model !== "transactions") continue;
      if (change.kind === "create") {
        created.add(change.id);
      } else if (change.kind === "delete") {
        if (created.delete(change.id)) continue; // created in this run, never counted
        const { accountId, amount } = change.before ?? {};
        if (typeof accountId === "string" && typeof amount === "number") {
          await accounts.increment(accountId, { total: -amount });
        }
      }
    }
    // The rows still there after the batch: a deleted one reads as null.
    for (const id of created) {
      const row = await transactions.get(id);
      if (row && typeof row.accountId === "string" && typeof row.amount === "number") {
        await accounts.increment(row.accountId, { total: row.amount });
      }
    }
  },
});
```

- **A long flagged value can be left out of `before`.** When `beforeOmitted` names a field, recompute what depends on it from the source model; flag short values (ids, numbers, dates).

### Webhook verification schemes

Choose `stripe`, `github`, `slack`, `discord`, `jwt`, `plaid`, or `custom`.
Shared-secret schemes require a whole `{{secrets.KEY}}` reference. Public-key
schemes use their verification settings instead.

Rotate to a second key with `primitive functions triggers rotate-secret`; the
old key remains valid during `secretGracePeriodMs` (24 hours by default, up to
30 days).

Duplicate signed events do not run the function again. GitHub and custom
signatures without freshness timestamps keep duplicate entries permanently.
Make handlers idempotent because a re-signed logical event can be new.

`triggers test` previews a signed payload. Add `--deliver` only when you intend
real side effects. `triggers verify` checks captured provider bytes without
running code. Find the receiver URL in `functions get`.

A provider that confirms an endpoint first (Slack `url_verification`, Discord
PING) is answered by a handshake rule. `allowedIpCidrs` refuses deliveries
from any other IPv4 address or prefix, before verification; a handshake rule
runs after verification, in turn.

A handshake `when` is a request matcher, not an access rule: by the time it
runs, the IP allowlist and signature verification have already decided
whether the delivery is admitted, so it doesn't authorize anything. It sees
no caller — no `user`, no memberships, no `md`, none of the access-control
identity context — only the shape of this request: `body`, `query`,
`headers`, `rawBody`. The first rule that matches answers with its `response` and the
function does not run.

```toml
[function.triggers.webhook]
verificationScheme = "slack"
signingSecret = "{{secrets.SLACK_SIGNING_SECRET}}"
allowedIpCidrs = ["203.0.113.0/24"]

[[function.triggers.webhook.handshakeRules]]
when = "body.type == 'url_verification'"   # CEL over this request's body, query, headers, rawBody — no caller
response = { status = 200, contentType = "text/plain", body = "{{ body.challenge }}" }
```

`maxBodyBytes` on `[function.triggers.webhook]` defaults to 5 MiB and goes up
to 25 MiB; a larger delivery is rejected before the function runs.

Public-key schemes take a `[function.triggers.webhook.verification.<scheme>]`
table and no `signingSecret`:

| Scheme | Setting | Value |
| --- | --- | --- |
| `discord` | `publicKey` | The application's public key: 64 hex characters |
| `jwt` | `header` | The header carrying the token |
| `jwt` | `algorithms` | A non-empty subset of `ES256`, `ES384`, `ES512`, `RS256`, `PS256`, `EdDSA` |
| `jwt` | `bodyHashClaim` | The claim holding the SHA-256 of the request body |
| `jwt` | `bodyHashEncoding` | `hex` (default), `base64` or `base64url` |
| `jwt` | `issuer` | Optional; the token's issuer must match |
| `jwt` | `jwks` or `jwksUrl` | Exactly one. Each inline `jwks` key needs a `kid` matching the token header (1–128 letters, digits, `_`, `.`, `-`). `jwksUrl` is a public HTTPS URL on port 443, fetched and cached, so a key rotation needs no push |
| `plaid` | `environment` | `sandbox` or `production` |
| `plaid` | `clientId`, `secret` | Whole `{{secrets.KEY}}` references; the header, algorithm and body-hash claim are fixed |

```toml
[function.triggers.webhook]
verificationScheme = "jwt"
toleranceSeconds = 300

[function.triggers.webhook.verification.jwt]
header = "X-Provider-Signature"
algorithms = ["ES256"]
bodyHashClaim = "request_body_sha256"
jwksUrl = "https://tenant.auth0.com/.well-known/jwks.json"
```

A credential field in a verification table must be a whole `{{secrets.KEY}}`
reference. Removing a setting from a declared verification table clears it on
the next push.

For a provider whose signature none of the named schemes match, describe it
under the `custom` scheme with
`[function.triggers.webhook.verification.custom.detachedSignature]`. Without
that table, `custom` reads `X-Webhook-Signature` as `t=<unix>,v1=<hmac hex>`
over `<t>.<body>`.

| Setting | Value |
| --- | --- |
| `primitive` | `"hmac-sha256"` |
| `encoding` | `hex`, `base64` or `base64url` |
| `signature` | `{ header, key?, prefix? }`. With `key`, the header is read as comma-separated `key=value` and that field is the signature; `prefix` is stripped from it |
| `signedPayload` | The signed parts, in the provider's order. Each part has exactly one of `literal`, `body = true`, `header`, `signatureField`; exactly one part is the body |
| `freshness` | Optional. `{ from = { header } or { signatureField }, format }`, with `format` one of `unixSeconds`, `unixMilliseconds`, `rfc3339`, `httpDate`. Its source must also be a `signedPayload` part |
| `dedup` | Optional. `{ signedBodyPointer }`: a JSON Pointer to the event id in the signed body. Without a usable id, the signed payload's hash is the duplicate key |
| `externalEventId` | Optional. `{ untrustedHeader }`: an id for display and correlation; it never drives deduplication |

```toml
[function.triggers.webhook]
verificationScheme = "custom"
signingSecret = "{{secrets.ACME_WEBHOOK_SECRET}}"
toleranceSeconds = 300

# HMAC-SHA256 over "<X-Acme-Timestamp>|<raw body>"
[function.triggers.webhook.verification.custom.detachedSignature]
primitive = "hmac-sha256"
encoding = "base64url"
signature = { header = "X-Acme-Signature" }
freshness = { from = { header = "X-Acme-Timestamp" }, format = "unixSeconds" }
dedup = { signedBodyPointer = "/event/id" }

[[function.triggers.webhook.verification.custom.detachedSignature.signedPayload]]
header = "X-Acme-Timestamp"

[[function.triggers.webhook.verification.custom.detachedSignature.signedPayload]]
literal = "|"

[[function.triggers.webhook.verification.custom.detachedSignature.signedPayload]]
body = true
```

Push validates the table. Check a captured provider delivery with
`triggers verify` before taking live traffic.

Removing a webhook block stops delivery; restoring it resumes the same URL.
Removing a cron entry cancels the schedule.

## Unit-testing a handler

Run a handler's logic offline with the test doubles in
`primitive-functions/testing`: `createTestContext(overrides)` returns a
`FunctionContext`, `createTestStep(overrides)` a `FunctionStep`. Install
`primitive-functions` as a dev dependency on the CLI's channel
(`primitive-functions@alpha` beside an alpha CLI), put the logic in a module of
its own as a function of `(input, ctx, step)` that the entry passes to
`defineFunction`, and override only what it calls. Overrides
are typed from the generated declarations, so a drifted override fails the
typecheck; keep spec files under `functions/` (or copy its tsconfig `paths`).

```typescript
import type { FunctionContext, FunctionStep } from "primitive-functions";
import { createTestContext, createTestStep } from "primitive-functions/testing";

// functions/archive-order/archive-order.ts — the logic, in a module of its own
// that calls nothing from `primitive-functions` at module scope.
export async function archiveOrder(input: { orderId: string }, ctx: FunctionContext, step: FunctionStep) {
  const ordersDb = await ctx.configVar("ORDERS_DB");
  const orders = ctx.db3(ordersDb).model("orders");
  return step.do("archive", () => orders.patch(input.orderId, { data: { archived: true } }));
}

// functions/archive-order/index.ts — the entry, the only module that calls
// `defineFunction`; the test never imports it:
//
//   import { defineFunction, requireSignedIn } from "primitive-functions";
//   import { archiveOrder } from "./archive-order";
//
//   export default defineFunction("archive-order", {
//     input: ["orderId"],
//     authorize: requireSignedIn(),
//     handler: archiveOrder,
//   });

// functions/archive-order/archive-order.spec.ts — the test imports the logic
// module (`import { archiveOrder } from "./archive-order"`) and overrides only
// what it calls. Anything else it touches throws TEST_MEMBER_NOT_PROVIDED,
// naming the member.
const ctx = createTestContext({
  configVar: async () => "orders-db",
  db3: (db3Id: string) => ({
    model: () => ({
      patch: async (recordId: string) => ({ record: { id: recordId, archived: true } }),
    }),
  }),
});

const result = await archiveOrder({ orderId: "o1" }, ctx, createTestStep());
console.log(result.record.id); // "o1"
```

| Member | Not overridden |
| --- | --- |
| Function (`ctx.configVar`, `ctx.users.send`, `ctx.api.<ns>.<op>`, `ctx.reauthorize`, `step.sleep`) | Throws `TEST_MEMBER_NOT_PROVIDED` when called; `error.member` is the path. |
| `ctx.user`, `trigger`, `runtime`, `runId`, `sliceId`, `auth` | Throws the same error when read. Set `null` or a value to read it. |
| `ctx.tool` | Reads `undefined`. |
| `step.do` | Runs the body once and resolves to its result, for both call forms. |

For an object-form handler, pass `auth` and, when the logic checks the caller
again, `reauthorize` (`reauthorize: async () => ({ userId: "u1" })`; a deny fake
rejects). Either one types the result as the handler's
`FunctionContext & FunctionAuthorizedContext`. With `auth` given, the
`reauthorize` fake must resolve the type of `auth`.

Gotchas:

- A namespace override (`users`, `api.groups`) must be a plain object; a class
  instance throws a `TypeError` at creation. Pass `{ send: fakes.send.bind(fakes) }`.
- A partial handle a function override returns has only the methods you gave it.
- Import the logic module, never the entry: a named import still runs the
  module, and its `defineFunction` call throws outside the platform.
- Annotate a `db3` override's parameters (`db3: (db3Id: string) => …`); it has
  several call forms. Leave `type` off or type it `string`: the override must
  fit every db3 type the pushed types declare.
- `config push` refuses a function whose bundle imports `primitive-functions/testing`.

## Recording

HTTP calls create `function.invoke` analytics events attributed to the caller.
Use logs for diagnostics and run records for tasks and triggers.

## Debugging a failing function

```bash
primitive functions logs <function-id> --invocation <invocation-id>
primitive functions logs <function-id> --run <run-id>
primitive functions runs steps <function-id> <run-id>
```

Logs include output, errors, duration, version, and timing, with step and attempt labels
where applicable. The attempt counts body runs since the task last paused and
restarts at 1 after a pause; integration calls made in the body carry the same
attempt. Console admins can read them for seven days.

A shortened record ends with
`… truncated: the platform's per-record cap dropped later lines`.

A record carries `timing`: the phases of `durationMs` the platform measured,
in whole milliseconds, each omitted when it could not be measured. The phases
present add up to `durationMs`. HTTP calls (member, signed out, system), agent
tool calls and context/history hooks, webhook deliveries and task slices all
record them. A webhook record starts when the delivery arrives, so it includes
input validation and `authorize`; a `denied` record has `authorizeMs` only.

- `waitMs`: request arrival to the function starting to load (lookup, access
  check, input schema, rate limit); on a task record, the record's start to
  the handler being called.
- `authorizeMs`: the `authorize` call, on a version that has one.
- `startupMs`: minting the credential and loading the bundle (request only).
- `handlerMs`: the handler's run, including a cold execution environment's start; on a task
  record, the slice's run with every step in it.
- `settleMs`: the answer to the record (output checks; on a task record, also
  reading the console output).
- `coldStart: true`: the first call an execution environment served.
- `beforeStart.startupMs` (task records): loading before `startedAt`, not part
  of `durationMs`.
- `calls`: up to 50 `ctx` platform calls as `{ op, offsetMs, ms, ok }`;
  `callsTruncated` counts the rest. No need to wrap `ctx` to time calls.
- A call's `target`: where it went, names only, at most 512 bytes. A
  database record call: `<type>/<model>` (`orders/LineItem`,
  `(untyped)/LineItem` with no type; up to three models, then `+N`).
  `ctx.db3.parallel`: the distinct targets joined by `;`. An integration or
  prompt call: its key. Absent on other calls.
- `calls[].rowsHandled`, `calls[].rowsRead`: on a database record call, the
  records it returned or applied, and the stored rows it read. `count` handles
  0, and so does a retried write that was already applied. `rowsHandled` and
  `rowsRead` on `timing` total every call, those past 50 included.

The time to send the answer comes after the record and is not in it.
`functions logs --invocation` and `--run` print a one-line summary;
`--json` carries the block under `detail.timing`.

A task run carries `executionStartedAt` (when its first slice began, an ISO
string) and `queueDelayMs` (the wait from `startedAt`). `functions runs` shows
it as QUEUED. Both are `null` on a request-runtime run and when the first
slice is not known. `functions runs` and the single-run reads show them while
the run is running; the app runs list fills them in once the run settles.

- Pre-execution refusals have no invocation log; inspect the HTTP error. An
  `authorize` denial is different: it writes no run row, but the call's
  invocation log records it `denied`.
- Task logs contain output from the finishing slice. Output before earlier
  pauses is unavailable. Store important progress as data.
- If a run's first slice could not record its start and the run resumes in a
  new slice, `queueDelayMs` counts from that slice, so it includes the earlier
  work and the wait. Treat a long delay on a run that slept as approximate.
- Never log credentials. Redaction cannot recognize transformed values;
  missing declared secrets suppress log content entirely.

## Operating

```bash
primitive functions list
primitive functions get <function-id>
primitive functions runs <function-id>
primitive functions runs steps <function-id> <run-id>
primitive functions runs terminate <function-id> <run-id>
primitive functions disable <function-id>
primitive functions enable <function-id>
primitive functions archive <function-id>
```

Disable stops new calls; pushing code does not re-enable the function.
Archive preserves versions for existing runs. Prune permanently deletes the
function and is refused until its runs finish or are terminated.

On a version with `authorize`, `functions get` prints a `Handler input` row
(the declared `input` keys, `none (empty list)` for `[]`, or
`missing (caller calls refused)` for a version with no list) and a
`Trigger doors` row (`all`: trigger and agent hook doors hand the handler the
whole input). A version whose `public` is a table also gets a
`Public options` row (`cacheSeconds = 60, cors = "*"`). One run's admissions are read with
`primitive functions logs <function-id> --run <run-id> --json`: on an allowed
call, `detail.authorize.input` is the key list, `"all"` or `"none"`; a refused
call's block has no `input`. `functions runs --json` carries no `authorize`
block.

### Running one

```bash
primitive functions invoke <key> --input '{"n":21}' --user ada@example.com
primitive functions start <key> --input '{"n":21}' --as system --wait
primitive functions runs wait <function-id> <run-id>
```

`invoke` and `start` take the key; inspection commands take the function ID,
which `primitive functions list` prints beside each key. Each run names who it
runs as, or is refused before anything is sent: `--user <userId|email>` runs as
that member through a ten-minute token the CLI revokes (`Ran as <user-id>`), and
`--as system` runs with no caller, `ctx.user` `null` and `ctx.trigger.kind`
`manual` (`Ran as system (manual, by admin:<admin-id>)`).
`--timeout <seconds>` bounds an invoke request or a CLI wait; waits default to
900 seconds. A wait timeout does not stop the task.

| Exit code | Meaning |
|---|---|
| `0` | The invocation completed, or the run you waited for completed |
| `1` | It failed, timed out, was terminated, or the platform refused the call |
| `124` | `runs wait` spent its budget with the run still going; it prints the resume command |
| `130` | Ctrl-C, same resume line; a second one exits at once |

| Flag | Identity | Notes |
|---|---|---|
| `--user <user-id>` | That app user | Mints a ten-minute token, invokes with it, revokes it on every path including Ctrl-C; the value is never printed. Console admins only |
| `--as system` | No caller at all | `ctx.user` null, `ctx.trigger` `{ kind: "manual", userId: sys:<appId> }`, the app's system authority — the shape a cron or webhook fire has. Console admins only |

`--user` and `--as system` are mutually exclusive, and one of them is required.

### Versions and rollback

List with `functions configs`; select with
`functions activate <function-id> <config-id>`. New calls use that version’s
code and configuration. Existing tasks keep their starting version.

## Gotchas

- Check a signed-in caller’s access to a database they name explicitly;
  function code has app authority. Triggers have no caller.
- Completed task steps reuse results, but interrupted attempts can run again.
  Keep side effects idempotent and nondeterministic reads inside `step.do`.
- Reusing a run key returns the existing run, even after failure. Retry with a
  new key.
- A timeout blocks later platform calls; it does not undo completed writes.
- A push can partially apply after local validation succeeds. Inspect errors
  and re-run after resolving them.
- Do not hard-delete a function with running tasks; archive it first.

## Related

- [Configuration](AGENT_GUIDE_TO_PRIMITIVE_CONFIGURATION.md) — the sync loop that pushes `functions/<key>.toml` and its code.
- [Databases](AGENT_GUIDE_TO_PRIMITIVE_DATABASES.md) — types, records, synced databases and access.
- [Integrations](AGENT_GUIDE_TO_PRIMITIVE_INTEGRATIONS.md), [Prompts](AGENT_GUIDE_TO_PRIMITIVE_PROMPTS.md), [App Secrets](AGENT_GUIDE_TO_PRIMITIVE_APP_SECRETS.md) — what a function calls out to.
- [Access Control](AGENT_GUIDE_TO_PRIMITIVE_ACCESS_CONTROL.md) — the `authorize` method every version defines.
