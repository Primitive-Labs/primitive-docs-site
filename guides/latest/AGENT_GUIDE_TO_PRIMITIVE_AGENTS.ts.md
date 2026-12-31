# Agent Guide to Primitive Agents

> **Status: beta.** Beta. Served in production; the API can still change.

An agent is a prompt of kind `agent`: it declares tools (server functions or client tools),
event kinds, turn context and who may answer a paused call. A session is one running
conversation with an agent, created by a server function; members then send messages,
attach files, answer calls, record events and cancel through the sessions API and the typed
clients — by `sessionId` alone, with no storage ID, permission or blob route in app code.
The platform stores the session's conversation and keeps every open view of it in sync.

## Declare an agent

```toml
# primitive/dev/prompts/advisor.toml
[prompt]
kind = "agent"
key = "advisor"
displayName = "Household advisor"

[prompt.inputSchema]
type = "object"
required = ["householdId"]

[prompt.inputSchema.properties.householdId]
type = "string"

[prompt.agent]
answeredBy = "participants"   # the owner or any participant may answer, supersede or cancel

[[prompt.agent.tools]]
name = "get_cashflow"
description = "Monthly income and spending for the household."
function = "cashflow"
invoke = "request"            # synchronous, 30 s at most (the default)

[[prompt.agent.tools]]
name = "generate_report"
description = "Build a detailed spending report. Takes a while."
function = "advisor-report"
invoke = "task"               # a durable task that reports back

[[prompt.agent.tools]]
name = "propose_budget_change"
description = "Show the member a proposed change to review."
runs = "client"
approval = true

[prompt.agent.tools.inputSchema]
type = "object"
required = ["category", "delta"]

[prompt.agent.tools.inputSchema.properties.category]
type = "string"

[prompt.agent.tools.inputSchema.properties.delta]
type = "number"

[prompt.agent.tools.outputSchema]
type = "object"
required = ["accepted"]

[prompt.agent.tools.outputSchema.properties.accepted]
type = "boolean"

[prompt.agent.turnContext]
function = "advisor-snapshot"

[prompt.agent.turnContext.schema]
type = "object"
required = ["plan"]

[prompt.agent.turnContext.schema.properties.plan]
type = "string"

[[prompt.agent.events]]
name = "applied"

[prompt.agent.events.schema]
type = "object"
required = ["callId"]

[prompt.agent.events.schema.properties.callId]
type = "string"

[[configs]]
name = "default"
active = true
provider = "openrouter"
model = "anthropic/claude-sonnet-4.5"

[configs.agent]
systemPrompt = "You advise household {{ input.householdId }}. Plan: {{ turn.plan | default: 'none' }}."
```

```bash
primitive config push
```

`[prompt.inputSchema]` validates the session's `variables`, set once at creation. There is
no `outputSchema` on an agent: the final answer is text; anything structured is a tool call.
`ctx.prompts.run` refuses an agent prompt by name — do not add tools or history to a
`chat`/`decisions` prompt to work around that.

`answeredBy` decides who may answer, supersede or cancel the active turn: the default,
`"initiator"`, admits only the member whose message started the turn (plus the owner, for
cancel); `"participants"` admits the owner or any participant.

Every agent schema can be a field table (see the server-functions guide): a tool takes
`input`/`output` in place of `inputSchema`/`outputSchema`, and an event or the turn context
carries the field-table keys directly in place of `schema`, keeping `name` or `function`:

```toml
[prompt.agent.tools.input.fields.delta]
type = "number"
required = true

[[prompt.agent.events]]
name = "applied"
[prompt.agent.events.fields.callId]
type = "string"
required = true

[prompt.agent.turnContext]
function = "advisor-snapshot"
ref = "Snapshot"            # the whole turn context is a shared shape
```

Push refuses `schema` beside field-table keys on one event or turn-context table.

## Tools

| Declared as | Schemas from | Runs |
| --- | --- | --- |
| `function = "<key>"`, `invoke = "request"` (default) | the function's `inputSchema`/`outputSchema` | synchronously, as that function, 30 s at most |
| `function = "<key>"`, `invoke = "task"` | the function's schemas | a durable task that reports back |
| `runs = "client"` | declared in the TOML (`inputSchema`/`outputSchema`) | a member's client answers it |
| `runs = "presentation"` | `inputSchema` in the TOML | never: data the model hands the client with its final answer |

`approval = true` on a server or client tool requires a person to approve first: a server tool runs once
approved; a client tool takes an approval, then a separate result — each stage won by the
first valid answer. `historyScope = "turn"` limits a call's full output to its own turn;
later turns see a stub. `statusText` is shown to members while the call is pending.

`endsTurn = true` is for server tools: the tool runs as usual, then the turn settles with no
further model round. A failing call does not end the turn.

Client tool, presentation, event and turn-context schemas may use refs, as prompt schemas do
(see the Prompts guide, Shared shapes): `ref = "schemas.<file>.<Name>"`, another prompt's
schema, a function's, or a db3 model (`ref = "<type>.<model>"`: the stored row in a client
tool's `outputSchema`, the declared fields in every other schema). Another prompt uses this agent's schemas as
`prompt.<agent key>.tools.<name>.input|output` (a server tool's are its function's) and
`prompt.<agent key>.events.<kind>`. Push replaces each ref before the provider check below,
and pushes an agent after every prompt and function it refs.

Push refuses: a server tool whose function is missing or lacks either schema; `endsTurn` on a
client tool, or with `approval = true`; on a presentation, `function`, `outputSchema`,
`approval`, `invoke` or `endsTurn`; `references` anywhere else, or naming a property that is
not an integer or a list of integers; a tool or event schema not translatable without loss to
every provider a non-archived config uses. While an agent uses a function (tool, `turnContext.function` or `history.function`),
archiving it, deleting it, or a schema change the agent cannot take is refused with
`FUNCTION_USED_BY_AGENT`; change the agent in the same push, or retire it.
Gemini's JSON Schema subset refuses an unresolved `$ref`, `allOf`, `not`, conditionals,
`patternProperties`, `prefixItems`, `contains`, `format`, and a free-form
`{ type: "object", properties: {} }`; it silently drops `additionalProperties: false` and
`$schema`/`$id`/`$comment` (not a refusal); a string `const` becomes an `enum`; a
discriminated `oneOf` becomes `anyOf`. Name a property, don't leave a tool's schema empty.
Push refuses a tool, event or turn-context schema keyword the platform does not enforce
(`allOf` on an OpenRouter-only agent, …) with `PROMPT_SCHEMA_UNSUPPORTED_KEYWORD`, naming the
path and the fix.

### Presentations

A presentation (`runs = "presentation"`) is structured data the model hands the client with
its final answer — result cards to show, follow-up chips. A valid call ends the turn: it is
final when the response is stored, with the result `{ "delivered": true }`, and once every
call of that response is final the response's text is the final answer. Declare
`inputSchema` only. Beside a call a person answers, the turn pauses on that call and settles
on its answer (the model never sees it). A call whose arguments fail the schema does not end
the turn. With `historyScope = "turn"`, later turns see its arguments stubbed too.

```toml
[[prompt.agent.tools]]
name = "present"
description = "Choose which results to show as cards beside your reply, and up to three follow-up suggestions."
runs = "presentation"
references = ["show"]

[prompt.agent.tools.inputSchema]
type = "object"
required = ["show"]

[prompt.agent.tools.inputSchema.properties.show]
type = "array"

[prompt.agent.tools.inputSchema.properties.show.items]
type = "integer"

[prompt.agent.tools.inputSchema.properties.suggestions]
type = "array"

[prompt.agent.tools.inputSchema.properties.suggestions.items]
type = "string"
```

