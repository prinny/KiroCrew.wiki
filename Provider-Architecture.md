# Provider Architecture

What the Phase 1 reviews established about the provider and backend seams, from the upstream project's code at the reviewed revision. The findings are posted in full on Issues #1 and #2.

## The provider value is locked to the ACP transport

- The provider setting is schema-locked to the ACP transport: its configuration schema admits exactly one value, `acp`.
- Configuration validation rewrites other values: a hand-edited configuration naming any other provider does not fail — validation logs the violation and applies the default, reverting the value to `acp` at load. There is no hard failure on a bad provider value.
- The provider factory builds the ACP provider unconditionally. No factory branch constructs a different provider from the provider setting.
- A second provider identity exists in the code in dormant form, documented as inactive in this build, where the schema admits only the ACP value. Reviving it would require the schema, the factory, and the seam pattern to change together.

## The live seam is the backend registry

Harness choice lives in the backend setting, resolved through a registry rather than a fixed list:

- The baseline selectable set ships ten backends today, including a Claude Code ACP backend. What the build refuses is a separate non-ACP provider value — not the Claude backend.
- The backend field carries no fixed list of allowed values; a single resolution step is the selection gate. An unregistered, policy-denied, or unservable value does not error: it degrades to the governance fallback with one logged warning. Testing a new backend must therefore assert the resolved backend, not the configured string.
- New backends enter only through the registry's registration step, before the first configuration load, and each must declare its authentication and credential handling. Capabilities are opt-in per backend; a new backend inherits none by default.
- A deployment policy can narrow the selectable set at load, but the governance fallback is kept even if a policy denies it.

## The settings interface

- The settings interface exposes the backend choice: Settings → Agent Backend is the only place a user chooses anything on the provider axis, and its options are read from the live registry rather than held as a separate list in the interface.
- The provider row is read-only: it appears once, as a display row with a lock icon, and no settings screen or form writes it.
- A registered backend appears in the backend tab, the readiness rows, the capability card, and the per-agent pin lists automatically. Its readiness facts — selectable, installed, and how it signs in — are reported separately per backend.
- Provider keys in configuration are reference-only: a configuration write that introduces a plaintext key is refused, and keys are held in the secrets store and referenced by name.

## Decision (2026-11-12)

The question this page previously left open — backend route or native provider — is decided. Both routes are being built, as part of five Phase 2 items:

1. Muse as an ACP backend, through an adapter between the ACP transport and the Muse session protocol.
2. A native provider via the Meta Model API — adopted as the maintainer's decision, taking on the second provider value and the agent-loop ownership it entails.
3. The OpenCode backend pointed at the Meta Model API.
4. MCP support.
5. A survey of other modern methods for interacting with agents.

The decision is recorded in [[Decision-Log]] (ADR-001) and on Issue #4.
