# Workflow

## The traceability chain

Every change in this project can be followed through the same chain:

Issue → research → Discussion or ADR decision → branch → pull request → Actions checks and scanning → independent review → merge → Wiki documentation → project board state.

A missing link in that chain is a process bug.

## Rules

- **Research first.** Non-trivial changes start from a research note that a reviewer can check. A change is defended from its evidence, not from preference, and a complicated approach is used when the evidence says it is better — not before.
- **Small units.** One branch and one pull request per unit of work. Commits are simple and describe one change.
- **Fewer bytes wins.** When two approaches meet the acceptance criteria, the smaller change is preferred. Extending an existing seam beats rewriting it.
- **Tests travel with the change.** Tests compile and run in the same pull request. A build-only pass is not verification.
- **Fresh-context review.** The reviewer did not write the change and reviews the rendered result and the evidence, not the author's summary.
- **No direct merges to the default branch.** Branch protection enforces pull requests; it is verified at every phase transition.
- **Authored-only, with two narrow exceptions.** Only work authored under this programme is merged. The exception paths are upstream changes adopted through the sync tooling (see [[Upstream-Sync]]) and dependency-update pull requests that pass the review below.

## Dependency Updates

Dependabot pull requests are outside-authored, and they are never merged on sight. Each one is reviewed by a programme agent against a fixed checklist, and the review is written on the pull request itself:

1. **The change is small and single-purpose:** one package, a version change only, with the changed files limited to the package manifest and the lockfile.
2. **Nothing else rides along:** no workflow, script, or configuration changes, and no new install scripts in the lockfile diff.
3. **The reason checks out:** an advisory behind the change, where there is one, is real and the new version resolves it; and a major-version bump is checked against how the package is used in this repository, with the tests covering the affected part run where they exist.
4. **The verdict is recorded on the pull request.** If every check passes, the change is merged. If a check fails, the review names the specific finding and what would resolve it, and the pull request stays unmerged. Where a check needs validation that has not been done — confirming an advisory applies to how a package is used here, for example — that validation is done and documented before any merge.

The project also checks itself: on a recurring basis, agents compare the project board, the issues, and the milestones against the programme record — states, settings, and records, including the state of dependency pull requests and the repository settings — and read the public pages as an outside reader would, flagging anything that reads as internal process rather than finished work. Gaps found this way are fixed by the agents; only decisions and unsafe findings are escalated.

## Lifecycle

The full lifecycle — Inception, Construction, Operations, with the Definition of Ready and the Definition of Done — is specified in [[AI-DLC-and-SDLC]].