Every tool call of a turn carries `callNumber`: 1 for the turn's first, every call counted in
order, refused ones included. `references` names the top-level input properties (each an
`integer` or a list of them) that refer to earlier calls by that number. With `references`
declared, every tool result reaches the model as `{ "call": n, "result": … }` or
`{ "call": n, "error": … }`, and the tool's description gains a sentence saying so. Each
referenced number must be a call from an earlier step of the same turn that succeeded; a
refused call, a call of the same response, or an unknown number is refused
`AGENT_PRESENTATION_REFERENCE_INVALID` and the model retries next round. Never ask the model
for a call's id.

### Every tool function checks rights on its first line

A tool call runs as the system, with the turn's initiator in `ctx.user` and the session in
`ctx.tool` (set only for a tool call). The function's `authorize` method still
runs first, against that same initiator. In a call about one user it may name
only the initiator (`SUBJECT_USER_FORBIDDEN` otherwise), whatever capabilities it declares, and so may anything it starts. The model chooses when to call a
tool and with what arguments, and the SAME function can also be invoked directly over HTTP —
so make `assertTrigger(ctx, "tool")` the first line, then check the caller's current rights
before doing anything else, reading the session's `variables` for whatever the check needs.
`assertTrigger` refuses every other trigger and narrows `ctx`: after it, `ctx.tool` and
`ctx.user` need no guard:

```toml
# primitive/dev/functions/cashflow.toml
[function]
key = "cashflow"
entry = "functions/cashflow/index.ts"

[function.inputSchema]
type = "object"

[function.inputSchema.properties.month]
type = "string"   # optional YYYY-MM; defaults to the current month

[function.outputSchema]
type = "object"
required = ["income", "spending"]

[function.outputSchema.properties.income]
type = "number"

[function.outputSchema.properties.spending]
type = "number"
```

```ts
// functions/cashflow/index.ts
import { allowCallers, assertTrigger, defineFunction, requireSignedIn } from "primitive-functions";

export default defineFunction({
  input: ["month"],
  // the gate checks the turn's initiator; household membership is the body's own check below
  authorize: allowCallers({ agents: true, users: requireSignedIn() }),
  handler: async (input: { month?: string }, ctx) => {
    assertTrigger(ctx, "tool"); // refuses any other trigger
    const { householdId } = ctx.tool.variables as { householdId: string };

    await assertHouseholdMember(ctx.user.userId, householdId); // check rights FIRST

    // "This month" in the member's timezone when the call came from a session; UTC otherwise
    const timezone = ctx.tool.source === "session" ? ctx.tool.session.timezone ?? "UTC" : "UTC";
    return await loadCashflow(householdId, input.month ?? currentMonth(timezone));
  },
});
```

