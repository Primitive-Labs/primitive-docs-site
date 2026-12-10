# Agent Guide to Primitive Multi-Client Apps

Web and native clients share one Primitive app: an app ID, environments, server configuration, and database schemas. Each client builds and deploys independently.

## Scaffolding it

```bash
primitive init my-app --platform web,ios   # one app, both clients, one repository
primitive init my-app --platform web       # one client: the flat standalone layout
primitive init my-app --platform web,android   # a web client and an Android client
```

The command creates one app and repository. Selecting several platforms creates one directory per client (`web/`, `ios/`, `android/`); selecting one creates the client at the repository root. Pass `--skip-install` to defer dependency installation.

## The layout

```
<repo>/
  primitive/config.json           # the environments: apiUrl + appId per environment
  primitive/<env>/                # exported server config (functions, db3-types/, app settings)
  AGENTS.md                       # app-wide: this layout
  web/                            # Vue client: its own package.json, .env, AGENTS.md
  ios/                            # SwiftUI client: its own Package.swift, primitive.json, AGENTS.md
  android/                        # Kotlin + Compose client: its own Gradle build, AGENTS.md
```

### Gotchas

- **One git repository, at the root.** No `.git` inside a client.
- **One `primitive/`, at the root.** The project config (`config.json`) and each environment's exported server config live there, shared by every client. `.primitive/` holds machine-local CLI state (credentials, the selected environment) and is gitignored. A client owns neither.
- **No root `package.json` and no workspace file.** The clients are independent projects sitting side by side, not a monorepo — each installs, builds, tests and deploys on its own.
- **No symlinks.** Every shared file is read in place by path.

## Adding a client to an app that already exists

Run init from inside the repository, pointing at the new client's directory:

```bash
cd my-app
primitive init ios --platform ios     # or just `primitive init --platform ios`
primitive init android --platform android
```

Init uses the app and selected environment from the nearest `primitive/config.json`, installs the client exactly as its template ships it, and leaves new files uncommitted for review. A web client's codegen already reads `db3-types/`. A Swift client builds with no data model until you point its `bao-codegen.json` at the type files (below); init prints the value for the client's directory.

Non-interactive (CI, scripted setup) — `.primitive-init.toml`:

```toml
action = "add-client"     # the app comes from the project config; name none here
platform = "ios"
```

## Per app vs per client

| Per app — at the repo root | Per client — in its directory |
|---|---|
| `primitive/config.json` (environments, app ID) | Generated code (models, function invokers) |
| `primitive/<env>/` server config | Runtime connection settings (`.env`, `primitive.json`) |
| `primitive/<env>/db3-types/*.toml` (database schemas) | Dependencies, build and test config |
| App secrets and config vars | Deploy configuration |
| The app-wide `AGENTS.md` | The client's own `AGENTS.md` |

Server function and database type **definitions** are per app — they live in the sync tree, and so do the type declarations functions compile against (`config push` writes `functions/primitive.d.ts` into the tree). The **client code** generated from the definitions is per client: run `primitive functions codegen --lang ts -o …` in the web client and `primitive functions codegen --lang swift -o …` in the native one, from each client's own directory, to write each client's typed invokers into its own source tree.

## The database schemas

A database's models are declared once, in `primitive/<env>/db3-types/<name>.toml`. Every client's codegen and `ctx.db3(id, "<name>")` in server functions read those same files, so model and field names never diverge.

Each client points at the type files by path; the `db3-types/` directory covers every kind of database the app opens:

- **Web** — the template's `pnpm codegen` reads every type file in the selected environment's `db3-types/` and generates one `src/models/<type>/` per type, plus a `src/models/index.ts` whose `allModels` holds them all. A `bao-codegen.json` beside the web client's `package.json` narrows that to the types it names, `{ "types": ["notes"] }` (type names, not paths, resolved in whichever environment is generated; each must exist in every environment the client builds for, and a type that names a model through `[type] models` needs the declaring type selected too). Outside the template, `js-bao-codegen-v2 -i ../primitive/dev/db3-types -o src/models` generates the whole directory in one run.
- **Swift** — `bao-codegen.json` at the root of the target's source directory:

  ```json
  { "inputs": ["../../../primitive/dev/db3-types"] }
  ```

  Paths resolve against the target directory. `inputs` takes type files or directories and generates them all with one `GeneratedModels` barrel; `{ "input": "<type file>" }` names one. The template ships `{ "input": null }` and builds with no data model. Set `inputs` only once the directory exists: codegen fails on a path that does not exist, and accepts an existing empty directory. The Swift template's `scripts/codegen.sh` and the SwiftPM codegen plugin read the same file. Elsewhere run `swift-bao-codegen --input <type file or directory> --output <dir>` (`--input` repeatable).

To add or change a model: edit the type file, `primitive config push`, then run each client's codegen (`pnpm codegen` in the web client, `bash scripts/codegen.sh` in the Swift one). Never edit generated model files. See the databases guide (`primitive guides get databases`) for the type file and codegen setup.

## Running CLI commands

Run CLI commands from the root or either client directory. The CLI finds the nearest `primitive/config.json` and uses its selected environment.

## Environments

`primitive env use <name>` selects the environment for the whole repository — one backend/app pair that every CLI command in every client directory then targets. It is an app-wide selection, not a per-client one; there is no such thing as the web client being on `dev` while the native client is on `prod` for CLI purposes.

```bash
primitive env list          # every environment in the project config
primitive env use staging   # this machine's selection (gitignored local state)
primitive -e prod config diff
```

Both clients resolve runtime connection settings from the shared project configuration. Keep any client-specific overrides consistent with that environment.

### Which tree codegen reads

The templates' codegen reads the tree of the environment a build targets. When one environment's tree is a copy of another's (`primitive/prod/` released from `primitive/alpha/`), set `"codegenEnvironment": "alpha"` in `primitive/config.json`: the web `pnpm codegen` and the Swift `scripts/codegen.sh` then read `primitive/alpha/` in every build configuration and run `primitive --env alpha functions codegen`, so a prod build leaves the generated code and the committed Swift file lists unchanged. The connection settings still follow the build's environment.

### Gotchas

- With `codegenEnvironment` set, the Swift `bao-codegen.json` must name paths under that tree: `scripts/generate-models.sh` stops on an entry under another environment's tree.
- The key must name an environment in `primitive/config.json`; every CLI command and both codegen scripts stop on any other value. `primitive env remove` drops it with its environment.
- An older CLI drops the key when it rewrites `primitive/config.json` (`env add`, `env remove`); use `primitive-admin` 1.4.0 or newer, the first CLI that keeps it.

## AGENTS.md ownership

The root `AGENTS.md` describes the app: the layout, what is shared, and where the database schemas are. Each client's `AGENTS.md` describes that client's stack and conventions and ships with its template — it is refreshed by template upgrades, so app-wide facts do not belong in it. When working inside a client directory, read both: the client's file for its stack, the root file for what it shares.
