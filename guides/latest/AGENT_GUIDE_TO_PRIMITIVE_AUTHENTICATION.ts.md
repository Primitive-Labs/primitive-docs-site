# Agent Guide to Primitive Authentication

Use the client’s authentication APIs to sign users in, restore sessions, and sign out. Starter templates provide the UI and session handling.

## Auth Methods

| Method | When to use |
|--------|-------------|
| OAuth (Google) | Primary auth, redirect-based |
| Email sign-in | One email carrying a 6-digit code and, optionally, a sign-in link (15 min expiry) |
| Passkey | WebAuthn for returning users (requires existing account) |

Each method is turned on under `[auth]` in `app.toml` (see the provider toggles row in Server App Settings ↔ Client Contract). Check availability with `getAuthConfig()` before showing UI.

## Client Setup (no template required)

All flows below run on a plain client — no starter template needed:

```typescript
  const client = await initializeClient({
    apiUrl: "https://primitiveapi.com",
    wsUrl: "wss://primitiveapi.com",
    appId: "YOUR_APP_ID",
  });

  // A persisted session (if any) has been restored by this point.
  if (client.isAuthenticated()) {
    const userId = await client.waitForUserId();
    console.log("signed in as", userId);
  }
```

In the starter template this wiring is owned for you by the template's `userStore`.

## Discovering Available Methods

```typescript
  const config = await client.getAuthConfig();
  // {
  //   appId, name, mode, waitlistEnabled,
  //   googleOAuthEnabled,
  //   googleClients: { clients: { web: { clientId, redirectUris, usable }, … } },
  //   passkeyEnabled, passkeyRpConfig, hasPasskey,
  //   appleSignInEnabled, hasApple, emailSignInEnabled
  // }

  const methods = {
    // Google registers a client per platform, so availability is the provider
    // being enabled AND this platform's entry being usable. `checkOAuthAvailable()`
    // computes the same thing; sharing one predicate is what keeps a rendered
    // button clickable.
    google: googleWebClientAvailable(config),
    // ONE email capability: one request sends one email carrying both a code
    // and (when a link can be issued) a link, so there is no method to offer.
    email: config.emailSignInEnabled,
    passkey: config.hasPasskey,
  };
```

`getAuthConfig()` returns enabled methods and configured Google clients. Each Google client entry includes `clientId`, `redirectUris`, and `usable`; secrets are excluded. It reads the public, unauthenticated `GET /app/{appId}/api/settings/sign-in`; code that doesn't use the client (a login page, a server) can read that route directly and gets the same fields.

Availability is the provider being enabled **and** your platform's entry being usable, together.
`checkOAuthAvailable()` computes exactly that against the `web` entry; `googleWebClientAvailable(config)` is the same predicate over a config you already have, so a button and its click handler can share one definition.

Use `emailSignInEnabled` to control email sign-in UI. It defaults to `true`.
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

## Email Sign-In (One Email, One or Two Credentials)

### Request + verify

One request sends ONE email carrying a 6-digit code and — when a link can be
issued — a sign-in link. Nothing chooses a method: the user types the code or
opens the link, and consuming either one retires both.

```typescript
  // The link lands on the page's origin + /oauth/callback (or the client's
  // oauthRedirectUri when set). When the app's `emailRedirectUris` is
  // non-empty, that target must be on it, or the request is rejected 400
  // `Invalid redirect URI`; with an empty list the email carries the code
  // alone. Pass `{ redirectUri: "https://..." }` to name another target, or
  // `{ redirectUri: null }` for an email that carries the code alone.
  await client.emailSignInRequest(email);

  // Finish by typing the code from the email...
  const { user, isNewUser } = await client.otpVerify(email, code);

  // ...or by clicking the link in the same email, which lands on the callback
  // page with ?magic_token=... — see the magic-link callback example. Either
  // one retires both: one email signs the user in once.
```

