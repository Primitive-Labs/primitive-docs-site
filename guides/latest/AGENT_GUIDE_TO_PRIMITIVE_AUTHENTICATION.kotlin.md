# Agent Guide to Primitive Authentication

Use the client’s authentication APIs to sign users in, restore sessions, and sign out. Starter templates provide the UI and session handling.

## Auth Methods

| Method | When to use |
|--------|-------------|
| OAuth (Google) | Primary auth, redirect-based |
| Email sign-in | One email carrying a 6-digit code and, optionally, a sign-in link (15 min expiry) |

Each method must be enabled in the Admin Console. Check availability with `getAuthConfig()` before showing UI.

## Client Setup (no template required)

All flows below run on a plain client — no starter template needed:

```kotlin
    val client = JsBaoClient(
        AndroidPlatform(context),
        JsBaoClientOptions(
            apiUrl = "https://primitiveapi.com",
            wsUrl = "wss://primitiveapi.com",
            appId = "YOUR_APP_ID",
        ),
    )

    // Wait for the bootstrap to restore a persisted session (if any).
    client.auth.waitForAuthBootstrap()
    if (client.auth.isAuthenticated()) {
        val userId = client.auth.waitForUserId(5.seconds)
        println("signed in as $userId")
    }
```


## Discovering Available Methods

```kotlin
    val config = client.auth.getAuthConfig()
    // AuthConfigInfo: appId, name, mode, waitlistEnabled,
    //   googleOAuthEnabled, googleClients, googleSignInAvailable,
    //   passkeyEnabled, passkeyRpConfig, hasPasskey,
    //   appleSignInEnabled, hasApple, emailSignInEnabled

    val methods = AuthMethods(
        // Google registers a client per platform: this is the provider being
        // enabled AND this app's `web` entry being usable, in one property so
        // the button and the Credential Manager flow cannot disagree.
        google = config.googleSignInAvailable,
        apple = config.hasApple,
        // ONE email capability: one request sends one email carrying both a
        // code and (when a link can be issued) a link, so there is no method
        // to offer.
        email = config.emailSignInEnabled,
        passkey = config.hasPasskey,
    )
```

`getAuthConfig()` returns enabled methods and configured Google clients. Each Google client entry includes `clientId`, `redirectUris`, and `usable`; secrets are excluded. It reads the public, unauthenticated `GET /app/{appId}/api/settings/sign-in`; code that doesn't use the client (a login page, a server) can read that route directly and gets the same fields.

Availability is the provider being enabled **and** your platform's entry being usable, together.

Use `emailSignInEnabled` to control email sign-in UI. It defaults to `true`.

## Email Sign-In (One Email, One or Two Credentials)

### Request + verify

One request sends ONE email carrying a 6-digit code and — when a link can be
issued — a sign-in link. Nothing chooses a method: the user types the code or
opens the link, and consuming either one retires both.

```kotlin
    // The link lands on `AuthConfig.oauthRedirectUri` when set, else on the
    // client's own base URL + /oauth/callback. When the app's
    // `emailRedirectUris` is non-empty, that target must be on it, or the
    // request is rejected 400 `Invalid redirect URI`; with an empty list the
    // email carries the code alone. Pass `EmailSignInTarget.Uri("https://...")`
    // to name another target, or `EmailSignInTarget.CodeOnly` for an email
    // that carries the code alone.
    client.auth.emailSignInRequest(email)

    // Finish by typing the code from the email...
    val result = client.auth.otpVerify(email, code)

    // ...or by opening the link in the same email, which arrives as an
    // `Intent`'s data — see the magic-link callback example. Either one
    // retires both: one email signs the user in once.
    val user = result.user
    val isNewUser = result.isNewUser ?: false
```

