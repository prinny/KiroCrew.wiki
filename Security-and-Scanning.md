# Security and Scanning

## Principles

- Nothing internal is published. Project texts on GitHub, the wiki, and any other public surface are written fresh for a public audience, and are screened before posting for names, addresses, hostnames, identifiers, and any other internal detail.
- Credentials never appear in code, issues, discussions, or documentation. Examples in documentation use reserved documentation addresses or omit addresses entirely.
- Bugs and scan findings are described only after a sensitive-data screen; where a finding involves sensitive detail, the public record describes the class of problem and the fix, not the data.

## In place today

- **Local pre-publication scan.** Every outbound text and commit is scanned locally before it is posted or pushed. The scan combines a private term list with generic detectors for credentials, IP addresses, e-mail addresses, home paths, and internal hostnames. A blocking finding stops the post or push.
- **Review-gate check on pull requests.** A required status check, introduced by PR #27, verifies that a pull request carries its validation evidence: an evidence comment whose marker matches the pull request head, and a wiki evidence page for the change (indexed from [[Validation-Evidence-Index]]).
- **Platform protections.** GitHub secret scanning, push protection, and Dependabot security updates are enabled on the fork.

## Adopted target — not yet in force

The following are adopted as targets in Issues #8 and #9, which are open. They are **not yet in force**, and this page does not present them as operating facts:

- **The completed repeatable scanning pipeline** (Issue #8): the local scan and the pull request gate above are the first pieces of it; the full pipeline, running the complete control set in CI on every pull request, remains to be built.
- **The Actions hardening list** (Issue #9): every action pinned to a full commit SHA, and workflow permissions defaulting to least privilege, widened per job only where required. The fork inherited the upstream project's workflows, and those workflows have not yet been audited against this list. The review-gate workflow is the fork's own addition and is the first workflow written to the target standard.

Findings from any scan are triaged in writing: a blocking finding stops a merge; a non-blocking finding becomes an issue with a rationale.
