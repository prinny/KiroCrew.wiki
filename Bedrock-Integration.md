# Bedrock Integration

How to run Crew sessions on Amazon Bedrock with your own AWS account.
This guide covers the solutions that exist as documented, tested routes.
Each solution has its own section below, with its credential posture,
setup, and limits stated in the section itself. The evaluation behind
these routes — every option considered, including the ones that do not
work — is on [[Bedrock Options]].

**Read this first, whichever solution you choose.** Every harness
session is spawned with its environment scrubbed of credential-shaped
variables: `AWS_SECRET_ACCESS_KEY` and `AWS_SESSION_TOKEN` never reach
a harness process, and `agent.env` refuses credential-shaped names at
configuration time. Do not try to deliver AWS credentials to a harness
through the environment — each solution below carries credentials the
way its section describes, and no other way works.

## Solution 1 — Native Bedrock provider

**Status: implemented in [PR #40](https://github.com/prinny/KiroCrew/pull/40) — available once that change lands.** The build is tracked in [Issue #35](https://github.com/prinny/KiroCrew/issues/35); the approach is announced in [Discussion #38](https://github.com/prinny/KiroCrew/discussions/38).

### What it is

A third value on the provider axis, `agent.provider = "bedrock"`. The
gateway itself calls the Bedrock Converse API (Converse /
ConverseStream) — streaming, with tool calls executed through Crew's
approval gate — and discovers the model catalogue at runtime. There is
no harness process in the session, and no hardcoded model list. The
session model is the ordinary per-session model selection, resolved
through the discovered catalogue; there is no Bedrock-specific model
setting.

The provider uses Boto3 from the project's `bedrock` install extra,
imported lazily. An install without that extra runs every other
provider unaffected and refuses a Bedrock session at start, naming the
missing install.

### Select the provider and its settings

Set `agent.provider` to `"bedrock"` through the same settings flow as
the other providers; `"acp"` remains the default. Every setting below
is read only when the provider is `"bedrock"`:

| Setting | Default | Purpose |
| --- | --- | --- |
| `agent.bedrock_region` | empty | The AWS Region for the session. Empty defers to the credential chain (the bound profile's Region, then `AWS_REGION` / `AWS_DEFAULT_REGION`). No Region is hardcoded: a session that resolves no Region refuses to start and names the miss. |
| `agent.bedrock_profile` | empty | A named AWS profile for the gateway to resolve credentials through. Empty defers to the per-session project binding, then `AWS_PROFILE`, then the ambient chain. Stores a name only. |
| `agent.bedrock_expected_account_id` | empty | Optional account pin. When set, the session refuses to start unless the STS-verified account matches it. |
| `agent.bedrock_access_key_id_ref`, `agent.bedrock_secret_access_key_ref`, `agent.bedrock_session_token_ref` | empty | Optional explicit credential triple, each a `secret://` vault reference and nothing else — plaintext in these fields is refused at configuration write. The triple applies only when no profile is selected (see the precedence below). |
| `agent.bedrock_guardrail_id`, `agent.bedrock_guardrail_version` | empty | Optional Bedrock guardrail applied to every Converse call. Both empty means no guardrail is sent. A configured guardrail evaluates model input and output; it does not evaluate tool results, tool definitions, or tool-call arguments. |
| `agent.bedrock_max_tool_steps` | `50` | Hard cap on Converse round-trips inside one turn. A turn that reaches the cap ends as a visible failure rather than looping. |
| `agent.bedrock_monthly_budget_usd` | `0` (off) | When set, new sessions are refused once the provider's monthly spend ledger reaches the cap. |

### Credential chain and per-session profile binding

Signing happens in the gateway process, so the provider resolves the
full AWS SDK credential chain and adds no credential source of its own.
Profile selection, highest precedence first:

1. **Per-session project binding** — `aws.project_profiles` maps a
   project directory to a profile name; a session created for a mapped
   directory is bound to that profile. This is the isolation unit:
   different projects can sign with different profiles and different
   accounts through the same gateway.
2. **`agent.bedrock_profile`**, when no project binding applies.
3. **The vault-reference triple**, only when no profile is selected by
   either surface above. A profile binding always outranks it.
4. **The ambient chain** — `AWS_PROFILE` in the gateway environment,
   then the SDK default chain (profile `default`).

With a profile selected, the SDK resolves everything that profile
carries. Without one, the full default chain applies:

- named profiles in `~/.aws/credentials` and `~/.aws/config`, including
  `aws_session_token` for temporary credentials;
- the raw IAM triple (`AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` /
  `AWS_SESSION_TOKEN`) in the gateway's own environment — the one route
  in this project where that form works by construction, because the
  gateway environment is not a harness child's environment;
- `credential_process` helpers, executed by the gateway with no
  restriction on where the helper or anything it reads lives;
- IAM Identity Center (SSO) profiles, assume-role profiles,
  web-identity credentials, and container or instance credentials,
  through the standard chain.

Two operator rules follow from that posture:

- **Interactive sign-in happens outside Crew.** For SSO profiles, run
  the sign-in on the host before starting the session; the provider
  does not drive it. Credentials that expire mid-session surface as a
  classified error naming the profile and the remedy.
- **A Bedrock bearer token is not a credential source for this
  provider.** If `AWS_BEARER_TOKEN_BEDROCK` is present in the gateway
  environment, the session refuses to start rather than silently
  signing with a different identity than the one the chain verified.

At start, the provider verifies the resolved identity with STS and
records the account, the principal, and the credential source class
(named profile, project binding, vault triple, or ambient chain), so
an ambient identity is never used silently. The doctor check prints
the same identity for the configured profile without starting a
session. Configuration stores profile names and vault references only
— never credential values. Tool subprocesses receive no exemption:
they continue to run under the existing scrub and sandbox, so the
gateway's credentials never reach a shell the model can drive.

A dedicated, least-privilege principal is recommended, scoped to the
Bedrock inference actions, `bedrock:GetInferenceProfile`,
`bedrock:ListInferenceProfiles`, and the read-only catalogue calls.
Note the posture this implies: the gateway process holds a live AWS
identity for these sessions, so the identity's own permissions are the
boundary — short-lived credentials (SSO or assume-role profiles) keep
that boundary narrow by construction.

### Model discovery behaviour

At session start the provider joins `ListFoundationModels` (text
models) with `ListInferenceProfiles` in the configured Region and
caches the snapshot per account and Region. The picker offers:

- on-demand models under their bare model IDs;
- models served through profiles under each active system-defined
  inference-profile ID, offered exactly as the API returns it — the ID
  carries its own routing scope and is never rewritten;
- application inference profiles under their ARNs, labelled with the
  account's own name for the profile.

Provisioned-throughput-only models are discovered but never offered.
Text models the Converse API does not serve are listed with an
annotation and are not served in this version. Capability data the
discovery APIs do not carry (Converse support, tool use, context
window) comes from a maintained overlay that annotates discovered IDs
and never introduces one: a model the overlay does not know is offered
with tool use off and its context window reported as unknown. With the
model set to `"auto"`, the session resolves to the first
availability-flagged row in discovery order, and fails closed with a
notice when no row is flagged.

**Listed is not the same as invocable.** Discovery lists what the
account's catalogue contains; whether a given model or profile can
actually be invoked also depends on the account's model access and
entitlements, which discovery does not decide. The catalogue therefore
annotates availability but never filters on it, and an invoke-time
failure is surfaced as-is, classified — the provider never substitutes
a different model silently. This is an observed account state, not a
theoretical one: in live verification the account's catalogue returned
151 models, and one listed Claude Sonnet inference profile answered
`ResourceNotFoundException` when invoked, while a different, invocable
Claude profile completed its turn.

### Verified behaviour

Live against a real AWS account in us-west-2, with synthetic prompts:

- A session bound to a shared profile completed a turn on Amazon Nova
  Pro (151 models discovered; usage and estimated cost recorded).
- A session resolving gateway environment credentials completed a turn
  on DeepSeek v3.2.
- A session resolving a `credential_process` profile completed a turn
  on Claude Opus.
- A tool call denied at the approval request executed nothing, and the
  denial was visible to the model on its next call.

Per-turn token usage is recorded for every completed turn, with a cost
estimate where a rated price exists and tokens-only where it does not;
totals that include an unrated turn are labelled partial. The AWS
account's own billing remains the authoritative total.

### Limits

- Conversational models only: the Converse surface. Embedding, image,
  and speech models are separate APIs with no chat surface, and
  InvokeModel-only text models are annotated in the catalogue but not
  served in this version.
- The Bedrock Mantle compatibility endpoint is a separate permission
  family and is out of scope for this provider.
- Commercial AWS partitions only in this version.

## Solution 2 — OpenCode `.aws/config` carve-out (PR #34)

**Status: implemented in PR #34.** Until that change lands, the Claude
profile route below is the supported harness route.

### What it is

OpenCode's `amazon-bedrock` provider resolves credentials through the
AWS default chain — but Crew's credential mask hid the whole `~/.aws`
directory from OpenCode sessions, so no profile could ever resolve.
PR #34 re-exposes `.aws/config` read-only for the OpenCode backend: the
same posture Codex already had, extended to OpenCode in two lines.
`~/.aws/credentials` and the SSO cache remain masked.

### Setup

1. Define a profile in `~/.aws/config` (a real file, not a symlink)
   whose credentials come from a `credential_process` that reads
   nothing under the masked stores:

   ```ini
   [profile crew-bedrock]
   region = us-west-2
   credential_process = /path/to/your/credential/helper
   ```

   The helper prints the standard process-credentials JSON
   (`AccessKeyId`, `SecretAccessKey`, optional `SessionToken`,
   optional `Expiration`). A session token is supported in exactly
   this form — returned by the helper — and in no other.
2. Bind the profile to the session, by project or by agent setting:

   ```bash
   kirocrew config set agent.env '{"AWS_PROFILE": "crew-bedrock", "AWS_REGION": "us-west-2"}'
   ```

   (`aws.project_profiles` binding works the same way.)
3. Select the OpenCode backend, and name the model in OpenCode's own
   provider configuration as `amazon-bedrock/<model-id>` — for example
   `amazon-bedrock/amazon.nova-pro-v1:0`. **Pin the model**: with no
   model named, the session starts on OpenCode's own default, which is
   not a Bedrock model.

Keep static keys in `~/.aws/credentials`, never in `~/.aws/config`: the
carve-out makes the configuration file readable in the session, which
is exactly why credentials do not belong in it.

### Limits

- The addressable catalogue is the Converse catalogue as OpenCode's
  model list knows it. A Bedrock ID missing from that list does not
  resolve until an explicit model entry is added in the provider
  configuration.
- Conversational models only: embedding, image, and speech models are
  separate APIs with no chat surface.
- Static-key profiles and SSO profiles do not resolve on this route —
  their stores stay masked. Use a `credential_process` profile.

### Verified behaviour

Through Crew sessions with this change: a turn on
`amazon-bedrock/amazon.nova-pro-v1:0` answered `CREW-OPENCODE-BEDROCK-OK`
and a turn on `amazon-bedrock/deepseek.v3.2` answered
`CREW-OPENCODE-DEEPSEEK-OK`, both signed through the operator's own IAM
profile. In the same testing, `~/.aws/config` was readable in every
spawn, `~/.aws/credentials` stayed unreadable, and planted
`AWS_SECRET_ACCESS_KEY` / `AWS_SESSION_TOKEN` environment values
remained scrubbed from every spawn.

## Solution 3 — Local router (LiteLLM loopback, OpenAI-compatible)

**Status: documented and verified live.** The approach is announced in [Discussion #43](https://github.com/prinny/KiroCrew/discussions/43); the work is tracked in [Issue #37](https://github.com/prinny/KiroCrew/issues/37). No Crew code changes are involved.

### What it is

A small local server — this guide uses LiteLLM, and any
OpenAI-compatible gateway works — listens on the loopback interface
only and sits between a Crew harness and the provider:

```text
Crew session ──(OpenAI-compatible HTTP, local key)──▶ local router ──(provider's real auth)──▶ provider
```

The router speaks the OpenAI shape on the client side and the
provider's native API on the upstream side. For Bedrock, that means it
signs and forwards to the Bedrock APIs with the operator's own AWS
credentials. The same pattern fronts any provider the router supports:
swap the router's model entries and its credential source, and nothing
on the Crew side changes except model names.

### Setup — the router

Install the router in its own virtual environment, separate from the
Crew tree:

```bash
python3 -m venv .venv
.venv/bin/pip install "litellm[proxy]"
```

Its configuration is the whole model surface. One entry per model:
`model_name` is the name clients use, and `litellm_params.model` is the
provider's own identifier, prefixed with the provider route:

```yaml
model_list:
  - model_name: nova-pro
    litellm_params:
      model: bedrock/us.amazon.nova-pro-v1:0
      aws_region_name: us-west-2
  - model_name: deepseek-v3-2
    litellm_params:
      model: bedrock/deepseek.v3.2
      aws_region_name: us-west-2

litellm_settings:
  drop_params: true

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
```

Start the router from a shell where its credentials and its own local
key resolve, bound to loopback only:

```bash
export AWS_PROFILE=default
export AWS_REGION=us-west-2
export LITELLM_MASTER_KEY="<router local key>"
exec .venv/bin/litellm --config config.yaml --host 127.0.0.1 --port 4000
```

Smoke-test the router directly — its model list and one chat call must
answer — before involving Crew. Start order in operation is router
first, then the Crew gateway; adding a model is one entry in the
router configuration and one entry in the client provider
configuration below, followed by a router restart.

### Credential posture

- **Credentials are resolved router-side only.** The router process
  resolves the provider's credential chain from the provider's own
  store — for AWS, the profile files, an SSO cache, a
  `credential_process` helper, or the environment supplied to the
  router process itself. Long-lived keys, temporary credentials with a
  session token, and SSO profiles all work in their usual forms.
- **No credential values in any configuration file.** Files hold names
  and references only: a profile name, an `os.environ/…` reference.
  Values live in the provider's own store and in the router process.
- **Loopback binding is part of the posture.** The router holds real
  provider credentials; it binds `127.0.0.1` only and must never be
  reachable off the host.
- **The local key is the router's own invention.** Clients present it
  to talk to the localhost process; it unlocks nothing else. Rotating
  a provider credential means rotating it in the provider's own store
  and restarting the router; rotating the local key means updating the
  client configuration to match.

### Crew-side wiring

The proven wiring uses the OpenCode backend with a custom provider.
Register the provider in the **global OpenCode configuration file**
(`~/.config/opencode/opencode.json`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "router": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Local Router (LiteLLM)",
      "options": { "baseURL": "http://127.0.0.1:4000/v1", "apiKey": "<router local key>" },
      "models": {
        "nova-pro": { "name": "Bedrock Nova Pro via router", "limit": { "context": 300000, "output": 4096 } },
        "deepseek-v3-2": { "name": "Bedrock DeepSeek V3.2 via router", "limit": { "context": 164000, "output": 4096 } }
      }
    }
  }
}
```

Two details in that file are load-bearing:

- **Use the global configuration file for the provider definition.**
  Under Crew's ACP mode, the ACP child loads that file and registers
  the provider. Defining the same provider through
  `OPENCODE_CONFIG_CONTENT` does not register it for an ACP session:
  the model is not found, and the session falls back to the backend's
  default model.
- **Set `limit` per model to the model's real sizes.** The harness
  otherwise asks for a catalogue default maximum that can exceed a
  model's output limit, and the upstream provider rejects the call.

Then select the backend and run with the model pinned:

```bash
kirocrew config set agent.acp_backend opencode
kirocrew config set agent.env '{}'
kirocrew gateway
kirocrew chat --model router/nova-pro -m "your prompt"
```

No AWS names are needed in Crew configuration at all. **Pin the
model** (`--model`, or the configured default): an unpinned session
takes the harness's own hosted default model, which is a different
service — the session does not error, it simply does not use the
router.

### Verified behaviour

Through a Crew session with this wiring: a session completed through
the router to Amazon Nova Pro on Bedrock, while the spawned harness
child held no AWS variables at all — `AWS_ACCESS_KEY_ID`,
`AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, and `AWS_PROFILE` were
all absent from its environment, and the credentials file was masked
from it. The session completed because signing happens in the router
process, not in the child.

### Limits

- **An extra moving part.** A separate process to install, start, and
  restart, on the path of every model call. When it is down, sessions
  fail at call time; an upstream error can surface through it in a form
  that looks like a model failure.
- **The agent loop still belongs to the harness.** The router moves
  inference, not agency: tool calling, approvals, and session handling
  remain whatever the harness does with an OpenAI-shaped stream, and a
  harness fallback can mask the router entirely.
- **Translation loss through the OpenAI shape.** Requests and
  responses are translated twice. Provider capabilities with no
  OpenAI-shape equivalent — Bedrock guardrail configuration and
  traces, provider reasoning controls, cache placement, per-provider
  refusal signals — are dropped or approximated. What survives is the
  common denominator: messages, tool calls, and usage counts.
- **Cost and usage mapping is approximate.** The router reports usage
  and cost from its own price table, translated from the provider's
  token counts. Inference-profile pricing and provider-side discounts
  do not survive the mapping; AWS billing remains the only true bill.
- **Model metadata is operator-declared.** Context windows and output
  limits in the client configuration are taken on trust, with no live
  discovery feeding the picker, unlike a native provider's catalogue
  calls.
- **A process boundary, on one host.** Anything that can read the
  router process or the provider's credential files has the
  credentials. Loopback binding and a local-only router key are the
  whole defence — a single-operator, single-host pattern, not a
  multi-tenant gateway design.

## Solution 4 — Custom backend registration, with the Bedrock ACP adapter (PR #44)

**Status: implemented in [PR #44](https://github.com/prinny/KiroCrew/pull/44) — available once that change lands.** The build is tracked in [Issue #36](https://github.com/prinny/KiroCrew/issues/36); the approach is announced in [Discussion #45](https://github.com/prinny/KiroCrew/discussions/45).

### What it is

A generic mechanism, not a Bedrock feature: an external ACP agent
becomes a selectable backend through one configuration declaration,
with no per-backend code in the fork. A dynamic registry parses and
validates each declaration at config load; one generic implementation
then answers for the registered id at the existing seams —
selectability, routing and permission answers, a generic spawn
adapter, synthesised host-auth declarations, a generic install probe
(the declared command is probed, and the declared hint is the remedy
shown when it is missing), the backend card, declared capabilities,
and the session MCP projection. Registration fails closed: a
malformed entry is refused with a message naming the backend id and
the offending key (never a value), valid sibling entries still
register, and an id removed from configuration stops being a backend
on the next load. A registered backend's session persists under its
own id.

The backend card reads the declaration: lines the declaration answers
are reported from it, and every other line is reported as not measured
rather than as a measured absence. Undeclared capabilities default to
the safe answer — not supported.

The Bedrock ACP adapter is the mechanism's first consumer, and its
entire footprint in the fork is the one configuration entry below.
There is no Bedrock-specific core code.

### Register a backend: the `agent.custom_backends` shape

Declare each backend under `agent.custom_backends`, an object mapping
a backend id to its declaration, then select the id with
`agent.acp_backend` exactly like a built-in (the member and per-agent
backend settings take it too). The worked example is the Bedrock
registration:

```json
{
  "agent": {
    "custom_backends": {
      "bedrock": {
        "label": "Bedrock (ACP adapter)",
        "command": "kirocrew-bedrock-acp",
        "args": ["--region", "us-west-2"],
        "install_hint": "pip install kirocrew-bedrock-acp",
        "env": { "AWS_PROFILE": "default" },
        "permission": {
          "kind": "session_config",
          "option_id": "approval_mode",
          "value": "promptUnmatched"
        },
        "mcp": "array",
        "credentials": { "posture": "adapter_chain", "reads": ["~/.aws"] },
        "capabilities": { "model_option_id": "model", "report_usage": true }
      }
    }
  }
}
```

| Key | Meaning |
| --- | --- |
| `command` | The program to spawn: a bare name searched on `PATH`, or a path. Required. There is no shell. |
| `args` | Arguments passed verbatim. |
| `label` | The name the panel and session records show. Defaults to the id. |
| `install_hint` | The command or text shown when `command` is not found. |
| `protocol_version` | The ACP protocol version to open the handshake with. Default `1`. |
| `env` | Environment bindings for the adapter process only — under the environment rules below. |
| `permission.kind` | How the backend's asking is established. `session_config`: Crew sets the named ACP config option (`option_id`, `value`) at session start and verifies the adapter advertises it. `seeded`: the `seed_env` bindings are written into the child's environment at spawn; with a `verify` block (`source: "config_option"`, `id`, `value`) Crew also reads the named option back off the session response and refuses the session when it does not carry the required value. `asks`: neither — the adapter's own asking is trusted, as declared. `session_config` and verified `seeded` sessions run under the sandbox credential mask, like every enforced backend; the other postures do not. |
| `mcp` | `array` (default): the session's MCP servers are delivered on the `session/new` `mcpServers` array through the shared projection, with a server the registration narrows per tool withheld whole. `withheld`: no MCP servers are delivered. |
| `credentials.posture` | `masked` (default): the sandbox mask hides the credential stores; `credentials.leaves` names this backend's own credential files (home-relative), which are fenced from the agent and spared for its own child, and `credentials.exposed_leaves` names masked files re-exposed read-only — a leaf that sits under nothing the mask hides is dropped, never honoured. `adapter_chain`: no mask; the adapter resolves its own provider's credential chain from the host, and `credentials.reads` declares what it reads, for the backend card and the audit trail — the declaration grants nothing. |
| `credentials.sign_in_hint` | The sign-in remedy the panel shows for this backend. |
| `capabilities.model_option_id` | The ACP config option that carries the model choice, when the adapter has one; model switching then goes through `session/set_config_option`. Empty means no model surface. |
| `capabilities.effort_option_id` | The config option that carries effort, when the adapter has one. |
| `capabilities.report_usage` | Whether the adapter returns per-prompt usage. |

### The environment rules

The `env` bindings are the security core of the surface, and they are
refusals, not conventions:

- A name the spawn scrub removes is refused outright — a binding the
  scrub would silently eat is never accepted.
- A credential-shaped name (`..._KEY`, `..._TOKEN`, `..._SECRET`,
  ...) is accepted only as a `secret://` vault reference, never as
  plaintext. A reference is resolved from the vault at spawn; one the
  vault cannot answer fails the spawn closed, naming the variable.
- Crew-owned names are refused in every form.
- The AWS credential names are refused in every form: no AWS
  credential can be bound through Crew's configuration at all.
  Registration is configuration only — it never carries a provider
  credential.

### The Bedrock adapter package

`packages/kirocrew-bedrock-acp` in this repository is a standalone
package (its sole dependency is Boto3) implementing ACP v1 over stdio:
`initialize`, `session/new` with a model config option built from the
account catalogue, `session/set_config_option`, `session/prompt` as a
ConverseStream loop (streamed text, tool calls surfaced as ACP
`tool_call` updates, `session/request_permission` before any MCP tool
runs, usage on the result), and `session/cancel`. Install it
(`pip install kirocrew-bedrock-acp`, or from the package directory);
its console entry point is `kirocrew-bedrock-acp`, which is the
`command` the registration above declares. See the package's README
for its flags (`--profile`, `--region`, `--model`, `--models`).

**Credential posture.** Signing happens in the adapter process, so
the adapter resolves the full AWS SDK credential chain itself:
named profiles, `credential_process` helpers, static keys, and
session tokens all work the way Boto3 resolves them, selected by the
ordinary SDK environment the operator sets outside Crew — the
registration's `AWS_PROFILE` binding above selects the profile, and
that name is all Crew's configuration ever holds. Per the environment
rules, no credential value can arrive through Crew instead.

**Listed is not the same as invocable,** on this route exactly as on
the native provider: the catalogue is `ListFoundationModels` joined
with `ListInferenceProfiles` — bare ids offered only where the model
supports on-demand inference, ACTIVE profile ids offered verbatim —
and whether a listed model or profile can actually be invoked also
depends on the account's model access and entitlements, which
discovery does not decide. An invoke-time failure is surfaced as-is;
the adapter never substitutes a different model silently.

### Verified behaviour

- 730 tests pass on the affected selection (baseline 455 before the
  change), covering the id grammar and collision rules, every
  environment refusal, and each seam's answer from a declaration.
- The test suite registers a second, unrelated ACP agent through the
  same configuration surface, in the same call as the Bedrock entry —
  a different permission kind (`seeded`, with verification), a
  different credential posture (`masked`, with its own leaf), and MCP
  withheld — and every seam answers each id from its own declaration.
- Live against a real AWS account in us-west-2: the adapter's
  catalogue listed 151 models; a Crew session selecting the
  registered `bedrock` backend completed a turn on Amazon Nova Pro;
  and a DeepSeek v3.2 turn completed through the adapter.

### Limits

- **Registration expresses facts, not behaviour.** A command, env
  bindings, an option name, credential leaves. An agent whose
  differences are behaviour — a gate extension injected into its
  process, a bespoke read-back, launch files written per session —
  still takes a code harness.
- **Declared postures include unenforced ones, labelled as such.** A
  `seeded` registration without a verify block, and an `asks`
  registration, rely on the agent's own asking; the backend card and
  the record say so rather than presenting them as enforced.
- **The adapter is a separate package to install.** The install probe
  names the remedy when its command is missing, but Crew does not
  install it.
- **Conversational models only,** as on the other Bedrock routes: the
  Converse surface. Embedding, image, and speech models are separate
  APIs with no chat surface.

## Choosing a solution

The three programme solutions integrate Bedrock at three different
depths. They are alternatives, not layers: pick by the shape of the
job.

|  | Solution 1 — Native Bedrock provider (PR #40) | Solution 4 — Custom backend registration with the Bedrock adapter (PR #44) | Solution 3 — Local router (Discussion #43) |
| --- | --- | --- | --- |
| **Integration depth** | Deepest: a third value on the provider axis. The gateway itself calls the Converse API; there is no harness process in the session. | Harness depth: a real ACP agent in the session, registered by configuration. Crew's session, approval, and record machinery applies as for any backend. | Shallowest in Crew: no Crew code changes at all. A local OpenAI-compatible endpoint the harness is pointed at. |
| **Credential posture** | The gateway resolves the full AWS chain and verifies the identity with STS at session start; the gateway process holds a live AWS identity. | The adapter resolves the full AWS chain inside its own process, under the declared `adapter_chain` posture; Crew's configuration holds names only, and its environment rules refuse AWS credential names outright. | The router process resolves the chain; the harness child holds only the router's own local key. |
| **Translation cost** | None: native Converse / ConverseStream, with guardrails, usage, and cost recorded per turn. | None on the provider side: the adapter speaks Converse natively, its catalogue is discovered live, and usage is reported on the result. | Real: requests and responses are translated through the OpenAI shape twice. Provider capabilities with no OpenAI-shape equivalent are dropped or approximated, cost mapping is approximate, and model metadata is operator-declared. |
| **Maintenance** | Crew carries the provider: catalogue overlay, credential-chain behaviour, and Converse changes are the fork's to maintain. | Crew carries one generic mechanism for every registered agent; the adapter package carries Bedrock. Registering the next agent is configuration. | The operator carries the router: a separate process to install, start, and restart, on the path of every model call. |

**Use the native provider** when Bedrock is a primary route and the
gateway-side posture is acceptable: the deepest integration, live
catalogue discovery, per-turn cost records, and no extra process to
run. **Use registration with the adapter** when the session should
stay a harness session — or when the agent being registered is not
Bedrock at all: the same surface registers any ACP agent, which no
other solution here does. **Use the router** when several local tools
should share one endpoint and one credential source, when the front
is any OpenAI-compatible client rather than Crew specifically, or
when no Crew change of any kind is available to you.

Two further routes remain documented above as additional options: the
OpenCode `.aws/config` carve-out (Solution 2), when the session is an
OpenCode session and a `credential_process` profile fits; and the
Claude profile route (below), when the models wanted are Claude
models and the Claude backend is already the session's harness.

## Also available today — the Claude profile route

For Claude models specifically, the Claude backend reaches Bedrock with
no code change: a named profile in `~/.aws/credentials` (session token
included, as `aws_session_token`), `CLAUDE_CODE_USE_BEDROCK=1` in
`agent.env` beside `AWS_PROFILE` and `AWS_REGION`, and the sandbox left
at its default tier, which keeps `~/.aws` readable. Verified end to
end: a Crew session answered `CREW-BEDROCK-OK`, served by
`us.anthropic.claude-opus-5-5` in us-west-2. Do not select the `strict`
or `cc` sandbox tiers for this route — both hide the profile files the
route depends on. The full comparison of this route against every other
option is on [[Bedrock Options]].
