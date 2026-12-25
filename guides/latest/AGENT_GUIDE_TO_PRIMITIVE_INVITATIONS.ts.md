# Agent Guide to Primitive Invitations

Guidelines for AI agents implementing app membership: access modes, invitations and quotas, deferred-grant resolution, and the invite-accept wiring.

## Core operations

### App invitations (quota / create / list / cancel)

```typescript
  // The caller's remaining invite quota (a console admin is unlimited)
  const quota = await client.invitations.quota();

  // Invite someone to the app by email
  const invitation = await client.invitations.create({
    email: "alice@example.com",
    role: "member",
  });

  // Pending invitations
  const { items } = await client.invitations.list();

  // Cancel one
  await client.invitations.delete(invitationId);
```

### Accept an invite token

```typescript
  const result = await client.invitations.accept(inviteToken);
```

## Mental Model

Invitations grant app membership. Sharing with a new user by email also creates pending access, which takes effect when the recipient signs up. Use the database, group, or collection API to grant access; the platform manages pending state.

-----------|--------|-------|
| `AppInvitation` | Right to join the app | App |
| `AppMembership` | Membership in an app | App |

**Internal (platform-managed):**

| Primitive | Purpose |
|-----------|---------|
| Deferred share | Tracks an email-based database share until the recipient signs up |
| Deferred group add (`type: "group"`) | Tracks an email-based group or collection add until the recipient signs up |

The deferred grants make email-based sharing work — the platform remembers the intent until a matching user account exists. **Do not interact with them directly in product code.** The sharing APIs (databases, groups, collections) accept emails transparently, and each lists its pending invitations with `listPendingInvitations` and cancels one with `revokePendingInvitation`.

**Decision rules:**

1. If you have a `userId` → write the direct membership/grant record.
2. If you only have an email → write the same record by email; the platform handles everything else. No manual "accept" call is needed for the standard email-match path — deferred grants resolve automatically when the recipient signs in with a matching email.
3. Use `client.invitations.accept(inviteToken)` only for cross-identity acceptance (invited at one email, signed in as another) or an existing signed-in user binding a fresh grant.

---

## Access Modes

An app's access mode decides who can sign up:

| Mode | Who can join |
|------|--------------|
| `public` | Anyone can sign up |
| `invite-only` | Only people holding an invitation |
| `domain` | Anyone with an email on the app's `allowedDomains` (e.g. `@mycompany.com`) |

`mode` is an app setting in `app.toml` — set it there and push:

```bash
primitive config set app app.mode=public     # | invite-only | domain
primitive config push --only app
```

In `domain` mode, the allowed domains are carried on the app's `allowedDomains` list. Deferred grants are re-validated against this list at resolution time (see [Domain re-validation](#domain-mode-apps)).

### The waitlist

For `invite-only` apps, `waitlistEnabled` defaults to `true`: visitors who try to sign up leave their email, and console admins invite them when capacity allows — one at a time or in batches.

```bash
primitive waitlist list                                  # who's waiting, oldest first (one page)
primitive waitlist list --search ada@ [--limit 50]       # entries whose email starts with ada@
primitive waitlist list --cursor '<nextCursor>'          # the next page (keep the same --search)
primitive waitlist invite <waitlist-id> --send-email [--signup-url <url>]  # invite one entry
primitive waitlist bulk-invite --ids <id>,<id> [--send-email]  # invite the entries you name
primitive waitlist bulk-invite --count 10 [--send-email] # invite the next N in line
primitive waitlist remove <waitlist-id>                  # drop an entry
```

`--search` matches the start of the email, ignoring case, and lists matches in email order; continue a page with the `--cursor` it prints and the same `--search`. `--ids` and `--count` are exclusive; an ID that is no longer on the waitlist is named in a warning and skipped. `--send-email` delivers the invitation email; `--signup-url` overrides the link the email points at. Inviting off the waitlist mints an `AppInvitation` for that email — the same primitive `invitations.create` produces.

---

## Invitations

### API surface

