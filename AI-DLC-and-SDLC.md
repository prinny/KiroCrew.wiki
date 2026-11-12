# AI-DLC and SDLC — the lifecycle this project runs

This project runs a software development lifecycle adapted for agent-performed work (an AI development lifecycle, AI-DLC). It keeps the discipline of a conventional SDLC — defined stages, entry and exit criteria, approval gates — and adds the controls that agent work specifically needs: fresh-context review, tiered agent effort matched to task complexity, and scanning gates that run without exception.

## Stage 1 — Inception

Purpose: decide what is worth doing, and prove it is understood before building.

- **Elaboration.** Each unit of work is elaborated into an issue: intent in plain language, scope boundaries (what is in, what is out), and acceptance criteria that a reviewer can test.
- **Risk.** Known risks and unknowns are written on the issue. An unknown that could change the design becomes a research task, not an assumption.
- **Research.** Non-trivial proposals are researched first: how the existing system behaves, what prior art exists, what the options cost. Research is written down with sources.
- **Peer review of proposals.** A reviewer who did not write the proposal reviews it against the evidence. The standard is not agreement; the standard is that the proposal can be defended from its own research.

Exit: the issue meets the Definition of Ready, and for phase-sized work, a maintainer approval gate is passed.

## Stage 2 — Construction

Purpose: build in small, verifiable units.

- One branch and one pull request per unit of work. Commits are small and simple.
- Tests compile and run with the change; new surfaces are developed test-first where the testing strategy requires it.
- A fresh-context reviewer reviews each pull request — a reviewer with no authorship stake in the change.
- Scanning gates (credentials, identifying data, vulnerabilities, hardening) run on every pull request and must pass before merge.
- Documentation on this wiki is updated in the same phase as the work it describes.

Exit: every acceptance criterion is met with evidence in the pull request, and the unit meets the Definition of Done.

## Stage 3 — Operations

Purpose: keep the delivered work correct, current, and releasable.

- CI runs on every pull request and on the default branch; failures are triaged as code, environment, or flake against a recorded baseline.
- Releases follow the written release checklist, including scanning results and upstream sync state.
- Upstream changes are adopted through the reviewed sync process (see [[Upstream-Sync]]).
- Each phase transition closes with a retrospective, published in Discussions, and actionable lessons become issues.

## Approval gates

Maintainers approve at phase transitions: Inception to Construction for a phase, and Construction to Operations (release). Agents perform the work and assemble the evidence; the gate decision is a maintainer decision, recorded in the phase retrospective.

## Definition of Ready

A unit of work is ready when all of the following are true:

- Its intent is stated in plain language, in one place (its issue).
- Its scope is bounded: inclusions and exclusions are written.
- Its acceptance criteria are testable by someone other than the author.
- Its dependencies are named, and each dependency is either complete or explicitly waived by a maintainer.
- For non-trivial work, its research exists and has passed peer review, or the issue states why research is not needed.
- Its risks and open questions are written down, with an owner for each.
- It is small enough to land as one pull request, or it has been split.

## Definition of Done

A unit of work is done when all of the following are true:

- Every acceptance criterion is met, with the evidence linked in the pull request.
- Tests for the change exist, compile, and pass; the suites for the components touched have run.
- Scanning gates pass, and any finding is either fixed or triaged into a follow-up issue with a written rationale.
- A fresh-context review has approved the change.
- Documentation — wiki pages, configuration docs, changelog where applicable — is updated in the same pull request or phase.
- The issue, the project board, and the decision records reflect the final state.
- Nothing was merged directly to the default branch, and nothing outside this programme's authorship was merged.