`ctx.tool` fields, every call: `callId` (session call: stable across retries — use it as an
idempotency key; MCP call: new for each request, so an assistant's retry is a new call and it
is not an idempotency key), `toolName`, `variables` (session call: the session's; MCP call: the
connection's, fixed when the connection was created; they grant nothing by themselves),
and `attachArtifact(value)` — an app-only value on the call the model never sees (session call:
a client reads it with `view.artifact`, see "Read a call's artifact", and over 4 MiB it is
refused `AGENT_ARTIFACT_TOO_LARGE`; MCP call: it comes back in the call's result, under a 1 MiB
limit shared with the function's output). Plus `source`
(beta) — `"session"` for a call an agent turn made in your app, `"mcp"`
for a call an outside assistant made over an MCP connection ("Marking a tool for MCP", below)
— and, present only when `source` is `"session"`, `session`: `sessionId`, `turnId`,
`ownerUserId`, `members: { viewerUserIds, participantUserIds }`, `context` (the turn's
validated turn context — the prompt's `turn.*`; `null` when the turn carried none), and
`timezone`/`locale` (what the turn's send carried — the prompt's `turn.timezone`/
`turn.locale`; `null` when absent). Check `source` before reading `session` — the push
typecheck refuses `ctx.tool.session.*` without it. When `source` is `"mcp"`, `scopes` holds the
names of the scopes in force for the connection: granted to it, and still declared by the agent.

A `task` tool is the same function, started durably instead of synchronously — same
`ctx.tool`, same first-line check:

```toml
# primitive/dev/functions/advisor-report.toml
[function]
key = "advisor-report"
entry = "functions/advisor-report/index.ts"

[function.inputSchema]
type = "object"

[function.inputSchema.properties.month]
type = "string"   # optional YYYY-MM; defaults to the current month

[function.outputSchema]
type = "object"
required = ["summary"]

[function.outputSchema.properties.summary]
type = "string"
```

```ts
// functions/advisor-report/index.ts
import { allowCallers, assertTrigger, defineFunction, requireSignedIn } from "primitive-functions";

export default defineFunction({
  input: [],
  authorize: allowCallers({ agents: true, users: requireSignedIn() }),
  handler: async (_input, ctx) => {
    assertTrigger(ctx, "tool"); // refuses any other trigger
    const { householdId } = ctx.tool.variables as { householdId: string };

    await assertHouseholdMember(ctx.user.userId, householdId); // check rights FIRST

    const report = await buildSpendingReport(householdId);
    await ctx.tool.attachArtifact({ reportId: report.id });
    return { summary: report.summary };
  },
});
```

### Marking a tool for MCP (beta)

`mcp = true` on a `[[prompt.agent.tools]]` entry marks a request server tool (`function =
"<key>"`, `invoke = "request"`) so an outside AI assistant, connected to the app by a member,
may call it; a client tool, a presentation, a task tool (`invoke = "task"`) and an
`approval = true` tool cannot be marked, and neither can a function with no `authorize` in its
active version. Declare `[prompt.agent.mcp]` on the agent with at least one scope; every
marked tool names one, and an agent that declares no scopes exposes no tool:

```toml
# primitive/dev/prompts/advisor.toml — add this block
[prompt.agent.mcp]
instructions = "Read this household's cashflow."
consentUrl = "/connect-assistant"

[[prompt.agent.mcp.scopes]]
name = "cashflow:read"
description = "See the household's monthly income and spending."
```

```toml
# the get_cashflow entry declared above, now marked for MCP — not a new entry; names are unique
[[prompt.agent.tools]]
name = "get_cashflow"
description = "Monthly income and spending for the household."
function = "cashflow"
invoke = "request"
mcp = true
scope = "cashflow:read"
```

`[[prompt.agent.mcp.scopes]]` (at most 32) each declare `name` (`[A-Za-z0-9_.:-]{1,64}`,
unique) and a required `description`, the sentence a member reads granting it. A marked
tool's `scope` is required and names one declared scope; a connection lists and calls the tool
only when it was granted that scope. `scope` is refused on an unmarked tool. `instructions`
and `consentUrl` are optional: `instructions` (at most 4,000 characters) is read by the
outside assistant; `consentUrl` is the web app's consent page, written as a path.

**Paths on the web app.** Write `consentUrl` and a view's `scriptUrl` as a path starting with a
single `/`, with no fragment. Each app puts its own web address in front, so one prompt file
works in every environment:

| App | Web address |
| --- | --- |
| Child app with a preview origin | Its preview origin; with several, the one added last |
| Any other app | `[app].baseUrl` in its `app.toml` |
| Child app with no preview origin | The `baseUrl` copied from its parent: the parent's site |

`baseUrl` must be `https` (`http` only on `localhost`/`127.0.0.1`) with no query, fragment, user
name, password or wildcard host. The consent page's origin must be in the app's `allowedOrigins`
setting or be one of the child app's own preview origins. A changed address is in use within
about a minute, with no push of the agent. Write an absolute `https` URL only when the web app
is not served from `baseUrl` or the script is hosted elsewhere; it is then the same in every
environment.

**Gotchas**

- Set `[app].baseUrl` to the deployed web app before members connect: `primitive init` with a
  non-default dev port sets it to `http://localhost:<port>`.
- To make an earlier preview origin the one in use, remove it and add it again; adding one that
  is already registered changes nothing.

Push refuses: the mark with no `[prompt.agent.mcp]` block; the mark on a client tool, a
presentation, a task tool or an `approval = true` tool; the mark on a function with no
`authorize`; a marked tool with no `scope`; a `scope` the agent does not declare; a path on an
app with no usable web address (`AGENT_MCP_BASE_URL_REQUIRED`: set `[app].baseUrl`, push it, then
push the agent); and a `consentUrl` on an origin the app does not allow
(`AGENT_MCP_CONSENT_URL_ORIGIN_NOT_ALLOWED`).

A marked tool's function is the same function, run the same way — `assertTrigger(ctx, "tool")`
first, then the rights check — except that, called by an outside assistant: `ctx.tool.source`
is `"mcp"` and `ctx.tool.session` is absent, as the `cashflow` handler above already checks;
`callId` is new per request instead of stable across retries; `variables` are the connection's,
fixed when the connection was created, instead of the session's; and `attachArtifact()` returns
its value in the call's result instead of onto a session's artifact.

`authorize` never sees `ctx.tool.variables`. A scope only narrows which marked tools a
connection may call — confining what data a call returns is still the handler's own rights
check, right after `assertTrigger`, exactly as for a session call.

Read `ctx.tool.scopes` (once `source` is `"mcp"`) to decide what the answer offers next, such as
`ctx.tool.scopes.includes("cashflow:write")`. It always includes the called tool's own scope and
grants nothing. It describes this call only and does not promise that a later call succeeds: each
call is checked again. `scopes` on a connection the member lists is different: everything
granted, including scopes the agent no longer declares.

### Showing a view in the assistant (beta)

A marked tool can show its result as a card in an assistant that supports MCP Apps; any other
assistant shows the same result as text. `view.scriptUrl` names the script that draws the card;
`viewOnly = true` marks a tool for the card's buttons, not the assistant's model:

```toml
# primitive/dev/prompts/planner.toml
[prompt]
kind = "agent"
key = "planner"
displayName = "Planner"

[prompt.agent.mcp]
instructions = "Propose a change with propose; the member applies it from the card."

[[prompt.agent.mcp.scopes]]
name = "propose"
description = "Propose changes to your household's plan"

[[prompt.agent.mcp.scopes]]
name = "apply"
description = "Apply a change you approve"

[[prompt.agent.tools]]
name = "propose"
description = "Propose a change to the household's plan"
function = "planner-propose"
mcp = true
scope = "propose"
view = { scriptUrl = "/mcp-views/proposal.js" }

[[prompt.agent.tools]]
name = "apply"
description = "Apply a proposed change"
function = "planner-apply"
mcp = true
scope = "apply"
viewOnly = true

[[configs]]
name = "default"
active = true
provider = "openrouter"
model = "anthropic/claude-sonnet-4.5"

[configs.agent]
systemPrompt = "You help a household plan its budget."
```

- `view`: a table with one key, `scriptUrl` — a path on the web app (above) or an absolute
  `https` URL (`http` only on `localhost`/`127.0.0.1`), at most 2,048 characters, no fragment,
  user name or password.
- `viewOnly`: `true` or `false` (default).
- Push refuses either on a tool without `mcp = true`. Neither requires the other.

The assistant renders this document, which the platform writes, in a sandbox:

```html
<!doctype html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light dark">
</head>
<body>
<div id="root"></div>
<script src="https://app.example.com/mcp-views/proposal.js"></script>
</body>
</html>
```

The script mounts on `#root` and exchanges JSON-RPC messages with the assistant over
`postMessage`: send `ui/initialize`, then `ui/notifications/initialized`; read the tool's result
from `ui/notifications/tool-result`; send `tools/call` for a button:

```js
// public/mcp-views/proposal.js — served by your web app
(() => {
  const host = window.parent; // the assistant
  const pending = new Map();
  let nextId = 1;
  let canCall = false; // whether the assistant passes a card's tool calls on
  const send = (message) => host.postMessage({ jsonrpc: "2.0", ...message }, "*");
  const request = (method, params) =>
    new Promise((resolve, reject) => {
      pending.set(nextId, { resolve, reject });
      send({ id: nextId++, method, params });
    });

  function show(result) {
    const root = document.getElementById("root");
    if (result.isError) return void (root.textContent = "The proposal could not be made.");
    const text = document.createElement("p");
    const { summary, canApply } = result.structuredContent; // what the function returned
    text.textContent = summary;
    const { code } = result._meta["app.primitive/artifact"]; // what it attached
    const button = document.createElement("button");
    button.textContent = !canApply
      ? "This connection may not apply changes"
      : canCall ? "Apply" : "This assistant cannot apply it from the card";
    button.disabled = !canApply || !canCall;
    button.onclick = async () => {
      button.disabled = true;
      try {
        const answer = await request("tools/call", { name: "apply", arguments: { code } });
        const applied = !answer.isError && answer.structuredContent.applied;
        text.textContent = applied ? "Applied." : "This proposal can no longer be applied.";
      } catch (error) {
        text.textContent = `Not applied: ${error.message}`; // for example, a call limit was reached
      }
    };
    root.replaceChildren(text, button);
  }

  window.addEventListener("message", ({ source, data }) => {
    if (source !== host || data?.jsonrpc !== "2.0") return;
    if (data.method === "ui/notifications/tool-result") show(data.params);
    if (data.method || !pending.has(data.id)) return;
    const { resolve, reject } = pending.get(data.id);
    pending.delete(data.id);
    data.error ? reject(data.error) : resolve(data.result);
  });

  request("ui/initialize", {
    protocolVersion: "2026-01-26",
    appInfo: { name: "proposal-card", version: "1.0.0" },
    appCapabilities: {},
  }).then(({ hostCapabilities }) => {
    canCall = Boolean(hostCapabilities?.serverTools);
    send({ method: "ui/notifications/initialized" });
  });
})();
```

The `propose` function returns `canApply` for the card's button and says the same to the model:

```ts
// functions/planner-propose/result.ts — what the propose handler returns
import type { FunctionToolCallContext } from "primitive-functions";

export function proposalResult(summary: string, tool: FunctionToolCallContext) {
  const canApply = tool.source !== "mcp" || tool.scopes.includes("apply");
  return {
    summary,
    canApply, // the card's button
    next: canApply // the model's answer
      ? "The member can apply this from the card, if this assistant shows one."
      : "The apply tool is not available on this connection, so the change cannot be applied from here.",
  };
}
```

The `App` class of the `@modelcontextprotocol/ext-apps` package does the same, bundled into the
script. In the result a card reads, `structuredContent` is the function's output (when it is an
object), `content[0].text` its JSON, and `_meta["app.primitive/artifact"]` the value passed to
`attachArtifact()`.

A card's `tools/call` is an ordinary call on the connection: same member in `ctx.user`, same
`authorize`, same limits, and the called tool's scope must be granted. Without it the endpoint
answers 403 `MCP_INSUFFICIENT_SCOPE` before app code runs and the card's request fails. Disable
the action when `ctx.tool.scopes` lacks the scope, and still show a failed request: scopes can
change after the card is drawn.
An assistant passes on a card's calls only when its `ui/initialize` answer has
`hostCapabilities.serverTools`: without it, still show the result and disable the action.

**Gotchas**

- Ship one classic script with its imports bundled; it is not loaded as an ES module. It may load
  scripts, styles, images and fonts from its own origin only and make no network request: put
  what the card needs in the tool's output or artifact.
- The script's origin needs no `allowedOrigins` entry, while `consentUrl`'s does unless it is one
  of a child app's own preview origins: only the consent page calls the Primitive API from the
  browser.
- `viewOnly` is honored by the assistant, not enforced by the endpoint, and an assistant without
  MCP Apps may still offer the tool to its model. It does not by itself prove that the member
  approved the call; when the call must come from the card, require a one-time code.

#### Accepting a call only from the card

The first tool makes a code, keeps it with the proposal and attaches it; the card passes it to
the second, which refuses a call without it and accepts it once:

```ts
// functions/planner-propose/index.ts — the handler
handler: async ({ change }, ctx) => {
  assertTrigger(ctx, "tool");
  const code = crypto.randomUUID();
  const proposal = await saveProposal(ctx.user.userId, change, code); // the code is kept with the proposal
  await ctx.tool.attachArtifact({ code }); // the card reads it
  return proposalResult(proposal.summary, ctx.tool); // the model reads this: never the code
},

// functions/planner-apply/index.ts — the handler
handler: async ({ code }, ctx) => {
  assertTrigger(ctx, "tool");
  // Finds this member's proposal by its code and spends the code, in one write
  const proposal = await takeProposal(ctx.user.userId, code);
  if (!proposal) return { applied: false };
  await applyChange(proposal);
  return { applied: true };
},
```

The code is only in the result's `_meta`; `content` and `structuredContent` hold the function's
output, so never return it. The pattern relies on the assistant keeping `_meta` from its model,
as MCP Apps intends.

### Connecting an assistant to the endpoint (beta)

Each active agent with a `[prompt.agent.mcp]` block has one MCP endpoint,
`/app/{appId}/mcp/{agentKey}` on the API host, stateless streamable HTTP: `initialize` returns
`instructions`, `tools/list` returns the marked tools within the connection's granted scopes,
`tools/call` runs one. When a marked tool sets `view`, `initialize` also declares `resources` and
the MCP Apps extension (`io.modelcontextprotocol/ui`), `tools/list` links the tool to its view
(`_meta.ui.resourceUri`, `ui://{agentKey}/{toolName}`), `resources/list` and `resources/read` serve
the views of tools within the granted scopes (any other URI is JSON-RPC error `-32002`), and
`resources/templates/list` is empty; with no view, those three answer `-32601`. Live only while the agent is active and declares `[prompt.agent.mcp]`;
with no marked tool, `tools/list` returns an empty list. An inactive agent's endpoint answers
404 and keeps its connections.

Mint a connection for a test member with the CLI, then paste its endpoint URL and
`Authorization` header into a client that accepts one (e.g. Claude Code):

```bash
primitive login --step-up --scope admin   # an admin session holding the admin scope
primitive mcp connections create --user ada@example.com --agent advisor \
  --scopes cashflow:read --vars '{"householdId":"h1"}'
```

The token is shown once, beside the endpoint URL. Add it to Claude Code as an HTTP MCP server:

```bash
claude mcp add --transport http advisor <endpoint-url> --header "Authorization: Bearer <token>"
```

`--scopes` left out still creates the connection, with a warning that it can list and call no
tool; naming a scope the agent does not declare is refused, `400` `MCP_SCOPE_NOT_DECLARED`.
`--ttl` sets its life, one minute to 30 days, 24 hours by default; it has no refresh token, so
reconnect with a fresh `create` once it expires. `primitive mcp connections list` reads a
member's live connections by user; `revoke` ends one by its connection id. A plain login runs
`list` on any app, and `revoke` on a `default` or `internal` one; on a `protected` app `revoke`
needs `primitive login --step-up --scope write --app <app-id>`.

Limits, each counted by clock minute (not a rolling 60 s, so a burst across a minute boundary
can exceed 60 on a connection, or 120 for a member, within 60 s); at 20 or more the platform's
rate counter takes slots a few at a time, so a call can be refused slightly before the limit,
never after:

| Limit | Answer |
| --- | --- |
| 60 `tools/call`/min per connection | 429 `MCP_CONNECTION_RATE_LIMITED` |
| 120 `tools/call`/min per member per app, across connections | 429 `MCP_MEMBER_RATE_LIMITED` |
| 20 live connections per member per app | 21st `create` refused |
| A tool outside the connection's granted scopes | 403 `MCP_INSUFFICIENT_SCOPE`, before any app code runs |

A connection spends its own slot before its member's; neither is returned once spent. Slots
already leased keep admitting through an outage; a counter that cannot be reached for a new
lease refuses the call `503` `MCP_RATE_UNAVAILABLE` rather than running it unmetered.

Lifecycle, each refusing the connection from its next request: revoked (`mcp connections revoke
<connection-id>`) for good; member disabled (refused while disabled, works again re-enabled);
member removed from the app (for good); agent made inactive (the endpoint 404s; works again once
enabled); agent archived (the endpoint 404s for good — an archived prompt cannot be enabled
again); agent deleted (for good, a
connection is bound to the agent's id); a granted scope no longer declared (refused for that
scope at once, works again if re-declared — no push rewrites a connection); the connection's
variables no longer validating against the agent's current input schema (`403`
`MCP_CONNECTION_VARIABLES_INVALID`, reconnect — a new connection validates its variables again);
unused 90 days (no longer live). A marked tool whose function loses `authorize` is hidden from
`tools/list` and refused in `tools/call`; function push itself gains no refusal for it.

### Building the consent page (beta)

An assistant with no token sends the member's browser to the agent's authorize endpoint, which
redirects to `consentUrl` with the request's id in an `mcp_request` query parameter. Decide it
with `client.mcp`, from the app's own web client:

```ts
const requestId = new URLSearchParams(location.search).get("mcp_request")!;
const request = await client.mcp.getRequest(requestId);
// Lead with the host of request.client.clientId — the platform fetched it from
// there, so it's the one fact to trust. name, uri and logoUri are only the
// client's own, unchecked claims (any can be null). Then request.agentName,
// request.scopes ({ name, description }[]) and request.expiresAt.

const { redirectUrl } = await client.mcp.approve(requestId, {
  scopes: request.scopes.map((scope) => scope.name),
  variables: { householdId: "h1" },
});
location.href = redirectUrl; // or, to refuse: (await client.mcp.deny(requestId)).redirectUrl
```

- `client.clientId` is the URL of the client's metadata document, which the platform fetched from
  that host — show the host first. `client.name`, `client.uri` and `client.logoUri` can be null
  and are only what that document says; any site can call itself "Claude" there.
- `getRequest`'s `scopes` are the ones the client asked for, or every scope the agent declares
  when it asked for none; `requestedScopes` is the client's own list, possibly empty.
- The platform, not the page, validates the decision: `approve` rejects with 400 for a granted
  scope the agent does not declare, or — once the client asked for specific scopes — one outside
  them; 400 for variables that fail the agent's input schema; 409 `MCP_CONNECTION_LIMIT` at 20
  live connections (the request can still be decided afterward).
- A request already decided, expired (10 minutes after the assistant started it), or whose agent
  is gone rejects `getRequest`, `approve` and `deny` alike; send the browser to each answer's
  `redirectUrl` so the assistant learns the outcome.

### Letting a member manage their connections (beta)

```ts
const connections = await client.mcp.listConnections(); // the signed-in member's own, newest first
await client.mcp.revokeConnection(connections[0].connectionId);
```

A revoked connection's client is refused from its next request and must be approved again to
reconnect; `listConnections` answers only the member's own connections, including ones an app
admin made for them with the CLI.


## Turn context and events

`turnContext.function` runs as the turn's initiator (`ctx.trigger.kind === "context"`) with
input `{}`: after `assertTrigger(ctx, "context")` it reads `ctx.trigger.variables`,
`timezone`, `locale` and `messageIds` — write `input: []` and no `inputSchema`. Its return, validated against
`turnContext.schema`, renders as `turn.*` in the system prompt for every model call of that
turn, and never enters the conversation. With no `function`, a send's own `context` is
validated against the schema instead — declaring both on one agent is a contradiction a send
with a client `context` is refused for.

```toml
# primitive/dev/functions/advisor-snapshot.toml
[function]
key = "advisor-snapshot"
entry = "functions/advisor-snapshot/index.ts"
```

```ts
// functions/advisor-snapshot/index.ts
import { allowCallers, assertTrigger, defineFunction, requireSignedIn } from "primitive-functions";

export default defineFunction({
  input: [],
  authorize: allowCallers({ agents: true, users: requireSignedIn() }),
  handler: async (_input, ctx) => {
    assertTrigger(ctx, "context"); // refuses any other trigger
    const householdId = String(ctx.trigger.variables.householdId);
    return { plan: await currentPlan(householdId) };
  },
});
```

Declared `events` are recorded by a member (`POST .../events`, `authorKind: "user"`) or
`ctx.agents.recordEvent(sessionId, event)` from a function the member invoked (`authorKind:
"app"`). An event reaches the model in a later turn's history, in arrival order. Identify an
event by its `kind`, not by `authorKind` — either path can record the same kind. A repeated
`eventId` with the same payload records nothing further; a different payload is refused.

A member's client passes `startTurn: true` to have the event take the agent's next turn as
its input, run as that member, with no message sent (the client example below shows it).
The answer adds `turnId` (null while it waits) and `queued`: idle, the turn starts at once;
behind a running or paused turn, the event waits in the member's queue entry. `context`,
`timezone` and `locale` ride beside it as on a send, and are refused without it.

- `startTurn` from `ctx.agents.recordEvent`, or from a console admin naming another
  member with `userId`, is refused `AGENT_EVENT_INVALID` (`details.field: "startTurn"`).
- A turn-starting event spends the send's rate limits (30 a minute per session, 120 per user,
  shared with messages) as well as the event limits.

