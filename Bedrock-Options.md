# Bedrock Options

How a Crew session can reach Amazon Bedrock with the operator's own AWS
account — every route evaluated, what each one accepts, and what the
live testing showed. The operator guide for the routes available today
is [[Bedrock Integration]]. The harness capability detail behind the
per-backend rows is in [[Harness Feature Matrix]].

## Summary

| Route | Status | IAM access key + secret | Session token |
| --- | --- | --- | --- |
| Claude backend + named AWS profile | Works today; recommended for Claude models | Yes — in the profile in `~/.aws/credentials` | Yes — as `aws_session_token` in the profile entry |
| Codex backend + `credential_process` profile | Works today, narrowly | Only through an external helper outside the masked stores | Yes — when the helper returns one |
| Strands backend + Bedrock API key | Works today; not IAM | No | No |
| Pi backend + Bedrock API key | Works today; not IAM | No | No |
| OpenCode backend + `.aws/config` carve-out (PR #34) | Works with PR #34; reaches the wider catalogue | Only through a `credential_process` profile | Yes — when the helper returns one |
| goose backend | No IAM route | No | No |
| Native Bedrock provider | Implemented in [PR #40](https://github.com/prinny/KiroCrew/pull/40); tracked in [Issue #35](https://github.com/prinny/KiroCrew/issues/35) | Yes | Yes |

Two mechanisms decide every row. Understanding them explains the whole
table.

## The two mechanisms

**The spawn scrub.** Every harness session is spawned through one shared
launch path that removes each environment variable whose name starts
with a sensitive prefix. The prefixes include `AWS_SECRET` and
`AWS_SESSION`, so `AWS_SECRET_ACCESS_KEY` and `AWS_SESSION_TOKEN` are
removed from every harness child's environment, on every backend.
`AWS_ACCESS_KEY_ID` survives, but an access key ID alone cannot sign a
request. The same names are also refused in `agent.env` configuration:
a name with a `KEY`, `TOKEN`, `SECRET`, `PASSWORD`, or `CREDENTIAL`
segment is rejected at load and at write. **The raw IAM triple therefore
cannot be delivered to any harness.** This was confirmed in live testing
by planting both variables in the gateway environment: they appeared in
zero harness spawns.

**The credential mask.** Backends divide into two filesystem postures.
Unenforced backends (Claude; the Kiro family) receive no credential
mask, and at the default sandbox tier `~/.aws` stays readable so profile
files resolve. Enforced backends (Codex, OpenCode, Pi, goose, and
others) run with the credential stores masked and only their own
credential file spared. One carve-out exists in the shipped code — Codex
gets `~/.aws/config` re-exposed read-only — and PR #34 extends the same
carve-out to OpenCode. Everything else under `~/.aws`, including
`~/.aws/credentials` and the SSO cache, stays hidden from enforced
backends.

## The routes

### Claude backend + named profile — works today

Set `CLAUDE_CODE_USE_BEDROCK=1`, bind a named profile with
`aws.project_profiles` (or `AWS_PROFILE` in `agent.env` — both names are
non-credential and accepted), and keep the sandbox at its default tier.
The profile carries the credentials in the shared files, so the scrub is
never involved. Temporary credentials work in their standard form, with
the token as `aws_session_token` in the credentials file. SSO profiles
work at the default tier. The limit is the harness itself: this route
serves Claude models, through Bedrock inference-profile IDs.

### Codex backend + `credential_process` — works today, narrowly

Codex is enforced, but `~/.aws/config` is re-exposed for it. A profile
in that file whose credentials come from a `credential_process` helper
resolves — provided the helper, and everything it reads, lives outside
the masked stores. A session token is supported when the helper returns
one in its output. Static keys in `~/.aws/credentials` and SSO profiles
do not resolve, because those stores stay masked. This route serves
OpenAI models on Bedrock only.

### Strands and Pi — Bedrock API key only

Strands accepts an allowlist of environment names for Bedrock, delivered
as vault references. The list contains `AWS_BEARER_TOKEN_BEDROCK` and
the Region names — and nothing else. IAM credentials are excluded by
design, and there is no name a session token could travel under. Pi has
the mirror-image posture: its own login file is spared, so a Bedrock API
key stored through its login works, while profiles are masked and the
environment triple is scrubbed. Both routes function; neither is an IAM
route.

### OpenCode with the `.aws/config` carve-out — PR #34

OpenCode's `amazon-bedrock` provider resolves credentials through the
AWS default chain, and its own recommended setup is a named profile —
which the mask made unreachable. PR #34 adds the Codex carve-out for
OpenCode: `.aws/config` is re-exposed read-only for that backend, two
lines in one table. A `credential_process` profile in that file then
reaches the wider Bedrock catalogue — every Converse-served family, not
only one vendor's models. Setup and model pinning are in
[[Bedrock Integration]].

### goose — no IAM route

goose's Bedrock support is real in the harness, but Crew-side delivery
is closed on both channels: the profile files are masked with no
carve-out, the environment triple is scrubbed, and goose has no
vault-backed environment channel of its own. Unblocking it takes the
same carve-out PR #34 gives OpenCode, or a new vault channel; neither
exists today.

### Not a route: the Kiro backends

The Kiro CLI and KAS backends are Bedrock-backed services, but they sign
in with Kiro's own account and login. There is no setting that
substitutes the operator's AWS credentials, so they cannot serve "the
operator's Bedrock account, the operator's billing".

### The native provider

A provider that signs in the gateway process is outside both mechanisms
entirely: the scrub and the mask act on harness children, and a native
session has none. That is what makes the full credential chain —
profiles, `credential_process`, SSO, assume-role, and the raw IAM triple
including the session token — supportable by design rather than by
exception. The design, the catalogue discovery, and the scope are
tracked in [Issue #35](https://github.com/prinny/KiroCrew/issues/35); the approach is announced
in [Discussion #38](https://github.com/prinny/KiroCrew/discussions/38). The provider is implemented in
[PR #40](https://github.com/prinny/KiroCrew/pull/40); setup and operation are in [[Bedrock Integration]].

## Live proof

All results below are from local testing with synthetic prompts, through
Crew sessions signed with the operator's own IAM profile. Result tokens
are quoted exactly as returned.

**Claude profile route (no code change).** A direct Claude Code run in
Bedrock mode answered `DIRECT-BEDROCK-OK`. A Crew session on the Claude
backend answered `CREW-BEDROCK-OK`, served by the inference profile
`us.anthropic.claude-opus-5-5` in us-west-2, with real per-turn usage
recorded (15 output tokens on the proof turn). The environment capture
confirmed the scrub claim on the real spawn path: planted secret and
session-token variables appeared in zero of four harness spawns.

**OpenCode carve-out route (PR #34).** Before the change, a Crew
OpenCode session could not see `~/.aws/config` and its turn never
completed — no credential source existed in the child. With the
carve-out in place, the configuration file was readable in every spawn,
planted secret and session-token variables remained scrubbed, and two
live Crew turns completed: `CREW-OPENCODE-BEDROCK-OK` on
`amazon-bedrock/amazon.nova-pro-v1:0` (Amazon Nova Pro) and
`CREW-OPENCODE-DEEPSEEK-OK` on `amazon-bedrock/deepseek.v3.2` — two
different model families, one through an inference profile and one
on-demand. Suites covering the changed surface: 749 passed.

**Native provider (PR #40).** Live against a real AWS account in
us-west-2, with synthetic prompts: discovery returned 151 models for
the account, and turns completed under three credential postures — a
shared profile (Amazon Nova Pro), gateway environment credentials
(DeepSeek v3.2), and a `credential_process` profile (Claude Opus). A
tool call denied at the approval request executed nothing. One listed
Claude Sonnet inference profile answered `ResourceNotFoundException`
when invoked: listed in discovery, not invocable on the account — the
distinction the native provider section of [[Bedrock Integration]]
documents.

Two operating notes from the same testing. First, **pin the model**: an
unpinned OpenCode session starts on OpenCode's own default model, which
is not a Bedrock model. Second, OpenCode's model catalogue is the
practical ceiling of the route — a Bedrock ID its catalogue does not
list does not resolve until an explicit model entry is added in the
provider configuration.

**Catalogue size.** In us-west-2 the account's catalogue lists 123
foundation models across 18 providers. Of those, 94 text models across
17 providers are addressable through the Converse API — Anthropic,
OpenAI, Mistral, Meta, Qwen, Amazon Nova, Cohere, DeepSeek, NVIDIA,
Moonshot, Z.AI, MiniMax, Google, Writer, xAI, TwelveLabs, and Luma
families among them. The remaining 29 are embedding, image, and speech
models, which are separate APIs with no conversational surface; no
harness route addresses them.

## What Bedrock requires on the account side

- Bedrock enabled in the account, and the model available in the chosen
  Region.
- Model access: most models are enabled by default on first use with
  the right AWS Marketplace permissions; some need an account-level
  grant, and Anthropic models need a one-time use-case form per account
  before the first invocation.
- Current Claude models are invoked through inference profiles; a
  policy that restricts by profile must also allow the backing
  foundation model in each associated Region.
- Inference permissions: `bedrock:InvokeModel`,
  `bedrock:InvokeModelWithResponseStream` (the harnesses stream), plus
  `bedrock:GetInferenceProfile` and `bedrock:ListInferenceProfiles` for
  profile resolution and discovery.
- The Mantle endpoint is a separate permission family
  (`bedrock-mantle:*`); ordinary `bedrock:` grants do not cover it.
- Usage bills to the operator's AWS account, under Bedrock's quotas —
  never to an Anthropic or OpenAI subscription.