Link issuance is **fail-closed**. The email carries a link only when the request
names a redirect target AND that target matches the app's non-empty
`emailRedirectUris`. With no target, or an empty allow-list, the same
`email-sign-in` template renders code-only; a target that misses a non-empty
allow-list is rejected 400 `Invalid redirect URI`. An app that never wants a
link deletes the `{{#if magicLink}}` block from its `email-sign-in` template —
no endpoint renders any other sign-in template, so that removal holds.


### Reading the token (callback page)

The callback delivers the token as a `magic_token` value — **not** `token`, `magicToken`, or `code`:

```kotlin
    val url = intent.data?.toString() ?: return
    val result = client.auth.handleSignInCallback(url)
    // Token is now stored on the client and the WebSocket auto-connects.
    if (result.isNewUser == true) showOnboarding()
    if (result.promptAddPasskey == true) offerPasskeyRegistration()
```


To accept an invitation server-side at verify time (so the deferred grant resolves to the signing-in user even when emails differ), pass `inviteToken`:

```kotlin
    val result = client.auth.magicLinkVerify(magicToken, inviteToken = inviteTokenFromUrl)
    val user = result.user
    val isNewUser = result.isNewUser ?: false
```

---

## Finishing With the Code

The code half of the same email is verified with the OTP verify call, unchanged:


### Error handling

`AuthError` is thrown for non-2xx responses with a machine-readable code:

```kotlin
    try {
        client.auth.otpVerify(email, code)
    } catch (error: HttpError) {
        when (error.authCode) {
            AuthErrorCode.INVALID_TOKEN, // bad/expired code
            AuthErrorCode.TOKEN_EXPIRED, // token expired
            AuthErrorCode.INVITATION_REQUIRED, // invite-only app, no invitation
            AuthErrorCode.DOMAIN_NOT_ALLOWED, // domain-mode app, email not in allowed domains
            AuthErrorCode.ADDED_TO_WAITLIST, // waitlist enabled, user added
            AuthErrorCode.WAITLIST_ENTRY_UPDATED, // existing waitlist entry updated
            AuthErrorCode.MAGIC_LINK_NOT_ENABLED, // magic link off in admin console
            AuthErrorCode.INVITE_TOKEN_INVALID, // bad invite token
            AuthErrorCode.INVITE_TOKEN_EXPIRED, // invite token expired
            AuthErrorCode.INVITE_ALREADY_ACCEPTED, // invite already used
            -> showUserMessage(error.serverMessage ?: error.message)
            else -> throw error
        }
    }
```

Handle `PASSKEY_USER_VERIFICATION_FAILED` by asking the user to retry and complete biometric or PIN verification. Branch on the returned code, not the app’s current verification policy.

Gate email sign-in UI on `emailSignInEnabled` from `getAuthConfig()`.


---

## Server App Settings ↔ Client Contract

Set authentication fields in the environment’s `app.toml`, then run `primitive config push --only app`. Inspect live values with `primitive apps get`.

| Server field | Contract | Set via |
|---|---|---|
| `corsAllowedOrigins` | Must contain the exact serving origin (scheme+host+port). `corsMode` defaults to `universal`; in `custom` mode an empty list blocks every cross-origin request. | `[cors]` (`mode`, `allowedOrigins`, `allowCredentials`) in `app.toml` → `config push` |
| `googleClients[<type>].redirectUris` | The Google callback is validated against the entries, and the matching one SELECTS the client used for the exchange — a URI listed by no entry returns 400 `Invalid redirect URI`, and a URI may appear in only one entry. | `[auth.google.clients.<type>].redirectUris` in `app.toml` → `config push` (non-localhost must be https) |
| `emailRedirectUris` | The sign-in-link allow-list. **Fail-closed**: with an empty or missing list the sign-in email carries the code alone; a target that misses a non-empty list is rejected 400 `Invalid redirect URI`. New apps are seeded with the localhost dev callback. `http`/`https` match by origin; a custom scheme matches on scheme + authority, so `myapp://` covers `myapp://oauth/callback` but no other scheme or host. | `[auth].emailRedirectUris` in `app.toml` → `config push` |
| `baseUrl` | Used for links in auth emails / redirects. | `[app].baseUrl` in `app.toml` → `config push` |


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

