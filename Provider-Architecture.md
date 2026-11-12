# Provider Architecture

What is known so far, from the upstream project's public documentation and code structure. This page will grow as the Phase 1 reviews complete.

## The provider seam

KiroCrew drives its language model through the Agent Client Protocol (ACP). The provider setting is fixed to that ACP path: there is one provider implementation, and the selectable choice behind it is the backend (harness) that the ACP session runs.

## Existing backends

Backends are selected in the user interface under developer settings, as a preview feature. Known backends include the Kiro CLI (the default), the Kiro agent harness relayed through the CLI, and ACP adapters for other harnesses such as Claude Code, Codex, OpenCode, Pi, and goose, plus a DeepSeek harness profile.

Each backend reports capabilities — model selection, reasoning controls, compaction, steering, tool (MCP) forwarding, and session resume support differ per backend, and the interface reports those differences per backend rather than assuming parity.

## Where a new backend plugs in

A backend registers a descriptor in the backend registry, appears in the selectable set once reviewed, and is checked by the project's diagnostic command before use. Credential handling belongs to the backend's own sign-in; the host application does not collect provider credentials centrally.

## Open architectural question

Whether Muse support should arrive as another backend behind this seam, or as a different kind of provider, is ADR-001 — currently open, decided by the research tracked in the issue tracker.