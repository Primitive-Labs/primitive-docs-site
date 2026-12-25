# Agent Guide to Primitive Client Versions

A `[clients.<platform>]` policy in `app.toml` declares, per platform, an app's `latest`, `minRecommended` and `minRequired` versions and an `updateUrl`. A built client reports its own version and reads the policy through `client.appVersion`, which computes a status; the Vue and Swift templates use the status to show a dismissible banner or a blocking gate, and the server can opt in to refusing outdated builds on its own.

## Declaring a policy

```toml
[clients.ios]
latest = "2.4.0"
minRecommended = "2.2"
minRequired = "2.0"
updateUrl = "itms-apps://apps.apple.com/app/id1234567890"

[clients.web]
latest = "10.1"
minRequired = "9.0"
```

Push it with `primitive config push --only app`. A platform name is a lowercase letter followed by up to 31 lowercase letters, digits or hyphens. A version is one to three dot-separated numbers of up to six digits, compared numerically (`1.10` > `1.9`; `1.0` == `1`). `minRequired` may not be above `minRecommended`, neither may be above `latest`, and `updateUrl` must use `https:`, `itms-apps:`, `itms-beta:`, `macappstore:` or `market:`. Every key is optional, but a table needs at least one; quote every version or TOML reads `1.10` as the number `1.1`. A push or `PUT settings` that breaks these rules is refused with `INVALID_CLIENT_VERSIONS`, naming `[clients.<platform>].<key>`.

Anyone, signed in or not, can read the policy from `GET /app/{appId}/api/settings/client-versions` (beta), which answers `{ clients: { <platform>: { latest?, minRecommended?, minRequired?, updateUrl?, enforce? } } }`.


**Gotchas when pushing:**
- A push that lowers or removes a stored `minRequired`/`minRecommended` (including by removing its table) asks for confirmation; pass `--yes` with no terminal, or it fails and applies nothing.
- A push that turns `enforce` on for a platform (no stored `enforce = true` with a legal `minRequired` before) lists `[clients.<platform>].enforce: off -> on` with the minimum and asks for confirmation; pass `--yes` with no terminal, or it fails and applies nothing. A push that keeps `enforce` on, even one raising `minRequired`, doesn't ask.
- If the stored policy changed since the push compared against it, the push fails with `CLIENT_VERSIONS_CHANGED` and writes nothing — push again.
- `enforce` (`true`/`false`, unquoted) is refused in a table with no `minRequired`.

## Reporting your version

Pass `appVersion` and, where it isn't implied, `platform` when constructing the client:

```kotlin
    scope.launch {
        client.appVersion.status.collect { status ->
            when (status) {
                AppVersionStatus.UPDATE_REQUIRED -> {
                    val policy = client.appVersion.getPolicy()
                    showUpdateGate(updateUrl = policy?.updateUrl)
                }
                AppVersionStatus.UPDATE_RECOMMENDED, AppVersionStatus.UPDATE_AVAILABLE -> showUpdateBanner()
                AppVersionStatus.CURRENT, AppVersionStatus.UNKNOWN -> Unit
            }
        }
    }
```

With no options, `appVersion` reads the app's `versionName` and `platform` is `android`; the `JsBaoClientOptions` `appVersion` and `platform` options replace either. An illegal option value throws `IllegalArgumentException` at construction, naming the value. An illegal `versionName` does not throw: the client logs a warning and reports no version.

With both known, the client sends `X-Primitive-App-Version` and `X-Primitive-App-Platform` on every app-API call and socket connect, and stamps the version on analytics events as `app_version`.

`client.analytics.setAppVersionOverride` still wins over the stamped version — see the analytics guide's Plan and App Version Overrides.

## Reading the status