Link issuance is **fail-closed**. The email carries a link only when the request
names a redirect target AND that target matches the app's non-empty
`emailRedirectUris`. With no target, or an empty allow-list, the same
`email-sign-in` template renders code-only; a target that misses a non-empty
allow-list is rejected 400 `Invalid redirect URI`. An app that never wants a
link deletes the `{{#if magicLink}}` block from its `email-sign-in` template —
no endpoint renders any other sign-in template, so that removal holds.

`emailSignInRequest(email, { redirectUri? })` picks the link's target in this order: the call's `redirectUri` (`null` asks for a code-only email), the client's `oauthRedirectUri`, the page's origin + `/oauth/callback`, and otherwise none (code only, e.g. in Node). `client.emailSignInLinkTarget(redirectUri?)` returns that target without sending anything.

**Gotcha:** when `[auth].emailRedirectUris` is non-empty, the chosen target must be on it, or the request is rejected `Invalid redirect URI` and no email is sent; the client does not retry without it. With an empty allow-list the email carries the code alone. Add the target and `primitive config push`, or pass `redirectUri: null`.

### Reading the token (callback page)

The callback delivers the token as a `magic_token` value — **not** `token`, `magicToken`, or `code`:

```typescript
  const { user, isNewUser, promptAddPasskey } = await client.handleSignInCallback();
  // Token is now stored on the client and WS auto-connects.
  if (isNewUser) showOnboarding();
  if (promptAddPasskey) offerPasskeyRegistration();
  return user;
```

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

To accept an invitation server-side at verify time (so the deferred grant resolves to the signing-in user even when emails differ), pass `inviteToken`:

```typescript
  const { user, isNewUser } = await client.magicLinkVerify(magicToken, {
    inviteToken: inviteTokenFromUrl,
  });
```

---

## Finishing With the Code

The code half of the same email is verified with the OTP verify call, unchanged:

`otpVerify(email, code)` also accepts an `{ inviteToken }` option to accept an invitation at verify time.

### Error handling

`AuthError` is thrown for non-2xx responses with a machine-readable code:

```typescript
  try {
    await client.otpVerify(email, code);
  } catch (err) {
    if (err instanceof AuthError) {
      switch (err.code) {
        case AUTH_CODES.INVALID_TOKEN:          // bad/expired code
        case AUTH_CODES.TOKEN_EXPIRED:          // token expired
        case AUTH_CODES.INVITATION_REQUIRED:    // invite-only app, no invitation
        case AUTH_CODES.DOMAIN_NOT_ALLOWED:     // domain-mode app, email not in allowed domains
        case AUTH_CODES.ADDED_TO_WAITLIST:      // waitlist enabled, user added
        case AUTH_CODES.WAITLIST_ENTRY_UPDATED: // existing waitlist entry updated
        case AUTH_CODES.PASSKEY_NOT_ENABLED:    // passkey off in admin console
        case AUTH_CODES.MAGIC_LINK_NOT_ENABLED: // magic link off in admin console
        case AUTH_CODES.INVITE_TOKEN_INVALID:   // bad invite token
        case AUTH_CODES.INVITE_TOKEN_EXPIRED:   // invite token expired
        case AUTH_CODES.INVITE_ALREADY_ACCEPTED: // invite already used
          showUserMessage(err.message);
          return;
      }
      // Server-only codes — not in the client's AUTH_CODES constant, so check
      // the string directly:
      switch (err.code) {
        case "RATE_LIMITED":             // too many requests; err may include retryAfter
        case "OTP_MAX_ATTEMPTS":         // too many bad guesses; request new code
        case "OTP_NOT_ENABLED":          // OTP off in admin console
        case "RESERVED_EMAIL_FOR_ADMIN": // +primitivetest emails can't hold admin/owner roles
          showUserMessage(err.message);
          return;
      }
    }
    throw err;
  }
```

Handle `PASSKEY_USER_VERIFICATION_FAILED` by asking the user to retry and complete biometric or PIN verification. Branch on the returned code, not the app’s current verification policy.

Gate email sign-in UI on `emailSignInEnabled` from `getAuthConfig()`.

