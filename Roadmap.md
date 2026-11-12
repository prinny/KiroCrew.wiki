# Roadmap

The work runs in five phases. Each phase is a milestone in the issue tracker, and a phase is complete only when the maintainers approve its transition at a gate review, with a retrospective published.

## Phase 1 — Review and Research
Complete review of the provider and authentication gates (internal and user interface), a full inventory of hardcoded models, evidence notes on how existing harnesses behave in real installations, and a read-only capacity assessment for the development environment.

## Phase 2 — Design and Peer Review
The provider design decision (recorded as ADR-001), the peer review process and evidence standard, the testing strategy, the ADR practice, and the governance policy, all written and reviewed.

## Phase 3 — Implementation
The Muse provider, built on the route ADR-001 selects, and configurable models everywhere the inventory requires. Delivered in small pull requests, each with tests and scanning results.

## Phase 4 — Hardening and Scanning
The repeatable scanning pipeline running in CI, the GitHub Actions supply-chain hardening, and the first phase retrospectives.

## Phase 5 — Upstream Sync and Release Readiness
Sync tooling proven against a real upstream state, release and versioning policy in use, and the README showcase section that lets any reader audit a change end to end.