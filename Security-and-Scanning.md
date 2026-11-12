# Security and Scanning

## Principles

- Nothing internal is published. Project texts on GitHub, the wiki, and any other public surface are written fresh for a public audience, and are screened before posting for names, addresses, hostnames, identifiers, and any other internal detail.
- Credentials never appear in code, issues, discussions, or documentation. Examples in documentation use reserved documentation addresses or omit addresses entirely.
- Bugs and scan findings are described only after a sensitive-data screen; where a finding involves sensitive detail, the public record describes the class of problem and the fix, not the data.

## The scanning programme

A repeatable scan runs locally before every push and in CI on every pull request. It covers:

1. **Leaked credentials** — secret scanning in the editor, pre-push, and by the platform's push protection.
2. **Identifying or internal data** — a project-specific term and pattern scan over everything about to be published.
3. **Vulnerabilities** — dependency auditing for the project's languages, plus platform dependency alerts.
4. **Hardening checks** — workflow permissions, pinned dependencies, and configuration review.

Findings are triaged in writing: a blocking finding stops a merge; a non-blocking finding becomes an issue with a rationale.

## GitHub Actions hardening

- Every action is pinned to a full commit SHA, with a reviewed update process.
- Workflow permissions default to read-only and are widened per job only where required.
- Pull requests from forks run with no secrets and cannot approve or merge.
- Cloud access, where unavoidable, uses short-lived federated credentials instead of stored secrets.
- Build provenance and attestation are adopted where the platform supports them, with the adoption state recorded in the CI hardening issue.