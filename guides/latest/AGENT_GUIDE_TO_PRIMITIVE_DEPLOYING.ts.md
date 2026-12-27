# Deploying Primitive apps to production

Deploy the web template to its hosting environment, or distribute the native app through TestFlight and the App Store.

## Protect the app

Before real users reach the app, raise its protection level in `app.toml`:

```toml
# primitive/prod/app.toml
[app]
protection = "protected"
```

```bash
primitive config push --only app
```

A CLI login can still read the app, but its writes, such as a `config push` or a deploy, then need a step-up pinned to the app (`primitive login --step-up --scope write --app <app-id>`); a CI session pinned to the app writes without one. Only the app's console owner changes the level. See [Admin access](AGENT_GUIDE_TO_PRIMITIVE_CONFIGURATION.md#admin-access-scopes-step-ups-and-ci-sessions) for the full access rules.

## Web

Build once for the Primitive environment the app serves:

```bash
pnpm build --env prod
```

`pnpm build` runs codegen, the type check and the Vite build, and prints the environment. The build holds no app ID, API URL or WebSocket URL: it writes them to `dist/__primitive/app.json`, and the app reads that file from its own origin at start-up. `--env` beats `PRIMITIVE_ENV` and `primitive env use`; without it the selected environment is built. Never set `VITE_APP_ID`, `VITE_API_URL` or `VITE_WS_URL` in a `.env` file or the shell: the app does not read them, and the build stops if its scripts would contain the app ID.

The same `dist/` runs on either path:

- **Primitive hosting:** `primitive hosting deploy dist --slug <slug>` (see [App hosting](AGENT_GUIDE_TO_PRIMITIVE_APP_HOSTING.md)).
- **A host of your own:** the host contract and the Cloudflare example below.

### A test app and production

Running a [test app beside production](AGENT_GUIDE_TO_PRIMITIVE_CONFIGURATION.md#test-and-production-apps) is building the same tree twice, once per environment, and deploying each build to its own app:

```bash
pnpm build --env prod-test
primitive hosting deploy dist --slug my-app-test --env prod-test

pnpm build --env prod
primitive hosting deploy dist --slug my-app --env prod
```

`--slug` claims each app's own slug on its first deploy; later deploys find that app by id. On Primitive hosting, deploy never uploads `dist/__primitive/app.json` — the origin answers that path itself with the identity of whichever app its slug belongs to, so the same build deployed under either slug comes up as that slug's app. Hosting it yourself has no such layer: the host serves the literal `dist/__primitive/app.json` your build wrote, which is what pins that copy of `dist/` to the app it was built for. Check the server configuration trees agree before the second build — see [Before a production deploy](AGENT_GUIDE_TO_PRIMITIVE_CONFIGURATION.md#test-and-production-apps).

### Hosting it yourself

Whatever serves `dist/` must:

- serve every file of `dist/` at its path, `__primitive/app.json` and `sql-wasm.wasm` included (the client loads the wasm from the site root at start-up; the app reads its identity from `app.json` on every load, before calling the API);
- answer any other path with `dist/index.html`;
- serve `/.well-known/apple-app-site-association` as `application/json` when the build has one (an environment with `iosAppId`);
- be trusted by the app: add the origin to `[cors].allowedOrigins` and `<origin>/oauth/callback` to `[auth].emailRedirectUris` in that environment's `app.toml` (and the callback to the Google web client's redirect URIs with Google sign-in on; a passkey relying party entry for the host with passkey sign-in on), then `primitive config push --env prod --only app`. When the environment declares `webUrl`, `pnpm build --env prod` warns with each entry that origin needs and `app.toml` lacks, as TOML to add; the build still succeeds.

A static host meets that contract with its files and the fallback rule alone, calling the API directly. A host that runs code can also put `createAuthProxy` from `js-bao-wss-client/auth-proxy` in front of the files: `/__primitive/app.json` then gains `authProxyBaseUrl`, and sign-in and refresh go through the origin with the refresh token in a first-party `HttpOnly` cookie.

**Watch out when hosting it yourself:**

- **No proxy:** the refresh token is the API's own `SameSite=None; Partitioned` cookie on the API's domain. A browser without `Partitioned` support (per MDN: before Safari 18.4, and Safari 18.5–26.1) blocks it as third-party, and the user signs in again once the hour-long access token expires.
- **Proxy:** every sign-in reaches the API from the proxy's address (on Cloudflare, one address for all Workers), so failures share one count: 20 failed verifies in an hour refuse sign-in for every user of the app. Set a proxy secret, below, to count each user's own address.

### Example: Cloudflare Workers

`deploy-examples/cloudflare/` is a Worker (`worker.js`) that mounts the auth proxy in front of `dist/`, with its own `wrangler.toml` and `package.json`; `primitive init` already filled in the Worker's name.

```bash
cd deploy-examples/cloudflare
pnpm install                    # Wrangler, in this directory only
pnpm exec wrangler login
```

```bash
pnpm build --env prod
cd deploy-examples/cloudflare
pnpm exec wrangler deploy       # uploads worker.js and ../../dist
```

`wrangler deploy` prints the Worker's origin, `https://<name>.<your-subdomain>.workers.dev`. Check it, then add and push the trust entries above:

```bash
curl https://<origin>/__primitive/app.json
primitive config push --env prod --only app
```

#### Count sign-in limits per user

Store one value as the app secret `PRIMITIVE_AUTH_PROXY_SECRET` and as the Worker secret of the same name; `worker.js` sends it with the browser's address:

```bash
SECRET="pap_$(openssl rand -hex 32)"
primitive secrets set PRIMITIVE_AUTH_PROXY_SECRET --value "$SECRET" --env prod
cd deploy-examples/cloudflare
printf %s "$SECRET" | pnpm exec wrangler secret put PRIMITIVE_AUTH_PROXY_SECRET
```

- The value is `pap_` plus at least 32 characters of `A-Z a-z 0-9 . _ ~ + / = -`, at most 256 in all.
- Rotate by setting a new value in both places. Turn it off with `primitive secrets delete PRIMITIVE_AUTH_PROXY_SECRET` and `wrangler secret delete PRIMITIVE_AUTH_PROXY_SECRET`. Changes take up to about two minutes to apply; until both values match, users share one count.
- In your own proxy, pass `edge: { token, clientAddress }` to `createAuthProxy`, per request. Take `clientAddress` from the connection or a header the host sets itself (Cloudflare's `cf-connecting-ip`), never one a browser can set.
- An app secret set while configuration references the name is refused `409 AUTH_PROXY_SECRET_REFERENCED`; see [App Secrets](AGENT_GUIDE_TO_PRIMITIVE_APP_SECRETS.md).

#### Roll back

```bash
cd deploy-examples/cloudflare
pnpm exec wrangler deployments list
pnpm exec wrangler rollback <version-id>
```

#### Preview a branch against a child app

A [child app](AGENT_GUIDE_TO_PRIMITIVE_CONFIGURATION.md#child-apps) (`primitive apps children create feature-x`) is a copy of the parent app for one branch. `create` does not push the configuration tree: set the child's own var values with `config set vars`, then push the tree into it (the template's `pnpm child:up feature-x` does both). Then three commands:

```bash
pnpm build --env feature-x
cd deploy-examples/cloudflare && pnpm exec wrangler versions upload --preview-alias feature-x && cd ../..
primitive apps children add-preview-origin feature-x <preview-origin>
```

`wrangler versions upload` prints the preview origin; the last command lets the child trust it. The live Worker is untouched.

