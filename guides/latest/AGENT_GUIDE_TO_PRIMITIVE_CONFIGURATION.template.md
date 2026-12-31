# Agent Guide to Primitive Configuration

Manage service configuration in `primitive/<env>/` as TOML, then apply it with
the CLI. Use the Admin Console for inspection and interactive testing.

Every `primitive` command below is shorthand: inside a project that pins the CLI — a
`package.json` dependency, run as `pnpm exec primitive …`, or a build-script wrapper like the
Swift template's `scripts/codegen.sh --run-cli …` — run it through that wrapper, never a bare
`primitive`, so your commands resolve the same CLI the project's own build does, rather than a
third, unrelated copy. That is not always the project's pin: the Swift wrapper's resolution
prefers an installed `primitive` over its pin, so on a machine that has one installed, run the
version or range `.primitive-cli-version` names with
`npx -y "primitive-admin@$(cat .primitive-cli-version)" <args…>`, from the app's root folder
where that file is, or `PRIMITIVE_CLI` set to a matching install.

## The sync loop

```bash
primitive config init
primitive config pull
# Edit the configuration files.
primitive config diff
primitive config push
```

Confirm the target with `primitive env show`. Each environment binds an API URL
and app ID in `primitive/config.json`. Select it with `--env <name>` or
`PRIMITIVE_ENV`; `primitive env use <name>` saves a machine-local selection.

## Child apps

A child app is a copy of the current environment's app — its `mode`, settings
and (unless `--no-secrets`) secrets — owned by whoever creates it and deleted
automatically once idle (7–30 days, 30 by default; it's warned by email
first). It runs your branch's configuration in isolation, so a push to it
reaches nobody else.

### When to create one

Recommend a child app whenever a change needs `config push` to be tested and
the environment you'd otherwise push to is used by anyone else: other
developers, live users, or you yourself from another agent or git worktree.
A push lands immediately, so pushing an unfinished branch to a shared
environment changes the app for everyone on it and gets overwritten by the
next push from another branch.

Pick the shape that matches how the work is done:

- **One developer, one line of work at a time:** one child per developer,
  used as that developer's own integration environment and re-pointed at each
  branch.
- **Parallel work in several worktrees or agents:** one child per worktree,
  each tracking that worktree's branch. Every git worktree keeps its own
  environment selection, so the children never cross. A linked worktree uses
  the main checkout's login, so it needs no `primitive login` (git 2.31 or
  newer); `primitive logout` in any worktree signs them all out.

Push to the shared environment directly only when the change is already
merged, or when nobody else uses that environment.

### The workflow