## Limits and history

`[prompt.agent]` lowers three limits, never raises them: `maxSteps` (model rounds per turn,
max 25), `waitLimitSeconds` (how long a paused call may wait, max 604800) and `maxRowBytes`
(JSON bytes of one conversation row, max 262144). A tool result or client answer that would
take its row past `maxRowBytes` is not written and the turn fails `AGENT_TURN_ROW_TOO_LARGE`
— keep tool output small and attach the bulk with `ctx.tool.attachArtifact`.

`[prompt.agent.history]` selects what the model sees of earlier turns; without it, the model
sees all of them. One key only — `config push` refuses a table with both:

```toml
[prompt.agent.history]
maxHistoryChars = 40000     # whole earlier turns drop, oldest first, until the rest fits
```

```toml
[prompt.agent.history]
function = "advisor-history"
```

The history function is a hook like `turnContext.function`, run as the turn's initiator
before every model call with input `{}`; after `assertTrigger(ctx, "history")` it reads
`ctx.trigger.variables`, `timezone`, `locale`, `round`, the candidate `ctx.trigger.messages`
and their `estimate`. Return `{ messages: [...] }`: each entry is `{ messageId }` for
a message you were given (sent in the order you list them) or `{ text }` for text of your
own, such as a summary of what you dropped. An empty list, an unknown `messageId` or any
other shape fails the turn `AGENT_TURN_HISTORY_INVALID`; a thrown error fails it
`AGENT_TURN_HISTORY_FAILED`. Whichever way it is selected, a history that still does not fit
the model's context fails the turn `AGENT_HISTORY_TOO_LARGE`.

