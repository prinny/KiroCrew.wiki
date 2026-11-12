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

**Status: in design; not yet available.** This section describes the
design and its credential posture so operators can prepare accounts and
profiles ahead of the build. The build is tracked in the native Bedrock
provider issue in the repository's issue tracker: [Issue #35](https://github.com/prinny/KiroCrew/issues/35). The approach is announced in [Discussion #38](https://github.com/prinny/KiroCrew/discussions/38).

### What it is

A third value on the provider axis, `agent.provider = "bedrock"`. The
gateway itself calls the Bedrock Converse API — streaming, with tool
calls executed through Crew's approval gate — and discovers the model
catalogue at runtime from `ListFoundationModels` and
`ListInferenceProfiles`. There is no harness process in the session, and
no hardcoded model list: the picker offers the bare model IDs,
system-defined inference-profile IDs, and application inference profile
ARNs the account can invoke in the configured Region.

### Credential posture

Because signing happens in the gateway process, this provider supports
the full AWS credential chain — the property no harness route can offer:

- named profiles in `~/.aws/credentials` / `~/.aws/config`, including
  `aws_session_token` for temporary credentials;
- the raw IAM triple, including the session token, in the gateway's own
  environment, or held as vault references in the provider's settings;
- `credential_process` helpers, executed by the gateway with no
  restriction on where the helper or its data lives;
- SSO profiles, assume-role profiles, web-identity and container
  credentials, through the standard chain;
- per-project profile binding through `aws.project_profiles`.

Configuration stores profile names and vault references only. At
startup the provider verifies the resolved identity and records the
account, principal, and credential source class. A dedicated,
least-privilege principal is recommended: `bedrock:InvokeModel`,
`bedrock:InvokeModelWithResponseStream`, `bedrock:GetInferenceProfile`,
`bedrock:ListInferenceProfiles`, and the read-only catalogue calls.

### Operator preparation

Nothing here depends on the build: a named profile with the permissions
above, created as for any AWS tool, is the profile this provider will
resolve. For temporary credentials, keep the token in the profile's
`aws_session_token` entry. For SSO, sign in on the host before starting
the session.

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
