# Agent Guide to Primitive Authentication

Use the client’s authentication APIs to sign users in, restore sessions, and sign out. Starter templates provide the UI and session handling.

## Auth Methods

| Method | When to use |
|--------|-------------|
| OAuth (Google) | Primary auth, redirect-based |
| Email sign-in | One email carrying a 6-digit code and, optionally, a sign-in link (15 min expiry) |
{{#lang ts}}
| Passkey | WebAuthn for returning users (requires existing account) |
{{/lang}}
{{#lang swift}}
| Sign in with Apple | Native one-call sign-in (`signInWithApple`); gate on `hasApple` |
| Passkey | Native one-call sign-in/registration via `AuthenticationServices`; for returning users |
{{/lang}}
{{#lang kotlin}}
| Passkey | One-call sign-in/registration through Credential Manager; for returning users |
{{/lang}}

Each method is turned on under `[auth]` in `app.toml` (see the provider toggles row in Server App Settings ↔ Client Contract). Check availability with `getAuthConfig()` before showing UI.

## Client Setup (no template required)

All flows below run on a plain client — no starter template needed:

{{ example: auth/initialize-client }}

{{#lang ts}}
In the starter template this wiring is owned for you by the template's `userStore`.
{{/lang}}
{{#lang swift}}
In the starter template this wiring is owned for you by `AppState.initialize()` + `AuthModel`.
{{/lang}}

## Discovering Available Methods

{{ example: auth/get-auth-config }}

`getAuthConfig()` returns enabled methods and configured Google clients. Each Google client entry includes `clientId`, `redirectUris`, and `usable`; secrets are excluded. It reads the public, unauthenticated `GET /app/{appId}/api/settings/sign-in`; code that doesn't use the client (a login page, a server) can read that route directly and gets the same fields.

Availability is the provider being enabled **and** your platform's entry being usable, together.
{{#lang ts}}
`checkOAuthAvailable()` computes exactly that against the `web` entry; `googleWebClientAvailable(config)` is the same predicate over a config you already have, so a button and its click handler can share one definition.
{{/lang}}
{{#lang swift}}
`AuthConfigInfo.googleSignInAvailable` computes exactly that against the `ios` entry, and `AppConfigInfo.googleAvailable` is projected from it — the launch UI and the flow cannot disagree.
{{/lang}}

Use `emailSignInEnabled` to control email sign-in UI. It defaults to `true`.
{{#lang swift}}
`hasApple` reports Sign in with Apple availability (`appleSignInEnabled` plus configured Apple audiences); gate the native `signInWithApple` button on it.
{{/lang}}
{{#lang ts}}
`hasPasskey` requires `passkeyEnabled` plus a non-empty `passkeyRpConfig` map.

### Passkey RP config (`passkeyRpConfig`)

`passkeyRpConfig` is a map keyed by RP ID (a bare domain — no protocol, no port, no path), with each value `{ name: string, androidCertHashes?: string[] }`. One app can register passkeys against several origins (e.g. `app.example.com` and `staging.example.com`):

```jsonc
"passkeyRpConfig": {
  "app.example.com":     { "name": "Example", "androidCertHashes": ["<base64url SHA-256>"] },
  "staging.example.com": { "name": "Example (staging)" }
}
```

`androidCertHashes` lists the Android signing certificates whose passkeys that RP accepts (the origin `android:apk-key-hash:<hash>`): 1 to 20 distinct unpadded base64url SHA-256 values (43 characters), omitted when none. A `keytool` colon-hex fingerprint is refused; convert it first.

`getAuthConfig()` returns the effective map without `androidCertHashes`. Configure passkeys via `passkeyRpConfig`.
{{/lang}}

## Email Sign-In (One Email, One or Two Credentials)

### Request + verify

One request sends ONE email carrying a 6-digit code and — when a link can be
issued — a sign-in link. Nothing chooses a method: the user types the code or
opens the link, and consuming either one retires both.

{{ example: auth/email-sign-in }}

Link issuance is **fail-closed**. The email carries a link only when the request
names a redirect target AND that target matches the app's non-empty
`emailRedirectUris`. With no target, or an empty allow-list, the same
`email-sign-in` template renders code-only; a target that misses a non-empty
allow-list is rejected 400 `Invalid redirect URI`. An app that never wants a
link deletes the `{{#if magicLink}}` block from its `email-sign-in` template —
no endpoint renders any other sign-in template, so that removal holds.

{{#lang ts}}
`emailSignInRequest(email, { redirectUri? })` picks the link's target in this order: the call's `redirectUri` (`null` asks for a code-only email), the client's `oauthRedirectUri`, the page's origin + `/oauth/callback`, and otherwise none (code only, e.g. in Node). `client.emailSignInLinkTarget(redirectUri?)` returns that target without sending anything.

**Gotcha:** when `[auth].emailRedirectUris` is non-empty, the chosen target must be on it, or the request is rejected `Invalid redirect URI` and no email is sent; the client does not retry without it. With an empty allow-list the email carries the code alone. Add the target and `primitive config push`, or pass `redirectUri: null`.
{{/lang}}
{{#lang swift}}
`auth.emailSignInRequest(email:)` picks the link's target in this order: the call's `redirectUri` or `target`, `options.auth.oauthRedirectUri`, `links.appBaseURL`'s origin + `/oauth/callback`, and otherwise none (code only). Pass `target: .codeOnly` for an email that carries the code alone; `auth.emailSignInLinkTarget()` returns the target without sending anything. `auth.magicLinkVerify(token:inviteToken:)` returns a `MagicLinkVerifyResult` (`.user`, `.promptAddPasskey?`, `.isNewUser?`) and `auth.otpVerify(email:code:)` an `OtpVerifyResult`.

**Gotcha:** when `[auth].emailRedirectUris` is non-empty, the chosen target must be on it, or the request is rejected `Invalid redirect URI` and no email is sent; the client does not retry without it. Add the target and `primitive config push`, or pass `target: .codeOnly`.

### Make the emailed sign-in link open your app (iOS)

The iOS template sends code-only emails by default. To add a link:

- **With a web app:** set the environment’s `webUrl`, allow-list its `/oauth/callback` URL, and set `iosAppId`. Deploy the association document before enabling the `applinks:` entitlement. To open the app from other web paths, add `"universalLinks": [{ "path": "/accounts", "query": { "tab": "connections" } }]` at the top level of `primitive/config.json`; `routePlatformLink(_:)` returns those URLs as `.notAPlatformLink(url)`. A hand-written document must require `"magic_token": "?*"` on `/oauth/callback`: `*` also matches a missing token, and takes the Google OAuth redirect into the app. The template receives universal links through `.onContinueUserActivity` and custom schemes through `.onOpenURL`.
- **Without a web app:** add `<scheme>://oauth/callback` to `[auth].emailRedirectUris`, then add the `PrimitiveOAuthRedirectURI` key to `Info-Partial.plist` with that same URI. Init supplies the scheme registration.

Without the template, a client sends scheme links when `options.auth.oauthRedirectUri` is `<scheme>://oauth/callback` and that URL is in `[auth].emailRedirectUris`.

Merge redirect URLs into the existing allow-list; pushing only the new URL removes existing entries. Keep URLs used by installed app builds. Custom-scheme links require the app to be installed; retain code entry as an alternative.

{{/lang}}

### Reading the token (callback page)

The callback delivers the token as a `magic_token` value — **not** `token`, `magicToken`, or `code`:

{{ example: auth/magic-link-callback }}

{{#lang ts}}
`handleSignInCallback(url?, { inviteToken? })` defaults to `window.location.href` and finishes both an emailed link (`magic_token`) and an OAuth redirect (`code` + `state`). It resolves with a `SignInCallbackResult`: `method`, `userId`, and for a link `user`, `isNewUser`, `promptAddPasskey`; `purpose` is `"login-add-passkey"` when the server suggests a passkey; `continueUrl` and `state` come from a base64 JSON `state` the app put on the link.

It accepts a URL only when every rule holds:

| # | Rule |
|---|---|
| 1 | A URL is given, or `window.location.href` exists |
| 2 | It is an `http:` or `https:` URL |
| 3 | Its origin is the page's origin or `oauthRedirectUri`'s |
| 4 | Its path is `oauthRedirectUri`'s path when set, else `/oauth/callback` |
| 5 | `magic_token`, `code` and `state` each appear at most once, and never empty |
| 6 | Not both `magic_token` and `code` |
| 7 | A `code` comes with a `state` |
| 8 | It carries `magic_token`, or `code` with `state` |
| 9 | A `state` decodes as base64 JSON to an object |

Anything else rejects before any request with `AuthError` code `INVALID_TOKEN` and a message starting `Sign-in callback refused:` that names the rule. A link's `state.inviteToken` is accepted with the sign-in unless `inviteToken` is passed.
{{/lang}}
{{#lang swift}}
`auth.handleSignInCallback(_:inviteToken:)` finishes both an emailed link (`magic_token`) and an OAuth redirect (`code` + `state`). It returns a `SignInCallbackResult`: `method` (`.magicLink` or `.oauth`), `userId`, and for a link `user`, `isNewUser`, `promptAddPasskey`; `purpose` is `"login-add-passkey"` when the server suggests a passkey; `continueUrl` and `state` come from a base64 JSON `state` the app put on the link.

It accepts a URL only when every rule holds:

| # | Rule |
|---|---|
| 1 | A URL is given |
| 2 | Its scheme is `http` or `https`, or the scheme of a non-http(s) `options.auth.oauthRedirectUri` |
| 3 | An http(s) URL is on `links.appBaseURL`'s origin |
| 4 | Its path is `oauthRedirectUri`'s path when the option is the same kind of URL (http(s) or scheme), else `/oauth/callback`; `myapp://oauth/callback` reads as `/oauth/callback` |
| 5 | `magic_token`, `code` and `state` each appear at most once, and never empty |
| 6 | Not both `magic_token` and `code` |
| 7 | A `code` comes with a `state` |
| 8 | It carries `magic_token`, or `code` with `state` |
| 9 | A `state` decodes as base64 JSON to an object |

Anything else throws before any request: `AuthError` with code `.invalidToken` and a message starting `Sign-in callback refused:` that names the rule. A link's `state.inviteToken` is accepted with the sign-in unless `inviteToken` is passed.

**Gotcha:** an http(s) `oauthRedirectUri` is accepted as a callback only on `links.appBaseURL`'s origin. On another origin the link is sent, but `handleSignInCallback` refuses it; use `<scheme>://oauth/callback` for links that open the app.
{{/lang}}

To accept an invitation server-side at verify time (so the deferred grant resolves to the signing-in user even when emails differ), pass `inviteToken`:

{{ example: auth/magic-link-invite }}

---

## Finishing With the Code

The code half of the same email is verified with the OTP verify call, unchanged:

{{#lang ts}}
`otpVerify(email, code)` also accepts an `{ inviteToken }` option to accept an invitation at verify time.
{{/lang}}
{{#lang swift}}
`auth.otpVerify(email:code:)` returns an `OtpVerifyResult` (`.user`, `.isNewUser?`). To accept an invitation at verify time, pass the `inviteToken` parameter: `auth.otpVerify(email:code:inviteToken:)`.
{{/lang}}

### Error handling

`AuthError` is thrown for non-2xx responses with a machine-readable code:

{{ example: auth/auth-error-handling }}

Handle `PASSKEY_USER_VERIFICATION_FAILED` by asking the user to retry and complete biometric or PIN verification. Branch on the returned code, not the app’s current verification policy.

Gate email sign-in UI on `emailSignInEnabled` from `getAuthConfig()`.

{{#lang ts}}
The exported `AUTH_CODES` constant covers: `ADDED_TO_WAITLIST`, `INVITATION_REQUIRED`, `DOMAIN_NOT_ALLOWED`, `INVALID_TOKEN`, `TOKEN_EXPIRED`, `PASSKEY_NOT_ENABLED`, `PASSKEY_RP_NOT_CONFIGURED`, `PASSKEY_USER_VERIFICATION_FAILED`, `MAGIC_LINK_NOT_ENABLED`, `WAITLIST_ENTRY_UPDATED`, `INVITE_TOKEN_INVALID`. A bad invite token — invalid, expired, or already redeemed — always answers `INVITE_TOKEN_INVALID`. The server may also return `RATE_LIMITED`, `OTP_MAX_ATTEMPTS`, `RESERVED_EMAIL_FOR_ADMIN`, `AUTH_USER_DISABLED`, `EMAIL_NOT_VERIFIED` (Sign in with Google or Apple refused because the provider reports the account's email as unverified), and `GOOGLE_OAUTH_MISCONFIGURED` (the selected Google client's `clientSecret` does not resolve to a stored app secret — an operator fix, not a user one; only the web flow returns it, since a PKCE sign-in is not failed closed on an unresolvable stored value — it still needs the same fix, it just fails at Google as `INVALID_TOKEN` instead) — compare those as string literals.

The same `AuthError` codes apply to `emailSignInRequest`/`magicLinkVerify`, the `passkey*` methods, and the OAuth code exchange — `handleOAuthCallback` and the static `exchangeOAuthCode` reject with `AuthError` too, so a Google sign-in that lands on the waitlist arrives as `err.code === AUTH_CODES.ADDED_TO_WAITLIST` rather than as message text.
{{/lang}}
{{#lang swift}}
`AuthCode` has a case for every code the server returns to an app, among them `.passkeyNotEnabled`, `.passkeyRpNotConfigured`, `.passkeyUserVerificationFailed`, `.memberInvitationsDisabled`, `.rateLimited`, `.otpMaxAttempts`, `.authUserDisabled` and `.emailNotVerified` (Sign in with Apple or Google refused because the provider reports the account's email as unverified), plus the SDK-generated cases `.tokenInvalid`, `.refreshFailed`, `.networkError` and `.unauthorized`. A code the SDK does not name yet arrives with `code == nil` — fall back to `error.message`.

The same `AuthError` codes apply to `emailSignInRequest`/`magicLinkVerify` and `handleSignInCallback`, which refuses a URL outside its grammar with `.invalidToken`.

**Don't sign the user out on every failed call.** When a request gets a 401 the client refreshes the token and retries. If the refresh itself can't reach the server, the call does not fail as an HTTP 401 — it fails as a transport error carrying no HTTP status, because that is a transient outage rather than a rejected credential. Retry it instead of clearing the session. Only a refresh the server actually rejects surfaces as `HttpError(status: 401, message: "Invalid credentials")`, and that is the one to sign out on.
{{/lang}}
{{#lang kotlin}}
`AuthErrorCode` has an entry for every code the server returns to an app, among them `PASSKEY_USER_VERIFICATION_FAILED`, `RATE_LIMITED`, `OTP_MAX_ATTEMPTS`, `AUTH_USER_DISABLED` and `EMAIL_NOT_VERIFIED` (Sign in with Google or Apple refused because the provider reports the account's email as unverified), plus the client's own `TOKEN_INVALID`, `REFRESH_FAILED`, `NETWORK_ERROR` and `UNAUTHORIZED`. A code the SDK does not name yet leaves `authCode` null — fall back to `serverCode`.
{{/lang}}

---

## Server App Settings ↔ Client Contract

Set authentication fields in the environment’s `app.toml`, then run `primitive config push --only app`. Inspect live values with `primitive apps get`.

| Server field | Contract | Set via |
|---|---|---|
| `corsAllowedOrigins` | Must contain the exact serving origin (scheme+host+port). `corsMode` defaults to `universal`; in `custom` mode an empty list blocks every cross-origin request. | `[cors]` (`mode`, `allowedOrigins`, `allowCredentials`) in `app.toml` → `config push` |
| `googleClients[<type>].redirectUris` | The Google callback is validated against the entries, and the matching one SELECTS the client used for the exchange — a URI listed by no entry returns 400 `Invalid redirect URI`, and a URI may appear in only one entry. | `[auth.google.clients.<type>].redirectUris` in `app.toml` → `config push` (non-localhost must be https) |
| `emailRedirectUris` | The sign-in-link allow-list. **Fail-closed**: with an empty or missing list the sign-in email carries the code alone; a target that misses a non-empty list is rejected 400 `Invalid redirect URI`. New apps are seeded with the localhost dev callback. `http`/`https` match by origin; a custom scheme matches on scheme + authority, so `myapp://` covers `myapp://oauth/callback` but no other scheme or host. | `[auth].emailRedirectUris` in `app.toml` → `config push` |
| `baseUrl` | Used for links in auth emails / redirects. | `[app].baseUrl` in `app.toml` → `config push` |
| Provider toggles | What `getAuthConfig()` reports. | `[auth]` in `app.toml` → `config push`: `googleOAuthEnabled`, `emailSignInEnabled`, `passkeyEnabled` (with a relying party under `[auth.passkeys]`), and `appleSignInEnabled` with `appleAudiences = ["<bundle-id>"]` (`hasApple` then reports true). |

{{#lang ts}}
**CORS misconfiguration blocks bootstrap.** When the serving origin is missing from `corsAllowedOrigins`, the browser blocks the client's bootstrap refresh (`POST …/api/auth/refresh` → 403, no `access-control-allow-origin`): `initializeClient` throws `initializeClient refresh failed (network)` before `getAuthConfig()` is reached, and the template app's login surfaces the error. Fix by adding the serving origin to `[cors].allowedOrigins` and running `primitive config push --only app`; inspect with `primitive apps get`. Common triggers: serving on a non-default port, or a newly deployed domain.
{{/lang}}

Dev → prod checklist: in `app.toml`, add the production origin to `[cors].allowedOrigins`, set `[app].baseUrl`, add the production OAuth callback to the `redirectUris` of the Google client that will redirect there (`[auth.google.clients.web]` for a browser), add the production sign-in-link callback to `[auth].emailRedirectUris`, and, with passkey sign-in on, add a relying party for the production host, `[auth.passkeys."<host>"]` with a `name`; run `primitive config push`; then re-check `getAuthConfig()` reports the expected methods.

---

## OAuth (Google)

### Google Client Configuration

Google registers an OAuth client **per platform**, so `app.toml` states one entry per client type: `web`, `ios`, `android`, `desktop`, `chrome-extension`. Each entry carries its own `clientId` and its own `redirectUris`, and — for the types Google issues one for — its own `clientSecret`:

```toml
[auth.google.clients.web]
clientId     = "1234-web.apps.googleusercontent.com"
clientSecret = "{{secrets.GOOGLE_CLIENT_SECRET}}"
redirectUris = ["https://app.example.com/oauth/callback"]

[auth.google.clients.ios]
clientId     = "1234-ios.apps.googleusercontent.com"
redirectUris = ["com.googleusercontent.apps.1234-ios:/oauth2redirect"]
```

| client type | `clientSecret` |
|---|---|
| `web`, `desktop` | **required** — a whole `{{secrets.KEY}}` reference, never the secret itself |
| `ios`, `android`, `chrome-extension` | **rejected** — Google issues none, and the exchange proves possession with PKCE |

A literal `clientSecret` value is rejected with `GOOGLE_CLIENT_SECRET_MUST_BE_SECRET_REF`, and a reference naming a key that doesn't exist with `MISSING_GOOGLE_CLIENT_SECRET_REF`. **A redirect URI belongs to the client that redirects, and selects it at the callback** — so a URI may appear in only one entry, and an iOS custom scheme is not a valid redirect for the web client. Removing a client is how you stop using it: for `web` and `desktop` you cannot blank the secret and keep the entry, because the map would then be invalid.

Configuration reads return secret references, not secret values.

If web sign-in returns `GOOGLE_OAUTH_MISCONFIGURED`, check that the selected Google client references an existing app secret.

{{#lang kotlin}}
### Credential Manager sign-in (the Android default)

On Android, Google sign-in normally goes through Credential Manager in one call: no browser, no redirect. It needs Google on and a usable `web` client.

{{ example: auth/google-credential-manager }}

The redirect flow below is for an app that drives its own browser UI, for example to carry a waitlist enrollment or a continue URL through Google sign-in.

{{/lang}}
### Start the flow

{{ example: auth/oauth }}

{{#lang kotlin}}
`client.auth.startOAuthFlow(redirectUri, continueUrl, waitlist, inviteToken)` reads the sign-in settings and **returns** the authorization URL; open it yourself, such as in a Custom Tab. It uses the client entry whose `redirectUris` lists `redirectUri` exactly, of any type, and puts that entry's client id on the URL, because the server selects the same entry at the callback. On Android the redirect is an App Link (`https`) on the `web` entry. A custom-scheme URI listed by an `android` entry is selected the same way, but Google may refuse custom schemes for Android OAuth clients.

`checkOAuthAvailable(redirectUri)` is true exactly when a flow can start for that URI, and false (never a throw) when the settings cannot be read. `waitlist` (`OAuthWaitlist(source, note)`) enrolls the user, and `inviteToken` accepts the named invitation when the callback resolves.

A blank URI, Google off, or no usable entry listing the URI throws `OAuthSignInError` with kind `NOT_CONFIGURED`.

{{/lang}}
{{#lang ts}}
`startOAuthFlow` throws `Error("OAuth not configured")` if `oauthRedirectUri` was not passed to `initializeClient`. The browser navigates away — code after the call doesn't run on success.

**`autoOAuth` client option.** Pass `autoOAuth: true` (with `oauthRedirectUri`) to `initializeClient` and the client will auto-redirect to OAuth whenever it comes back online without a valid token (e.g. a refresh failed, or there was no persisted token). For apps where OAuth is the only sign-in path this avoids hand-rolling the "no token, send to login" branch. Leave it off if you have multiple sign-in methods or want to render your own login screen first.

Optional second argument supports waitlist enrollment and invite-token acceptance:

```typescript
await client.startOAuthFlow(continueUrl, {
  waitlist: { source: "landing-page", note: "interested in beta" },
  inviteToken: tokenFromEmail,
});
```
{{/lang}}
{{#lang swift}}
`startOAuthFlow(redirectUri:continueUrl:)` takes an explicit `redirectUri` and **returns** the authorization URL to open yourself (e.g. via `ASWebAuthenticationSession`). It throws `OAuth not configured` if OAuth is unavailable.

It also accepts an optional `waitlist: OAuthWaitlist` (`source` / `note`, enrolls the user via the callback) and `inviteToken: String` (accepts the named invitation when the callback resolves):

```swift
let authUrl = try await client.startOAuthFlow(
  redirectUri: redirectUri,
  waitlist: OAuthWaitlist(source: "landing-page", note: "interested in beta"),
  inviteToken: tokenFromEmail
)
```

Both are threaded through `signInWithGoogle(...)` as well — `signInWithApple(...)` has no `startOAuthFlow` building block (native Sign in with Apple never redirects), but it takes its own `inviteToken` parameter directly; see [Native one-call sign-in](#native-one-call-sign-in-google--apple) below.
{{/lang}}

### Handle the callback (instance method — preferred)

When the callback page can construct a client (you already have the JWT or are happy to re-init), extract `code`/`state` from the callback and pass them to `handleOAuthCallback`:

{{ example: auth/oauth-callback }}

{{#lang kotlin}}
`handleOAuthRedirect(url)` reads `code`, `state` and `error` from the redirect URL; `handleOAuthCallback(code, state)` takes them parsed, and `handleSignInCallback(url)` accepts the same URL inside its callback grammar and answers `SignInMethod.OAUTH`. Each sends `POST auth/oauth/callback` with the flow's PKCE verifier and no `Authorization` header, applies the token (`AuthSuccess` cause `oauthCallback`), and answers `OAuthCallbackResult(user, isNewUser)`; the token is `client.auth.token`.

| Refusal | Thrown | Request sent |
|---|---|---|
| `error` on the redirect (`access_denied`, say) | `OAuthSignInError` `PROVIDER_ERROR`, `providerError` set | none |
| No `code` or no `state` | `OAuthSignInError` `MISSING_CALLBACK_PARAMETERS` | none |
| A state that is not this client's latest flow, used, or over an hour old | `AuthError` `INVALID_TOKEN` (`TOKEN_EXPIRED` when too old) | none |
| The server refuses the exchange | `HttpError` with its status and code | one |

**Gotchas:**

- The state is accepted once, from the latest `startOAuthFlow` of this client, within an hour. Starting another flow replaces the pending one, so start the flow once per sign-in attempt.
- The pending flow is kept in the secure store, so a client created after the app's process was killed finishes it. When the store cannot write it, the flow works in this process only; when the store cannot remove the earlier flow either, `startOAuthFlow` throws `SecureStoreException` and the earlier flow stays pending.
- An accepted state is spent whatever the exchange answers. After a refusal, start a new flow.

{{/lang}}
### Handle the callback (static method — when no client yet)

{{ example: auth/oauth-exchange-code }}

{{#lang kotlin}}
`JsBaoClient.exchangeOAuthCode(ExchangeOAuthCodeParams(apiUrl, appId, code, state, codeVerifier))` answers the token without a client and keeps no cookie. It does **not** check the state: accept only the state of the flow you started, once and within an hour, and pass that flow's verifier. For a refresh proxy, set `refreshProxyBaseUrl` and `refreshProxyCookieMaxAgeSeconds`.

{{/lang}}
{{#lang ts}}
If your app uses a refresh proxy, also pass `refreshProxyBaseUrl` (e.g. `` `${window.location.origin}/proxy` ``) and `refreshProxyCookieMaxAgeSeconds` to `exchangeOAuthCode`.

**Watch out when handling the callback:**

- The `state` is bound to the browser tab that called `startOAuthFlow`. `handleOAuthCallback`, `handleSignInCallback` and `exchangeOAuthCode` accept it only from that tab, on the same origin, once, and within an hour. Anything else rejects with `AuthError` `INVALID_TOKEN` (`TOKEN_EXPIRED` after an hour) and sends no request. Serve the callback route from the app's own origin and let Google's redirect return to the starting tab.
- Run the exchange once per callback. A handler that runs twice (a React StrictMode effect, a re-mounted component) gets `INVALID_TOKEN` on the second run; guard it.
- Pass the `state` exactly as it arrived. A rebuilt or edited state is refused.
- The exchange needs `sessionStorage`; with it blocked, Google sign-in fails with `INVALID_TOKEN`.
{{/lang}}

**Don't:**

{{#lang ts}}
```typescript
// WRONG — startOAuthFlow does not return a token. It redirects.
const token = await client.startOAuthFlow();

// WRONG — handleOAuthCallback does not return the token either; it stores it.
const { token } = await client.handleOAuthCallback(code, state);
```
{{/lang}}
{{#lang swift}}
```swift
// WRONG — handleOAuthCallback does not return the token; it stores it.
let token = try await client.handleOAuthCallback(code: code, state: state)
```
{{/lang}}
{{#lang kotlin}}
```kotlin
// WRONG — the result carries no token; the client stores it. Read client.auth.token.
val token = client.auth.handleOAuthRedirect(url).token
```
{{/lang}}

### The API's callback routes

`GET /app/{appId}/api/oauth/callback?code&state` and `POST /app/{appId}/api/auth/oauth/callback` (JSON `{ code, state, codeVerifier? }`) do the code exchange and set the refresh cookie. They answer only a request made by code: a navigation or `no-cors` request (`Sec-Fetch-Mode` other than `cors` or `same-origin`), a `Sec-Fetch-Dest` other than `empty`, or an `Origin` outside `[cors].allowedOrigins` gets `403` `ACCESS_DENIED` and no cookie. Point Google's redirect at the app's page, never at the API.

A request with no `Sec-Fetch-*` and no `Origin` (native clients, servers) is trusted. Server code that calls these routes for a browser must therefore:

1. Check the browser's request first: validate a single-use OAuth `state` bound to the browser session that started the sign-in (refuse it missing, mismatched or reused), or accept only the app's own requests, as the auth proxy module (`createAuthProxy` from `js-bao-wss-client/auth-proxy`) does.
2. Then call the route from server code. A server-to-server request carries no browser `Sec-Fetch-*` or `Origin`.

Removing the browser's headers alone is not a fix. Without step 1 it hides the navigation from the API and leaves the sign-in open to login-CSRF: an attacker's callback link signs the user in to the attacker's account.

{{#lang swift}}
### Native one-call sign-in (Google / Apple)

`startOAuthFlow` + `handleOAuthCallback` are the raw building blocks. For the native experience use the one-call helpers — each presents the system auth sheet, runs the redirect + code exchange, applies the session token (cause `"oauthCallback"` / `"apple"`, emitting `.authSuccess` / `.authState`), and re-authenticates the WebSocket. Both return the signed-in `userId` and the server's `isNewUser` flag:

```swift
let google = try await client.signInWithGoogle()   // GoogleSignInResult(userId, isNewUser)
let apple = try await client.signInWithApple()      // AppleSignInResult(userId, isNewUser)
```

- `signInWithGoogle(presentationAnchor:redirectUri:continueUrl:waitlist:inviteToken:)` — when `redirectUri` is nil it derives the URI from the bundled `GoogleService-Info.plist`; it throws if neither is available. Throws `OAuthSignInError.cancelled` when the user dismisses the sheet.
- `signInWithApple(presentationAnchor:inviteToken:)` — uses the app's "Sign in with Apple" entitlement and the server's configured Apple audiences. Throws `AppleSignInError.cancelled` on dismissal, `.notConfigured` when the server has no Apple audiences.

Both take an optional `inviteToken: String?`. When present, the server accepts the named invitation as part of that sign-in and resolves its deferred grants (database/collection/group access) to the new user atomically — no follow-up `client.invitations.accept(inviteToken:)` call needed:

```swift
let apple = try await client.signInWithApple(
  presentationAnchor: anchor,
  inviteToken: tokenFromEmail
)
// apple.userId, apple.isNewUser
```

For Apple, this only resolves on **first** sign-in (`isNewUser == true`); a repeat sign-in from an existing Apple identity takes a different internal path and does not resolve `inviteToken` grants — call `client.invitations.accept(inviteToken:)` afterward for that case, or for any other post-hoc acceptance. The invite token is validated server-side only after the Apple identity token is cryptographically verified, and only before any user/grant mutation — so any bad, expired, or already-used token throws `HttpError` with `serverCode == "INVITE_TOKEN_INVALID"` (one code for every invalid-token reason, by design, to avoid a validity oracle). A domain-restricted app also throws `DOMAIN_NOT_ALLOWED` when the Apple-verified email itself falls outside `allowedDomains`.

**Gotcha:** an Apple identity token signs in once, even when that sign-in then fails (for example with `INVITE_TOKEN_INVALID`). Retry by calling `signInWithApple` again, which asks Apple for a new token; never re-send an identity token to the callback route yourself. A re-sent token throws `HttpError` with `serverCode == "APPLE_IDENTITY_INVALID"` (HTTP 401).

Gate the buttons on the auth config: `googleSignInAvailable` for Google — the provider enabled and this app's `ios` client entry usable — and `hasApple` for Apple (`AuthConfigInfo` also carries `appleSignInEnabled`). The starter template's `AuthModel` wraps both helpers and renders only the providers `availableProviders` reports.
{{/lang}}

### Google ID-token sign-in

For a Google ID token the app gets itself (One Tap, Android Credential Manager), two unauthenticated requests sign in. Needs Google enabled and a usable `web` client.
{{#lang ts}}

From a web page, use the client: `startGoogleSignIn()` resolves `{ attemptId, nonce, clientId, expiresAt }`; give `clientId` and `nonce` to One Tap; `completeGoogleSignIn({ attemptId, idToken })` with One Tap's `credential` signs the client in as `otpVerify` does and resolves `{ user, isNewUser }`. Completion goes through `auth.refreshProxy` when one is configured; start always calls the API.

{{ example: auth/google-id-token-sign-in }}

A refusal rejects with an `AuthError` carrying the server's message and `code` (the table below). `GOOGLE_SIGN_IN_ATTEMPT_INVALID` is not in `AUTH_CODES`; compare the string, and start a new sign-in on it. The client validates nothing itself, so a blank or malformed input draws the server's 400 validation message, even on an app with Google off.

Other callers send the requests directly:
{{/lang}}

1. `POST /app/{appId}/api/auth/google/start` {{ status: op:POST /app/{appId}/api/auth/google/start }}, no body → `{ attemptId, nonce, clientId, expiresAt }`. Request the ID token from Google with audience `clientId` (the app's `web` client) and nonce `nonce`.
2. `POST /app/{appId}/api/auth/google/verify` {{ status: op:POST /app/{appId}/api/auth/google/verify }}, `Content-Type: application/json`, body `{ attemptId, idToken }` → `{ token, user: { userId, email, name }, isNewUser, expiresAt }` plus the `rt-{appId}` refresh cookie, as `POST auth/oauth/callback` answers.

| Answer | Meaning |
|---|---|
| 400 `Google sign-in is not enabled for this app` | Google off, or no usable `web` client (both requests) |
| 401 `GOOGLE_SIGN_IN_ATTEMPT_INVALID` | Attempt unknown, expired (10 minutes) or already used; start again |
| 401 `INVALID_TOKEN` | Token refused; for another client, the message names the expected `clientId` |
| 403 | A request `Origin` the app's `[cors].allowedOrigins` does not list |
| 415 | Body not sent as `application/json` |
| 429 `RATE_LIMITED` | Too many starts or failed verifies from one address; `retryAfter` seconds |

**Watch out when calling verify:**

- An attempt signs in once. A refused token leaves it usable; a sign-in refused after the token checks out (unverified email, invite-only app) spends it.
- A native app sends no `Origin` header. A browser page's origin must be listed in `[cors].allowedOrigins`.

`primitive google-sign-in-attempts list` {{ status: cli:google-sign-in-attempts list }} lists the app's unexpired attempts (`attemptId`, `createdAt`, `expiresAt`, `usedAt`), newest first; `--limit`, `--cursor` and `--json` page and script it.

---

## One Account Across Providers

Google and Apple sign-ins with the same email use the same account. Linked provider identities remain attached to that account even if their email changes. Use `isNewUser` to decide whether onboarding is needed.

Email sign-in resolves by the submitted email. Passkeys belong to the account that registered them.

---

{{#lang kotlin}}
## Passkeys

`client.auth.signInWithPasskey` and `client.auth.registerPasskey` each run a whole passkey ceremony through a `CredentialPrompt`. On Android pass `CredentialManagerPrompt(activity)`, a new one per call, with the Activity the user is on.

{{ example: auth/passkey-credential-manager }}

- **Sign in** works without a session and ends signed in as the passkey's user (`AuthSuccess` with cause `passkeyAuth`). `preferImmediatelyAvailableCredentials = true` fails at once on a device with no passkey rather than offering another device.
- **Register** adds a passkey to the signed-in user, so sign in by another method first. `deviceName` labels it; `inviteToken` accepts that invitation in the same call.
- **Relying party:** name it with `AuthConfig(passkeyRpId = ...)` for the whole client, or `rpId` on one call. It must be a key of the app's `[auth.passkeys]`, list the app's signing-certificate hash in `androidCertHashes`, and serve an `assetlinks.json` naming the app. An unconfigured one fails with `PASSKEY_RP_NOT_CONFIGURED`.
- **Errors:** a dismissed sheet throws `CredentialError` with `CredentialErrorKind.CANCELLED`; a passkey the server refuses throws `HttpError`; offline, both calls throw `JsBaoError` with `OFFLINE` before the prompt is shown.

Gate the UI on `getAuthConfig()`'s `hasPasskey` rather than catching a failure.

---

{{/lang}}
{{#lang ts}}
## Passkeys

WebAuthn passkeys for returning users, built on the browser's `@simplewebauthn/browser` helpers.

`passkeyAuthStart` works without an existing session (used to sign in). `passkeyRegisterStart` and management methods require an authenticated client.

Both start calls take an optional `{ rpId }`. Omit it in a browser — the server derives the relying party from the request's `Origin`: its host when that is a key of `passkeyRpConfig`, else the longest key the host is a subdomain of (on a label boundary, so `evilexample.com` never matches `example.com`), else the only key when there is just one. A named `rpId` must be a key of the app's `passkeyRpConfig`, or the call fails with `PASSKEY_RP_NOT_CONFIGURED`.

### Sign in

```typescript
import { startAuthentication } from "@simplewebauthn/browser";

const { options, challengeToken } = await client.passkeyAuthStart();
const credential = await startAuthentication({ optionsJSON: options });
const { user, isNewUser } = await client.passkeyAuthFinish(credential, challengeToken);
```

### Register (must be authenticated)

```typescript
import { startRegistration } from "@simplewebauthn/browser";

const { options, challengeToken } = await client.passkeyRegisterStart();
const credential = await startRegistration({ optionsJSON: options });

const result = await client.passkeyRegisterFinish(
  credential,
  challengeToken,
  "MacBook Pro",
  { inviteToken: tokenFromEmail } // optional — accepts an invite during registration
);
// {
//   success: true,
//   credentialBackedUp?: boolean,           // present when the authenticator advertises BE/BS bits
//   invitation?: {                          // present only if inviteToken was supplied AND accepted
//     invitationId: string,
//     grantsResolved: { groups: number, documents: number },
//   }
// }
```

When `inviteToken` is supplied and the invitation resolves successfully, the `invitation` field reports how many deferred grants were resolved to the new user — `groups` counts group memberships and `documents` counts database shares — useful for a post-registration confirmation toast (e.g. "Joined 2 groups and 3 projects").

**Don't:**

```typescript
// WRONG — must call startAuthentication/startRegistration between start and finish.
const { challengeToken } = await client.passkeyAuthStart();
await client.passkeyAuthFinish(/* ??? */, challengeToken);

// WRONG — passkeyRegisterStart 401s if there is no current session.
// Sign the user in (OAuth/magic link/OTP/existing passkey) before registering.
```

### Manage

```typescript
const { passkeys } = await client.passkeyList();
// [{ passkeyId, deviceName, createdAt, lastUsedAt }]

await client.passkeyUpdate(passkeyId, { deviceName: "Work Laptop" });
await client.passkeyDelete(passkeyId);
```
{{/lang}}
{{#lang swift}}
## Passkeys

The client wraps Apple's `AuthenticationServices` in two one-call helpers on `client.auth` (iOS/macOS), so app code never touches the WebAuthn challenge handshake directly.

### Sign in

`signInWithPasskey` runs the discoverable-credential flow — the system sheet lists the passkeys saved for the app, the user picks one, and the call applies the session token (cause `"passkeyAuth"`, emitting `.authSuccess` / `.authState`) and re-authenticates the WebSocket. It works without an existing session.

```swift
let result = try await client.auth.signInWithPasskey()   // PasskeySignInResult(user, isNewUser)
```

- `signInWithPasskey(presentationAnchor:preferImmediatelyAvailableCredentials:rpId:)` — pass `preferImmediatelyAvailableCredentials: true` to restrict the prompt to passkeys already on the device and fail fast (no QR/cross-device fallback). Throws `PasskeyError.canceled` when the user dismisses the sheet; server-side failures surface as `HttpError`.

### Register (must be authenticated)

`registerPasskey` adds a passkey to the **currently signed-in** user — sign in by another method first.

```swift
let reg = try await client.auth.registerPasskey(deviceName: "My iPhone")
```

- `registerPasskey(deviceName:inviteToken:presentationAnchor:rpId:)` — `deviceName` labels the credential (server default `"Unknown device"` when omitted). Pass `inviteToken` to fold invitation acceptance into registration. Throws `PasskeyError.canceled` on dismissal.

### Relying party

A native request sends no `Origin`, so name the relying party (RP ID) for every ceremony; with none, the server picks among the app's configured relying parties and a multi-RP app can get the wrong one. The RP ID must be a key of `passkeyRpConfig` and appear in the app's `webcredentials:` entitlement; an unconfigured one fails with `PASSKEY_RP_NOT_CONFIGURED`.

- Client-wide: `AuthConfig(passkeyRpId:)`. Per call: the `rpId:` argument on `signInWithPasskey` / `registerPasskey`, which wins over the config value.
- The starter template's `AppState.initialize()` sets `passkeyRpId` from the selected environment's `webUrl` host (`AppConfig.defaultPasskeyRpId(webUrl:)`). When the configured relying party is another host (e.g. `passkeyRpConfig` names `example.com`, `webUrl` is `https://app.example.com`), every ceremony fails with `PASSKEY_RP_NOT_CONFIGURED` — change what `AppState.clientOptions(config:storage:)` passes as `passkeyRpId` (this is app code) to return the configured host (or `nil` to let the server pick), or add the `webUrl` host to `passkeyRpConfig`.
- One ceremony: `client.auth.signInWithPasskey(rpId:)` / `client.auth.registerPasskey(deviceName:rpId:)`, which the template's `AuthModel` calls directly.

### Manage

The management methods match the JS client:

```swift
let list = try await client.auth.passkeyList()                              // PasskeyListResult
try await client.auth.passkeyUpdate(passkeyId: id, deviceName: "Work iPad")  // rename
try await client.auth.passkeyDelete(passkeyId: id)                          // remove
```

Passkey sign-in requires `passkeyEnabled` plus a non-empty `passkeyRpConfig`, and the app's associated-domains entitlement must list the RP domain (see [Deep links and universal links](#deep-links-and-universal-links)). Gate the UI on `getAuthConfig()`'s `passkeyEnabled` rather than catching a failure.

---

## Deep links and universal links

A native app receives Primitive URLs through universal links (an `NSUserActivity`) or a custom scheme — an invitation accept link, a shared-database link, or a magic-link callback. `client.links` turns an incoming URL into a typed `LinkTarget` so the app can route it without parsing query strings by hand, and builds the canonical outbound URLs.

Point it at the app's base URL once (the same value as the server's `app.baseUrl`); the builders return `nil` until it is set, and the host is automatically trusted for resolution:

```swift
client.links.appBaseURL = URL(string: "https://app.example.com")
// Optional: extra http(s) hosts to accept when resolving incoming links
client.links.trustedLinkHosts = ["links.example.com"]
```

### Resolve an incoming link

```swift
// From a universal link (e.g. .onContinueUserActivity / scene delegate)
let target = try await client.links.resolve(userActivity: activity)

switch target {
case .document(let id):              showDatabase(id)   // a shared database's id
case .invitation(let token):         acceptInvite(token)
case .magicLink(let token, _):       try await client.auth.magicLinkVerify(token: token)
case .unknown(let url):              route(url)   // not a Primitive link — hand to your own router
}
```

- `resolve(userActivity:)` throws `JsBaoError(.invalidArgument)` when the activity carries no URL. `parse(url:)` is the synchronous counterpart for a URL in hand; neither touches the network.
- A share link names a database by its id (`/document/{id}`); a trailing segment that is not an id parses as `.unknown`.

`LinkTarget` cases: `.document(id:)` (a shared database), `.invitation(token:)`, `.magicLink(token:purpose:)`, `.unknown(_:)`.

### Build outbound links

```swift
let share  = client.links.shareURL(forDocument: db3Id)             // {appBaseURL}/document/{id}
let invite = client.links.inviteAcceptURL(inviteToken: token)      // {appBaseURL}/invite/accept?inviteToken=...
```

Both return `URL?` and are `nil` until `appBaseURL` is configured. `inviteAcceptURL` produces the same URL shape Primitive's default invitation emails use, so a share sheet and an emailed invite land on the same route.
{{/lang}}

---

## Auth Events

These are the canonical events.

{{#lang ts}}
`auth-failed` and `auth:onlineAuthRequired` are the ones most apps must handle. Register handlers with `client.on(...)`:
{{/lang}}
{{#lang kotlin}}
`AuthFailed`, `AuthOnlineRequired` and `AuthStateChanged` are the ones most apps must handle. `AuthOnlineRequired` means the app went online with no session and none could be restored; the client is back in `NetworkMode.OFFLINE` with reason `onlineAuthRequired`:
{{/lang}}
{{#lang swift}}
`authFailed` and `authState` are the ones most apps must handle. Each event has exactly one payload type that names it, so `client.stream(for: AuthFailedEvent.self)` (an `AsyncStream`, for a `for await` loop in a `.task`) or `client.observeOnMainActor(AuthFailedEvent.self) { ... }` (a main-actor callback, returning an `EventSubscription` to hold for as long as you want the handler live) resolves the subscription with no separate event argument:
{{/lang}}

{{ example: auth/auth-events }}

A rejected token refresh reports a `reason` from a small, stable set. The launch-time refresh emits no failure event at all — a signed-out start is not an auth failure. A refresh triggered by a 401 on a request reports `reason: "refresh_failed"` (with no message). A refresh from any other trigger reports the trigger itself as the `reason` (the same cause vocabulary as the success event, e.g. `"networkMode:online"`, `"ws-challenge"`), with `"refresh_invalid"` as the fallback when no trigger is attached. Branch on `reason`, and treat unknown values as a generic failure — the set may grow.
{{#lang ts}}
An access token the server refuses reports `reason: "access_token_rejected"` with the server's `code` (see [Headless Sign-In](#headless-sign-in-access-token)).
{{/lang}}

{{#lang ts}}
**Don't:**

```typescript
// WRONG — there is no onAuthStateChange or signInWithGoogle on JsBaoClient.
// Use the events above and the explicit start*/verify* methods.
client.onAuthStateChange((u) => {});
await client.signInWithGoogle();
```
{{/lang}}

### Minimal handler

{{ example: auth/auth-events-minimal }}

---

## Disabled Users

A user a console admin has disabled for the app is refused by every sign-in method (OAuth callback, email code or link, passkey) with `AUTH_USER_DISABLED`, before any token is issued. App code does not need to special-case disabled users: they never get an authenticated session. Render `AUTH_USER_DISABLED` differently from generic auth errors so the user knows to contact an admin. Disabling and enabling a user, and what a disable revokes, are in the Users and Groups guide ([Looking up users](AGENT_GUIDE_TO_PRIMITIVE_USERS_AND_GROUPS.md#looking-up-users)).

---

## Token Inspection & Manual Token

{{ example: auth/session-state }}

`isAuthenticated()` returns true when either an online JWT or an unlocked offline identity is present.

To read or manually set the token:

{{ example: auth/manual-token }}

**Don't:**

{{#lang ts}}
```typescript
// WRONG — there is no client.auth.setToken. It's client.setToken(...).
client.auth.setToken(jwt);

// WRONG — subscribing to a database before auth is ready throws or fails silently.
const sub = client.db3.subscribe(id);          // before await client.waitForAuthReady()
```
{{/lang}}
{{#lang swift}}
```swift
// WRONG — subscribing to a database before auth is ready throws or fails silently.
let sub = try client.db3.subscribe(id)  // before try await client.waitForAuthReady()
```
{{/lang}}

---
{{#lang ts}}

## Headless Sign-In (Access Token)

A Node script, cron job or CI step signs in with an app access token (`prim_…`) passed as `token` — no browser, no password, no refresh cookie. Mint it for the user the job runs as with `primitive tokens create --name <name> --user <userId|email>` and keep it in a secret. `--ttl <duration>` (`m`/`h`/`d`/`w`/`mo`/`y`) sets an expiry; without it the token never expires. `primitive tokens list --user <userId|email>` and `primitive tokens revoke <token-id>` manage existing tokens on a plain login, except that revoking on a `protected` app needs `primitive login --step-up --scope write --app <app-id>`. `tokens create` takes the `admin` scope, so ask the user to run `primitive login --step-up --scope admin` first.

{{ example: auth/access-token-sign-in }}

- `initializeClient` resolves once `GET /me` has confirmed the token; the client then works as that user (`getUserId()`, `me.get()`, local stores scoped to the user).
- A refused token rejects `initializeClient` with a 401 `JsBaoApiError` (`code: "INVALID_TOKEN"`); an unreachable server rejects with a `JsBaoNetworkError`.
- `setToken(accessToken)` signs in asynchronously: `getUserId()` is null until it resolves. Await `waitForUserId()` before doing work as the new user.
- In Node.js the session lives in SQLite through `better-sqlite3` when it is installed and built, in memory when it is not installed; an installed but unbuilt `better-sqlite3` rejects `initializeClient` with `JsBaoError` `code: "STORAGE_UNAVAILABLE"` — run `pnpm rebuild better-sqlite3`, or pass `storageConfig: { type: "memory" }` for a run that needs no store.

**Watch out when a token stops working:** the client never refreshes, persists or discards an access token. A revoked or expired token emits one `auth-failed { reason: "access_token_rejected", code }` (`INVALID_TOKEN` over HTTP, `TOKEN_REVOKED` on the socket) and the token stays set. Handle that event: mint a new token and `setToken` it, or exit.

---
{{/lang}}

## JWT Persistence

Optional — opt in through the client's `auth` options so a relaunch reuses the short-lived token while it's still within the refresh window, instead of forcing a fresh sign-in. The client reports whether persistence is on.

{{ example: auth/jwt-persistence }}

{{#lang ts}}
The token is written to browser storage; `storageKeyPrefix` namespaces it (required for multiple clients on the same origin). `getAuthPersistenceInfo()` returns `{ mode: "memory" | "persisted", hydrated }` — `hydrated` is whether a cached token was restored this session. Persisted tokens within ~2 min of expiry are not reused; tokens are cleared on logout and on `auth-failed`.

---

## Refresh Proxy (Safari / 3rd-party cookie blockers)

```typescript
const client = await initializeClient({
  // ...
  auth: {
    refreshProxy: {
      baseUrl: `${window.location.origin}/proxy`,
      cookieMaxAgeSeconds: 7 * 24 * 60 * 60,
      enabled: true, // optional; defaults to true when refreshProxy is provided
    },
  },
});
```

`baseUrl` must be a same-origin worker that forwards `/auth/*` and `/oauth/callback` to `/app/:appId/api/auth/*`. When configured, `magicLinkVerify`, `otpVerify`, `handleOAuthCallback`, `logout`, and the OAuth-code static helper all route through the proxy.

The proxy sets the session cookie, so it must answer only the app's own pages: forward a request only when `Sec-Fetch-Site` is `same-origin` and it is not a navigation (`Sec-Fetch-Mode` not `navigate`, `Sec-Fetch-Dest` not `document`). Without Fetch Metadata it refuses a foreign `Origin`, and forwards a `GET` to `oauth/callback` only with the header `X-Js-Bao-OAuth-Exchange: 1`, which the client sends. Anything else gets `403` and is not forwarded. The auth proxy module (`createAuthProxy` from `js-bao-wss-client/auth-proxy`, which Primitive hosting and the template's `deploy-examples/cloudflare/` Worker mount) forwards only requests whose `Sec-Fetch-Site` is `same-origin`, or, without Fetch Metadata, whose `Origin` is its own.
{{/lang}}
{{#lang swift}}
Call `waitForAuthBootstrap()` before checking sign-in state. It restores a usable persisted session or attempts a cookie-based refresh. `storageKeyPrefix` separates stored sessions; `authPersistenceInfo` reports the persistence mode and prefix.

### Gotchas when restoring a session

- A rejected startup refresh leaves the client signed out without emitting `authFailed`. Check the resulting authentication state.
- `logout()` clears the persisted session even without `wipeLocal`.
- After startup, a refresh rejected with 401 clears the session and emits `auth:state` with `authenticated: false`.
{{/lang}}

---

## Offline Grants

While a user is signed in and online, `enableOfflineAccess` stores an offline grant for them on the device. Later, with no network, `unlockOffline` signs that user in from the grant without a token: their user ID is set and their local data opens. A grant lasts `ttlDays` days (1 to 30, default 14).

{{ example: auth/offline-grant }}

{{#lang ts}}
- **Enabling** needs a browser and a client that is not in `offline` mode; it throws otherwise. It emits `offlineAuth:enabled`.
- **Unlocking** answers `false` when no usable grant is stored. On success it emits `offlineAuth:unlocked` and pins `networkMode` to `offline` until the network returns.
- **Status:** `getOfflineGrantStatus()` answers `{ available, expiresAt, daysLeft, method }` for the signed-in user's stored grant, online or offline, with no prompt. Read it after `initializeClient` resolves, or after `await client.waitForAuthReady()` following a later sign-in. `available` is `false` with no user, no grant or an expired one. When `available` is `true` with no `expiresAt` (a protected grant stored by an older client), renew the grant to get one.
- **Managing the grant:** `renewOfflineGrantOnline()` replaces the grant while online, and `revokeOfflineGrant()` or `logout({ revokeOffline: true })` removes it. With nobody signed in, for example after the server refused the session, both remove the grant `hasOfflineGrantStored()` reports. `revokeOfflineGrant()` rejects with `STORAGE_UNAVAILABLE` when the device's storage doesn't confirm the removal or doesn't say whose grant it is: call it again. `logout` completes either way; `offlineAuth:revoked` fires only once the grant is gone. `revokeOfflineGrant({ wipeLocal: true })` also deletes everything the signed-in user stored on the device, or with nobody signed in the grant's user, local-only databases included.

### Protecting the grant

`enableOfflineAccess({ allowPinFallback: true, pinProvider })` stores a grant that only the user's PIN unlocks; without it, no name, email or token in the grant is readable. The app shows its own PIN screen and answers the PIN from `pinProvider`: once when the grant is stored, before the request, and once per unlock. With no network, `unlockOffline(pinProvider)` then makes that user the client's, and `getOfflineGrantStatus().method` is `"pin"`.

{{ example: auth/offline-grant-protection }}

Add `preferBiometric: true` to protect the grant with a passkey on the device (`method` is `"largeBlob"`), and keep the PIN for where no passkey can protect it or the user declines. `result.method` says which was stored.

| Options | Stored grant |
|---|---|
| neither option | `signed`: unlocks with no prompt |
| `allowPinFallback`, `pinProvider` | `pin` |
| `preferBiometric`, `allowPinFallback`, `pinProvider` | `largeBlob`, else `pin` |
| `preferBiometric` | `largeBlob`, else nothing: `{ enabled: false, reason: "biometric_unavailable" }` |

- **No PIN:** when the PIN would protect the grant and there is no `pinProvider`, or one that answers `""`, `enableOfflineAccess` sends no request, stores nothing and returns `{ enabled: false, reason: "pin_required" }`.
- **Launch:** a PIN grant is never unlocked at launch; call `unlockOffline(pinProvider)` from your PIN screen.
- **Renewal:** `renewOfflineGrantOnline(pinProvider)` keeps the grant's protection and retention. It asks for the passkey, or the PIN the grant was stored with, before the request. It returns `false` and keeps the stored grant when that does not open it, or when the signed-in user changes meanwhile.
- **Sign-out:** `retention: { preserveOnSignOut: false }` makes every `logout()` remove the grant. With `true`, or no `retention`, a plain `logout()` keeps it.
- **User changes:** `enableOfflineAccess` throws `JsBaoError` with code `UNAVAILABLE` and stores nothing when the signed-in user changes before the grant is stored.
- **Refusals:** `unlockOffline` returns `false`, emits `offlineAuth:failed` with one of these reasons and leaves the grant stored:

| `reason` | When | What the app does |
|---|---|---|
| `pin_required` | A PIN grant and no PIN provider | Pass a PIN provider |
| `pin_incorrect` | A wrong or empty PIN | Ask for the PIN again |
| `invalid_grant` | The stored grant cannot be read | Ask the user to sign in online and enable offline access again |
| `expired` | The grant's expiry has passed | Ask the user to sign in online and enable offline access again |
| `biometric_cancelled` | The user dismissed the passkey prompt, or the passkey is no longer on the device | Offer to try again, or to sign in online |
| `biometric_failed` | The passkey could not be read | Offer to try again, or to sign in online |
| `interrupted` | A sign-out, a new token or a change of the stored grant came while the passkey or the PIN was asked | Call `unlockOffline(pinProvider)` again if the user still wants to |

**Gotchas**

- **Call `enableOfflineAccess` from a user action such as a click when it creates a passkey.** Some browsers refuse a passkey prompt without one.
- **The new passkey is not a sign-in passkey.** It appears in the user's passkey list as "(offline access)" and the server does not know it. Revoking the grant leaves it there.
- **The protection gates the unlock, not the data.** It keeps the grant's email and name encrypted; it does not encrypt the user's local documents or databases. The client also keeps a last-user record in browser storage, with the user ID and, when the token carries them, the email and name, unencrypted.
- **Require a long PIN.** The client does not limit wrong PINs, so a short one can be guessed from a copy of the browser's storage.
{{/lang}}
{{#lang swift}}
- **Enabling** throws `JsBaoError` `.invalidArgument` in `.offline` mode. `EnableOfflineAccessOptions(preferBiometric: true)` stores the grant behind Face ID / Touch ID, which `unlockOffline()` then asks for.
- **Unlocking** behaves as described under [Offline Launch](#offline-launch).
- **Status:** `client.auth.offlineGrantStatus` answers `available`, `expiresAt`, `daysLeft` and `method` for the signed-in user's stored grant, online or offline, with no prompt. Read it after `await client.waitForStorageReady()`. `available` is `false` with no user, no grant, an expired one or another user's. `client.auth.hasOfflineGrantStored()` says only whether a grant is on the device, also after a sign-out.
- **Managing the grant:** `renewOfflineGrant(options:)` replaces the grant while online, and `revokeOfflineGrant()` or `logout(options: LogoutOptions(revokeOffline: true))` removes it, also with nobody signed in. `RevokeOfflineGrantOptions(wipeLocal: true)` also deletes everything the signed-in user stored on the device, or with nobody signed in the grant's user, local-only databases included. It throws, removing nothing, when the device doesn't say whose grant it is: call it again, or without `wipeLocal` to remove only the grant.

### Protecting the grant

`enableOfflineAccess(options: EnableOfflineAccessOptions(allowPinFallback: true, pinProvider: ...))` stores a grant that only the user's PIN unlocks; nothing in the grant is readable without it. The app shows its own PIN screen and answers the PIN from `pinProvider`: once when the grant is stored, before the request, and once per unlock. With no network, `unlockOffline(pinProvider:)` then makes that user the client's, as `unlockOffline()` does for any other grant, with `offlineIdentity?.method` `"pin"`.

{{ example: auth/offline-grant-protection }}

Add `preferBiometric: true` to store the grant behind Face ID / Touch ID, and keep the PIN for devices with no usable biometrics. The result's `method` says which was stored, `"largeBlob"` or `"pin"`, and `unlockOffline(pinProvider:)` opens either.

- **No usable biometrics:** `preferBiometric` without `allowPinFallback` then sends no request, leaves any stored grant and returns `EnableOfflineAccessResult(enabled: false, reason: "biometric_unavailable")`.
- **No PIN:** when the PIN would protect the grant and there is no `pinProvider`, or one that answers `""`, `enableOfflineAccess` sends no request, stores nothing and returns `EnableOfflineAccessResult(enabled: false, reason: "pin_required")`.
- **Renewal:** `renewOfflineGrant(options:)` never stores less protection than the stored grant has, and keeps its retention unless the options state one. A biometric grant stays biometric with no options and no prompt. A PIN grant needs `allowPinFallback` and a `pinProvider`, whose PIN protects the new grant. When the protection cannot be kept, it returns `false` and leaves the stored grant.
- **Sign-out:** `retention: OfflineRetentionOptions(preserveOnSignOut: false)` makes every `logout()` remove the grant. With `true`, or no `retention`, a plain `logout()` keeps it.
- **User changes:** when the user signs out or another signs in before the grant is stored, nothing is stored: `enableOfflineAccess` throws `JsBaoError` `.unavailable` and `renewOfflineGrant` returns `false`.
- **Refusals:** `unlockOffline(pinProvider:)` and `unlockOffline()` return `false`, emit `OfflineAuthFailedEvent` with one of these reasons and leave the grant stored:

| `reason` | When | What the app does |
|---|---|---|
| `pin_required` | A PIN grant and no PIN provider | Pass a PIN provider |
| `pin_incorrect` | A wrong or empty PIN | Ask for the PIN again |
| `invalid_grant` | The stored grant cannot be read | Ask the user to sign in online and enable offline access again |
| `expired` | The grant's expiry has passed | Ask the user to sign in online and enable offline access again |
| `biometric_cancelled` | The user dismissed Face ID / Touch ID | Offer to try again, or to sign in online |
| `interrupted` | A sign-out, a new token or a change of the stored grant came while the PIN or Face ID / Touch ID was asked | Call `unlockOffline(pinProvider:)` again if the user still wants to |
| `user_mismatch` | A user is signed in with a token and the stored grant is another user's | Enable offline access for the signed-in user |
| `pin_unverified` | A `pin` grant stored without PIN protection; it never unlocks | Ask the user to sign in online and enable offline access again |

The PIN keeps the grant's email and name encrypted; it does not encrypt the user's local documents or databases. The client also keeps a last-user record in the app's storage, with the user ID and, when the token carries them, the email and name, unencrypted.
{{/lang}}
{{#lang kotlin}}
After `unlockOffline()` answers `true`, `userId` is set, `networkMode` is `OFFLINE`, and the user's stored documents and db3 copies open. The default grant is `signed`: the secure store seals it, and it unlocks with no prompt.

### Protecting the grant

Pass `preferBiometric = true` to store a grant that only the system biometric prompt unlocks (its `method` is `largeBlob`); enabling shows no prompt. Add `allowPinFallback = true` and a `pinProvider` so that, where no strong biometric is enrolled, the grant is protected by a PIN instead (`method` is `pin`). The app shows its own PIN screen and answers the PIN from `pinProvider`: once when the grant is stored, and once per unlock. To unlock, pass what opens the stored grant: `UnlockOfflineOptions(biometric = BiometricPromptUnlock(activity, title, cancelLabel), pinProvider = { ... })`. The prompt is shown over the Activity the user is on.

{{ example: auth/offline-grant-protection }}

- **PIN only:** `allowPinFallback = true` without `preferBiometric` always stores a PIN grant.
- **No protection available:** with `preferBiometric = true`, no strong biometric and no PIN fallback, `enableOfflineAccess` answers `enabled = false` with `reason = "biometric_unavailable"`. It sends no request and leaves a stored grant as it was.
- **Invalid PIN setup:** `allowPinFallback = true` with no `pinProvider`, or a provider that answers an empty PIN, throws `JsBaoError` with `INVALID_ARGUMENT` before any request. An exception your provider throws reaches the caller.
- **Wrong PINs:** a wrong PIN keeps the grant. The 10th wrong PIN in a row removes it; the right PIN resets the count.
- **Refusals:** `unlockOffline` answers `false` and emits `JsBaoEvent.OfflineAuthFailed` with one of these reasons:

| `reason` | When | What the app does |
|---|---|---|
| `biometric_required` | A biometric grant and no `UnlockOfflineOptions.biometric` | Pass a `BiometricPromptUnlock` |
| `biometric_cancelled` | The user dismissed the prompt; the grant is kept | Offer to try again |
| `biometric_invalidated` | A new enrolment, or removing the lock screen, invalidated the key; the grant is removed | Ask the user to sign in online again |
| `biometric_failed` | Any other prompt failure, such as a lockout; the grant is kept | Offer to try again later |
| `pin_required` | A PIN grant and no `UnlockOfflineOptions.pinProvider` | Pass a `pinProvider` |
| `pin_incorrect` | The PIN was wrong; the grant is kept | Ask for the PIN again |
| `pin_locked` | The 10th wrong PIN in a row; the grant is removed | Ask the user to sign in online again |
| `interrupted` | A logout, a revoke, a renewal or another unlock ran while the prompt showed or the PIN was asked; nothing changed | Call `unlockOffline` again if the user still wants to |
| `expired`, `app_mismatch`, `user_mismatch` | Checked before the prompt or PIN, and the expiry again after it | Sign in online |

### Retention on sign-out

`retention = OfflineRetentionOptions(preserveOnSignOut = ...)` decides what a sign-out does to the stored grant. The policy is stored with the grant, so it also holds after a restart:

- `false`: every `logout()` removes the grant and emits `OfflineAuthRevoked`.
- `true`, or no `retention`: a plain `logout()` keeps the grant, so the user can unlock offline afterwards without going online. A protected grant still asks for the biometric or the PIN.
- `logout(LogoutOptions(revokeOffline = true))` and `revokeOfflineGrant()` remove the grant whatever the policy, with no prompt.

### Renewal

`renewOfflineGrant()` never stores weaker protection than the stored grant of the same user:

- A biometric grant stays biometric, re-sealed with no prompt. Where biometrics can no longer be used, it becomes a PIN grant if you pass `allowPinFallback` and a `pinProvider`; otherwise it answers `false` and keeps the stored grant.
- A PIN grant needs `allowPinFallback = true` and a `pinProvider`, and is stored under the PIN it answers. Without them, the renewal throws `INVALID_ARGUMENT` and keeps the stored grant.
- A renewal with no `retention` keeps the stored policy; one with a `retention` replaces it.

**Gotchas**

- **The protection gates the unlock, not the data.** It decides who can become the client's user offline and keeps the grant's email and name sealed. It does not encrypt the user's local documents or db3 copies.
- **Don't count on a new fingerprint enrolment to remove the grant.** The client asks the Android Keystore to invalidate the key when a biometric is enrolled (`setInvalidatedByBiometricEnrollment(true)`), but that has not been verified on a device. If enrolling a new fingerprint must end offline access in your app, call `revokeOfflineGrant()` yourself when you detect it.
- **Pass a new `BiometricPromptUnlock` with the current Activity on each unlock.** The prompt needs a screen; cancelling the coroutine that called `unlockOffline` dismisses it and changes nothing.
- **Renew a PIN grant with the same options you enabled it with.** A renewal timer that calls `renewOfflineGrant()` with no options fails with `INVALID_ARGUMENT` for a PIN grant.

---
{{/lang}}

{{#lang ts}}

## Offline Launch

A launch that can't reach the server, or with `navigator.onLine` false, starts as the user who last signed in on the device, with no token, whether or not `persistJwtInStorage` is on. `initializeClient` resolves, `getUserId()` answers that user, `isAuthenticated()` is true, and the user's local stores and stored databases are bound and readable. `getAuthState().offline` and the `auth:state` payload's `offline` are true while a user is known and no token is held.

{{ example: auth/offline-launch }}

- **Who is resumed:** only the last user signed in on the device. With `autoUnlockOfflineOnInit` (default `true`) the launch unlocks that user's own stored offline grant (`offlineAuth:unlocked` fires); a grant for another user is ignored. With no usable grant, or the option `false`, the user is resumed from the device's record when they were online within the past 7 days; otherwise the launch is signed out.
- **Protected grants:** a `pin` or `largeBlob` grant is the only way in for its user. A `pin` grant is never unlocked at launch (no PIN to ask for), so the launch is signed out.
- **Reconnect:** when the server is reachable, the client refreshes as the same user: `auth-success` and `auth:state` (`offline: false`) fire, the socket connects, and no database is released, so writes made offline are sent.
- **Ending it:** only a refresh answered 401, `logout()` or `setToken(null)`. The 401 emits one `auth-failed` and an unauthenticated `auth:state`. Afterwards no offline launch resumes that user or unlocks their grant by itself until a token is applied again; an explicit `unlockOffline()` still works.

**Watch out when gating the sign-in screen:** gate it on `authenticated`, not on holding a token, and don't send the user to sign-in on a network error. Read `offline` to show that the app is working from the device's data.

---
{{/lang}}
{{#lang swift}}

## Offline Launch

A launch whose session refresh can't reach the server starts as the user who last signed in on the device, with no token, whether or not `persistJwtInStorage` is on. `userId` is set, `isAuthenticated()` and `authState.authenticated` are true, and the user's storage and stored db3s are bound and readable once `waitForStorageReady(timeout:)` returns. `authState.offline` and `AuthStateEvent.offline` are true while a user is known and no token is held.

{{ example: auth/offline-launch }}

- **Who is resumed:** only the last user signed in on the device. With `JsBaoClientOptions(autoUnlockOfflineOnInit:)` at its default `true`, the launch unlocks that user's own stored offline grant (`OfflineAuthUnlockedEvent`, `offlineIdentity?.method` `"signed"`; a biometric grant asks for Face ID / Touch ID). With no usable grant, or the option `false`, the user is resumed from the device's record (`method: "lastUser"`) when they were online within the past 7 days; otherwise the launch is signed out.
- **Reconnect:** when the server is reachable, the client refreshes as the same user: `AuthSuccessEvent` and an `AuthStateEvent` with `offline` false fire, the socket connects, and no db3 is released, so writes made offline are sent. With `JsBaoClientOptions(autoNetwork: false)`, call `setShouldConnect(true)` once at launch; the socket then connects when the session returns.
- **Ending it:** only a refresh answered 401, or `logout()`. The 401 emits `AuthFailedEvent` and an unauthenticated `AuthStateEvent`. Afterwards no offline launch resumes that user or unlocks their grant by itself until they sign in again; an explicit `unlockOffline()` still works.
- **`unlockOffline()`:** makes `isAuthenticated()` true and binds the user's storage and db3s before it returns. It pins `networkMode` to `.offline` until reachability returns, then puts back the mode it replaced, unless the app called `setNetworkMode` in between.

**Watch out when implementing offline launch:**

- **Gate the sign-in screen on `authenticated`, not on holding a token.** Use `client.auth.token != nil` only where a token itself is needed, and read `offline` to show that the app is working from the device's data.
- **A PIN grant is never unlocked at launch.** The launch with a PIN-protected grant is signed out; call `unlockOffline(pinProvider:)` from your PIN screen.

---
{{/lang}}

## Logout

{{ example: auth/logout }}

{{#lang ts}}
`logout` accepts an options object to control teardown:

```typescript
await client.logout({
  redirectTo: "/signed-out",
  wipeLocal: true,         // delete all locally stored database copies, their titles and permissions, and the KV cache
  revokeOffline: true,     // also delete the persisted offline grant
  clearOfflineIdentity: true, // default true — drop in-memory offline identity
  waitForDisconnect: true, // wait for WS close before resolving
});
```

With nobody signed in (a launch whose session was refused), `wipeLocal` deletes the data of the last user signed in on the device, local-only databases included, and signs out tabs still signed in as that user.

Logout fires `auth:logout` immediately and `auth:logout:complete` when finished.

- **Other tabs:** the app's other open tabs signed in as the same user are signed out too, with the same events and the same `wipeLocal`. Handle `auth:logout` or `auth:state` in every tab; don't broadcast the sign-out yourself.
- **No connection:** the sign-out holds across reloads until someone signs in, and the client ends the server session once it can reach the server.

**Watch out when using `wipeLocal`:** it deletes edits not yet sent, including those made in another tab, and databases stored only on the device. To warn first, look for `pendingWrites > 0` or `localOnly` in `await client.db3.stored()`, which covers every tab's edits.
{{/lang}}
{{#lang swift}}
`auth.logout(options:)` takes a `LogoutOptions` — `wipeLocal` (delete locally stored database copies + KV cache), `revokeOffline` (also revoke any stored offline grant), `clearOfflineIdentity` (defaults `true`), `waitForDisconnect` (await WebSocket teardown before returning; defaults `false`). With nobody signed in (a launch whose session was refused), `wipeLocal` deletes the data of the last user signed in on the device, local-only databases included. Logout fires `auth:logout` immediately and `auth:logout:complete` when finished — the same event names as JS.
{{/lang}}

---

## Auth State in Apps

The neutral signal is the client's own auth state: `client.isAuthenticated()` is the live boolean, and `client.waitForAuthReady()` waits until a user is authenticated, returning the `userId` and auth `mode` (`online`/`offline`) — it resolves on sign-in, not on mere client readiness, and times out if nobody signs in. See [Token Inspection & Manual Token](#token-inspection--manual-token) for the compiled calls. Gate the app's main layout on that signal so child views can assume an authenticated user, and react to auth loss centrally. The patterns below are **framework wiring** around that flag — the starter template implements them; if you're not using it, replicate them.

{{#lang ts}}
The template ([primitive-vue-template](https://github.com/Primitive-Labs/primitive-vue-template)) provides a `userStore` (Pinia) and `AppLayout` that mirror `client.isAuthenticated()` into a reactive `userStore.isAuthenticated`.

### Two key flags (template store)

- **`isInitialized`** — one-way. Becomes `true` once the store has wired listeners and loaded auth config. Does not mean the user is signed in. Used by router guards.
- **`isAuthenticated`** — live reactive. Can flip in either direction at any time (token expiry, server invalidation, login).

### Layout gate (recommended default)

Web-template glue (Vue) gating `<router-view>` on the auth flag:

```vue
<template v-if="!userStore.isAuthenticated">
  <LoadingSpinner />
</template>
<div v-else>
  <router-view />  <!-- currentUser guaranteed non-null inside here -->
</div>
```

Components inside the gate **don't** need to null-check `currentUser` or watch `isAuthenticated`. If auth is lost, they unmount.

### Offline launch and sign-out (template)

- **Offline launch is a setting.** With `offlineLaunch` in `src/config/offlineLaunch.ts` `false` (the default), an open app works offline and opening it needs the network. Set it to `true` and deploy a new build to let a signed-in member's app open offline too.
- **Device check.** An offline launch shows `DeviceUnlock` instead of the routes while `userStore.deviceLocked` is true: the member unlocks with this device's passkey, or the connection returns. Only a member who signed in with a passkey kept on the device, or created one there, while the setting was on is asked.
- **Sign-out removes the member's data.** `userStore.logout()` passes `wipeLocal` and `revokeOffline`. Ask first when unsent edits would be lost, as `SignOutConfirm.vue` does:

```typescript
const startedAs = await userStore.signedInMember();
const unsent = await userStore.unsentEdits(); // null: could not be counted
if (unsent === 0 || (await confirmSignOut(unsent))) {
  await userStore.logout(undefined, { startedAs });
}
```

**Watch out when changing the template's session handling:**

- **Don't call `client.logout()` on `auth-failed`.** With `wipeLocal` it deletes edits the member has not sent. The store only clears its own state; the edits are sent at the member's next sign-in.
- **The device check is a screen, not encryption.** It does not protect the data in the browser's storage.
- **`currentUser` can be provisional offline.** With no stored profile, `properties` is `{}` until the server answers. Write an `authCheck` that denies by default.
- **Reload an app that stays offline** after more than about four minutes without the server.

### Onboarding hand-off (template)

Every sign-in method in the template funnels through a shared `/onboarding` route (`PrimitiveOnboarding`): `PrimitiveLogin` (OTP verify and passkey conditional UI) and `PrimitiveSignInCallback` (the emailed-link/OAuth callback page) push to it with `continueURL`, `isNewUser`, and `promptAddPasskey` as query params (state survives a refresh), and the route handles profile completion and the passkey prompt before navigating to the continue URL. `PrimitiveLogin` takes `onboardingRoute` or `onboardingUrl` to configure the target (omit both and sign-in navigates straight to the continue URL); `PrimitiveSignInCallback` always hands off to the route named `"onboarding"` — rename it in `src/router/routes.ts` if you rename the route. Customize the step (name/avatar required or optional, passkey prompt) in `PrimitiveOnboarding.vue` directly — it's template code, not a props contract.

### Reactive watchers (downstream stores)

Web-template glue (Vue) reacting to auth-state transitions — initialize on sign-in, reset on sign-out:

```typescript
watch(
  () => userStore.isAuthenticated,
  async (isAuth, wasAuth) => {
    if (isAuth && !wasAuth) await myStore.initialize();
    else if (!isAuth && wasAuth) myStore.reset();
  },
  { immediate: true }
);
```
{{/lang}}
{{#lang swift}}
The template ([primitive-swift-template](https://github.com/Primitive-Labs/primitive-swift-template)) provides `AppState` + `AuthModel` (`@Published isAuthenticated`/`userId`/`loginState`, and `authFailure` — the last failed sign-in with its typed `AuthCode` and message, so branch on `authFailure?.code` rather than on message text) and `AuthGate` — SwiftUI glue that mirrors `client.isAuthenticated()` into observable state. All of it is app code: read and change it like the rest of your source.

### Layout gate (recommended default)

The template's `AuthGate(appState:appName:) { content }` is the layout gate; it walks initializing → restoring a session → login (`LoginView`) → connecting → connected and renders `content` only for a signed-in user who has connected once, or who unlocked an offline launch (below), so views inside never null-check the user:

```swift
AuthGate(appState: appState, appName: "MyApp") {
  RootView()  // user guaranteed non-nil inside here
}
```

### Offline launch and sign-out (template)

- **Offline launch is a setting.** With `OfflineLaunch.isEnabled` in `App/OfflineLaunch.swift` `false` (the default), an open app works offline and opening it needs the network. Set it to `true` and ship a new build to let a signed-in member open the app offline too.
- **Device unlock.** An offline launch shows `DeviceUnlockView` instead of `content` while `appState.launchPhase` is `.locked`: the member unlocks with Face ID, Touch ID or the device passcode, or the connection returns. Keep `NSFaceIDUsageDescription` in `Info-Partial.plist`; iOS stops an app that asks for Face ID without it.
- **Reconnecting is the client's.** The setting also passes `autoNetwork: true` to the client, which refreshes the session, reconnects and sends queued edits when the network returns. Add no reconnect code.
- **Sign-out removes the member's data.** Call `requestSignOut()` from a button: it signs out, or sets `signOutPrompt` when unsent edits would be lost. `ProfileView` shows the question:

```swift
Button("Sign Out", role: .destructive) { Task { await appState.requestSignOut() } }
  .alert("Sign out?", isPresented: .constant(appState.signOutPrompt != nil), presenting: appState.signOutPrompt) { _ in
    Button("Sign Out", role: .destructive) { appState.confirmSignOut() }
    Button("Cancel", role: .cancel) { appState.cancelSignOut() }
  } message: { Text($0.warning) }
```

**Watch out when changing the template's session handling:**

- **Don't call `client.logout` on `AuthFailedEvent`.** With `wipeLocal` it deletes edits the member has not sent. `AuthModel` only clears its own state; the edits are sent at the member's next sign-in.
- **The device unlock is a screen, not encryption.** It does not encrypt the data on the device, and a device with no passcode opens without a prompt.
- **Quit and reopen an app that stays offline** after more than about four minutes without the server.

### Reactive observers (downstream state)

SwiftUI/Combine glue reacting to auth-state transitions — subscribe to `auth.$isAuthenticated` (the `AuthModel` `AppState` owns) to initialize or reset downstream state:

```swift
appState.auth.$isAuthenticated
  .sink { isAuth in
    if isAuth { Task { await myStore.initialize() } }
    else { myStore.reset() }
  }
  .store(in: &cancellables)
```
{{/lang}}

### Initialization order

1. Auth ready (`isAuthenticated` true, or `await client.waitForAuthReady()`)
2. Subscribe to databases (`db3.subscribe(...)`)
3. Query data

Don't subscribe to databases or hit data APIs before step 1.

---

## Deferred Grant Resolution at Signup

Sign-in resolves any pending database shares and group adds addressed to the user's email automatically.

Implications:

1. **Don't re-grant after signup.** If a database was shared with the email pre-signup, the new user already has access — the deferred grant resolved automatically.
2. **Domain-mode apps re-validate at resolution.** Deferred grants for emails outside allowed domains are silently dropped.
3. **No WebSocket event announces the resolution.** Refresh the inviter's UI on their next read.

See the [Invitations guide](AGENT_GUIDE_TO_PRIMITIVE_INVITATIONS.md#deferred-grants).

---

{{#lang ts}}
## Invite Token Persistence Across Auth Round-Trips (Template Pattern)

The neutral contract is small: pass the `inviteToken` to the auth call that completes sign-in (`client.otpVerify(...)`, `magicLinkVerify`, or the OAuth flow) so the server resolves deferred grants atomically at verification time. The only hard part is that when the recipient isn't signed in, the token must **survive the auth redirect** — and that round-trip is web-template glue.

The template implements the round-trip in `src/lib/inviteToken.ts` (sessionStorage); the one Primitive call below is `client.otpVerify(email, code, { inviteToken })`:

```typescript
import {
  isPlausibleInviteToken,
  setPendingInviteToken,
  getPendingInviteToken,
  settleInviteToken,
} from "@/lib/inviteToken";

// Stash on the accept page when user is signed out:
if (!user.isAuthenticated && isPlausibleInviteToken(rawToken)) {
  setPendingInviteToken(rawToken);  // saved to sessionStorage
}

// Consume during auth (done automatically by userStore):
const inviteToken = getPendingInviteToken() ?? undefined;
await client.otpVerify(email, code, { inviteToken });
if (inviteToken) settleInviteToken(inviteToken); // pending → carried
```

The token is saved to `sessionStorage` under the key `"primitive:pendingInviteToken"`. The template's `userStore` automatically reads and forwards it through every auth path — `login()` (OAuth), `verifyOtp()`, the magic-link callback, and `registerPasskey()`. For OAuth and emailed links, the token also rides in the `state` parameter so the callback page can recover it even when the link opens in a tab without the original `sessionStorage`.

After a sign-in that sent it, the token moves to `"primitive:carriedInviteToken"`, which the accept page reads when the visitor returns and which is never sent to another sign-in.

**`InviteAcceptPage` (template-provided):** The template ships a ready-made component at `src/pages/InviteAcceptPage.vue`, routed at `/invite/accept?inviteToken=...`. It handles:

- **Preview** — reads `client.invitations.preview(token)` and shows what the invitation shares, to signed-in and signed-out visitors.
- **Signed-in user** — prompts "Accept with this account or sign out and use a different one." Calls `client.invitations.accept(token)` on confirm.
- **Signed-out user** — stashes the token in `sessionStorage` and redirects to login with `continueURL=/invite/accept`. The auth method sends the token, so the server accepts the invitation during sign-in, and the visitor lands back on the page, which shows the invitation accepted. A sign-in that sent no token (a passkey sign-in) leaves it pending, and the page accepts it on return without asking again.
- **Error states** — unknown or revoked links, expired and already-accepted invitations, `INVITE_TOKEN_INVALID` from accept, and a retryable state when the preview can't be read after sign-in.

If you're using the template, this route is already wired in `src/router/routes.ts`. Point your invitation emails at `${yourApp.baseUrl}/invite/accept?inviteToken=${token}`. You do **not** need to rebuild any of this.

**When building on the raw API** (without the template): stash and restore the token manually, pass it to the auth method that completes sign-in, and never send it to a later sign-in: a used token fails that sign-in with `INVITE_TOKEN_INVALID`. The `isPlausibleInviteToken` helper (16–512 chars, URL-safe charset) guards against obviously invalid input before touching storage.
{{/lang}}

---

## Test User Sign-In (per-app whitelist)

There is **no `primitive test-users` CLI command**. The bypass is server-side: an OTP request for an email shaped like `<base-local>+primitivetest<suffix>@<base-domain>` accepts the magic code `"000000"` instead of the emailed code, but **only when the base address is on the app's `testAccountBaseEmails` whitelist**.

This is the recommended sign-in for local/dev builds as well as CI: sign in through the app's real login UI with a derived address and `"000000"`, so routine development exercises the production auth flows on short-lived, member-scoped tokens.

{{ example: auth/test-user-otp }}

Guardrails:

- Per-app whitelist. The base address (`alice@example.com`) must be on the app's `testAccountBaseEmails` list — explicit owner consent.
- Only `+primitivetest<suffix>` derivatives are eligible. The bare base is never a test account.
- First verify provisions the derived user through the standard signup path and returns the real `isNewUser`, so first-run/new-user flows are testable through the bypass. Signup-mode gates apply as 403s exactly like a normal signup: `INVITATION_REQUIRED` (invite-only, no invitation), `ADDED_TO_WAITLIST` (invite-only with waitlist — the address is added), `DOMAIN_NOT_ALLOWED` (domain mode); an `inviteToken` is honored and provisions with the invitation's role (member-role invitations only — see the reserved-email boundary below).
- Issued tokens are short-lived (~30 minutes) and carry a `primitiveBypass: true` claim that gets re-checked on every request, so removing the base from the whitelist revokes sessions immediately.
- `+primitivetest*` accounts can sign in as ordinary members but are reserved at admin / owner / invitation boundaries — they cannot hold those roles. Admin-only paths need a real admin sign-in.

The whitelist is `[app].testAccountBaseEmails` in `app.toml` (max 50 bases per app), applied with `primitive config push --only app`. The web-admin settings UI edits the same list.

Every user listing marks these accounts with `testUser: true` and filters them with `testUsers=include|exclude|only`: `primitive users list --test-users exclude`, `ctx.users.list({ testUsers: "exclude" })`, and the users REST endpoint. The admin console's Users page hides them by default.

**Invite-only apps: pre-create the member.** A fresh derived address on an invite-only app is gated at the email step (`INVITATION_REQUIRED` / `ADDED_TO_WAITLIST`) before any code is accepted. For CI, skip the invitation flow: `primitive users create <base>+primitivetest-<x>@<domain>` adds the membership directly (no invitation email), and the OTP sign-in with `"000000"` then proceeds as an existing member (the response's `isNewUser` is `false` — pre-created members can't exercise new-user flows).

**Entitlement-gated features: grant via a property write.** When features key off a [user property](AGENT_GUIDE_TO_PRIMITIVE_USER_PROPERTIES.md) (subscription tier, feature flags), a console admin sets the test user's state directly — `primitive users set-properties <userId> --data '{...}'`.

**Don't use this in production user flows.**

---

## Customizing Email Templates

The `email-sign-in` email is one of the transactional types Primitive sends; override it with a custom subject and branded HTML/text body — and delete the `{{#if magicLink}}` block if the app should never send a clickable link. Sign-in renders only `email-sign-in`: an override stored under `magic-link` or `otp` is listed as retired and never rendered. Email templates are a cross-cutting configuration surface — the full type list, template variables, override/revert model, and CLI commands live in the [Configuration guide](AGENT_GUIDE_TO_PRIMITIVE_CONFIGURATION.md). Custom types are sent from a server function with `ctx.api.email.send`.

---

## Gotchas {#implementation-checklist}

- **Check method availability before rendering sign-in controls.** Use `getAuthConfig()` so disabled providers are not offered.
- **Wait for authentication before loading app data.** Initialize auth, subscribe to databases, then run queries. React to later sign-out as well as sign-in.
- **Preserve invitation tokens through redirects.** Pass the token into sign-in verification; use explicit acceptance for an already signed-in user.
- **Keep email code entry available.** A sign-in link may be opened on a device without the app.
- **Use error codes for recovery.** Show your own message and retain a generic fallback for unknown errors.

{{#lang ts}}
- **A network interruption is not proof of sign-out.** Use `auth-failed` and `auth:onlineAuthRequired` to decide when to request sign-in again.
- **A headless job must handle `access_token_rejected`.** The client keeps a refused access token; set a new token or stop the job.
- **Offer passkey registration after sign-in.** The template’s onboarding route handles this; custom UI should check `promptAddPasskey`.
{{/lang}}
{{#lang swift}}
- **Do not clear the session after a transport failure.** Retry transient failures; request sign-in again when the server rejects refresh credentials.
- **Returning Apple identities need explicit invitation acceptance.** Call `invitations.accept` after sign-in when carrying a pending token.
{{/lang}}
{{#lang kotlin}}
- **Going online with no session ends offline.** `goOnline()` or `setNetworkMode(NetworkMode.ONLINE)` with no session the client can restore raises `AuthOnlineRequired` (after an `AuthFailed` with reason `networkMode:online` when the server refused the session) and sets `NetworkMode.OFFLINE`. Sign the user in with an email code or link, then call `goOnline()` again.
- **Passkey and Google sign-in are refused offline.** After `AuthOnlineRequired`, call `setNetworkMode(NetworkMode.AUTO)` before offering them.
{{/lang}}
