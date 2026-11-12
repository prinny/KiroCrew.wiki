# Phase 1 Retrospective

Phase 1 — Review and Research. Gate passed 2026-11-12.

## What Phase 1 set out to establish

- A complete review of the provider and authentication gates inside the codebase.
- A complete review of the same gates in the user interface.
- A full inventory of hardcoded models, with a configurability classification for each finding.
- Evidence notes on how existing agent harnesses behave in real installations.
- A research assessment of the routes by which Muse support could be added.
- A read-only capacity assessment for the development environment.

## Headline findings

- **The provider is locked, and the backend registry is the live seam.** The provider value is schema-locked to the ACP transport, and configuration validation rewrites any other value back to it. Harness choice lives in a backend registry that ships ten backends today, including a Claude Code ACP backend — see [[Provider-Architecture]].
- **92 hardcoded model findings.** 13 already configurable, 3 straightforward to make configurable, and 76 structurally embedded, concentrated in the twinned model registry and two disagreeing context-window tables — see [[Configurable-Models]].
- **The routes analysis recommended the ACP route.** Muse as a backend behind the existing seam, through an adapter — the route the maintainer later adopted as one of five parallel Phase 2 items, alongside the native-provider route and three further items (see [[Decision-Log]]).
- **PR #25 set the validation standard.** Validating the happy-dom major-version bump caught a breaking incompatibility that a clean two-file diff did not show. The standing gate now requires CI-mode install evidence and affected test-scope evidence for dependency updates of that class — see [[Validation-Evidence-Index]].

## What went wrong, and the standing fix

The first posting pass shipped before the sign-off standard for posted work existed, and the gap was found by the maintainer rather than by the process. It was remediated the same night it was flagged. The standing fix: whenever any standard is created or changed, a full sweep of everything already posted runs in the same pass, checking every posted item against the new standard and fixing gaps before anything new is posted.

## Gate outcome

Phase 1 is complete. The findings were independently validated by a pass separate from the pass that produced them, and the Phase 1 gate passed on 2026-11-12.