The exported `AUTH_CODES` constant covers: `ADDED_TO_WAITLIST`, `INVITATION_REQUIRED`, `DOMAIN_NOT_ALLOWED`, `INVALID_TOKEN`, `TOKEN_EXPIRED`, `PASSKEY_NOT_ENABLED`, `PASSKEY_RP_NOT_CONFIGURED`, `PASSKEY_USER_VERIFICATION_FAILED`, `MAGIC_LINK_NOT_ENABLED`, `WAITLIST_ENTRY_UPDATED`, `INVITE_TOKEN_INVALID`. A bad invite token — invalid, expired, or already redeemed — always answers `INVITE_TOKEN_INVALID`. The server may also return `RATE_LIMITED`, `OTP_MAX_ATTEMPTS`, `RESERVED_EMAIL_FOR_ADMIN`, `AUTH_USER_DISABLED`, `EMAIL_NOT_VERIFIED` (Sign in with Google or Apple refused because the provider reports the account's email as unverified), and `GOOGLE_OAUTH_MISCONFIGURED` (the selected Google client's `clientSecret` does not resolve to a stored app secret — an operator fix, not a user one; only the web flow returns it, since a PKCE sign-in is not failed closed on an unresolvable stored value — it still needs the same fix, it just fails at Google as `INVALID_TOKEN` instead) — compare those as string literals.

The same `AuthError` codes apply to `emailSignInRequest`/`magicLinkVerify`, the `passkey*` methods, and the OAuth code exchange — `handleOAuthCallback` and the static `exchangeOAuthCode` reject with `AuthError` too, so a Google sign-in that lands on the waitlist arrives as `err.code === AUTH_CODES.ADDED_TO_WAITLIST` rather than as message text.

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

**CORS misconfiguration blocks bootstrap.** When the serving origin is missing from `corsAllowedOrigins`, the browser blocks the client's bootstrap refresh (`POST …/api/auth/refresh` → 403, no `access-control-allow-origin`): `initializeClient` throws `initializeClient refresh failed (network)` before `getAuthConfig()` is reached, and the template app's login surfaces the error. Fix by adding the serving origin to `[cors].allowedOrigins` and running `primitive config push --only app`; inspect with `primitive apps get`. Common triggers: serving on a non-default port, or a newly deployed domain.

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

```typescript
  // True when Google OAuth is enabled AND the `web` client entry is usable.
  const googleAvailable = await client.checkOAuthAvailable();
  if (googleAvailable) {
    // Redirects the browser to Google. Code after this does not run on success.
    await client.startOAuthFlow(continueUrl);
  }

  // On the callback route (?code=&state=): token is stored, WS reconnects.
  await client.handleOAuthCallback(code, state);
```

`startOAuthFlow` throws `Error("OAuth not configured")` if `oauthRedirectUri` was not passed to `initializeClient`. The browser navigates away — code after the call doesn't run on success.

**`autoOAuth` client option.** Pass `autoOAuth: true` (with `oauthRedirectUri`) to `initializeClient` and the client will auto-redirect to OAuth whenever it comes back online without a valid token (e.g. a refresh failed, or there was no persisted token). For apps where OAuth is the only sign-in path this avoids hand-rolling the "no token, send to login" branch. Leave it off if you have multiple sign-in methods or want to render your own login screen first.

Optional second argument supports waitlist enrollment and invite-token acceptance:

```typescript
await client.startOAuthFlow(continueUrl, {
  waitlist: { source: "landing-page", note: "interested in beta" },
  inviteToken: tokenFromEmail,
});
```

### Handle the callback (instance method — preferred)

When the callback page can construct a client (you already have the JWT or are happy to re-init), extract `code`/`state` from the callback and pass them to `handleOAuthCallback`:

```typescript
  const params = new URLSearchParams(window.location.search);
  const code = params.get("code");
  const state = params.get("state");

  if (code && state) {
    await client.handleOAuthCallback(code, state);
    // Token now stored, WebSocket reconnected. Navigate.
    window.location.href = "/";
  }
```