Use `create`, `list`, `get`, `delete`, `quota`, and `accept` to manage invitations. A console admin (or a server function's dispatch) manages every invitation; a member manages only the ones they created. See the examples below and the generated client reference for signatures.

The invitation email is stored trimmed and lowercased; a case variant of a member or pending email is refused as a duplicate (`USER_ALREADY_MEMBER`, `INVITATION_PENDING`).

From the CLI, as a console admin:

```bash
primitive users invite alice@example.com [--json]                # --json prints the inviteToken
primitive users invitations list [--limit <n>] [--cursor <c>]     # newest first; status + accept link per invitation
primitive users invitations list --status pending --email ali     # filter: pending|expired|accepted, address start
primitive users invitations preview <invite-token> [--json]       # what the token shows before sign-in
primitive users invitations revoke <invitation-id> --yes          # also removes every deferred grant it carries
```

`invitations list` prints each pending invitation's accept link, `<baseUrl>/invite/accept?inviteToken=<token>`; with no `[app].baseUrl` in `app.toml` it reads `unavailable` (`acceptLink: null` in `--json`). The admin console's Invitations tab copies the same link for a pending invitation. A filtered page (`--status`, `--email`) can be short or empty while `hasMore`; follow `nextCursor` with the same flags.

A server function invites through `ctx.api.invitations` (everything but `accept`, member role only) — see [Server Functions — Inviting someone with no account](AGENT_GUIDE_TO_PRIMITIVE_SERVER_FUNCTIONS.md#inviting-someone-with-no-account).

### Console-admin / member create

An invitation's `role` is always `"member"` now — `admin` and `owner` are refused, whoever asks (#6968). A console admin (or a function's dispatch) invites with no quota; a member invites only when `memberInvitationsEnabled` is true (check `quota()` first). `sendEmail` defaults to `false` — when `true` the server delivers a default invitation email, otherwise you deliver the `inviteToken` yourself. `source` (≤64 chars) and `note` are optional audit/admin-UI metadata; `expiresAt` overrides the default expiry. `initialProperties` (function, admin API and CLI only) seeds the invitee's user properties — see the [User Properties guide](AGENT_GUIDE_TO_PRIMITIVE_USER_PROPERTIES.md#invitations).

```typescript
  // Console admin: no quota
  await client.invitations.create({
    email: "alice@example.com",
    role: "member",
  });

  // Full options
  await client.invitations.create({
    email: "alice@example.com",
    role: "member",
    expiresAt: new Date(Date.now() + 7 * 86400_000).toISOString(), // optional override
    source: "team-onboarding-flow",
    note: "Backend hire — Q2 cohort",
    sendEmail: true,
  });

  // Members: gate on quota first
  const quota = await client.invitations.quota();
  if (!quota.unlimited && quota.remaining <= 0) {
    return; // quota exhausted — hide the invite UI
  }
  await client.invitations.create({ email, role: "member" });
```

### Member invitations + quotas

By default only a console admin can invite. Two app fields control member invitations:

| Field | Meaning |
|-------|---------|
| `memberInvitationsEnabled` | If `true`, users with role `"member"` can create invitations |
| `memberInvitationLimit` | Max active (non-accepted, non-expired) invitations per member |

Set both in the `[invitations]` table of `app.toml` — `enabled` and `limit` (`0` = unlimited) — and apply with `primitive config push --only app`.

`quota()` returns `{ used: 0, limit: 0, remaining: 0, unlimited: false }` for a member when `memberInvitationsEnabled` is `false` — treat that as "no quota, hide the button." A console admin (or a function's dispatch) always gets `unlimited: true` and is exempt from the limit. `role` is always `"member"`; passing `"admin"`/`"owner"` is rejected, whoever asks.

### Server error codes (in the HTTP error body)

Check `quota()` before showing the invitation form. Handle server codes using the client’s structured error fields; see [Error Handling](AGENT_GUIDE_TO_PRIMITIVE_ERROR_HANDLING.md).

### Custom invitation emails (`inviteToken`)

`AppInvitation` carries an `inviteToken`. Combine with your accept-page URL to send your own email. The token is returned **inline** when invitations are first minted:

| Where the token comes back | Field |
|---------------------------|-------|
| `client.invitations.create()` | `AppInvitationInfo.inviteToken` |
| `client.db3.permissions(id).set(...)` deferred result | `inviteToken` |
| `client.groups.addMember(...)` deferred result | `DeferredGroupAdd.inviteToken` |
| `client.collections.addMember(...)` deferred result | `inviteToken` |

Capture the `inviteToken` from the mint response if you need to build accept URLs later — the deferred-result fields above carry it on the same call that creates the grant.

To resend an invitation, fetch it with `get()` and build a URL from its `inviteToken`. Only a console admin (or a function's dispatch), or the original inviter, can read it.

```typescript
  const inv = await client.invitations.get(invitationId);
  const acceptUrl = `${baseUrl}/invite/accept?inviteToken=${inv.inviteToken}`;
  // Send `acceptUrl` to `inv.email` from your own email provider.
```

Treat `inviteToken` as a bearer credential: anyone holding it can redeem the invitation.

### Token-based acceptance (authenticated caller)

For the cases where the platform can't infer intent from the recipient's email:

- **Cross-identity acceptance** — invited at `work@example.com`, signing in as `home@gmail.com`.
- **Existing user binding a fresh deferred grant** — the invitee is already signed in to a working account and wants to redeem an invite without going through signup again.

Email-matched signup resolves deferred grants automatically — your app does NOT call accept for that path. Use `invitations.accept` only when the invitee is already authenticated as someone other than (or in addition to) the email the invitation was sent to.

The accept call (shown in [Accept an invite token](#accept-an-invite-token) above) returns `{ status: "accepted", invitationId, grantsResolved: { groups, documents } }` (`documents` counts database shares), and throws `401 INVITE_TOKEN_INVALID` for any bad token (invalid, expired, or already redeemed — the server returns one code to avoid leaking invitation existence).

The template provides `/invite/accept?inviteToken=...`. It shows the preview; a signed-in visitor confirms the account, and a signed-out visitor signs in or up with the page as `continueURL` and returns to it with the invitation accepted (the page accepts it then if sign-in didn't). See [Authentication](AGENT_GUIDE_TO_PRIMITIVE_AUTHENTICATION.md#invite-token-persistence-across-auth-round-trips-template-pattern) when implementing your own flow.

### Preview before sign-in (beta)

`GET /app/{appId}/api/invitations/preview?inviteToken=…` answers, with no session and in every app, `{ appName, appIconUrl, inviterName, role, shared, sharedTruncated, maskedEmail, status, expiresAt }`. `shared` lists at most 20 items the invitation shares, oldest first, each `{ kind: "db3" | "group" | "collection", title, level }`; `status` is `pending`, `expired` or `accepted`; `maskedEmail` reads `a***@example.com`. No id, token or full email is answered. Show it on the invite page before sending the visitor through sign-in.

```typescript
  const preview = await client.invitations.preview(inviteToken);
  // { appName, appIconUrl, inviterName, role, shared: [{ kind, title, level }],
  //   sharedTruncated, maskedEmail, status, expiresAt }
  if (preview.status === "pending") {
    console.log(`${preview.inviterName ?? "Someone"} invited you to ${preview.appName}`);
    for (const item of preview.shared) console.log(`${item.kind}: ${item.title} (${item.level})`);
  }
```

An unknown, revoked or other-app token answers `404 INVITATION_NOT_FOUND`. Each 404 counts toward the per-address failure limit `invitations.accept` uses (20 an hour); past it both answer `429 RATE_LIMITED` with `retryAfter`. A 200 counts nothing. A server function admits the holder with `requireInvitation` — see [Server Functions — Admitting the holder of an invitation](AGENT_GUIDE_TO_PRIMITIVE_SERVER_FUNCTIONS.md#admitting-the-holder-of-an-invitation).

---

## Deferred Grants

Email-based shares remain pending until the recipient joins. The database, group, and collection APIs manage these grants.

### Lifecycle

1. Agent writes a grant by email for `alice@outside.com`.
2. The server creates or reuses an invitation and records the pending access.
3. Send the invitation email with `sendEmail: true`, or deliver a custom link using `inviteToken`.
4. Alice becomes a user — via one of two paths the **recipient** chooses, not the app.

### Path A — automatic email-match (the common case)

Alice signs in with `alice@outside.com` (any auth method). The signup flow resolves *every* pending deferred grant for that email in one transaction — app membership, database shares, group adds, collection memberships — **with no manual `accept` call**. Don't re-grant after signup; the access is already there.

### Path B — explicit `accept(inviteToken)` (cross-identity)

When the recipient is signed in (or wants to sign in) under a **different** email than the invite was sent to — invited at `work@example.com`, redeeming as `home@gmail.com` — or is an existing user binding a fresh grant to their current account, the platform can't infer intent from the email. The app calls `client.invitations.accept(inviteToken)` from that session. The invitation is marked accepted (write-once) and every grant linked to it binds to the **currently signed-in user**, regardless of the invited email.

### Domain-mode apps

Deferred grants are re-validated at resolution time. In a `domain`-restricted app, a grant for an email outside `allowedDomains` is silently dropped at resolution and the invitation is rejected. Don't use deferred grants as a side channel around domain policy.

### Cascade on revoke

`client.invitations.delete(invitationId)` removes every pending grant attached to the invitation in the same operation — there's no risk of an orphan share activating after you change your mind. Conversely, deleting an invitation to cancel a *single* share is too broad: revoke it on its resource with `revokePendingInvitation`, keyed by the `invitationId` that resource's `listPendingInvitations` returns.

```typescript
  const permissions = client.db3.permissions(db3Id);

  const pending = await permissions.listPendingInvitations();
  const invite = pending.find((p) => p.email === "colleague@example.com");

  if (invite) {
    await permissions.revokePendingInvitation(invite.invitationId);
  }
```

Databases (`client.db3.permissions(db3Id)`), groups and collections each have the pair. The grantor, a console admin, and on a group or collection anyone who manages its members, may revoke; anyone else gets 403. A share already resolved at signup answers 409 `ALREADY_RESOLVED`.

### Listing pending invitations

For a "people with access + pending invitations" UI, use the per-resource `listPendingInvitations` on databases, groups and collections (`client.db3.permissions(db3Id).listPendingInvitations()` for a database — see the [Databases guide](AGENT_GUIDE_TO_PRIMITIVE_DATABASES.md#sharing-a-synced-database)).

---

## Common Patterns

### Onboard a teammate end-to-end

Check quota, mint the app invitation, share the project's database by email, and add the email to the team group. After signup all three resolve in one server-side transaction.

```typescript
  // 1. Invite a teammate
  await client.invitations.create({ email: "newhire@example.com", role: "member" });

  // 2. Share the project's database with them (pending until signup)
  await client.db3.permissions(projectDb3Id).set({
    email: "newhire@example.com",
    permission: "read-write",
  });

  // 3. Add them to the engineering group (pending until signup)
  await client.groups.addMember("engineering", { email: "newhire@example.com" });

  // When they sign up, all three apply in one transaction. They land in the
  // app with team-group access and the project already shared with them.
```

---

<a id="anti-patterns"></a>

## Gotchas {#critical-rules}

1. **Always accept email in user-facing flows.** Users know each other's emails, not userIds. The server resolves the userId or creates a deferred grant.

2. **Never assume a deferred grant is immediate.** Email-based grants resolve at signup, not at write time. Don't show "Alice is a member" until she actually has an `AppMembership` row (i.e. her `addMember`/share response had a direct `status`, not `"pending_signup"`).

3. **Check member-invitation quota before showing invite UI.** Hide the button when `remaining` is zero and `unlimited` is false.

4. **Choose the cancellation scope.** Use the resource’s `revokePendingInvitation` (by `invitationId`) or its by-email `removePermission`/`removeMember` to cancel one pending share. `invitations.delete` cancels the invitation and every pending grant attached to it.

---

## Error Codes Quick Reference

Server-emitted body codes, surfaced on the thrown HTTP error.

| Code / `error` field | Endpoint | Meaning |
|----------------------|----------|---------|
| `INVITATION_LIMIT_REACHED` | `invitations.create` | Member at quota; body has `used`, `limit` |
| `MEMBER_INVITATIONS_DISABLED` | `invitations.create` | App has member invitations off and caller is a member |
| `INVITE_TOKEN_INVALID` | `invitations.accept` | 401 for any bad token: doesn't decode, past `expiresAt`, or already redeemed |
| `INVITATION_NOT_FOUND` | `invitations.preview` | 404 for an unknown, revoked or other-app token; counts toward the failed-accept limit |

---

## Related Guides

- [Databases](AGENT_GUIDE_TO_PRIMITIVE_DATABASES.md) — Database sharing and access requests (the grant side of deferred email shares)
- [Users and Groups](AGENT_GUIDE_TO_PRIMITIVE_USERS_AND_GROUPS.md) — Group membership by email and CEL
- [Authentication](AGENT_GUIDE_TO_PRIMITIVE_AUTHENTICATION.md) — How signup triggers deferred-grant resolution