## Create a session from a server function

```ts
// functions/start-advisor/index.ts
import { defineFunction, requireSignedIn } from "primitive-functions";

export default defineFunction({
  input: ["householdId"],
  authorize: requireSignedIn(),
  handler: async (input: { householdId: string }, ctx) => {
    await assertHouseholdMember(ctx.user!.userId, input.householdId); // your own authorization

    return await ctx.agents.createSession({
      agent: "advisor",
      scope: input.householdId,
      variables: { householdId: input.householdId },
    });
    // => { sessionId, timing }; ctx.user becomes the session's owner
  },
});
```

Drive everything from `sessionId`: open, send, upload and read all take it alone. The
session's conversation is a db3 with the same id, held by the session: its members read it,
and nothing writes, shares or deletes it except the session's own calls.

`timing` is the create's milliseconds: `totalMs`, `resolveMs`, `db3Ms`, `bindMs`, `rowsMs`
(overlapping steps each report their own). The view's `session` record carries the same as
`createTotalMs`, `createResolveMs`, `createDb3Ms`, `createBindMs`, `createRowsMs` shortly after
the create; `createTotalMs` stops at the rows written, so it is slightly under `totalMs`.

The owner is `userId`, else the invoking user. `createSession` works from any kind of run:
one with no caller (cron, a webhook) must pass `userId` (`FUNCTION_SUBJECT_REQUIRED`), and
naming another member needs a run with no caller, or a
function declaring `users:actAsAny`. A
tool, context or history function, and anything it starts, acts only for the turn's
initiator (`SUBJECT_USER_FORBIDDEN`). The function's `authorize` method is the entire
authorization for who may use the agent — nothing on the agent prompt itself gates it.
Variables are re-validated against `inputSchema`; a declared agent key and bad variables are
compile errors once a tree has pushed.

`ctx.agents.getSession(sessionId, { userId })`, `listSessions({ userId })`,
`recordEvent(sessionId, event, { userId })` and `deleteSession(sessionId, { userId })` follow
the same rule: they act as that member, with no admin arm, and never return a session's
`object`, `turnContexts` or `lastTurn`. `listSessions` only reads, so a member-invoked
function needs `users:readAny` for it rather than `users:actAsAny`.

`deleteSession` deletes as the owner, with the same outcome as the client's delete, and
answers `{ deleted: true, sessionId }`. It is the way to remove a member's
sessions from an account-deletion or reset function (list with `listSessions({ userId })`
and delete the items whose `role` is `"owner"`). A session whose stored conversation is already
gone can still be deleted. A participant or viewer is refused `AGENT_SESSION_OWNER_ONLY`, anyone
else `AGENT_SESSION_NOT_FOUND`. A `userId` passed as `null` or a non-string is refused
`SUBJECT_USER_INVALID`, never read as the invoking user. None of the five ever sends,
answers, cancels, marks a session read, renames or manages members — those are the
members', from a client.