### Handle the callback (static method — when no client yet)

```typescript
  const token = await JsBaoClient.exchangeOAuthCode({
    apiUrl,
    appId,
    code,
    state,
  });
  // Persist however your app does (storage / cookie / pass to initializeClient)
```

If your app uses a refresh proxy, also pass `refreshProxyBaseUrl` (e.g. `` `${window.location.origin}/proxy` ``) and `refreshProxyCookieMaxAgeSeconds` to `exchangeOAuthCode`.

**Watch out when handling the callback:**

- The `state` is bound to the browser tab that called `startOAuthFlow`. `handleOAuthCallback`, `handleSignInCallback` and `exchangeOAuthCode` accept it only from that tab, on the same origin, once, and within an hour. Anything else rejects with `AuthError` `INVALID_TOKEN` (`TOKEN_EXPIRED` after an hour) and sends no request. Serve the callback route from the app's own origin and let Google's redirect return to the starting tab.
- Run the exchange once per callback. A handler that runs twice (a React StrictMode effect, a re-mounted component) gets `INVALID_TOKEN` on the second run; guard it.
- Pass the `state` exactly as it arrived. A rebuilt or edited state is refused.
- The exchange needs `sessionStorage`; with it blocked, Google sign-in fails with `INVALID_TOKEN`.

**Don't:**

```typescript
// WRONG — startOAuthFlow does not return a token. It redirects.
const token = await client.startOAuthFlow();

// WRONG — handleOAuthCallback does not return the token either; it stores it.
const { token } = await client.handleOAuthCallback(code, state);
```

### The API's callback routes

`GET /app/{appId}/api/oauth/callback?code&state` and `POST /app/{appId}/api/auth/oauth/callback` (JSON `{ code, state, codeVerifier? }`) do the code exchange and set the refresh cookie. They answer only a request made by code: a navigation or `no-cors` request (`Sec-Fetch-Mode` other than `cors` or `same-origin`), a `Sec-Fetch-Dest` other than `empty`, or an `Origin` outside `[cors].allowedOrigins` gets `403` `ACCESS_DENIED` and no cookie. Point Google's redirect at the app's page, never at the API.

A request with no `Sec-Fetch-*` and no `Origin` (native clients, servers) is trusted. Server code that calls these routes for a browser must therefore:

1. Check the browser's request first: validate a single-use OAuth `state` bound to the browser session that started the sign-in (refuse it missing, mismatched or reused), or accept only the app's own requests, as the auth proxy module (`createAuthProxy` from `js-bao-wss-client/auth-proxy`) does.
2. Then call the route from server code. A server-to-server request carries no browser `Sec-Fetch-*` or `Origin`.

Removing the browser's headers alone is not a fix. Without step 1 it hides the navigation from the API and leaves the sign-in open to login-CSRF: an attacker's callback link signs the user in to the attacker's account.


### Google ID-token sign-in

For a Google ID token the app gets itself (One Tap, Android Credential Manager), two unauthenticated requests sign in. Needs Google enabled and a usable `web` client.

From a web page, use the client: `startGoogleSignIn()` resolves `{ attemptId, nonce, clientId, expiresAt }`; give `clientId` and `nonce` to One Tap; `completeGoogleSignIn({ attemptId, idToken })` with One Tap's `credential` signs the client in as `otpVerify` does and resolves `{ user, isNewUser }`. Completion goes through `auth.refreshProxy` when one is configured; start always calls the API.

```typescript
export async function signInWithOneTap(
  client: JsBaoClient,
  onSignedIn: (userId: string, isNewUser: boolean) => void,
) {
  const { attemptId, nonce, clientId } = await client.startGoogleSignIn();

  google.accounts.id.initialize({
    client_id: clientId, // the app's `web` client
    nonce,
    callback: async ({ credential }) => {
      try {
        const { user, isNewUser } = await client.completeGoogleSignIn({
          attemptId,
          idToken: credential,
        });
        onSignedIn(user.userId, isNewUser ?? false);
      } catch (err) {
        if (err instanceof AuthError && err.code === "GOOGLE_SIGN_IN_ATTEMPT_INVALID") {
          // The attempt expired or was already used: start a new sign-in.
          await signInWithOneTap(client, onSignedIn);
          return;
        }
        throw err;
      }
    },
  });
  google.accounts.id.prompt();
}
```