In an app made from the Vue or Swift template, [the template
scripts](#one-command-per-worktree-the-template-scripts) run steps 1–3 and
the delete in one command each. The steps by hand:

1. **Create the child from the branch's checkout.** Confirm the header names
   the parent environment first (`primitive env show`).

   ```bash
   primitive env use dev
   primitive apps children create feature-x
   ```

   `create` copies the parent's settings and secrets, registers the child as
   this checkout's machine-local environment `feature-x`, and selects it. It
   pushes nothing: its last line names the push to run once the child is set
   up (step 3). `--branch` defaults to the current git branch. Exit code 2
   means the child was created but isn't registered on this machine: run
   `primitive env use feature-x` to attach it, and don't create it again.
   Exit code 1 means no child was created.

2. **Set up what isn't copied.** Users, databases, blobs and other app data
   are not copied: the child starts empty. An
   `invite-only` parent's `mode` carries over, so the child admits nobody —
   even a whitelisted `testAccountBaseEmails` address is stopped at the
   email step (waitlisted or rejected, exactly like a normal signup) until
   it's added directly with `primitive users create`; see [Test User
   Sign-In](AGENT_GUIDE_TO_PRIMITIVE_AUTHENTICATION.md#test-user-sign-in-per-app-whitelist).
   Otherwise, sign in to the child to create your user, then seed the data
   the change needs to be tested against: create and seed the databases it
   needs (`primitive db3 create`, `primitive db3 records save`). A database
   created on the child has its own id, so any var that names a parent
   database's id needs the child's id instead. Every admin of the parent can already
   administer the child. Secrets the branch adds are set on the child with
   `primitive secrets set`. Config vars whose value belongs to the child —
   its database ids, URLs containing its app id, its origins — go in its
   override file (see Reference), set before the first push:

   ```bash
   primitive --env feature-x config set vars DB_ID=01M4VFW6B2WANJXA58FG810HDX
   ```

3. **Push the tree into the child**, with the command `create` printed:

   ```bash
   primitive --env feature-x config push --yes
   ```

4. **Iterate.** With the child selected, `config push`, `config diff` and
   `config pull` act on the child, and the app template's dev, test and
   codegen scripts resolve to it with no other setup. Edit the TOML, push, test,
   repeat. Before declaring the work done, merge the base branch in and push
   once more so the child is tested against the parent's current
   configuration.

5. **Merge, then apply to the parent.** After the branch merges, switch back
   and push the merged tree to the parent. Set any secret the branch added on
   the parent first, so the pushed configuration never references a secret
   the parent lacks.

   ```bash
   primitive env use dev
   primitive secrets set NEW_KEY --value <value>   # only secrets the branch added
   primitive config diff
   primitive config push
   ```

6. **Delete the child** once the parent has the change, or when the work is
   abandoned. Deleting removes its data and this checkout's registration.
   An admin of the parent deletes the child with `write`, so `apps children
   delete` needs no step-up: every child app is `internal`.

   ```bash
   primitive apps children delete feature-x --yes
   ```

A teammate, or another of your worktrees, attaches an existing child with
`primitive env use feature-x`.

### One command per worktree: the template scripts

Apps made from the Vue and Swift templates bring a child up for a branch, and
tear it down, with one command each. Run them with the parent environment
selected (or a sibling child, whose parent is then used):

```bash
pnpm child:up feature-x --port 5174   # Vue; --port defaults to 5173
pnpm child:down feature-x
scripts/child-app.sh up feature-x     # Swift
scripts/child-app.sh down feature-x
```

`up` creates the child, or attaches or resumes one that exists, checks that
`--env feature-x` resolves to that child, runs the app's
`scripts/child-app-init`, pushes the tree, allows the Vue dev server's
`http://localhost:<port>` origin, and selects the child. Every step is safe
to repeat, so rerunning `up` resumes an interrupted run. A Swift app is then
rebuilt so `primitive.json` names the child. `down` checks the child's
environment the same way, runs `scripts/child-app-teardown`, then deletes the
child and its local state; when the child was selected, `down` selects its
parent, so the next command targets the parent app.

The two hooks are the app's own code; the templates ship neither. Add one as
an executable file when the app needs it:

- **`scripts/child-app-init`** seeds what a fresh child needs: users,
  databases, the child's own config vars (`primitive config set vars
  KEY=value`). It runs before the first push because a function caches the
  config vars it reads, and on every `up`, so it must be safe to repeat.
  Seeding that needs a schema pushes it first: a typed `primitive db3 create
  --type <type>` needs the type, and `primitive users create
  --initial-properties` needs the user-properties schema. Push them from the
  hook before seeding:
  `primitive --env "$PRIMITIVE_ENV" config push --only user-properties,db3-type/<type> --yes`.
- **`scripts/child-app-teardown`** revokes or deletes anything the child
  created outside the platform — third-party connections, webhooks, external
  buckets. That cleanup is the app's responsibility: deleting the child
  doesn't reach those services. `down --skip-teardown` deletes the child
  without running the hook and leaves them behind.

Each hook runs from the app root with `PRIMITIVE_ENV` (the child's local
environment name), `CHILD_APP_ID`, `CHILD_APP_SLUG` and `PARENT_ENV` set.
The Vue `up` also passes the init hook `CHILD_APP_PORT`, its `--port` value
(default 5173), for anything that needs the child's dev origin before the
push. Address the child through `PRIMITIVE_ENV` or `--env`, never through the
selected environment: a hook may change the selection, and the scripts don't
rely on it afterwards. A hook that exits non-zero stops the script before the
push (`up`) or the delete (`down`); a hook that exists but isn't executable
is an error.

**Gotchas**

- A child's slug must not be the name of a committed environment in
  `primitive/config.json`: `up` refuses it before anything runs.
- `down` refuses a child that isn't registered on this machine, since its
  teardown hook couldn't act on it; attach it with `primitive env use <slug>`
  first, or pass `--skip-teardown`.
- An exported `PRIMITIVE_ENV` outranks the selection `up` writes; `up` says
  so when it's set.

### Reference

```bash
primitive apps children create feature-x   # create, register and select it
primitive apps children list                # this app's children
primitive apps children get feature-x       # one child, and its local status
primitive apps children delete feature-x --yes
```

`create` takes `--branch <name>` (default: the checkout's current git
branch), `--idle-days <n>` (7–30), `--no-secrets`, `--no-use` and `--json`.
It fails closed: a create that errors on the server leaves no child behind.
`--json` prints one document whose `nextStep` is the command to run next.

A child's own var values live in `primitive/<env>/vars.<slug>.override.toml`,
a flat `KEY = "value"` table beside `vars.toml`:

```toml
# primitive/dev/vars.feature-x.override.toml
REFERENCE_DB_ID = "01M4VFW6B2WANJXA58FG810HDX"
WEB_ORIGIN = "https://feature-x.example.com"
```

With the child selected, `config push` sends `vars.toml` with the override's
keys replacing or adding to it, `config diff` compares against those values,
`config pull` writes differing server values into the override (never into
`vars.toml`), and `config set vars KEY=value` edits the override. The parent
and other children never read it. It is git-ignored
(`primitive/*/*.override.toml`), and `apps children delete` removes it.

**Gotchas**

- The override cannot remove a var: every `vars.toml` key reaches the child.
- A running function version caches the config vars it reads. Adding an
  override to a child whose functions are already pushed can leave them
  reading the old values until each one is pushed as a new version (any
  change to its code or TOML) or its running instance is recycled on its
  own; `config push` prints a note when a changed var left a function's
  version unchanged. Set the child's vars with `config set vars` before its
  first push to avoid it.

A child shares its parent's `primitive/<env>/` tree but keeps its own
sync-state baseline and snapshot backups — `config pull`, `push`, and `diff`
on a child never touch the parent's committed state. With a child selected,
those three commands act on the child itself, but every `apps children`
command acts on its **parent**, so running `create` again makes a sibling,
not a grandchild. A pull on a child never writes `[app].name`, so a branch
merged back into the parent's tree keeps the parent's name.

`primitive env use <name>` selects a committed environment or an existing
local entry as usual; otherwise it looks the name up as a child slug of the
current environment's app, and if found, registers it and selects it in one
step. It refuses an unknown slug, and refuses a known one only when that
child's app id is already registered here under a different name.

A child uses its server's login and step-up, which reach it through the
parent's pin; it has none of its own. `login` or `logout` in any environment
on that server signs in or out all of them, and names them.

`primitive apps list` shows parent apps only; `--all` includes children.
Deleting a parent with children is refused, naming them;
`primitive apps delete <app-id> --with-children` deletes each child, then the
parent, stopping before the parent on the first child it can't delete. A
plain login deletes the children; the parent needs an `admin` step-up unless
it is `internal`.

An agent's MCP `consentUrl` or view `scriptUrl` written as a path resolves on the child's
preview origin, or on the `baseUrl` copied from the parent while it has none. The child's first
push is checked against that copied address, so the parent needs a `baseUrl` its
`allowedOrigins` lists; once `apps children add-preview-origin` registers an origin the agent
uses it, with no second push.

See the deploying guide's [Preview a branch against a child app](AGENT_GUIDE_TO_PRIMITIVE_DEPLOYING.md#preview-a-branch-against-a-child-app)
for previewing a child's front end.

## Test and production apps

An app with real users commonly runs two apps on the production server from one codebase: `prod-test`, for trying a change against real infrastructure before it reaches anyone, and `prod`, the app your users are on. Give the test app its own committed environment — not a [child app](#child-apps): a child expires, and the point of this one is that it stays around for the whole team and CI to reach.

```bash
primitive env add prod-test --api-url https://primitiveapi.com --app-id app_...
primitive env add prod      --api-url https://primitiveapi.com --app-id app_...
```

Each environment gets its own config directory, `primitive/prod-test/` and `primitive/prod/`. Within that pair, some files are your app's logic and belong in both, byte for byte; others are what makes each one its own app and belong in exactly one:

| Shared between the two trees | Per app |
| --- | --- |
| `functions/` | `app.toml` |
| `db3-types/` | `vars.toml` |
| `prompts/` | `email-templates/` |
| `schemas/` | Secrets (`primitive secrets set`) |
| `integrations/` | `[cors].allowedOrigins`, `[auth].emailRedirectUris`, and any other origin or redirect URI `app.toml` names |
| `blob-buckets/` | |
| `user-properties.toml` | |

Server functions, database types, prompts, shared schemas, integrations, blob bucket definitions and user property declarations are the behavior you're testing, so the test app needs exactly what production has. The per-app files are what tells the two apps apart: each has its own secrets, its own config vars (a test app's `vars.toml` can point at a sandboxed external API where production's points at the real one), its own email template overrides, and its own trusted origins and redirect URIs — a test app's web build runs on a different origin than production's, so pushing production's `allowedOrigins` or `emailRedirectUris` to the test app (or the reverse) trusts the wrong host.

A shared prompt that points at your web app, such as an agent's MCP `consentUrl`, names a path (`"/connect-assistant"`). Each app puts its own `[app].baseUrl` in front, so set `baseUrl` in both `app.toml` files; see the agents guide's [Marking a tool for MCP](AGENT_GUIDE_TO_PRIMITIVE_AGENTS.md#marking-a-tool-for-mcp).

**The loop.** Edit and push against `prod-test` — or, for one branch, a [child](#child-apps) of it — and test there. Once the change is good, copy the shared directories and `user-properties.toml` into `primitive/prod/`, leaving that tree's `app.toml`, `vars.toml`, `email-templates/` and secrets untouched:

```bash
for dir in functions db3-types prompts schemas integrations blob-buckets; do
  rsync -a --delete "primitive/prod-test/$dir/" "primitive/prod/$dir/"
done
cp "primitive/prod-test/user-properties.toml" "primitive/prod/user-properties.toml"
primitive config push --env prod
```

**Before a production deploy**, check the two trees still agree on everything shared:

```bash
for dir in functions db3-types prompts schemas integrations blob-buckets; do
  diff -rq "primitive/prod-test/$dir" "primitive/prod/$dir"
done
diff "primitive/prod-test/user-properties.toml" "primitive/prod/user-properties.toml"
```

No output means the two apps run the same server logic. Any reported difference is a change one tree has that the other doesn't — reconcile it before you push to `prod`. See the deploying guide's [A test app and production](AGENT_GUIDE_TO_PRIMITIVE_DEPLOYING.md#a-test-app-and-production) for the client side of the same split.

## Authoring

```bash
primitive config fields function
primitive config create function order-intake
primitive config set function/order-intake function.description="Order intake"
primitive config push --only function/order-intake
```

`fields` lists accepted keys, types, and defaults. `create` scaffolds a file;
`set` changes scalars locally. Edit arrays and tables directly. Use native
TOML tables for schemas and other structured values.

`--only` accepts `<type>/<key>`, `app`, or `var/<key>`. Secrets and resource
creation use their own commands; service configuration uses files and push.

## Directory map

```
primitive/<env>/
  app.toml                        # App settings
  vars.toml                       # Config vars for this environment
  vars.<child>.override.toml      # A child app's own var values (git-ignored)
  prompts/*.toml                  # Managed prompts
  prompts/{key}.tests/*.toml      # Prompt test cases
  integrations/*.toml             # External API integrations
  integrations/{key}.tests/*.toml # Integration test cases (fixture files in integrations/{key}.tests/{case}/)
  functions/*.toml                # Server functions ([function] + [function.triggers.*])
  functions/{key}/**              # Function sources (the `entry` its TOML names)
  functions/*.d.ts                # Generated by config push (see Functions directory below)
  functions/generated/*.generated.ts # Generated: typed client invokers, one per function
  functions/tsconfig.json         # Scaffolded once: wires sources + declarations together
  db3-types/*.toml                # Database types: [type], [models.*], [triggers.*]; pushing one updates every database of it
  schemas/*.toml                  # Shared shapes: [defs.<Name>] tables, JSON Schema or a field table, referenced as schemas:<file>#/$defs/<Name> or ref = "schemas.<file>.<Name>"
  blob-buckets/*.toml             # Blob bucket configs
  email-templates/*.toml          # Email template overrides
```

### Functions directory

`functions/<key>.toml` and the TypeScript its `entry` names are yours. Everything else under `functions/` is written by `config push` (and by `primitive functions codegen`, which writes the same files without pushing; `--check` exits non-zero when they are stale — the CI form; both refuse a schema push would refuse, with push's message):

- `primitive.d.ts` — every generated type, one namespace per family: `Schemas.<Def>` for each `schemas/*.toml` def, `Functions.<Key>Input` / `Functions.<Key>Output`, `Prompts.<Key>PromptOutput` and the agent types, `Db3.<Model>` (and `Db3.<Model>Row` / `Db3.<Model>Declared` for a projection a schema refs), and `UserProperties`. A ref is a reference to its target's one declaration. Import with `import type { Functions, Schemas } from "./primitive"`. It types `defineFunction`, `ctx.prompts.run`, `ctx.db3` and `ctx.users`.
- `primitive-functions.d.ts` — the `primitive-functions` module's own types.
- `generated/<key>.generated.ts` — typed client invokers (both `invoke` and `start`), each exporting a `<Type><Field>Values` list per enum it types; `primitive functions codegen -o <dir>` writes them elsewhere. A field that is exactly a shared `schemas/` enum is typed `<Name>`, imported from `generated/shared-enums.generated.ts` (written only when an invoker uses one; it exports `<Name>` and `<Name>Values`, and the per-use list is a deprecated alias of `<Name>Values`). A function keyed `shared-enums` is refused while that file is written. `--lang swift` emits Swift, plus `Primitive.generated.swift`: each `schemas/` def, prompt output type and referenced db3 row, declared once and referenced by name from the per-key files.
- `generated/schema-defs.generated.ts` — the type and compiled schema of each `schemas/` object def a db3 JSON field refs, written only when one does; the web models generated with `js-bao-codegen-v2 --schema-defs-import <specifier>` import it (see [Databases](AGENT_GUIDE_TO_PRIMITIVE_DATABASES.md)).
- `tsconfig.json` — scaffolded once, then yours; wires the sources and declarations into one program.

Generated on every push, and none of it is sent to the server; see [Server Functions — Pushing](AGENT_GUIDE_TO_PRIMITIVE_SERVER_FUNCTIONS.md#pushing) for the rewrite rule, the tsconfig repair, and `codegen --check`.

See [Server Functions](AGENT_GUIDE_TO_PRIMITIVE_SERVER_FUNCTIONS.md) for
function declarations and trigger configuration.

A pushed function or prompt keeps the shapes it inlined until it is pushed
again: `schemas/` defs, db3 models, and for a prompt, other prompts' and
functions' schemas. `config diff` names each one that has since changed on the
server, as `pinned to schemas/<file>.toml#<Name> (older)`,
`pinned to db3-types/<type>.toml#<model>/<projection> (older)`,
`pinned to prompts/<key>.toml#<target> (older)` or
`pinned to functions/<key>.toml#<input|output> (older)`, `(removed)` when the
file no longer declares the def or model, or `(deleted)` when it was deleted;
`--json` lists them as the row's `pins`, each with its `family` (`schemas`,
`db3`, `prompt` or `fn`). Push the function or prompt again to pick up the
current shape.

`config diff` also previews each schema a push changes, under its function,
prompt or `schemas/` row: `<slot>: <class> — <changes>`, `<slot> refs: …` (a
db3 ref with its projection) and `types: <Namespace>.<Name> +n/−n lines` for each
declaration of `primitive.d.ts` that changes. Each schema's changes are classified as `additive`, `tightening` or `breaking`:
`breaking` is a narrower `type`, `enum`, `required`, `properties`, `items`,
`format` or ref, any edit inside `oneOf`, `anyOf` or `allOf`, or a schema the
push clears; `tightening` is a narrower bound or flag (`minimum`, `pattern`,
`nullable` removed). A target row (a `schemas/` file, db3 type, function or
prompt) prints `dependants:`, the objects pinned to it, server-only ones
marked. `--json` carries these as `schemas` (`slot`, `class`, `changes`,
`refs`, `declaration`) and `dependants` (`type`, `key`, `slot`, `state`,
`inTree`). A reffed member is a reference (`price: Schemas.Money`), so a def
change shows on the `schemas/` row's `Schemas.<Def>` declaration, not as a
changed line of the declarations using it. The preview never blocks a push.

`config push` pushes db3 types first, then `schemas/` files, and each prompt after the
`schemas/` files, prompts and functions its schemas ref, even when that puts a
chat prompt after the functions leg. `--only prompt/<key>` also pushes the
prompts and `schemas/` files the selection refs; a function it refs must be
selected or already on the server.

## App settings

Edit `app.toml` and use `primitive config push --only app`. Its sections are
`[app]`, `[auth]`, `[cors]`, `[invitations]` and `[clients.<platform>]`.
`[app].name` and `[app].mode` are required. See the authentication guide for
sign-in settings.

`[app].protection` is the app's protection level, one of
`default`, `protected` and `internal`: `protected` for an app with real users,
`internal` for a throwaway app (every child app is `internal`). Only the app's
console owner changes it; a push from anyone else
that would change it fails with `PROTECTION_OWNER_ONLY`, and a child's level
cannot change (`PROTECTION_FIXED_ON_CHILD`). A file without the line pushes
`default`. The deprecated `protected = true` still reads as
`protection = "protected"`; `primitive config pull --only app` rewrites it. On a `protected` app a login's
writes need a step-up; see
[Admin access](#admin-access-scopes-step-ups-and-ci-sessions).

`[app].signedOutAccess = true` lets callers who are not signed in invoke the
app's functions that declare `public = true`, or `public` as a table of
options such as `{ cacheSeconds = 60, cors = "*" }` (see the server functions
guide's "Callers who are not signed in"). Off by default; a file without the
line pushes `false`.
`[app].signedOutCeiling` caps those calls per hour across the app, 0 to
10,000,000 (0 refuses all); a file without the line clears it, back to the
provisional default of 10,000.
`[app].turnstileSiteKey` is the public Turnstile site key a page renders the
widget with, for functions whose `public` table sets `turnstile = true`; 1–100
characters of `A-Z a-z 0-9 _ -`. Pulled only when set; a file without the line
clears it.
`[app].iconUrl` (an absolute `https:` URL, at most 2,048 characters, no
username or password) and `[app].brandColor` (`#` and six hex digits, stored
lowercase) brand the app: `GET settings/sign-in` and `getAuthConfig()` return
them, and the invitation preview returns the icon as `appIconUrl`. The web
template's `AppIcon` (login page and sidebar), the console and the CLI login's
approval page draw the icon, else the first letter of the app's name on the
color; for a fixed picture in the web template, replace `<AppIcon>` with an
`<img>`. A bad value is refused (`INVALID_ICON_URL`,
`INVALID_BRAND_COLOR`); pulled only when set; a file without the line clears it.

`[app].allowFieldRemoval = true` lets `config push --allow-field-removal`
push database type changes that would make stored records unreadable (see the
databases guide's "Changing a type"). The flag reads the setting as stored
before the push, so enable it in one push and use it in the next; that push
keeps the stored setting when the file has no line, so the line need not be
committed. Pulled only when set; a push without the flag and without the line
clears it.

`[app].untypedDb3Create = "admins"` keeps creating databases with no type to
console admins and server functions; a member is refused `DB3_CREATE_ROLE_REQUIRED` (see the
databases guide's "Who creates a type"). `"members"` or no line is every member; pulled only when
set, and a file without the line clears it.

`[clients.<platform>]` declares which versions of the app are current on a
platform. Keys: `latest`, `minRecommended`, `minRequired`, `updateUrl`,
`enforce`, and `[[clients.<platform>.backendOverrides]]` tables. See
[Client Versions](AGENT_GUIDE_TO_PRIMITIVE_CLIENT_VERSIONS.md) for the grammar,
`enforce`, the confirmations a push asks for, and overrides.

Removing a managed setting clears it or restores its default. Keep explicit
values when a feature must stay disabled, especially
`emailSignInEnabled = false`.

## Gotchas

### Push failures

Preflight validates files before changes are applied. A `function` check
includes entry, capabilities, and trigger settings. Any local validation
failure aborts the push.

Pushing a function or a `schemas/` file needs `primitive-admin` 1.3.0 or
newer. The server refuses an older CLI's push with `CLI_VERSION_TOO_OLD`, or
`COMPILED_PAYLOAD_REQUIRED` when it carries no compiled schemas; update the
CLI that actually runs the push. In a project with the `package.json`
dependency, that is `pnpm add -D primitive-admin@latest`. Through the Swift
template's script, it is the copy the script resolves: the one
`PRIMITIVE_CLI` names, else the installed `primitive` (update it with the
package manager that installed it), and the version in
`.primitive-cli-version` only when there is neither. Outside a project, or
for the global install itself, update it with the package manager that
installed it (`pnpm add -g primitive-admin@latest` or
`npm install -g primitive-admin@latest`). Then push again.

Apply is incremental: missing secrets, app limits, or conflicts can fail after
other changes succeed. There is no rollback. Resolve the reported problem and
push again; applying successful changes again is safe.

A warning starting `platform transition <name>:` means a pushed `schemas/` file
or function uses a form the platform is replacing. The push succeeded; the line
names the call site and its replacement. Make that change and push again.

### Drift and conflicts

Server-only edits are reported as drift; edits on both sides produce conflicts.
Pull takes the server’s values. Use `--force` only to deliberately overwrite
remote changes. `diff --json` is available for automation.

`app.toml` is written only over the settings the push compared it with,
`--force` included. If the settings change on the server in between (a save in
the console), the push fails for `app.toml`, writes none of it and exits
non-zero; push again, and the change is reported as drift.

Keep `.sync-state.json` committed with configuration. If an external deletion
leaves an entry pointing to a missing object, remove that object’s state entry
before pushing to recreate it. Pull also reconciles state and rewrites every
file that differs from the server; preserve local edits first. A file `diff`
reports as in sync keeps its bytes, comments and key order included.

### Deletion and availability

- Remove a managed field to clear it or restore its default on push.
- Remove a file and push with `--prune` to permanently delete its managed
  server object. Ordinary push leaves it in place.
- Pull removes previously managed files whose objects were deleted remotely.
  It preserves uncommitted changes; `--no-prune` preserves all local files.
- Use `disable` and `enable` for availability. Do not put object `status` in
  TOML. A prompt configuration’s `[[configs]] status` remains TOML-owned.
- Archive preserves a function, integration, or prompt and its key. To reuse
  the key, pull, prune the archived object, then add it again.
- Pruning a function, integration, or prompt needs `admin`. Run
  `primitive login --step-up --scope write,admin` first; without it the push
  stops before applying anything.

Review prune output before confirming. Prune skips objects edited on the
server or still referenced; any other refused delete fails the push. `--yes`
skips confirmation for an already-reviewed automated operation.

### Restore a pull

Pull saves a local snapshot retained for 28 days. Revert replaces the config
directory, so inspect local edits first:

```bash
primitive config revert --list
primitive config revert --snapshot <id>
primitive config diff
```

### Test cases

A `<key>.tests/<case>.toml` filename identifies the case. Reference the
configuration and judge prompt by name — `configName`, `evaluatorPromptKey`,
`evaluatorConfigName` — so the file works unchanged in every app. Push changes
before running tests: runners use registered server cases, not local files.
Delete a case file and push with `--prune` to remove it. A prompt's default
judge is `[prompt] defaultEvaluatorPromptKey`, a prompt key the app has or the
same push creates; `""` clears it and an absent key leaves it unchanged.

## Secrets and email

Store credentials with `primitive secrets set` and reference
`{{secrets.KEY}}` in TOML. See the App Secrets guide.

Email overrides live in `email-templates/<emailType>.toml`. A `[template]`
requires `emailType` and `subject`; `htmlBody` and `textBody` are optional.
`htmlBody` HTML-escapes each `{{variable}}`; `textBody` inserts it as written.
Use `email-sign-in` for sign-in email, retaining its code and expiry variables.
Delete an override and prune it to restore the built-in template.
`primitive email-templates preview <type> [--vars '<json>']` renders the
server's saved template with the type's sample values, `--vars` overriding
them, without sending. It does not render a local file: push first.

## Admin access: scopes, step-ups and CI sessions

Every CLI login and token is an admin session with a scope, optionally pinned
to some apps. A plain `primitive login` holds the default scope:
`read`, `write`, `data:read` and `data:write`. In a project it is pinned to the
project's apps: the app of every environment in `primitive/config.json` on that
server, and their child apps. The project stores one login per server, which
every environment on that server uses; an environment on another server needs
`primitive -e <env> login`. `primitive login --app all` asks for every app the
user is an admin of; outside a project a login needs `--app all` or
`--app <ids>`. `primitive whoami` shows the user, server and app a command run
from the current directory uses, the session's kind, scope and pins, and the
user's app creation limit and app counts;
outside a project the server is `PRIMITIVE_SERVER_URL` or the default and there
is no app. Outside a project `apps list`, `apps delete`, the `usage` reads
given an app id (`usage get <app-id>`, `--app`), `auth passkeys`,
`auth sessions list|revoke`, `auth set-name` and `auth set-email` run against that server with its
login; every other command needs a project. Every login, step-up and CI session is
granted only when the user signs in on the login page and presses Approve there,
after checking that the match code it shows matches the one in the terminal, so
an agent cannot complete one alone; ask the user to approve it.

The scopes are `read`, `write`, `admin`, `data:read` and `data:write`:

| Scope | Allows |
|---|---|
| `read` | Listing and reading configuration, a member's access tokens and MCP connections (never a token's value), groups, collections and their members, a database's own row, and the databases and documents a user holds or was given |
| `write` | Changing configuration, setting and deleting secrets, raising the protection level, deleting an `internal` app you're an admin of, deploying and activating functions and prompts, changing groups, collections and their members, creating and renaming databases, moving who holds a database, group or collection, inviting users, revoking a member's access tokens and MCP connections, rebuilding, reconciling and setting the limits of the user index |
| `data:read` | Reading database records, files and sharing (admin API, app API, WebSocket) |
| `data:write` | Changing database records and files, sharing a database |
| `admin` | Deleting `default` and `protected` apps, users and (with `data:write`) databases, removing collaborators, minting a member's access tokens, creating a member's MCP connections, hard deletes, lowering the protection level from `protected` |

None implies another; a command needs every scope its route declares. The
data scopes guard direct access only: a token holding `write` can deploy and
activate code, and that code reads and writes the app's data whatever the
token's data scopes are.

**Protected apps.** On an app whose level is `protected`, anything beyond
`read` and `data:read` needs a step-up pinned to that app, even from a login
pinned to it; a pinned CI session needs none. Only the app's own level counts,
so writing to the `internal` child of a protected app needs no step-up. On a
`default` or `internal` app, a step-up is only for what needs `admin`. Lowering
the level from `protected` also needs `admin`.
An admin of an `internal` app deletes it with `write`, and its databases with
`data:write`, with no step-up (an admin of a parent app counts for its child
apps); anyone else needs `admin`.

A pin also reaches the pinned app's child apps: a login pinned to an app
creates its children (with no step-up, even under a `protected` parent) and
lists them with it. A pin on a child app does not reach its parent.

**Step-up.** A step-up is a 15-minute session holding exactly the scopes the
command needs, pinned to the environment's app (`--app <id>` pins another).
Ask the user to run the command a refusal prints:

```bash
primitive login --step-up --scope write --app <app-id>
primitive login --step-up --scope admin
primitive login --step-up --scope admin,data:write   # before primitive db3 delete
```

Deleting a `default` or `protected` app, removing a
collaborator, and lowering the protection level need
`admin`; deleting a database of a `default` or `protected` app needs `admin`
and `data:write`. A step-up holds `admin` only when asked for. The login page
asks for Approve, and Google re-prompts for `admin`. A
command refused for lacking `admin`, or by a protected app, retries once with
the stored step-up; `primitive logout` ends both. A step-up ends when the login
it was made from is revoked or expires.

**Primitive Console.** A user who signs in to Primitive Console
(`console.primitiveapi.com`) gets a session scoped the same way: `read`,
`write` and `data:read` by default, pinned to no app — it reaches every app
they're an admin of. `admin` comes only from a step-up, pinned to the app
they're working in — an action that needs it asks in a prompt on the
page, opens the check in a new window and is carried out once it succeeds,
with nothing written first — and it lasts 15 minutes, the same as a CLI step-up.

**A narrower token** for a script or an agent, at most 1 hour:

```bash
primitive token --scope read --app <app-id> --ttl 15m
```

It prints with no browser when it is no wider than the login, and opens the
approval page otherwise. `primitive token --step-up --scope <list>` prints a
step-up, always after approval.

**CI sessions.** Create one from your own login, then run the CLI with the
printed token in `PRIMITIVE_TOKEN`; no credentials file is needed:

```bash
primitive auth sessions create --name deploys --scope read,write --app <app-id>
PRIMITIVE_TOKEN=<token> primitive config push
```

A session from `primitive auth sessions create` lasts 90 days, at most 1 year.
It is always pinned, never holds `admin`, and cannot be refreshed or derive
tokens. So it cannot delete a database of a `default` or `protected` app; have
a server function make an unattended delete. To log in as yourself without a
browser, pipe a refresh token on stdin:

```bash
primitive token --refresh | primitive -e <env> login --token-stdin
```

`primitive token --refresh` hands off a separate login and prints its refresh
token, which works once. A login's refresh token is replaced on every refresh;
presenting a replaced one ends the login.

**Sessions.** Every login, step-up and CI session is listed and revocable:

```bash
primitive auth sessions list
primitive auth sessions list --status active
primitive auth sessions revoke <session-id>
```

`--status` (`active`, `pending`, `expired`, `revoked`) filters the list. A
filtered page can be short or empty while more follow: keep passing the
printed `--cursor` until there is none.

When an admin's sign-in is reset, every session they hold is revoked; they run
`primitive login` again and create new CI tokens.

**Display name.** `primitive auth set-name "<name>"`, or
`PATCH /admin/api/me` with body `{ "name": "<name>" }`, changes the caller's
own console display name; the route answers as `GET /admin/api/me`. The name is trimmed, 1 to 200 characters; any other body
field (`email`, `role`, …) is refused 400 `INVALID_PROFILE` and nothing is
written. It needs `write` and an unpinned login (`primitive login --app all`):
a pinned token gets `APP_NOT_PINNED`, one without `write` gets
`INSUFFICIENT_SCOPE`.

**Email address.** `primitive auth set-email` {{ status: cli:auth set-email }} changes the caller's own
address. A person has to finish it in the browser: they sign in again, type the
new address and enter the code sent there, while the command waits: 10 minutes
for the sign-in, and 10 more from then to change the address. Sessions, CLI
logins and CI tokens keep working. It needs an unpinned login. An agent cannot
complete it alone: ask the user to run it. No route sets an address directly; `PUT /admin/api/profile` with a different `email` is
refused 400 `ADMIN_EMAIL_CHANGE_REFUSED`.

**Refusals.** A refused command answers 403 with a `code` and, for a missing
scope or pin, prints the `primitive login …` command that grants it. A login
that can no longer be refreshed answers 401 instead:

| `code` | Means | Do |
|---|---|---|
| `INSUFFICIENT_SCOPE` | The login lacks a scope the route declares (`details.missing`) | Ask the user to run the printed `primitive login …` command |
| `APP_NOT_PINNED` | The login's pins do not reach the app or route named | Confirm the command targets the intended app (`primitive whoami` shows the pins), then ask the user to run the `primitive -e <env> login` the error names, or the printed command |
| `PROTECTED_APP_STEP_UP_REQUIRED` | The app is protected; the login is neither a step-up pinned to it nor a CI session | Ask the user to run the printed `primitive login --step-up …` command, then retry |
| `PROTECTION_OWNER_ONLY` | Only the app's console owner changes the protection level | `primitive config pull --only app` if `app.toml` is stale; otherwise the owner |
| `PROTECTION_FIXED_ON_CHILD` | A child app's level is always `internal` | Change the level on the parent |
| `SESSION_UNSCOPED` | A 401 on refresh: the login predates scoped sessions | Ask the user to run `primitive login` |
| `SESSION_REVOKED` | A 401 on refresh: the login was revoked; `details.reason` is `refresh_token_reuse`, `parent_revoked`, `handoff_contested` or `sign_in_reset` when the server ended it | Ask the user to run `primitive login` (for `handoff_contested`, rerun `primitive token --refresh`) and check `primitive auth sessions list` |

### Gotchas

- **`write` deploys code that reaches data.** A `read,write` CI session cannot
  read data itself but can deploy a function that does. Grant `write` only
  where deploying is intended.
- **A parent pin reaches its child apps.** A token pinned to an app can create
  that app's children and change them with the scopes it holds.
- **A printed `--app` does not mean the app is protected.** `APP_NOT_PINNED`
  and `INSUFFICIENT_SCOPE` print it too; act on the `code`.
- **A pushing CI session needs `read` too.** `config push` reads the app's
  settings before it writes them; give a pushing session `read,write`.
- **Never copy a credentials file, or store a printed refresh token.** A
  replaced refresh token ends the login when presented, and a token from
  `primitive token --refresh` works once. Move a login with the
  `token --refresh | login --token-stdin` pipe; give a pipeline a CI session.
- **Keep every CLI sharing a login current.** An older CLI running a
  long-lived command, or its `token --refresh`, on a login a newer CLI made can
  end that login.
- While `PRIMITIVE_TOKEN` is set it takes precedence over the stored login,
  and `primitive auth sessions create` is refused. Unset it to create sessions.
- **A server older than the CLI cannot pin a login.** The CLI stores nothing
  and names the apps it asked for; there, ask the user for
  `primitive login --app all`.

Target the environment explicitly in automated pushes. Keep tokens out of
configuration files and logs.