## Use a session from a client

### Listing sessions and unread activity

`client.agents.sessions.list()` answers the signed-in user's sessions, newest first, without
opening any session. An item's `hasUnread` is true when the session has activity the user has
not marked read: an agent's answer, a turn paused for an answer, a turn's end, or another
member's message or event. The user's own messages, events and cancels never count, and a
session they have never marked is unread. Mark it read when the user opens it:

```typescript
  const page = await client.agents.sessions.list({ agent: "advisor" });
  for (const session of page.items) {
    const dot = session.hasUnread ? "•" : " ";
    console.log(dot, session.title ?? "Untitled", session.lastActivityAt);
  }

  // When the user opens a session, mark it read: the dot clears on every device.
  const first = page.items[0];
  if (!first) return;
  const view = await client.agents.sessions.open(first.sessionId);
  await view.markRead();
```

The mark is the user's own and is stored on the server, so the dot clears in `list()` and
`get()` on every device; `get()` answers the caller's own `hasUnread` and `lastReadAt`. The
owner, participants and viewers may mark a session read; a console admin who is not in
it is refused `AGENT_SESSION_MEMBER_ONLY`.

### Keeping a session list live

`client.agents.sessions.watch(options)` answers the first page of `list()` kept current from
the server's changes, with no polling and no session opened: activity turns the dot on and
moves the session up, a read on another device clears it, and title, `status` and members
update in place. Items are ordered by last activity, newest first; `loadMore()` reads the next
page, `onChange` fires on every change, and the list reads its loaded pages again after a
reconnect. Open the session the user is viewing with `markRead: "while-open"`: it is marked
read at open and again whenever activity arrives while it is open. The view's `info` follows
the same changes.

```typescript
  const list = await client.agents.sessions.watch({ agent: "advisor" });
  const render = () => {
    for (const session of list.items) {
      const dot = session.hasUnread ? "•" : " ";
      console.log(dot, session.title ?? "Untitled", session.status, session.lastActivityAt);
    }
  };
  render();
  const stopListening = list.onChange(render);

  // The session the user is looking at: marked read now, and again as new
  // activity arrives, so it is not unread on their other devices.
  const first = list.items[0];
  if (!first) return;
  const view = await client.agents.sessions.open(first.sessionId, { markRead: "while-open" });
  view.onChange(() => console.log(view.info.title, view.info.status));

  // later, when the screen goes away:
  await view.close();
  stopListening();
  list.close();
```

### Opening a session

`client.agents.sessions.open(sessionId)` runs `get`, loads the session's conversation onto the
device and returns a live view.

```typescript
  const view = await client.agents.sessions.open(sessionId);
  const unsubscribe = view.onChange(() => {
    for (const entry of view.messages) {
      if (entry.kind === "pending") continue; // not yet synced
      for (const part of entry.parts) {
        if (part.kind === "text") console.log(entry.message.authorKind, part.text);
      }
    }
  });

  // later, when the view is no longer shown:
  unsubscribe();
  await view.close();
```

The view is the session's own synced database, read from the device's copy. A member removed
while a view is open sees it empty — `gone` set, one more `onChange`, the copy evicted; a
removal that lands before the view is live rejects `open` with `DB3_ACCESS_REFUSED` and subscribes
nothing. Close the view; a fresh `open` after being re-added works as before.

```typescript
  try {
    const { timeZone, locale } = Intl.DateTimeFormat().resolvedOptions();
    await view.send(question, { timezone: timeZone, locale });
  } catch (error) {
    if (error instanceof JsBaoApiError) {
      console.error(error.code, error.message); // e.g. AGENT_SESSION_RATE_LIMITED
    }
  }
```

The message is a `pending` entry in `messages` until its row syncs; the row then replaces it in
the same change, before `send` returns if need be, so each message appears once.

A send's `timezone` and `locale` render as `turn.timezone` and `turn.locale` for its turn and
reach the context function's `ctx.trigger`. With no `turnContext.function`, the send also carries
`context`, validated against the schema (`AGENT_SESSION_CONTEXT_NOT_ALLOWED`,
`AGENT_SESSION_CONTEXT_INVALID`); a failed message keeps it for a retry.

Attach a file by uploading it with `view.attachments.upload`, then sending a message naming the
upload's `blobId`. The upload is retried in the background and survives the view's `close()`; a
send naming one still queued shows `waiting` on the message until it lands, and fails with the
upload's error if it never does. A message's files must be an image (png, jpeg, webp, gif) or a
PDF:

```typescript
  const file = await view.attachments.upload(receipt, {
    filename: "receipt.png",
    contentType: "image/png",
  });
  await view.send("Here's the receipt from today.", { files: [{ blobId: file.blobId }] });
```

Read any file of the session — including one another member sent — with
`view.attachments.read(blobId)`: a copy this client already holds (an upload it made, or an
earlier read) answers at once, else it downloads through the session and is kept for next time;
an id the session does not hold rejects `AGENT_SESSION_ATTACHMENT_NOT_FOUND`. Nothing in this
flow names a storage ID, a permission or a blob route.

A turn pauses on an approval or a client tool that takes an answer, surfacing every call of
one model response together. Find a pending call from the view's parts (`tool_call`, state
`approval-requested` or `input-available`), then:

```typescript
  await view.answer(callId, { approval: { approved } });
  if (approved) {
    await view.answer(callId, { output: { accepted: true } });
  }
```

A presentation needs no answer. `view.presentations` answers an agent message's presentations
(pass the generated `presentationNames`), each with `name`, `input`, `part` and `call(n)`,
which resolves a referenced number to that call's part in the view's window:

```typescript
  const renderAll = () => {
    for (const message of view.messages) {
      if (message.kind !== "synced") continue;
      const presented = view.presentations<AdvisorAgentPresentation>(message, {
        names: AdvisorAgent.presentationNames,
      });
      for (const { input, call } of presented) {
        // Each number in `show` names an earlier call of the turn: show its result.
        const cards = input.show.map((n) => call(n)?.output);
        render(cards, input.suggestions ?? []);
      }
    }
  };
  view.onChange(renderAll);
  // Opening loads the conversation without a change event: render it now.
  renderAll();
```

### Read a call's artifact

The view's `artifact` method answers a tool call's artifact (from `ctx.tool.attachArtifact`
or a client tool handler's `artifact`), the same value whether it was stored on the row or,
being large, as a blob stored with the session. Pass a `tool_call` part; a blob is
downloaded only by this call.

```typescript
  for (const entry of view.messages) {
    if (entry.kind === "pending") continue;
    for (const part of entry.parts) {
      if (part.kind === "tool_call" && part.toolName === "report" && part.state === "output-available") {
        // The same value whether it was stored on the row or, being large,
        // as a blob — which is downloaded only now.
        const report = await view.artifact(part);
        if (report !== undefined) render(report);
      }
    }
  }
```

- A call with no artifact answers `undefined`.
- A failed download throws the blob read's error; show a fallback rather than an empty result.
- Read the artifact through `view.artifact`, not the part's `artifact` field, which is empty
  when the artifact is stored as a blob.

### Handle client tools

`view.handleClientTools(handlers)` answers client tools for you. When the active turn is the
current user's (their message started it), each call of a named tool that waits for its
result runs the handler, and the handler's `output` (and optional `artifact`, read back with
`view.artifact`) answers the call. Calls already waiting when you register, or found again
when the conversation re-syncs after a reconnect, run too. It returns a function that removes the handlers; a run in flight
still answers.

