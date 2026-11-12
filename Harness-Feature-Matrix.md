# Harness Feature Matrix

A summary of the fork's evaluation of every selectable agent harness —
ten backends on the main branch, plus an eleventh on its feature
branch — assessed on one shared schema: identity and version pins,
provider and model reach, MCP posture, approval routing, sandbox and
credential posture, session behaviour, extensibility, authentication,
and Crew-side maturity.

Two columns run through the whole evaluation and are never merged:
**what the harness can do** in its vendor's own product, and **what Crew
wires today** through `agent.acp_backend`. They diverge often, and the
divergence is the useful part — most provider reach, for example, exists
in a harness's own configuration files long before it exists as a Crew
surface.

## The registry

| Backend | Harness | Notes |
| --- | --- | --- |
| `""` (stored as `kiro`) | Kiro CLI | Governance floor on a normal build |
| `kas` | KAS (Kiro Agent Service engine) | Default backend |
| `claude` | Claude Code | Only backend with a working own-account Bedrock route today |
| `codex` | Codex | Only per-call MCP tool denial in the registry |
| `opencode` | OpenCode | Widest harness catalogue; Meta route on its feature branch |
| `pi` | Pi | MCP mounted through a broker-only handoff, not the wire array |
| `goose` | goose | Its extension ecosystem is MCP servers throughout |
| `deepseek` | DeepSeek Harness | No credential file of its own; keys injected from the Crew vault |
| `copilot` | GitHub Copilot CLI | Pinned to one exact version; other versions refused |
| `strands` | Strands | Provider keys delivered as a one-time file from the Crew vault |
| `muse` | Muse | Feature branch only; the approval-routing reference implementation |

Native providers are not in this registry: the Meta Model API provider
(PR #32) is selected at `agent.provider`, not `agent.acp_backend`, and
the native Bedrock provider is tracked the same way.

## The five sharpest divides

**1. Approval enforcement.** Nine backends prove the effective approval
mode before the first prompt: Crew forwards its approval value and the
effective value is read back, through three different mechanisms
(session configuration, verified seeded settings, verified gate
extensions). Claude is the exception — its routing seeds a starting mode
that is declared rather than enforced, with no full read-back. The Kiro
family sits outside the comparison: its harnesses read the agent spec
and ask by construction. Practical consequence: the backend that is
otherwise the strongest in the registry is the one choice that does not
carry the approval guarantee.

**2. Credential carriage comes in three species.** Harnesses with their
own credential file spared under Crew's mask (Codex, OpenCode, Pi,
goose's file store, Copilot, Muse). Harnesses with no file of their own,
fed from Crew's vault (DeepSeek by per-spawn environment injection with
a scrub proof; Strands by a one-time owner-only file deleted on every
outcome). And the unenforced group (Kiro CLI, KAS, Claude) with no mask
at all — which is simultaneously why Claude has the only working
own-account Bedrock route and why it cannot receive the mask's
protection. "Which backend?" is partly "who holds the keys, and who can
prove they were not exposed to the model's own tools?"

**3. Provider reach is bimodal.** Four harnesses are single-service
(Kiro CLI, KAS, DeepSeek, Muse): the vendor's models on the vendor's
account, no bring-your-own route. The other six are bring-your-own
platforms whose vendor reach — Bedrock, Vertex, Azure, local models,
custom endpoints — mostly lives in the harness's own configuration
files, not in Crew surfaces. Crew wires three non-native reach stories
today: Claude with an AWS profile to Bedrock (proven live), Strands with
a Bedrock API key, and OpenCode to the Meta Model API (feature branch;
wiring proven to the authentication step). See [[Bedrock Options]] for
the Bedrock detail.

**4. Session semantics diverge at the protocol level.** One backend
cannot load a session at all and resumes without replaying history; its
mirror image implements load but not resume; one offers no compaction
of any kind over ACP; one backend's thread survives eviction and even
an adapter restart; one alone can fork at a message and start a new
conversation on a live process. Transport shape splits too: three
backends multiplex many sessions per process, the other eight spawn a
process per session. Long-lived, resumable work is a backend choice,
not a Crew feature.

**5. MCP projection has four shapes — and two silent-failure modes.**
Servers reach sessions natively (Kiro CLI), by external projection
(KAS), by broker-only handoff (Pi), by mirroring onto the wire array
(most adapted backends) or into a launch file (Copilot, Strands), or
not at all by default (Muse, whose MCP tools would run unsandboxed).
Per-tool denial reaches per-call granularity for exactly one backend's
control plane; elsewhere, narrowing a server costs the whole server,
except where denial is translated into settings rules. Against that,
two measured silent failures: one backend drops an unstartable MCP
server with nothing on the wire, and another drops one while the
session looks healthy. "Supports MCP" is the least informative sentence
in the evaluation; the mount path, the deny granularity, and the
failure visibility are the actual features.

A sixth divide, close behind: **usage visibility.** Six backends report
usage into Crew's per-turn record. Codex and Pi report none, DeepSeek
reports context occupancy only, and Strands sends none in project mode —
cost-accounted work cannot run blind on those four.

## Reading the full evaluation

The complete matrix — one scored table across all eleven backends, a
nine-part section per harness with the evidence for every cell, and an
explicit list of everything left unverified rather than smoothed over —
is maintained with the programme's design records and is published in
summary here so the divides above can be checked against the per-backend
detail in [[Provider-Architecture]] and the Bedrock routes in
[[Bedrock Options]].