A refusal rejects with an `AuthError` carrying the server's message and `code` (the table below). `GOOGLE_SIGN_IN_ATTEMPT_INVALID` is not in `AUTH_CODES`; compare the string, and start a new sign-in on it. The client validates nothing itself, so a blank or malformed input draws the server's 400 validation message, even on an app with Google off.

Other callers send the requests directly:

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

---

## Auth Events

These are the canonical events.

`auth-failed` and `auth:onlineAuthRequired` are the ones most apps must handle. Register handlers with `client.on(...)`:

```typescript
  // Token refresh failed or server invalidated session — prompt re-login.
  client.on("auth-failed", ({ message, reason }) => {
    // reason: "refresh_failed" when a 401 on a request triggered the refresh;
    // otherwise the trigger cause itself (e.g. "networkMode:online"), with
    // "refresh_invalid" as the fallback. The launch refresh emits no event.
    redirectToLogin();
  });

  // Token applied successfully (login, refresh, or OAuth callback).
  client.on("auth-success", ({ token, previousToken, cause }) => {
    // cause names the operation that produced the token. Stable values:
    //   Sign-in:    "oauthCallback" | "magicLinkVerify" | "otpVerify" | "passkeyAuth"
    //   Refresh:    "httpRefresh" | "ws-challenge" | "bootstrap:refresh" | "backoff-retry"
    //   Lifecycle:  "persisted-hydrate" | "ws-handshake" | "auto-network:online"
    //               | "networkMode:online" | "http-request"
    //   Manual:     "manual"
    // Treat unknown values as a generic success — the set may grow.
  });

  // Came back online without a valid token. Show sign-in.
  client.on("auth:onlineAuthRequired", () => {
    promptSignIn();
  });

  // Generic state machine event — fires on transitions.
  client.on("auth:state", ({ authenticated, mode, userId }) => {
    // mode: "online" | "offline" | "none" | "auto"
  });

  client.on("auth:logout", () => clearSensitiveUI());
  client.on("auth:logout:complete", () => navigateHome());
```

A rejected token refresh reports a `reason` from a small, stable set. The launch-time refresh emits no failure event at all — a signed-out start is not an auth failure. A refresh triggered by a 401 on a request reports `reason: "refresh_failed"` (with no message). A refresh from any other trigger reports the trigger itself as the `reason` (the same cause vocabulary as the success event, e.g. `"networkMode:online"`, `"ws-challenge"`), with `"refresh_invalid"` as the fallback when no trigger is attached. Branch on `reason`, and treat unknown values as a generic failure — the set may grow.
An access token the server refuses reports `reason: "access_token_rejected"` with the server's `code` (see [Headless Sign-In](#headless-sign-in-access-token)).

**Don't:**

```typescript
// WRONG — there is no onAuthStateChange or signInWithGoogle on JsBaoClient.
// Use the events above and the explicit start*/verify* methods.
client.onAuthStateChange((u) => {});
await client.signInWithGoogle();
```

### Minimal handler

```typescript
  const promptLogin = () => navigateToLogin();
  client.on("auth-failed", promptLogin);
  client.on("auth:onlineAuthRequired", promptLogin);
  client.on("auth:state", ({ authenticated }) => {
    if (!authenticated) promptLogin();
  });
```

---

## Disabled Users