```typescript
  const stop = view.handleClientTools<AdvisorAgentClientTools>(
    {
      pick: async ({ input }) => {
        const count = input.question.length > 20 ? 3 : 1; // your app's own logic
        return { output: { count } };
      },
    },
    {
      onError: (error) => console.warn(error.toolName, error.code ?? "offline", error.message),
    },
  );

  // Show progress: the calls a handler is running now.
  view.onChange(() => console.log("running", view.runningClientToolCalls));

  // later, when the view is no longer shown:
  stop();
  await view.close();
```

- The handler gets the decoded `input` and the call's `sessionId`, `turnId`, `callId`,
  `messageId`, `partId` and `toolName`. A thrown error answers the call with its message
  (`output-error`) and the turn goes on.
- Type handlers with the agent's generated client-tool types, as above; a handler whose input
  or output does not match its tool is a compile error.
- A call waiting for approval is left to your UI; once approved, its handler runs.
- `runningClientToolCalls` lists the calls a handler is running now; `onChange` fires as it
  changes. The answer itself shows on the call's part.
- `onError` hears an answer that did not land. With a `code` the server refused it (for
  example `AGENT_ANSWER_INVALID` for an output that fails the tool's `outputSchema`): the call
  is not run again while it waits, so answer it with `view.answer`. Without a `code` (offline,
  network) the call runs again on the next refresh or re-sync.

The handler's `signal` aborts when the view closes; no answer is sent after `close()`.



```typescript
  const recorded = await view.recordEvent({
    kind: "applied",
    refersTo: callId,
    data: { callId },
    startTurn: true,
  });
  // recorded.turnId names the turn it started; null while it waits (recorded.queued).
```

```typescript
  await view.cancel(); // the active turn, however it names itself
```

`view.cancel()` cancels the active turn, naming it; pass a turn id for a specific one (a stale
id is refused `AGENT_TURN_STALE`).

`view.uiMessages()` converts the window to AI SDK v7 `UIMessage`s (no `ai` runtime
dependency; it targets the structural types). Platform-only fields ride in `metadata` and
`metadata.parts[i]`; pending sends append as `metadata.pending`; an unmappable part throws.



A message sent while a turn runs queues; one from the owner or whoever `answeredBy` allows,
sent while the turn is paused, supersedes it instead (unanswered calls end `superseded`, the
model sees it).

### Read a turn's steps

Each view message's `steps` are its turn's timed rows, by `seq`: `kind`, `status` (`running`,
`completed`, `failed`), `startedAt`, and once ended `endedAt`, `durationMs`, `errorCode`.

| Kind | Times |
| --- | --- |
| `model_call` | One model round; `providerDurationMs`, token usage, `cost` |
| `tool_call` | One server tool run; `functionName`, `functionVersion`, `dispatchMs`, `authorizeMs`, `handlerMs` |
| `client_call` | One client tool call, from the call written to its answer arriving |
| `context_call` | The turn context function |
| `history_call` | The history function, per model round |

A `tool_call` step splits `durationMs`: `handlerMs` (the handler), `authorizeMs` (absent
without `authorize`), `dispatchMs` (platform time before the handler, less `authorize`); the
rest is placing the result. The step ends just before the write that records the result; that
write is the gap to the next step's `startedAt`. A call refused before its handler has no
`handlerMs`/`dispatchMs`; a task tool's step has `dispatchMs` for its start.

A `client_call` step's `callId` and `toolName` match the call's part; `resolvedByUserId` is the
member whose answer or cancel made it final. An approval-gated client tool has one step over
approval and result. A call that ends unanswered is `failed` with `AGENT_CALL_CANCELLED`,
`AGENT_CALL_SUPERSEDED`, `AGENT_CALL_EXPIRED` or the failed turn's code; a denial is
`AGENT_CALL_DENIED`, an error answer `AGENT_CLIENT_TOOL_FAILED`. A presentation call has no step.

## Test an agent

A test case on an agent runs one real model round from a history you write, then checks
what the model did. Only the model call happens: no tool runs and no session is created.
For `advisor`, declared above, with its `get_cashflow` tool and `plan` turn context:

```toml
# primitive/dev/prompts/advisor.tests/corrects-a-refused-input.toml
[test]
name = "corrects-a-refused-input"
inputVariables = '{"householdId": "h1"}'

[test.agent]
history = '''[
  {"role": "user", "text": "How much did we spend in August 2026?"},
  {"role": "assistant", "calls": [{"callId": "call_1", "name": "get_cashflow", "arguments": {"month": "08-2026"}}]},
  {"role": "tool", "callId": "call_1", "error": {"code": "INVALID_MONTH", "message": "month must be YYYY-MM"}}
]'''
context = '{"plan": "Cut dining out by 15%"}'
timezone = "Europe/Madrid"
locale = "es-ES"
expectedToolCall = '{"name": "get_cashflow", "arguments": {"month": "2026-08"}}'
```

```bash
primitive config push --only prompt/advisor
primitive prompts tests run-all advisor
```

| Key | Meaning |
| --- | --- |
| `history` | JSON text, oldest first: `user` (`text` and/or `files`), `assistant` (`text` and/or `calls`), `tool` (`callId` with `output` or `error`), `event` (`kind`, `refersTo`, `data`, `startTurn`). A turn starts at a `user` entry or an `event` with `"startTurn": true`; the last one is the current turn. |
| `context` | `turn.*` for the round, as a send carries it. |
| `timezone` | `turn.timezone`; `now` renders in it. |
| `locale` | `turn.locale`. |
| `expectedToolCall` | The round calls this tool; `arguments`, when given, is matched as a subset. |
| `expectedNoToolCall` | `true`: the round calls no tool. |

`inputVariables` are the session's variables (`input.*`), checked against
`[prompt.inputSchema]`. `expectedOutputPattern` and `expectedOutputContains` check the round's
text, and `evaluatorPromptKey` judges it with a chat prompt that reads `{{ input }}`,
`{{ output }}`, `{{ calls | json }}` and `{{ history | json }}`. Each run records a `Round completed` check
with the stop reason and the calls made, and a `Calls <tool>` or `No tool call` check for the
assertions.

To test the turn a `recordEvent` with `startTurn: true` starts, end the history on that event.
The case's `context`, `timezone` and `locale` are the turn's, and the assertions apply to it as
to a turn a message starts:

```json
{"role": "event", "kind": "applied", "refersTo": "call_1", "data": {"callId": "call_1"}, "startTurn": true}
```

To test how the agent treats an attached file, put the file in the folder named after the case,
here `advisor.tests/reads-a-bill/bill.pdf`, and name it on the `user` entry with the media type
the model is told:

```toml
# primitive/dev/prompts/advisor.tests/reads-a-bill.toml
[test]
name = "reads-a-bill"
inputVariables = '{"householdId": "h1"}'
expectedOutputContains = '["58.27"]'

[test.agent]
history = '''[
  {
    "role": "user",
    "text": "What is the total on this bill?",
    "files": [{"filename": "bill.pdf", "mediaType": "application/pdf"}]
  }
]'''
context = '{"plan": "Cut dining out by 15%"}'
```

The model, and an evaluator prompt, get the files of the current turn's `user` entry, and none
when an event starts the turn. A file on an earlier entry reaches the model as the text
`[file: <name> (<type>, <N> bytes)]`, as in a session. The files follow a send's rules:
`config push` refuses a type or size a member could not send, and a file the folder does not hold.

### Watch out when writing a test case

- Answer every call in the history exactly once, right after its assistant entry; write an
  unanswered call as an `error`.
- Put an event without `"startTurn": true` before the entry that starts the current turn: a live
  event reaches the model only in a later turn. After that entry, the case is refused.
- A declared `history.function` does not run in a test, so the history goes whole; a
  `maxHistoryChars` cap still applies.
- Assert a structured answer with `expectedToolCall`; `expectedJsonSubset` is refused on an
  agent's case.
- Removing a tool or event kind a stored case uses makes its runs fail the `Test case input`
  check with `AGENT_TEST_CASE_INVALID`; update the case.

## Inspecting sessions from the CLI

```bash
primitive agent-sessions list --user-id <user-id> [--agent <key>] [--scope <scope>]
primitive agent-sessions get <session-id>
primitive agent-sessions transcript <session-id> [--turn <turn-id>] [--json]
primitive agent-sessions steps <session-id> [--turn <turn-id>] [--json]
primitive agent-sessions artifacts <session-id> [--json]
primitive agent-sessions artifacts <session-id> <part-id>
primitive agent-sessions upload <session-id> <file-path> [--blob-id <id>]
primitive agent-sessions download <session-id> <blob-id> [--output <path>]
primitive agent-sessions delete <session-id>
```

Every command takes the session ID alone and answers as the signed-in user: a member reads
their own sessions, a console admin any. `transcript`, `steps` and `artifacts` are read by
every member of the session and by a console admin of the app, whether or not the admin is
in the session's roster. `list` marks the listed user's unread sessions
with `•` in its `UNREAD` column. `transcript` prints one page of messages (`--limit`,
`--cursor`) with every part; under `--json` each message carries a `parts` array and JSON
columns (`input`, `output`, `artifact`, `data`) are decoded. `artifacts <session-id>
<part-id>` prints one tool call's artifact, inline or blob-backed. `upload` (owner and
participants) prints the blob ID a message's `files` references; `download` reads any session
file. The pinned system prompt and turn contexts are never in the rows: only `get` shows them,
to a console admin. A client signed in as a console
admin reads the kept turn contexts from `get()`'s `turnContexts`; a member's `get()`
never carries them.

