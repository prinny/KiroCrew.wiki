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
