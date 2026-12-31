# Agent Guide to Primitive Authentication

Use the client’s authentication APIs to sign users in, restore sessions, and sign out. Starter templates provide the UI and session handling.

## Auth Methods

| Method | When to use |
|--------|-------------|
| OAuth (Google) | Primary auth, redirect-based |
| Email sign-in | One email carrying a 6-digit code and, optionally, a sign-in link (15 min expiry) |
| Sign in with Apple | Native one-call sign-in (`signInWithApple`); gate on `hasApple` |
| Passkey | Native one-call sign-in/registration via `AuthenticationServices`; for returning users |

Each method is turned on under `[auth]` in `app.toml` (see the provider toggles row in Server App Settings ↔ Client Contract). Check availability with `getAuthConfig()` before showing UI.

## Client Setup (no template required)

All flows below run on a plain client — no starter template needed:

```swift
  let client = JsBaoClient(options: JsBaoClientOptions(
    apiUrl: "https://primitiveapi.com",
    wsUrl: "wss://primitiveapi.com",
    appId: "YOUR_APP_ID"
  ))

  // Wait for the bootstrap to restore a persisted session (if any).
  try await client.waitForAuthBootstrap()
  if client.isAuthenticated() {
    let userId = try await client.waitForUserId(timeout: 5)
    print("signed in as \(userId)")
  }
```

In the starter template this wiring is owned for you by `AppState.initialize()` + `AuthModel`.

## Discovering Available Methods

```swift
  let config = try await client.auth.getAuthConfig()
  // AuthConfigInfo: appId, name, mode, waitlistEnabled,
  //   googleOAuthEnabled,
  //   googleClients: { clients: ["ios": (clientId, redirectUris, usable), …] },
  //   passkeyEnabled, passkeyRpConfig, hasPasskey,
  //   appleSignInEnabled, hasApple, emailSignInEnabled

  let methods = (
    // Google registers a client per platform: this is the provider being
    // enabled AND this app's `ios` entry being usable, in one property so the
    // button and the flow cannot disagree.
    google: config.googleSignInAvailable,
    apple: config.hasApple,
    // ONE email capability: one request sends one email carrying both a code
    // and (when a link can be issued) a link, so there is no method to offer.
    email: config.emailSignInEnabled,
    passkey: config.hasPasskey
  )
```

`getAuthConfig()` returns enabled methods and configured Google clients. Each Google client entry includes `clientId`, `redirectUris`, and `usable`; secrets are excluded. It reads the public, unauthenticated `GET /app/{appId}/api/settings/sign-in`; code that doesn't use the client (a login page, a server) can read that route directly and gets the same fields.

Availability is the provider being enabled **and** your platform's entry being usable, together.
`AuthConfigInfo.googleSignInAvailable` computes exactly that against the `ios` entry, and `AppConfigInfo.googleAvailable` is projected from it — the launch UI and the flow cannot disagree.

Use `emailSignInEnabled` to control email sign-in UI. It defaults to `true`.
`hasApple` reports Sign in with Apple availability (`appleSignInEnabled` plus configured Apple audiences); gate the native `signInWithApple` button on it.

## Email Sign-In (One Email, One or Two Credentials)

### Request + verify

One request sends ONE email carrying a 6-digit code and — when a link can be
issued — a sign-in link. Nothing chooses a method: the user types the code or
opens the link, and consuming either one retires both.

```swift
  // The link lands on `options.auth.oauthRedirectUri` when set, else on
  // `client.links.appBaseURL`'s origin + /oauth/callback. When the app's
  // `emailRedirectUris` is non-empty, that target must be on it, or the
  // request is rejected 400 `Invalid redirect URI`; with an empty list the
  // email carries the code alone. Pass `target: .uri("https://...")` to name
  // another target, or `target: .codeOnly` for an email that carries the
  // code alone.
  _ = try await client.auth.emailSignInRequest(email: email)

  // Finish by typing the code from the email...
  let result = try await client.auth.otpVerify(email: email, code: code)

  // ...or by opening the link in the same email, which arrives as a
  // `.magicLink(token:purpose:)` link target. Either one retires both:
  // one email signs the user in once.
  let user = result.user
  let isNewUser = result.isNewUser ?? false
```