## Error codes

Every refusal and failure here carries a stable `code` under the standard error envelope
(see [Error Handling](AGENT_GUIDE_TO_PRIMITIVE_ERROR_HANDLING.md)). Codes worth branching on:

| Code | When |
| --- | --- |
| `FUNCTION_SUBJECT_REQUIRED` | A `ctx.agents` call from a run with no caller named no `userId`. |
| `SUBJECT_USER_FORBIDDEN` | The run may not name that member: an ordinary member invoked it and the function does not declare `users:actAsAny` (`users:readAny` for listing), or an agent drives it. |
| `AGENT_SESSION_VARIABLES_INVALID` | Session variables fail `inputSchema`. `details.errors` lists each path. |
| `AGENT_TOOL_ARGUMENTS_INVALID` | A model call's arguments failed the tool's input schema — the model sees this and may retry; it is not thrown at you. |
| `AGENT_SESSION_PARTICIPANT_ONLY` | A viewer tried to send, upload a file or record an event. |
| `AGENT_SESSION_ATTACHMENT_NOT_FOUND` | `view.attachments.read`'s blob isn't the session's: absent, or another session's or app's. |
| `AGENT_SESSION_MEMBER_ONLY` | A console admin who is not in the session tried to mark it read. |
| `AGENT_SESSION_RATE_LIMITED` | Past the send limit (a turn-starting event counts as a send). `details.retryAfter` names the wait in seconds. |
| `AGENT_SESSION_NOT_FOUND` | The caller is not a member (and not a console admin), or the id doesn't exist. |
| `AGENT_SESSION_CONTEXT_NOT_ALLOWED` | A send's `context` for an agent with no turn context, or one a `function` fills. |
| `AGENT_SESSION_CONTEXT_INVALID` | A send's `context` fails `turnContext.schema`, or a required one is missing. `details.errors` lists each path. |
| `AGENT_CALL_ANSWERED` | A second answer to a call that already has one. |
| `AGENT_TURN_STALE` | `cancel`/an answer named a `turnId` that is no longer active. |
| `AGENT_ARTIFACT_TOO_LARGE` | `ctx.tool.attachArtifact` over 4 MiB of JSON. |
| `AGENT_TURN_ROW_TOO_LARGE` | A tool result or client answer would make its row larger than `maxRowBytes`; the turn fails. |
| `AGENT_HISTORY_TOO_LARGE` | The selected history does not fit the model's context; add or tighten `[prompt.agent.history]`. |
| `AGENT_SESSION_DB3_MISSING` | The session's stored conversation (its db3) is gone; every operation but delete answers this. |
| `AGENT_TEST_CASE_INVALID` | A test case's `[test.agent]` block cannot be a round of this agent. `details.refusals` lists every problem. |
| `AGENT_PRESENTATION_REFERENCE_INVALID` | A presentation's `references` named a refused call, one of the same response, or a number the turn never gave; the model sees it and retries. |

## Gotchas

- A kind check (`ctx.trigger.kind === "tool"`) narrows `ctx.trigger`, not `ctx`, so
  `ctx.tool` stays possibly undefined and the push typecheck refuses reading it — call
  `assertTrigger(ctx, "tool")` instead. Always re-check `ctx.user`'s rights after it; never
  trust `ctx.tool.variables` as authorization.
- An agent has no `outputSchema`, no `userPromptTemplate`, and no single-shot run through
  `ctx.prompts.run`.
- `turnContext.function` and a send's client `context` are mutually exclusive — declaring a
  function refuses a client-supplied context by name.
- A client tool with `approval = true` has TWO answers, not one: approve, then the output.
- A presentation has none: don't answer it (an answer is refused `AGENT_CALL_ANSWERED`) and
  don't register a handler for it (the generated handler types refuse one); read it with
  `view.presentations`.
  A server tool with `approval = true` has one: approving it runs the tool.
- Every one of the initiator's open views (each tab or device) runs a waiting client tool
  with `handleClientTools`; the first answer wins and the others are dropped silently. Keep
  handlers free of side effects, or gate the work inside the handler when it must run once.
- `handleClientTools` runs only in the turn initiator's views, even under
  `answeredBy = "participants"`; another member answers through your own code and
  `view.answer`.
- Gemini refuses a free-form object (`{ type: "object", properties: {} }`) in a tool, event or
  turn-context schema, as it does in a chat prompt's `outputSchema`: name a property.
- `createSession`, `getSession`, `listSessions` and `recordEvent` act for `userId`, else the
  invoking user; a tool can create a session only for its initiator. Sending, answering,
  cancelling, marking read and member management are client-only.
- `watch` lists only the signed-in user's sessions and refuses a `userId`; an admin screen
  for another user's sessions uses `list({ userId })` and calls it again to update.
- Close every watched list and session view when its screen goes away; until then each keeps
  listening, and a `markRead: "while-open"` view keeps marking the session read.
- `ctx.tool.session` is typed only after `ctx.tool.source === "session"` narrows it — reading
  it unguarded is a compile error, and it is absent (not an empty object) for an MCP call.

## Related guides

- [Prompts](AGENT_GUIDE_TO_PRIMITIVE_PROMPTS.md)
- [Server Functions](AGENT_GUIDE_TO_PRIMITIVE_SERVER_FUNCTIONS.md)