A user a console admin has disabled for the app is refused by every sign-in method (OAuth callback, email code or link, passkey) with `AUTH_USER_DISABLED`, before any token is issued. App code does not need to special-case disabled users: they never get an authenticated session. Render `AUTH_USER_DISABLED` differently from generic auth errors so the user knows to contact an admin. Disabling and enabling a user, and what a disable revokes, are in the Users and Groups guide ([Looking up users](AGENT_GUIDE_TO_PRIMITIVE_USERS_AND_GROUPS.md#looking-up-users)).

---

## Token Inspection & Manual Token

```typescript
  const signedIn = client.isAuthenticated(); // boolean

  // Wait until a userId is available. Default timeout 5000ms.
  const userId = await client.waitForUserId({ timeoutMs: 5000 });

  // Wait until authenticated AND offline DBs are ready. Returns the mode.
  const ready = await client.waitForAuthReady({ timeoutMs: 6000 });
```

`isAuthenticated()` returns true when either an online JWT or an unlocked offline identity is present.

To read or manually set the token:

```typescript
  client.getToken(); // string | null

  // Manually set a token (e.g. you obtained one out-of-band). Triggers
  // auth-success and pushes through the normal apply-token pipeline.
  client.setToken(jwt, { cause: "external" });
```

**Don't:**

```typescript
// WRONG — there is no client.auth.setToken. It's client.setToken(...).
client.auth.setToken(jwt);

// WRONG — subscribing to a database before auth is ready throws or fails silently.
const sub = client.db3.subscribe(id);          // before await client.waitForAuthReady()
```

---

## Headless Sign-In (Access Token)

A Node script, cron job or CI step signs in with an app access token (`prim_…`) passed as `token` — no browser, no password, no refresh cookie. Mint it for the user the job runs as with `primitive tokens create --name <name> --user <userId|email>` and keep it in a secret. `--ttl <duration>` (`m`/`h`/`d`/`w`/`mo`/`y`) sets an expiry; without it the token never expires. `primitive tokens list --user <userId|email>` and `primitive tokens revoke <token-id>` manage existing tokens on a plain login, except that revoking on a `protected` app needs `primitive login --step-up --scope write --app <app-id>`. `tokens create` takes the `admin` scope, so ask the user to run `primitive login --step-up --scope admin` first.

```typescript
  let client;
  try {
    client = await initializeClient({
      apiUrl: "https://primitiveapi.com",
      wsUrl: "wss://primitiveapi.com",
      appId: "YOUR_APP_ID",
      token: accessToken, // "prim_…"
    });
  } catch (err) {
    if (isJsBaoApiError(err) && err.status === 401) {
      // Revoked, expired or unknown: mint a new token.
      throw new Error(`access token refused (${err.code})`);
    }
    throw err; // the server could not be reached
  }

  // The client works as the token's user.
  console.log("signed in as", client.getUserId());

  // A token revoked or expired later is reported, never refreshed or dropped.
  client.on("auth-failed", (event) => {
    if (event.reason === "access_token_rejected") {
      console.error("access token rejected:", event.code);
    }
  });
```

- `initializeClient` resolves once `GET /me` has confirmed the token; the client then works as that user (`getUserId()`, `me.get()`, local stores scoped to the user).
- A refused token rejects `initializeClient` with a 401 `JsBaoApiError` (`code: "INVALID_TOKEN"`); an unreachable server rejects with a `JsBaoNetworkError`.
- `setToken(accessToken)` signs in asynchronously: `getUserId()` is null until it resolves. Await `waitForUserId()` before doing work as the new user.
- In Node.js the session lives in SQLite through `better-sqlite3` when it is installed and built, in memory when it is not installed; an installed but unbuilt `better-sqlite3` rejects `initializeClient` with `JsBaoError` `code: "STORAGE_UNAVAILABLE"` — run `pnpm rebuild better-sqlite3`, or pass `storageConfig: { type: "memory" }` for a run that needs no store.

**Watch out when a token stops working:** the client never refreshes, persists or discards an access token. A revoked or expired token emits one `auth-failed { reason: "access_token_rejected", code }` (`INVALID_TOKEN` over HTTP, `TOKEN_REVOKED` on the socket) and the token stays set. Handle that event: mint a new token and `setToken` it, or exit.

---

## JWT Persistence

Optional — opt in through the client's `auth` options so a relaunch reuses the short-lived token while it's still within the refresh window, instead of forcing a fresh sign-in. The client reports whether persistence is on.

```typescript
  const client = await initializeClient({
    apiUrl: "https://primitiveapi.com",
    wsUrl: "wss://primitiveapi.com",
    appId: "YOUR_APP_ID",
    auth: {
      persistJwtInStorage: true,
      storageKeyPrefix: "my-app",
    },
  });

  // mode: "memory" | "persisted"; hydrated: was a cached token restored?
  const info = client.getAuthPersistenceInfo();
```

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

---

## Offline Grants

While a user is signed in and online, `enableOfflineAccess` stores an offline grant for them on the device. Later, with no network, `unlockOffline` signs that user in from the grant without a token: their user ID is set and their local data opens. A grant lasts `ttlDays` days (1 to 30, default 14).

```typescript
  // Signed in and online: store a grant that lasts 30 days.
  const result = await client.enableOfflineAccess({ ttlDays: 30 });
  console.log("offline access enabled:", result.enabled);

  // Later, with no network: sign the grant's user in from the device.
  const unlocked = await client.unlockOffline();
```

- **Enabling** needs a browser and a client that is not in `offline` mode; it throws otherwise. It emits `offlineAuth:enabled`.
- **Unlocking** answers `false` when no usable grant is stored. On success it emits `offlineAuth:unlocked` and pins `networkMode` to `offline` until the network returns.
- **Status:** `getOfflineGrantStatus()` answers `{ available, expiresAt, daysLeft, method }` for the signed-in user's stored grant, online or offline, with no prompt. Read it after `initializeClient` resolves, or after `await client.waitForAuthReady()` following a later sign-in. `available` is `false` with no user, no grant or an expired one. When `available` is `true` with no `expiresAt` (a protected grant stored by an older client), renew the grant to get one.
- **Managing the grant:** `renewOfflineGrantOnline()` replaces the grant while online, and `revokeOfflineGrant()` or `logout({ revokeOffline: true })` removes it. With nobody signed in, for example after the server refused the session, both remove the grant `hasOfflineGrantStored()` reports. `revokeOfflineGrant()` rejects with `STORAGE_UNAVAILABLE` when the device's storage doesn't confirm the removal or doesn't say whose grant it is: call it again. `logout` completes either way; `offlineAuth:revoked` fires only once the grant is gone. `revokeOfflineGrant({ wipeLocal: true })` also deletes everything the signed-in user stored on the device, or with nobody signed in the grant's user, local-only databases included.

### Protecting the grant

`enableOfflineAccess({ allowPinFallback: true, pinProvider })` stores a grant that only the user's PIN unlocks; without it, no name, email or token in the grant is readable. The app shows its own PIN screen and answers the PIN from `pinProvider`: once when the grant is stored, before the request, and once per unlock. With no network, `unlockOffline(pinProvider)` then makes that user the client's, and `getOfflineGrantStatus().method` is `"pin"`.

```typescript
  // Signed in and online: protect the grant with a PIN.
  const result = await client.enableOfflineAccess({
    allowPinFallback: true,
    pinProvider: choosePin, // your PIN screen; asked once, before the request
  });
  if (!result.enabled) {
    console.log("offline access not enabled:", result.reason); // "pin_required": no PIN
  }

  // Later, signed out and offline: the PIN unlocks the grant.
  const unlocked = await client.unlockOffline(askPin);
  // false on a wrong PIN (offlineAuth:failed reason "pin_incorrect"): ask again.
```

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


## Offline Launch

A launch that can't reach the server, or with `navigator.onLine` false, starts as the user who last signed in on the device, with no token, whether or not `persistJwtInStorage` is on. `initializeClient` resolves, `getUserId()` answers that user, `isAuthenticated()` is true, and the user's local stores and stored databases are bound and readable. `getAuthState().offline` and the `auth:state` payload's `offline` are true while a user is known and no token is held.

```typescript
  const client = await initializeClient({
    apiUrl: "https://primitiveapi.com",
    wsUrl: "wss://primitiveapi.com",
    appId: "YOUR_APP_ID",
  });

  // Offline, the last signed-in user is resumed with no token: `offline` is true.
  const { authenticated, offline, userId } = client.getAuthState();
  if (authenticated && userId) showApp(userId, offline);
  else showSignIn();

  // `offline` turns false once the client reconnects as the same user.
  client.on("auth:state", (state) => {
    if (state.authenticated && state.userId) showApp(state.userId, state.offline);
    else showSignIn();
  });
```

- **Who is resumed:** only the last user signed in on the device. With `autoUnlockOfflineOnInit` (default `true`) the launch unlocks that user's own stored offline grant (`offlineAuth:unlocked` fires); a grant for another user is ignored. With no usable grant, or the option `false`, the user is resumed from the device's record when they were online within the past 7 days; otherwise the launch is signed out.
- **Protected grants:** a `pin` or `largeBlob` grant is the only way in for its user. A `pin` grant is never unlocked at launch (no PIN to ask for), so the launch is signed out.
- **Reconnect:** when the server is reachable, the client refreshes as the same user: `auth-success` and `auth:state` (`offline: false`) fire, the socket connects, and no database is released, so writes made offline are sent.
- **Ending it:** only a refresh answered 401, `logout()` or `setToken(null)`. The 401 emits one `auth-failed` and an unauthenticated `auth:state`. Afterwards no offline launch resumes that user or unlocks their grant by itself until a token is applied again; an explicit `unlockOffline()` still works.

**Watch out when gating the sign-in screen:** gate it on `authenticated`, not on holding a token, and don't send the user to sign-in on a network error. Read `offline` to show that the app is working from the device's data.

---

## Logout

```typescript
  await client.logout({
    wipeLocal: true, // delete locally cached document data + KV cache
    waitForDisconnect: true, // wait for the WS to close before resolving
  });
  // Fires `auth:logout` immediately and `auth:logout:complete` when finished.
```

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

---

## Auth State in Apps

The neutral signal is the client's own auth state: `client.isAuthenticated()` is the live boolean, and `client.waitForAuthReady()` waits until a user is authenticated, returning the `userId` and auth `mode` (`online`/`offline`) — it resolves on sign-in, not on mere client readiness, and times out if nobody signs in. See [Token Inspection & Manual Token](#token-inspection--manual-token) for the compiled calls. Gate the app's main layout on that signal so child views can assume an authenticated user, and react to auth loss centrally. The patterns below are **framework wiring** around that flag — the starter template implements them; if you're not using it, replicate them.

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

---

## Test User Sign-In (per-app whitelist)

There is **no `primitive test-users` CLI command**. The bypass is server-side: an OTP request for an email shaped like `<base-local>+primitivetest<suffix>@<base-domain>` accepts the magic code `"000000"` instead of the emailed code, but **only when the base address is on the app's `testAccountBaseEmails` whitelist**.

This is the recommended sign-in for local/dev builds as well as CI: sign in through the app's real login UI with a derived address and `"000000"`, so routine development exercises the production auth flows on short-lived, member-scoped tokens.

```typescript
  // Requires the app owner to have added "alice@example.com" to the app's
  // testAccountBaseEmails whitelist. Then any `alice+primitivetest<suffix>@example.com`
  // derivative becomes a test account that accepts code "000000".
  await client.emailSignInRequest("alice+primitivetest@example.com");
  await client.otpVerify("alice+primitivetest@example.com", "000000");
  // client is now authenticated; the access token expires in 30 minutes

  // Role-distinguished derivatives (Gmail/Workspace deliver them to the same inbox):
  await client.emailSignInRequest("alice+primitivetest-teacher@example.com");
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

- **A network interruption is not proof of sign-out.** Use `auth-failed` and `auth:onlineAuthRequired` to decide when to request sign-in again.
- **A headless job must handle `access_token_rejected`.** The client keeps a refused access token; set a new token or stop the job.
- **Offer passkey registration after sign-in.** The template’s onboarding route handles this; custom UI should check `promptAddPasskey`.