Link issuance is **fail-closed**. The email carries a link only when the request
names a redirect target AND that target matches the app's non-empty
`emailRedirectUris`. With no target, or an empty allow-list, the same
`email-sign-in` template renders code-only; a target that misses a non-empty
allow-list is rejected 400 `Invalid redirect URI`. An app that never wants a
link deletes the `{{#if magicLink}}` block from its `email-sign-in` template —
no endpoint renders any other sign-in template, so that removal holds.

`auth.emailSignInRequest(email:)` picks the link's target in this order: the call's `redirectUri` or `target`, `options.auth.oauthRedirectUri`, `links.appBaseURL`'s origin + `/oauth/callback`, and otherwise none (code only). Pass `target: .codeOnly` for an email that carries the code alone; `auth.emailSignInLinkTarget()` returns the target without sending anything. `auth.magicLinkVerify(token:inviteToken:)` returns a `MagicLinkVerifyResult` (`.user`, `.promptAddPasskey?`, `.isNewUser?`) and `auth.otpVerify(email:code:)` an `OtpVerifyResult`.

**Gotcha:** when `[auth].emailRedirectUris` is non-empty, the chosen target must be on it, or the request is rejected `Invalid redirect URI` and no email is sent; the client does not retry without it. Add the target and `primitive config push`, or pass `target: .codeOnly`.

### Make the emailed sign-in link open your app (iOS)

The iOS template sends code-only emails by default. To add a link:

- **With a web app:** set the environment’s `webUrl`, allow-list its `/oauth/callback` URL, and set `iosAppId`. Deploy the association document before enabling the `applinks:` entitlement. To open the app from other web paths, add `"universalLinks": [{ "path": "/accounts", "query": { "tab": "connections" } }]` at the top level of `primitive/config.json`; `routePlatformLink(_:)` returns those URLs as `.notAPlatformLink(url)`. A hand-written document must require `"magic_token": "?*"` on `/oauth/callback`: `*` also matches a missing token, and takes the Google OAuth redirect into the app. The template receives universal links through `.onContinueUserActivity` and custom schemes through `.onOpenURL`.
- **Without a web app:** add `<scheme>://oauth/callback` to `[auth].emailRedirectUris`, then add the `PrimitiveOAuthRedirectURI` key to `Info-Partial.plist` with that same URI. Init supplies the scheme registration.

Without the template, a client sends scheme links when `options.auth.oauthRedirectUri` is `<scheme>://oauth/callback` and that URL is in `[auth].emailRedirectUris`.

Merge redirect URLs into the existing allow-list; pushing only the new URL removes existing entries. Keep URLs used by installed app builds. Custom-scheme links require the app to be installed; retain code entry as an alternative.


### Reading the token (callback page)

The callback delivers the token as a `magic_token` value — **not** `token`, `magicToken`, or `code`:

```swift
  let result = try await client.auth.handleSignInCallback(callbackURL)
  // Token is now stored on the client and WS auto-connects.
  if result.isNewUser == true { showOnboarding() }
  if result.promptAddPasskey == true { offerPasskeyRegistration() }
```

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

To accept an invitation server-side at verify time (so the deferred grant resolves to the signing-in user even when emails differ), pass `inviteToken`:

```swift
  let result = try await client.auth.magicLinkVerify(
    token: magicToken,
    inviteToken: inviteTokenFromUrl
  )
  let user = result.user
  let isNewUser = result.isNewUser ?? false
```

---

## Finishing With the Code

The code half of the same email is verified with the OTP verify call, unchanged:

`auth.otpVerify(email:code:)` returns an `OtpVerifyResult` (`.user`, `.isNewUser?`). To accept an invitation at verify time, pass the `inviteToken` parameter: `auth.otpVerify(email:code:inviteToken:)`.

### Error handling

`AuthError` is thrown for non-2xx responses with a machine-readable code:

```swift
  do {
    _ = try await client.auth.otpVerify(email: email, code: code)
  } catch let error as AuthError {
    switch error.code {
    case .invalidToken,          // bad/expired code
         .tokenExpired,          // token expired
         .invitationRequired,    // invite-only app, no invitation
         .domainNotAllowed,      // domain-mode app, email not in allowed domains
         .addedToWaitlist,       // waitlist enabled, user added
         .waitlistEntryUpdated,  // existing waitlist entry updated
         .magicLinkNotEnabled,   // magic link off in admin console
         .otpMaxAttempts,        // too many wrong codes; request a new one
         .rateLimited,           // too many requests; wait and retry
         .inviteTokenInvalid,    // bad invite token
         .inviteTokenExpired,    // invite token expired
         .inviteAlreadyAccepted: // invite already used
      showUserMessage(error.message)
    default:
      throw error
    }
  }
```

Handle `PASSKEY_USER_VERIFICATION_FAILED` by asking the user to retry and complete biometric or PIN verification. Branch on the returned code, not the app’s current verification policy.

Gate email sign-in UI on `emailSignInEnabled` from `getAuthConfig()`.

`AuthCode` has a case for every code the server returns to an app, among them `.passkeyNotEnabled`, `.passkeyRpNotConfigured`, `.passkeyUserVerificationFailed`, `.memberInvitationsDisabled`, `.rateLimited`, `.otpMaxAttempts`, `.authUserDisabled` and `.emailNotVerified` (Sign in with Apple or Google refused because the provider reports the account's email as unverified), plus the SDK-generated cases `.tokenInvalid`, `.refreshFailed`, `.networkError` and `.unauthorized`. A code the SDK does not name yet arrives with `code == nil` — fall back to `error.message`.

The same `AuthError` codes apply to `emailSignInRequest`/`magicLinkVerify` and `handleSignInCallback`, which refuses a URL outside its grammar with `.invalidToken`.

**Don't sign the user out on every failed call.** When a request gets a 401 the client refreshes the token and retries. If the refresh itself can't reach the server, the call does not fail as an HTTP 401 — it fails as a transport error carrying no HTTP status, because that is a transient outage rather than a rejected credential. Retry it instead of clearing the session. Only a refresh the server actually rejects surfaces as `HttpError(status: 401, message: "Invalid credentials")`, and that is the one to sign out on.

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

### Start the flow

```swift
  // True when Google OAuth is enabled AND the `ios` client entry is usable.
  let googleAvailable = await client.checkOAuthAvailable()
  if googleAvailable {
    // Open this URL in a browser / ASWebAuthenticationSession.
    let authUrl = try await client.startOAuthFlow(
      redirectUri: redirectUri,
      continueUrl: continueUrl
    )
    _ = authUrl
  }

  // On the callback (?code=&state=): token is stored, WS reconnects.
  try await client.handleOAuthCallback(code: code, state: state)
```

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

### Handle the callback (instance method — preferred)

When the callback page can construct a client (you already have the JWT or are happy to re-init), extract `code`/`state` from the callback and pass them to `handleOAuthCallback`:

```swift
  if !code.isEmpty && !state.isEmpty {
    try await client.handleOAuthCallback(code: code, state: state)
    // Token now stored, WebSocket reconnected. Navigate.
  }
```

### Handle the callback (static method — when no client yet)

```swift
  let token = try await JsBaoClient.exchangeOAuthCode(
    apiUrl: apiUrl,
    appId: appId,
    code: code,
    state: state
  )
  // Persist however your app does (e.g. Keychain), or pass to the client.
```


**Don't:**

```swift
// WRONG — handleOAuthCallback does not return the token; it stores it.
let token = try await client.handleOAuthCallback(code: code, state: state)
```

### The API's callback routes

`GET /app/{appId}/api/oauth/callback?code&state` and `POST /app/{appId}/api/auth/oauth/callback` (JSON `{ code, state, codeVerifier? }`) do the code exchange and set the refresh cookie. They answer only a request made by code: a navigation or `no-cors` request (`Sec-Fetch-Mode` other than `cors` or `same-origin`), a `Sec-Fetch-Dest` other than `empty`, or an `Origin` outside `[cors].allowedOrigins` gets `403` `ACCESS_DENIED` and no cookie. Point Google's redirect at the app's page, never at the API.

A request with no `Sec-Fetch-*` and no `Origin` (native clients, servers) is trusted. Server code that calls these routes for a browser must therefore:

1. Check the browser's request first: validate a single-use OAuth `state` bound to the browser session that started the sign-in (refuse it missing, mismatched or reused), or accept only the app's own requests, as the auth proxy module (`createAuthProxy` from `js-bao-wss-client/auth-proxy`) does.
2. Then call the route from server code. A server-to-server request carries no browser `Sec-Fetch-*` or `Origin`.

Removing the browser's headers alone is not a fix. Without step 1 it hides the navigation from the API and leaves the sign-in open to login-CSRF: an attacker's callback link signs the user in to the attacker's account.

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

### Google ID-token sign-in

For a Google ID token the app gets itself (One Tap, Android Credential Manager), two unauthenticated requests sign in. Needs Google enabled and a usable `web` client.

1. `POST /app/{appId}/api/auth/google/start` (beta), no body → `{ attemptId, nonce, clientId, expiresAt }`. Request the ID token from Google with audience `clientId` (the app's `web` client) and nonce `nonce`.
2. `POST /app/{appId}/api/auth/google/verify` (beta), `Content-Type: application/json`, body `{ attemptId, idToken }` → `{ token, user: { userId, email, name }, isNewUser, expiresAt }` plus the `rt-{appId}` refresh cookie, as `POST auth/oauth/callback` answers.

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

`primitive google-sign-in-attempts list` (beta) lists the app's unexpired attempts (`attemptId`, `createdAt`, `expiresAt`, `usedAt`), newest first; `--limit`, `--cursor` and `--json` page and script it.

---

## One Account Across Providers

Google and Apple sign-ins with the same email use the same account. Linked provider identities remain attached to that account even if their email changes. Use `isNewUser` to decide whether onboarding is needed.

Email sign-in resolves by the submitted email. Passkeys belong to the account that registered them.

---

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

---

## Auth Events

These are the canonical events.

`authFailed` and `authState` are the ones most apps must handle. Each event has exactly one payload type that names it, so `client.stream(for: AuthFailedEvent.self)` (an `AsyncStream`, for a `for await` loop in a `.task`) or `client.observeOnMainActor(AuthFailedEvent.self) { ... }` (a main-actor callback, returning an `EventSubscription` to hold for as long as you want the handler live) resolves the subscription with no separate event argument:

```swift
  // The payload type names its own event, so there is no separate event
  // argument to get wrong. `observeOnMainActor` runs the handler on the main
  // actor, so it can touch UI state directly.

  // Token refresh failed or server invalidated session — prompt re-login.
  let failed = client.observeOnMainActor(AuthFailedEvent.self) { event in
    // event.reason: "refresh_failed" when a 401 on a request triggered the
    // refresh; otherwise the trigger cause itself (e.g. "networkMode:online"),
    // with "refresh_invalid" as the fallback. The launch refresh emits no event.
    redirectToLogin()
  }

  // Token applied successfully (login, refresh, or OAuth callback).
  let success = client.observeOnMainActor(AuthSuccessEvent.self) { event in
    // event.cause names the operation that produced the token.
    // Treat unknown values as a generic success — the set may grow.
  }

  // Generic state-machine event — fires on transitions.
  let state = client.observeOnMainActor(AuthStateEvent.self) { event in
    // event.authenticated, event.userId, event.mode (NetworkMode)
  }
```

A rejected token refresh reports a `reason` from a small, stable set. The launch-time refresh emits no failure event at all — a signed-out start is not an auth failure. A refresh triggered by a 401 on a request reports `reason: "refresh_failed"` (with no message). A refresh from any other trigger reports the trigger itself as the `reason` (the same cause vocabulary as the success event, e.g. `"networkMode:online"`, `"ws-challenge"`), with `"refresh_invalid"` as the fallback when no trigger is attached. Branch on `reason`, and treat unknown values as a generic failure — the set may grow.


### Minimal handler

```swift
  func promptLogin() { navigateToLogin() }
  let failed = client.observeOnMainActor(AuthFailedEvent.self) { _ in promptLogin() }
  let state = client.observeOnMainActor(AuthStateEvent.self) { event in
    if !event.authenticated { promptLogin() }
  }
```

---

## Disabled Users

A user a console admin has disabled for the app is refused by every sign-in method (OAuth callback, email code or link, passkey) with `AUTH_USER_DISABLED`, before any token is issued. App code does not need to special-case disabled users: they never get an authenticated session. Render `AUTH_USER_DISABLED` differently from generic auth errors so the user knows to contact an admin. Disabling and enabling a user, and what a disable revokes, are in the Users and Groups guide ([Looking up users](AGENT_GUIDE_TO_PRIMITIVE_USERS_AND_GROUPS.md#looking-up-users)).

---

## Token Inspection & Manual Token

```swift
  let signedIn = client.isAuthenticated() // Bool

  // Wait for a userId, including one from a sign-in that starts after the call.
  let userId = try await client.waitForUserId(timeout: 5)

  // Wait until signed in. Returns the userId and the network mode.
  let ready = try await client.waitForAuthReady(timeout: 6)
```

`isAuthenticated()` returns true when either an online JWT or an unlocked offline identity is present.

To read or manually set the token:

```swift
  // Manually set a token (e.g. obtained out-of-band). Triggers authSuccess
  // and pushes through the normal apply-token pipeline. Local storage
  // switches to the token's user, so a database subscribed next is theirs.
  client.updateToken(jwt, cause: "external")

  // Read the current token via the decoded JWT payload, or track it from the
  // authSuccess event.
  let payload = client.jwtPayload
```

**Don't:**

```swift
// WRONG — subscribing to a database before auth is ready throws or fails silently.
let sub = try client.db3.subscribe(id)  // before try await client.waitForAuthReady()
```

---

## JWT Persistence

Optional — opt in through the client's `auth` options so a relaunch reuses the short-lived token while it's still within the refresh window, instead of forcing a fresh sign-in. The client reports whether persistence is on.

```swift
  let client = JsBaoClient(options: JsBaoClientOptions(
    apiUrl: "https://primitiveapi.com",
    wsUrl: "wss://primitiveapi.com",
    appId: "YOUR_APP_ID",
    auth: AuthConfig(
      persistJwtInStorage: true,
      storageKeyPrefix: "my-app"
    )
  ))

  try await client.waitForAuthBootstrap()
  // [String: JSONValue] — ["mode": "persisted" | "memory", "prefix": <storageKeyPrefix>]
  let info = client.authPersistenceInfo
```

Call `waitForAuthBootstrap()` before checking sign-in state. It restores a usable persisted session or attempts a cookie-based refresh. `storageKeyPrefix` separates stored sessions; `authPersistenceInfo` reports the persistence mode and prefix.

### Gotchas when restoring a session

- A rejected startup refresh leaves the client signed out without emitting `authFailed`. Check the resulting authentication state.
- `logout()` clears the persisted session even without `wipeLocal`.
- After startup, a refresh rejected with 401 clears the session and emits `auth:state` with `authenticated: false`.

---

## Offline Grants

While a user is signed in and online, `enableOfflineAccess` stores an offline grant for them on the device. Later, with no network, `unlockOffline` signs that user in from the grant without a token: their user ID is set and their local data opens. A grant lasts `ttlDays` days (1 to 30, default 14).

```swift
  // Signed in and online: store a grant that lasts 30 days.
  let result = try await client.auth.enableOfflineAccess(
    options: EnableOfflineAccessOptions(ttlDays: 30)
  )
  print("offline access enabled:", result.enabled)

  // Later, with no network: sign the grant's user in from the device.
  let unlocked = try await client.auth.unlockOffline()
```

- **Enabling** throws `JsBaoError` `.invalidArgument` in `.offline` mode. `EnableOfflineAccessOptions(preferBiometric: true)` stores the grant behind Face ID / Touch ID, which `unlockOffline()` then asks for.
- **Unlocking** behaves as described under [Offline Launch](#offline-launch).
- **Status:** `client.auth.offlineGrantStatus` answers `available`, `expiresAt`, `daysLeft` and `method` for the signed-in user's stored grant, online or offline, with no prompt. Read it after `await client.waitForStorageReady()`. `available` is `false` with no user, no grant, an expired one or another user's. `client.auth.hasOfflineGrantStored()` says only whether a grant is on the device, also after a sign-out.
- **Managing the grant:** `renewOfflineGrant(options:)` replaces the grant while online, and `revokeOfflineGrant()` or `logout(options: LogoutOptions(revokeOffline: true))` removes it, also with nobody signed in. `RevokeOfflineGrantOptions(wipeLocal: true)` also deletes everything the signed-in user stored on the device, or with nobody signed in the grant's user, local-only databases included. It throws, removing nothing, when the device doesn't say whose grant it is: call it again, or without `wipeLocal` to remove only the grant.

### Protecting the grant

`enableOfflineAccess(options: EnableOfflineAccessOptions(allowPinFallback: true, pinProvider: ...))` stores a grant that only the user's PIN unlocks; nothing in the grant is readable without it. The app shows its own PIN screen and answers the PIN from `pinProvider`: once when the grant is stored, before the request, and once per unlock. With no network, `unlockOffline(pinProvider:)` then makes that user the client's, as `unlockOffline()` does for any other grant, with `offlineIdentity?.method` `"pin"`.

```swift
  // Signed in and online: protect the grant with a PIN.
  let result = try await client.enableOfflineAccess(options: EnableOfflineAccessOptions(
    allowPinFallback: true,
    pinProvider: choosePin // your PIN screen; asked once, before the request
  ))
  if !result.enabled {
    print("offline access not enabled:", result.reason ?? "") // "pin_required": no PIN
  }

  // Later, signed out and offline: the PIN unlocks the grant.
  let unlocked = try await client.unlockOffline(pinProvider: askPin)
  // false on a wrong PIN (OfflineAuthFailedEvent reason "pin_incorrect"): ask again.
```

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


## Offline Launch

A launch whose session refresh can't reach the server starts as the user who last signed in on the device, with no token, whether or not `persistJwtInStorage` is on. `userId` is set, `isAuthenticated()` and `authState.authenticated` are true, and the user's storage and stored db3s are bound and readable once `waitForStorageReady(timeout:)` returns. `authState.offline` and `AuthStateEvent.offline` are true while a user is known and no token is held.

```swift
  let client = JsBaoClient(options: JsBaoClientOptions(
    apiUrl: "https://primitiveapi.com",
    wsUrl: "wss://primitiveapi.com",
    appId: "YOUR_APP_ID"
  ))

  // Wait for the launch to restore a session, with or without a user.
  await client.waitForStorageReady(timeout: 10)

  // Offline, the last signed-in user is resumed with no token: `offline` is true.
  let state = client.authState
  if state.authenticated, let userId = state.userId {
    showApp(userId, state.offline)
  } else {
    showSignIn()
  }

  // `offline` turns false once the client reconnects as the same user.
  let subscription = client.observeOnMainActor(AuthStateEvent.self) { event in
    if event.authenticated, let userId = event.userId {
      showApp(userId, event.offline)
    } else {
      showSignIn()
    }
  }
```

- **Who is resumed:** only the last user signed in on the device. With `JsBaoClientOptions(autoUnlockOfflineOnInit:)` at its default `true`, the launch unlocks that user's own stored offline grant (`OfflineAuthUnlockedEvent`, `offlineIdentity?.method` `"signed"`; a biometric grant asks for Face ID / Touch ID). With no usable grant, or the option `false`, the user is resumed from the device's record (`method: "lastUser"`) when they were online within the past 7 days; otherwise the launch is signed out.
- **Reconnect:** when the server is reachable, the client refreshes as the same user: `AuthSuccessEvent` and an `AuthStateEvent` with `offline` false fire, the socket connects, and no db3 is released, so writes made offline are sent. With `JsBaoClientOptions(autoNetwork: false)`, call `setShouldConnect(true)` once at launch; the socket then connects when the session returns.
- **Ending it:** only a refresh answered 401, or `logout()`. The 401 emits `AuthFailedEvent` and an unauthenticated `AuthStateEvent`. Afterwards no offline launch resumes that user or unlocks their grant by itself until they sign in again; an explicit `unlockOffline()` still works.
- **`unlockOffline()`:** makes `isAuthenticated()` true and binds the user's storage and db3s before it returns. It pins `networkMode` to `.offline` until reachability returns, then puts back the mode it replaced, unless the app called `setNetworkMode` in between.

**Watch out when implementing offline launch:**

- **Gate the sign-in screen on `authenticated`, not on holding a token.** Use `client.auth.token != nil` only where a token itself is needed, and read `offline` to show that the app is working from the device's data.
- **A PIN grant is never unlocked at launch.** The launch with a PIN-protected grant is signed out; call `unlockOffline(pinProvider:)` from your PIN screen.

---

## Logout

```swift
  try await client.auth.logout(options: LogoutOptions(
    wipeLocal: true, // delete locally cached document data + KV cache
    waitForDisconnect: true // wait for the WS to close before resolving
  ))
```

`auth.logout(options:)` takes a `LogoutOptions` — `wipeLocal` (delete locally stored database copies + KV cache), `revokeOffline` (also revoke any stored offline grant), `clearOfflineIdentity` (defaults `true`), `waitForDisconnect` (await WebSocket teardown before returning; defaults `false`). With nobody signed in (a launch whose session was refused), `wipeLocal` deletes the data of the last user signed in on the device, local-only databases included. Logout fires `auth:logout` immediately and `auth:logout:complete` when finished — the same event names as JS.

---

## Auth State in Apps

The neutral signal is the client's own auth state: `client.isAuthenticated()` is the live boolean, and `client.waitForAuthReady()` waits until a user is authenticated, returning the `userId` and auth `mode` (`online`/`offline`) — it resolves on sign-in, not on mere client readiness, and times out if nobody signs in. See [Token Inspection & Manual Token](#token-inspection--manual-token) for the compiled calls. Gate the app's main layout on that signal so child views can assume an authenticated user, and react to auth loss centrally. The patterns below are **framework wiring** around that flag — the starter template implements them; if you're not using it, replicate them.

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


---

## Test User Sign-In (per-app whitelist)

There is **no `primitive test-users` CLI command**. The bypass is server-side: an OTP request for an email shaped like `<base-local>+primitivetest<suffix>@<base-domain>` accepts the magic code `"000000"` instead of the emailed code, but **only when the base address is on the app's `testAccountBaseEmails` whitelist**.

This is the recommended sign-in for local/dev builds as well as CI: sign in through the app's real login UI with a derived address and `"000000"`, so routine development exercises the production auth flows on short-lived, member-scoped tokens.

```swift
  // Requires the app owner to have added "alice@example.com" to the app's
  // testAccountBaseEmails whitelist. Then any `alice+primitivetest<suffix>@example.com`
  // derivative becomes a test account that accepts code "000000".
  _ = try await client.auth.emailSignInRequest(email: "alice+primitivetest@example.com")
  _ = try await client.auth.otpVerify(email: "alice+primitivetest@example.com", code: "000000")
  // client is now authenticated; the access token expires in 30 minutes

  // Role-distinguished derivatives (Gmail/Workspace deliver them to the same inbox):
  _ = try await client.auth.emailSignInRequest(email: "alice+primitivetest-teacher@example.com")
```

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

- **Do not clear the session after a transport failure.** Retry transient failures; request sign-in again when the server rejects refresh credentials.
- **Returning Apple identities need explicit invitation acceptance.** Call `invitations.accept` after sign-in when carrying a pending token.