```kotlin
    // True when Google sign-in is enabled AND the app's `web` client entry is
    // usable — the same flag a "Sign in with Google" button should check.
    val googleAvailable = client.auth.getAuthConfig().googleSignInAvailable
    if (!googleAvailable) return null

    // Shows the system account chooser and signs the user in.
    val result = client.auth.signInWithGoogle(CredentialManagerPrompt(context))
```


### Handle the callback (instance method — preferred)

When the callback page can construct a client (you already have the JWT or are happy to re-init), extract `code`/`state` from the callback and pass them to `handleOAuthCallback`:

```kotlin
    val result = client.auth.completeGoogleSignIn(attemptId, idToken)
    // Token now stored, WebSocket reconnected. Navigate.
```

### Handle the callback (static method — when no client yet)

```kotlin
    val start = client.auth.startGoogleSignIn()
    // Ask Google for an ID token using start.clientId as the server client id
    // and start.nonce as the nonce, then call client.auth.completeGoogleSignIn
    // (see the oauth-callback example) with the token it returns.
```


**Don't:**


### The API's callback routes

`GET /app/{appId}/api/oauth/callback?code&state` and `POST /app/{appId}/api/auth/oauth/callback` (JSON `{ code, state, codeVerifier? }`) do the code exchange and set the refresh cookie. They answer only a request made by code: a navigation or `no-cors` request (`Sec-Fetch-Mode` other than `cors` or `same-origin`), a `Sec-Fetch-Dest` other than `empty`, or an `Origin` outside `[cors].allowedOrigins` gets `403` `ACCESS_DENIED` and no cookie. Point Google's redirect at the app's page, never at the API.

A request with no `Sec-Fetch-*` and no `Origin` (native clients, servers) is trusted. Server code that calls these routes for a browser must therefore:

1. Check the browser's request first: validate a single-use OAuth `state` bound to the browser session that started the sign-in (refuse it missing, mismatched or reused), or accept only the app's guarded programmatic exchange, as `refuseUntrustedProxyRequest` in the template's `worker.js` does.
2. Then call the route from server code. A server-to-server request carries no browser `Sec-Fetch-*` or `Origin`.

Removing the browser's headers alone is not a fix. Without step 1 it hides the navigation from the API and leaves the sign-in open to login-CSRF: an attacker's callback link signs the user in to the attacker's account.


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


---

## Auth Events

These are the canonical events.


```kotlin
    // `client.events` is one `SharedFlow<JsBaoEvent>`; `filterIsInstance`
    // narrows it to one event's subtype, so there is no separate event tag to
    // get wrong.

    // Token refresh failed or server invalidated session — prompt re-login.
    scope.launch {
        client.events.filterIsInstance<JsBaoEvent.AuthFailed>().collect { event ->
            // event.reason: "refresh_failed" when a 401 on a request triggered
            // the refresh; otherwise the trigger cause itself (e.g.
            // "networkMode:online"), with "refresh_invalid" as the fallback.
            // The launch refresh raises no event.
            redirectToLogin()
        }
    }

    // Token applied successfully (login, refresh, or a sign-in callback).
    scope.launch {
        client.events.filterIsInstance<JsBaoEvent.AuthSuccess>().collect { event ->
            // event.cause names the operation that produced the token.
            // Treat unknown values as a generic success — the set may grow.
        }
    }

    // Generic state-machine event — fires on transitions.
    scope.launch {
        client.events.filterIsInstance<JsBaoEvent.AuthStateChanged>().collect { event ->
            // event.authenticated, event.userId, event.mode (NetworkMode)
        }
    }
```