`client.appVersion` exposes `version`, `platform`, `getStatus()`, `getPolicy()` (this platform's entry), `refresh()`, and the `status` and `policy` `StateFlow`s. The status is `updateRequired` below `minRequired`, else `updateRecommended` below `minRecommended`, else `updateAvailable` below `latest`, else `current`; `unknown` with no version or platform, no policy ever fetched, or no entry for the platform.

`getStatus()` and `refresh()` answer an `AppVersionStatus` (`CURRENT`, `UPDATE_AVAILABLE`, `UPDATE_RECOMMENDED`, `UPDATE_REQUIRED`, `UNKNOWN`; `rawValue` is the name above); neither throws. `getPolicy()` answers this platform's `ClientPlatformVersions` (`latest`, `minRecommended`, `minRequired`, `updateUrl`, `enforce`), or null. `status` is a `StateFlow<AppVersionStatus>` and `policy` a `StateFlow<ClientPlatformVersions?>` that changes when the entry does, a raised `latest` that keeps the status included. Collecting either is an ask; reading `.value` alone is not.

Nothing is fetched until the app asks (a call above, or collecting `status` or `policy`) or the server refuses the build. From then on: a random wait of up to 30 s after each socket reconnect, and hourly; call `refresh()` when the app returns to the foreground to check at once. The last fetched policy is kept for offline use and the next launch; a failed fetch never changes the status.

A server refusal (426 over HTTP, 4426 on the socket, both carrying `CLIENT_UPDATE_REQUIRED`) sets `updateRequired` at once, asked or not, and the client holds off reconnecting on its own until a later fetch moves the status off `updateRequired`. A status computed from the policy alone never closes or holds a connection — only a refusal does.

## The template banner and gate

Both templates ship a dismissible banner (`updateAvailable`, `updateRecommended`) and a blocking gate (`updateRequired`), each independent and removable on its own.


## Enforcing a minimum version

Add `enforce = true` beside `minRequired` to have the server refuse that platform's builds below it:

```toml
[clients.ios]
minRequired = "2.0"
enforce = true
```

A call or connect reporting `ios` and a version below `2.0` is refused — 426 `CLIENT_UPDATE_REQUIRED` over HTTP with `details: { platform, version, minRequired }`, close code 4426 on the socket. A caller reports its version in the `X-Primitive-App-Version` and `X-Primitive-App-Platform` headers. The policy route, `settings/sign-in` (and its `oauth-config` alias), `auth/refresh` and `auth/logout` still answer. Invoking or starting a server function is an app-API call, so an outdated build's function calls are refused and counted too; the platform calls a function's own code makes through `ctx` report no version and are never refused. A caller reporting no version, another platform, or a version it cannot parse is admitted. Refusals are logged and counted per app per day in the `client.update_refused` usage meter (`resourceId` is the platform).

**This is not a security boundary.** It only catches a caller that truthfully reports its own outdated platform and version; nothing stops a caller from sending no version or a version that passes. Don't rely on `enforce` to keep a capability away from an old build — gate the capability itself.

## Pointing a build at another app for review

A **backend override** sends copies of your app, from a version upward, to a different app id
and optionally a different server. Add it to a platform's table in `app.toml`:

```toml
[clients.ios]
latest = "1.9"

[[clients.ios.backendOverrides]]
from = "2.0"
appId = "01REVIEWAPP000000000000000"
apiUrl = "https://review.example.com/"   # optional; omitted means the home server
```

A table holds up to 16 overrides; the one with the highest `from` at or below the running
version applies, else the build's own app and server. `appId` is required and may not be the
pushed app's own id. `apiUrl` is optional and, when given, must already be canonical (its own
`href`, root slash included, no user info, query or fragment) — push names the correction when
it isn't.

Call `resolveBackend` (beta) before constructing the client, on every
launch, and build from its answer:

```kotlin
    val platform = AndroidPlatform(context)
    val options = JsBaoClientOptions(
        apiUrl = "https://primitiveapi.com",
        wsUrl = "wss://primitiveapi.com",
        appId = "YOUR_APP_ID",
    )

    val backend = JsBaoClient.resolveBackend(platform, options)
    val client = JsBaoClient(platform, backend.applied(options, platform))
```

`JsBaoClient.resolveBackend(platform, options, timeout)` is a `suspend` function taking the
`Platform`, the client's own `JsBaoClientOptions` and a `Duration` (default 10 seconds),
answering a `ResolvedBackend` (`appId`, `apiUrl`, `wsUrl`, `overridden`, `source`: `FRESH`,
`STORED`, `BUILD`). `applied(options, platform)` returns `options` with those three values
replaced, and drops `token` when `overridden` is true, since sessions do not follow an override;
an explicit SQLite path gets a file of its own for the override's app. Never throws; logs one
line at every `logLevel` but `NONE`. The resolver keeps its own record in
`<database file>.backend-resolver.json`, and none with `StorageConfig.Memory`.

A constructed client never changes target: removing an override reaches a copy that already has
one on its next launch, and a copy with no override picks up one added later after its next
background refresh. Only the home app's policy is read — a client built against a target never
reads the target's own overrides.

**Make the review app a committed environment, not a [child
app](AGENT_GUIDE_TO_PRIMITIVE_CONFIGURATION.md#child-apps), so CI and every teammate can push to it.** The home
app carries the override; the review app's own `[clients]` table stays empty so it shows no
update prompt. Sign-in settings match the home app; functions, schemas, rules and prompts in the
review app are the next version's.

**Limits:**
- A build made before the app called the resolver ignores overrides and stays on the home app.
- Users, sessions and local data never follow an override, and nothing migrates.
- The target app needs its own sign-in configuration (OAuth redirect URIs, CORS origins).
- The policy is public: an override's app id and URL are readable by anyone, signed in or not.

**Release checklist:** before submitting, give the review app its secrets, a demo account, and
the next version's config, with the override still on the home app. On release day, in order:
push the next version's config to the home app (confirm, or pass `--yes`, if the override's
`from` is now at or below `latest`); remove the override and set `latest`; release the build.

## Gotchas

- Once a push turning `enforce` on is confirmed, every older build is refused at once — ship the build that meets `minRequired` first.
- A lowered minimum can take up to a minute to reach every call; a build at the new minimum may still be refused until then.
- An illegal `appVersion` or `platform` option throws at construction, once — fix the value and rebuild. An illegal `versionName` only logs a warning and the client reports no version, so the server never refuses that build and the status stays `UNKNOWN`; set a legal `versionName` in the app's `build.gradle`.
