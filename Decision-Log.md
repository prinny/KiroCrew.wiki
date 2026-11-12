# Decision Log

The index of decision records for this fork.

- Design decisions are discussed and recorded in the repository Discussions area, in the design decisions log thread.
- Architecture decisions are indexed on the [[ADR-Index]] page.
- Phase transitions and retrospectives are recorded in Discussions and summarised on [[Roadmap]].

| Date | Decision | Record |
| --- | --- | --- |
| 2026-11-12 | ADR-001: Muse support is added by both routes — Muse as an ACP backend and a native provider via the Meta Model API — with the OpenCode route, MCP support, and a methods survey completing the five Phase 2 items | Decided — see [[ADR-Index]] |
| 2026-11-12 | Review-evidence pipeline adopted: the review-gate status check is a required check on pull requests, verifying that a pull request carries its validation evidence (ADR-002) | Decided — PR #27; see [[ADR-Index]] |
| 2026-11-11 | Dependency-update evidence gate, with a recorded exception: dependency-update pull requests are the one exception to the authored-only rule and may be merged only after a documented review on the pull request finds them safe; a pull request that touches the website tree, or bumps a major version of a test-environment library, additionally requires a clean CI-mode install of the updated tree and a green run of the affected test scope, both evidenced in the review | Recorded on Issue #14; checklist summarised in [[Workflow]] |
