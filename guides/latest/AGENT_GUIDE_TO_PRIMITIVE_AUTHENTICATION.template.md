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

Each method must be enabled in the Admin Console. Check availability with `getAuthConfig()` before showing UI.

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

- **With a web app:** set the environment’s `webUrl`, allow-list its `/oauth/callback` URL, and set `iosAppId`. Deploy the association document before enabling the `applinks:` entitlement. The template receives universal links through `.onContinueUserActivity` and custom schemes through `.onOpenURL`.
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
The exported `AUTH_CODES` constant covers: `ADDED_TO_WAITLIST`, `INVITATION_REQUIRED`, `DOMAIN_NOT_ALLOWED`, `INVALID_TOKEN`, `TOKEN_EXPIRED`, `PASSKEY_NOT_ENABLED`, `PASSKEY_RP_NOT_CONFIGURED`, `PASSKEY_USER_VERIFICATION_FAILED`, `MAGIC_LINK_NOT_ENABLED`, `WAITLIST_ENTRY_UPDATED`, `INVITE_TOKEN_INVALID`. A bad invite token — invalid, expired, or already redeemed — always answers `INVITE_TOKEN_INVALID`. The server may also return `RATE_LIMITED`, `OTP_MAX_ATTEMPTS`, `RESERVED_EMAIL_FOR_ADMIN`, and `GOOGLE_OAUTH_MISCONFIGURED` (the selected Google client's `clientSecret` does not resolve to a stored app secret — an operator fix, not a user one; only the web flow returns it, since a PKCE sign-in is not failed closed on an unresolvable stored value — it still needs the same fix, it just fails at Google as `INVALID_TOKEN` instead) — compare those as string literals.

The same `AuthError` codes apply to `emailSignInRequest`/`magicLinkVerify`, the `passkey*` methods, and the OAuth code exchange — `handleOAuthCallback` and the static `exchangeOAuthCode` reject with `AuthError` too, so a Google sign-in that lands on the waitlist arrives as `err.code === AUTH_CODES.ADDED_TO_WAITLIST` rather than as message text.
{{/lang}}
{{#lang swift}}
`AuthCode` also carries the SDK-generated cases `.tokenInvalid`, `.refreshFailed`, `.networkError`, and `.unauthorized`, plus `.passkeyNotEnabled`, `.passkeyRpNotConfigured`, `.passkeyUserVerificationFailed` and `.memberInvitationsDisabled` from the server. Server codes outside the enum (e.g. rate limiting) arrive with `code == nil` — fall back to `error.message`.

The same `AuthError` codes apply to `emailSignInRequest`/`magicLinkVerify` and `handleSignInCallback`, which refuses a URL outside its grammar with `.invalidToken`.

**Don't sign the user out on every failed call.** When a request gets a 401 the client refreshes the token and retries. If the refresh itself can't reach the server, the call does not fail as an HTTP 401 — it fails as a transport error carrying no HTTP status, because that is a transient outage rather than a rejected credential. Retry it instead of clearing the session. Only a refresh the server actually rejects surfaces as `HttpError(status: 401, message: "Invalid credentials")`, and that is the one to sign out on.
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
{{#lang ts}}
| Provider toggles | What `getAuthConfig()` reports. | `[auth]` in `app.toml` (`googleOAuthEnabled`, `emailSignInEnabled`, `passkeyEnabled` + `[auth.passkeys]`) → `config push`. |
{{/lang}}
{{#lang swift}}
| Provider toggles | What `getAuthConfig()` reports. | `[auth]` in `app.toml` (`googleOAuthEnabled`, `emailSignInEnabled`, `appleSignInEnabled`, `appleAudiences`) → `config push`. Enable Sign in with Apple by setting `appleSignInEnabled = true` and `appleAudiences = ["<bundle-id>"]` (`hasApple` then reports true). |
{{/lang}}

{{#lang ts}}
**CORS misconfiguration blocks bootstrap.** When the serving origin is missing from `corsAllowedOrigins`, the browser blocks the client's bootstrap refresh (`POST …/api/auth/refresh` → 403, no `access-control-allow-origin`): `initializeClient` throws `initializeClient refresh failed (network)` before `getAuthConfig()` is reached, and the template app's login surfaces the error. Fix by adding the serving origin to `[cors].allowedOrigins` and running `primitive config push --only app`; inspect with `primitive apps get`. Common triggers: serving on a non-default port, or a newly deployed domain.
{{/lang}}

Dev → prod checklist: in `app.toml`, add the production origin to `[cors].allowedOrigins`, set `[app].baseUrl`, add the production OAuth callback to the `redirectUris` of the Google client that will redirect there (`[auth.google.clients.web]` for a browser), and add the production sign-in-link callback to `[auth].emailRedirectUris`; run `primitive config push`; then re-check `getAuthConfig()` reports the expected methods.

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

### Start the flow

{{ example: auth/oauth }}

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

### Handle the callback (static method — when no client yet)

{{ example: auth/oauth-exchange-code }}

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

### The API's callback routes

`GET /app/{appId}/api/oauth/callback?code&state` and `POST /app/{appId}/api/auth/oauth/callback` (JSON `{ code, state, codeVerifier? }`) do the code exchange and set the refresh cookie. They answer only a request made by code: a navigation or `no-cors` request (`Sec-Fetch-Mode` other than `cors` or `same-origin`), a `Sec-Fetch-Dest` other than `empty`, or an `Origin` outside `[cors].allowedOrigins` gets `403` `ACCESS_DENIED` and no cookie. Point Google's redirect at the app's page, never at the API.

A request with no `Sec-Fetch-*` and no `Origin` (native clients, servers) is trusted. Server code that calls these routes for a browser must therefore:

1. Check the browser's request first: validate a single-use OAuth `state` bound to the browser session that started the sign-in (refuse it missing, mismatched or reused), or accept only the app's guarded programmatic exchange, as `refuseUntrustedProxyRequest` in the template's `worker.js` does.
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

## Per-App User Disable

Admins can disable a user's access to a single app without deleting their global user account. The `AppUser` record carries:

| Field | Meaning |
|---|---|
| `status` | `"active"` or `"disabled"`. Missing/null is treated as `"active"`. |
| `disabledAt` | Timestamp the user was disabled. |
| `disabledBy` | `adminId` that performed the disable. |

When `status === "disabled"`:

- Every auth-completion endpoint (OAuth callback, magic-link verify, OTP verify, and any other sign-in path) rejects with `AUTH_USER_DISABLED` before issuing tokens.
- The user's open WebSocket connections are force-disconnected by the server's connection layer.
- Existing access tokens are revoked; in-flight task runs the user started are terminated.

Admin endpoints (admin token required):

```http
PUT /admin/api/apps/{appId}/users/{userId}/disable
PUT /admin/api/apps/{appId}/users/{userId}/enable
```

The admin console exposes the same toggles. App code does not need to special-case disabled users — the platform rejects them before they get an authenticated session. Make sure error UIs render `AUTH_USER_DISABLED` differently from generic auth errors so the user knows to contact an admin.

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

A Node script, cron job or CI step signs in with an app access token (`prim_…`) passed as `token` — no browser, no password, no refresh cookie. Mint it for the user the job runs as with `primitive tokens create --name <name> --user <userId>` and keep it in a secret. `--ttl <duration>` (`m`/`h`/`d`/`w`/`mo`/`y`) sets an expiry; without it the token never expires. `primitive tokens list` and `primitive tokens revoke <token-id>` manage existing tokens.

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

The proxy sets the session cookie, so it must answer only the app's own pages. The template's `worker.js` forwards a request only when `Sec-Fetch-Site` is `same-origin` and it is not a navigation (`Sec-Fetch-Mode` not `navigate`, `Sec-Fetch-Dest` not `document`). Without Fetch Metadata it refuses a foreign `Origin`, and forwards a `GET` to `oauth/callback` only with the header `X-Js-Bao-OAuth-Exchange: 1`, which the client sends. Anything else gets `403` and is not forwarded. A hand-written proxy must apply the same rule; keep a copied `worker.js` in step with the template's.
{{/lang}}
{{#lang swift}}
Call `waitForAuthBootstrap()` before checking sign-in state. It restores a usable persisted session or attempts a cookie-based refresh. `storageKeyPrefix` separates stored sessions; `authPersistenceInfo` reports the persistence mode and prefix.

### Gotchas when restoring a session

- A rejected startup refresh leaves the client signed out without emitting `authFailed`. Check the resulting authentication state.
- `logout()` clears the persisted session even without `wipeLocal`.
- After startup, a refresh rejected with 401 clears the session and emits `auth:state` with `authenticated: false`.
{{/lang}}

---

## Logout

{{ example: auth/logout }}

{{#lang ts}}
`logout` accepts an options object to control teardown:

```typescript
await client.logout({
  redirectTo: "/signed-out",
  wipeLocal: true,         // delete all locally stored database copies + KV cache
  revokeOffline: true,     // also delete the persisted offline grant
  clearOfflineIdentity: true, // default true — drop in-memory offline identity
  waitForDisconnect: true, // wait for WS close before resolving
});
```

Logout fires `auth:logout` immediately and `auth:logout:complete` when finished.
{{/lang}}
{{#lang swift}}
`auth.logout(options:)` takes a `LogoutOptions` — `wipeLocal` (delete locally stored database copies + KV cache), `revokeOffline` (also revoke any stored offline grant), `clearOfflineIdentity` (defaults `true`), `waitForDisconnect` (await WebSocket teardown before returning; defaults `false`). Logout fires `auth:logout` immediately and `auth:logout:complete` when finished — the same event names as JS.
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

The template's `AuthGate(appState:appName:) { content }` is the layout gate; it walks initializing → restoring a session → login (`LoginView`) → connecting → connected and only renders `content` when connected, so views inside never null-check the user:

```swift
AuthGate(appState: appState, appName: "MyApp") {
  RootView()  // user guaranteed non-nil inside here
}
```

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

**Entitlement-gated features: grant via a property write.** When features key off a [user property](AGENT_GUIDE_TO_PRIMITIVE_USER_PROPERTIES.md) (subscription tier, feature flags), an app owner or admin sets the test user's state directly — `primitive users set-properties <userId> --data '{...}'`.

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