A rejected token refresh reports a `reason` from a small, stable set. The launch-time refresh emits no failure event at all — a signed-out start is not an auth failure. A refresh triggered by a 401 on a request reports `reason: "refresh_failed"` (with no message). A refresh from any other trigger reports the trigger itself as the `reason` (the same cause vocabulary as the success event, e.g. `"networkMode:online"`, `"ws-challenge"`), with `"refresh_invalid"` as the fallback when no trigger is attached. Branch on `reason`, and treat unknown values as a generic failure — the set may grow.


### Minimal handler

```kotlin
    fun promptLogin() = navigateToLogin()

    scope.launch {
        client.events.filterIsInstance<JsBaoEvent.AuthFailed>().collect { promptLogin() }
    }
    scope.launch {
        client.events.filterIsInstance<JsBaoEvent.AuthStateChanged>().collect { event ->
            if (!event.authenticated) promptLogin()
        }
    }
```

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

```kotlin
    val signedIn = client.auth.isAuthenticated() // Boolean

    // Wait for a userId, including one from a sign-in that starts after the call.
    val userId = client.auth.waitForUserId(5.seconds)

    // Wait until signed in. Returns the userId and the network mode.
    val ready = client.auth.waitForAuthReady(6.seconds)
```

`isAuthenticated()` returns true when either an online JWT or an unlocked offline identity is present.

To read or manually set the token:

```kotlin
    // Manually set a token (e.g. obtained out-of-band). Triggers
    // `JsBaoEvent.AuthSuccess` and pushes through the normal apply-token
    // pipeline. Local storage switches to the token's user, so a database
    // subscribed next is theirs.
    client.auth.setToken(jwt, cause = "external")

    // Read the current token via the decoded JWT payload, or track it from
    // the AuthSuccess event.
    val payload = client.auth.jwtPayload
```

**Don't:**


---

## JWT Persistence

Optional — opt in through the client's `auth` options so a relaunch reuses the short-lived token while it's still within the refresh window, instead of forcing a fresh sign-in. The client reports whether persistence is on.

```kotlin
    val client = JsBaoClient(
        AndroidPlatform(context),
        JsBaoClientOptions(
            apiUrl = "https://primitiveapi.com",
            wsUrl = "wss://primitiveapi.com",
            appId = "YOUR_APP_ID",
            auth = AuthConfig(
                persistJwtInStorage = true,
                storageKeyPrefix = "my-app",
            ),
        ),
    )

    client.auth.waitForAuthBootstrap()
    // AuthPersistenceInfo(mode = "persisted" | "memory", prefix = <storageKeyPrefix>)
    val info = client.auth.authPersistenceInfo
```


---

## Logout

```kotlin
    client.auth.logout(LogoutOptions(waitForDisconnect = true))
```


---

## Auth State in Apps

The neutral signal is the client's own auth state: `client.isAuthenticated()` is the live boolean, and `client.waitForAuthReady()` waits until a user is authenticated, returning the `userId` and auth `mode` (`online`/`offline`) — it resolves on sign-in, not on mere client readiness, and times out if nobody signs in. See [Token Inspection & Manual Token](#token-inspection--manual-token) for the compiled calls. Gate the app's main layout on that signal so child views can assume an authenticated user, and react to auth loss centrally. The patterns below are **framework wiring** around that flag — the starter template implements them; if you're not using it, replicate them.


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

```kotlin
    // Requires the app owner to have added "alice@example.com" to the app's
    // testAccountBaseEmails whitelist. Then any
    // `alice+primitivetest<suffix>@example.com` derivative becomes a test
    // account that accepts code "000000".
    client.auth.emailSignInRequest("alice+primitivetest@example.com")
    client.auth.otpVerify("alice+primitivetest@example.com", "000000")
    // client is now authenticated; the access token expires in 30 minutes

    // Role-distinguished derivatives (Gmail/Workspace deliver them to the same inbox):
    client.auth.emailSignInRequest("alice+primitivetest-teacher@example.com")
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

