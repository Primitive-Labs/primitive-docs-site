# App Hosting

Primitive can serve a static web front end — any build of HTML, CSS and JavaScript — directly at its own origin, `https://<slug>.primitive.app`, with no cloud account of your own.


## Deploying

```bash
primitive hosting deploy dist --slug my-app   # first deploy: claims the slug, then checks trust (below)
primitive hosting deploy                      # later deploys: finds the app by id
```

`deploy` hashes the build, uploads only the files that changed since the last deployment, activates the new one, and waits (at most 120 s) until the origin actually serves it before returning — it reports `uploaded`/`reused` counts. For a short time after it returns, a request can still get `503` with `Retry-After`; a smoke test right after a deploy should retry those for up to about 30 s. `--routing spa` (the default) serves `index.html` for any path with no matching file; `--routing static` answers 404 with the deployment's own `404.html` when it has one. `--app <app-id>` targets another app than the environment's current one, on every `hosting` command.

## Schema check

Before it claims a slug or uploads anything, `deploy` compares the schema recorded in the build's `__primitive/build.json` with the target environment's: `user-properties.toml` and the `*.toml` files directly in `db3-types/`, `functions/`, `prompts/` and `schemas/` of the tree codegen reads, plus the `bao-codegen.json` type selection the build recorded. Rebuild after editing any of them.

| Build | Outcome | `--json` `schemaCheck` |
|---|---|---|
| hash equals the target's | deploys; prints `Schema check: … matches …` | `{ status: "matched", pinned, build, target }` |
| hash differs | exit 1, `schema_mismatch`, nothing sent | — |
| no `build.json` | deploys after `No __primitive/build.json in <dir>: schema check skipped.` | `{ status: "skipped", reason: "no_build_json" }` |
| `--app` names an app no project environment names on the current server | deploys after `App <id> on <api url> is not one of this project's environments: schema check skipped.` | `{ status: "skipped", reason: "app_outside_project" }` |

`build` and `target` are `{ environment, codegenTree, schemaHash }`. After `schema_mismatch`, rebuild for the target environment, then deploy again. A `build.json` that is not JSON, has the wrong shape or is over 64 KiB is refused with `build_json_invalid`; one with a `formatVersion` this CLI does not read, with `build_format_unsupported` (rebuild an older build; update `primitive-admin` for a newer one). With `codegenEnvironment` set, every environment generates from that tree, so `pinned` is true and one build passes for each environment.

`__primitive/app.json` and `__primitive/build.json` are never uploaded; `--json` lists the ones the build held in `withheld`. A build script writes `build.json` by serializing `describePrimitiveBuild({ primitiveEnv })` from `primitive-admin/vite` unchanged.

## Configuration check

After the schema check matched and the trust check passed, `deploy` runs the comparison `primitive config diff` makes for the target environment's tree (`primitive/<env>/`, with that environment's own sync state) and decides by each row's `status`:

| Rows | Without `--allow-unpushed` | With it | `--json` `configCheck` |
|---|---|---|---|
| all `exists` or `remote only (left alone)` | deploys; left-alone rows named in one notice | same | `{ status: "clean", environment, tree, leftAlone }` |
| any other status | exit 1, `config_differs`, nothing created | deploys, prints the rows | `{ status: "differs", allowed: true, environment, tree, differences, leftAlone, notCompared, commands, message }` |
| a family not compared, no `primitive/<env>/` folder, or the comparison threw; none pending | exit 1, `config_not_compared` | deploys | `{ status: "not_compared", allowed: true, environment, tree, notCompared, error?, commands, message }` |
| schema check skipped | no comparison | same | `{ status: "skipped", reason }` |

A refusal's `details` is the same object without `allowed`, plus `appId` and `overrideFlag: "--allow-unpushed"`. Each row is `{ type, key, status, hint?, remedy }` with `config diff --json`'s own `type`, `key`, `status` and `hint`; a test-case row is `{ type: "test-case", key: "<blockType>/<blockKey>/<slug>" }`. `commands` holds each command the rows' remedies name, with `--env <env>`. They are alternatives, not a sequence: choose each row's command by its `remedy` from this table, never run the list in order:

| `status` | `remedy` | Clear it with |
|---|---|---|
| `local only` | `push` | `config push` |
| `modified` | `push_or_pull` | `config push`; a row push reports as `DRIFT` changed on the server: `config pull` takes it, `config push --force` overwrites it |
| `validation error` | `fix_then_push` | fix the file (`hint` is push's message), then `config push` |
| `local only (absent from export)` | `recreate_or_pull` | `config push` re-creates it, `config pull` removes the file |
| `remote only (will delete with push --prune)` | `prune` | `config push --prune` |
| same, `type: "var"` | `push_or_pull` | a plain `config push` unsets it (no `--prune`); if push reports a conflict, `config pull` or `config push --force` |

`config diff` itself reports a server var or test case the tree lacks as will-delete only when `config push` acts on it (the sync state records it; for a var, a vars file exists), and as left alone otherwise.

## iOS association document

For a build with `__primitive/build.json`, `deploy` never uploads the build's generated `.well-known/apple-app-site-association`. It renders the target environment's document from `iosAppId` in `primitive/config.json` and serves it as `application/json`.

The document claims the emailed sign-in link. To open the iOS app from other paths, list them under `universalLinks` at the top level of `primitive/config.json`; they apply to every environment with `iosAppId`, in the build's document and the deployed one:

```json
"universalLinks": [
  { "path": "/accounts", "query": { "tab": "connections" } },
  { "path": "/invite/*" }
]
```

| Key | Rule |
|---|---|
| `path` | required; starts with `/`, at most 256 characters, no `?` or `#`; `*` is a wildcard; `/oauth/callback` is refused |
| `query` | optional; up to 4 items, each name at most 64 characters and each value at most 128; `*` matches anything, including a missing or empty item; `?*` requires a non-empty value |

At most 32 entries; any other key in an entry is refused. Deploy reads the list at deploy time, so an edit needs no rebuild on Primitive hosting; another host serves the build's copy, so rebuild. A CLI that does not know the key drops it when it rewrites the file (`primitive env add`): upgrade `primitive-admin` everywhere first.

| File at the path | Target environment | Outcome | `--json` `associationDocument` |
|---|---|---|---|
| generated, or none | sets `iosAppId` | target's document published | `{ status: "generated", environment, iosAppId }`, plus `universalLinks: <count>` when entries are declared |
| generated, or none | no `iosAppId` (or machine-local) | nothing published | `{ status: "none", reason: "no_ios_app_id" }` |
| generated, or none | `--app` outside the project | nothing published | `{ status: "none", reason: "app_outside_project" }` |
| your own (no Primitive marker) | no `iosAppId` | uploaded unchanged | `{ status: "own_file" }` |
| your own | sets `iosAppId` | exit 1, `association_document_conflict`, nothing sent | — |

A build with no `build.json` uploads the file like any other (`{ status: "skipped", reason: "no_build_json" }`). `withheld` lists the path when the build's copy was left out.

The origin serves any file at `/.well-known/apple-app-site-association` as `application/json`, your own included, and answers 404 there when the deployment has none, in `spa` mode too (never `index.html`).

## From the web template

```bash
pnpm build --env prod                         # codegen, type check, build into dist/ with __primitive/build.json
primitive hosting deploy dist --slug my-app
```

The template's one build bakes in no app id, API URL or WebSocket URL: it reads `/__primitive/app.json` from the origin at start-up and signs in through the origin's proxy, so the runtime code below is already in place. Hosting answers that path for the app the slug belongs to. `VITE_APP_NAME` in `.env` sets the display name.

## Rollback and state

```bash
primitive hosting deployments           # every deployment, newest first, active one marked
primitive hosting activate <deploy-id>  # serve an earlier one again, with its own routing; nothing uploads
primitive hosting disable               # origin answers 404; slug and deployments are kept
primitive hosting enable                # serve the last active deployment again
primitive hosting rename <slug>         # move to a new slug; the old origin redirects (308) for 90 days
```

`activate`, `disable`, `enable` and `rename` prompt for confirmation unless `-y`, and each one waits for the origin before returning, the same way `deploy` does — activating while the app is disabled or suspended fails at once naming the state, and an origin that never starts serving fails with `activation_timeout` after 120 s.

## Trust: the entries every deploy checks

Every `deploy` reads the app's settings after the slug is held and, while the hosted origin lacks an entry, refuses before creating or uploading anything (`origin_not_trusted`); the slug stays held. Nothing under `hosting` writes `app.toml` — add the entries and push them yourself. The entries:

- the origin in `[cors].allowedOrigins`;
- the origin in `[auth].emailRedirectUris` (https origins);
- with a web Google client, the origin plus each callback path that client already lists, in `[auth.google.clients.web].redirectUris`;
- with `passkeyEnabled = true`, the table `[auth.passkeys."<slug>.primitive.app"]` with a `name`.

`deploy --json` refuses with one object on stdout:

```json
{
  "ok": false,
  "code": "origin_not_trusted",
  "message": "App 01J… does not trust its hosted origin https://my-app.primitive.app, so nothing was uploaded. The slug \"my-app\" is held for the app.",
  "details": {
    "appId": "01J…", "slug": "my-app", "origin": "https://my-app.primitive.app", "claimed": true,
    "environment": "dev", "settingsFile": "primitive/dev/app.toml",
    "entries": [
      { "kind": "cors_origin", "path": ["cors", "allowedOrigins"], "value": "https://my-app.primitive.app",
        "toml": "[cors]\nallowedOrigins = [\"https://my-app.primitive.app\"]", "inFile": false }
    ],
    "commands": ["primitive --env dev config push --only app", "primitive --env dev hosting deploy dist --slug my-app --json"],
    "warnings": [], "notes": []
  }
}
```

Add each entry's `value` to the list at its `path` in `settingsFile` (a `passkey_rp` entry is the table at its `path`, with its `name`), then run `commands` in order. `inFile: true` means the file already holds the entry and only the push is missing; with no settings file the first command is the pull. `settingsFile` and `environment` are `null` for `--app` naming an app no environment of the project holds — add the entries to that app's own settings. `rename` takes the new slug at once and prints the new origin's entries to add and the former origin's to delete; `--json` carries them as `trust` and `former`.

**Watch out when adding Google sign-in to a hosted origin:** pushing `app.toml` never registers anything with Google. Add `https://<slug>.primitive.app/oauth/callback` to the OAuth client's Authorized redirect URIs in the Google Cloud Console yourself, or the callback fails even though the server-side allow-list already names it.

## Reading the app's identity at runtime

A build for hosting carries no app id, API URL or WebSocket URL at build time — fetch them from the platform at startup, and route token refresh and passkey sign-in through the proxy it runs there:

```typescript
  const config = await (await fetch("/__primitive/app.json")).json();
  const client = await initializeClient({
    apiUrl: config.apiUrl,
    wsUrl: config.wsUrl,
    appId: config.appId,
    auth: {
      refreshProxy: { baseUrl: config.authProxyBaseUrl, passkey: true },
    },
  });
```

`passkey: true` sends the passkey sign-in and registration *finish* calls through the same proxy that already carries magic-link and code sign-in, so every method sets the same first-party cookie; passkey *start* calls, and listing, renaming and deleting passkeys, go straight to the API regardless.

## Gotchas

- **Size and shape limits are enforced before anything uploads:** at most 99,999 files, 25 MiB per file, 768 UTF-8 bytes per path, and an 88 MiB manifest (the full file listing) in total. A build over any of these is refused outright (`too_many_files`, `path_too_long`, `manifest_too_large`) — split or shrink it rather than retrying.
- **`__primitive/` is reserved.** `__primitive/app.json` and `__primitive/build.json` are left out of the upload; a deploy containing any other path under the prefix is refused (`path_reserved`). That prefix is where `app.json` and the sign-in proxy above answer.
- **`_headers` and `_redirects` at the build root are refused.** Hosting reads neither.
- **Only an admin of the app may publish.** The CLI derives a short-lived `write`-only token from the caller's own login for every hosting command (pinned to the app for a pinned login); a CI token is sent as it is.
- **Child apps cannot claim a slug.** A child app's front end keeps the preview alias it already uses.
- **Every web client needs `sql-wasm.wasm` at the site root.** This holds for the default `sqljs` engine (no `databaseConfig` set) and for `opfs`, unless `databaseConfig` sets `locateFile` or `wasmURL` to serve it elsewhere. The template's `codegen` copies it there for you. In any other app, copy it into the build from the `sql.js` package js-bao installed, and re-copy it whenever that version changes — a mismatched copy stops the client from starting. See [Databases — Synced databases on a device](AGENT_GUIDE_TO_PRIMITIVE_DATABASES.md#synced-databases-on-a-device).
