# KiroCrew Fork — Muse Provider Support

This wiki documents a fork of the upstream KiroCrew project. The fork has two aims:

1. Add full support for Muse as a provider, at parity with the existing backends, with any genuine capability difference labelled openly.
2. Make every model choice in the codebase configurable instead of hardcoded.

## Current status

| Item | State |
| --- | --- |
| Phase 1 | Complete — gate passed 2026-11-12 |
| Phase 2 | In progress |
| Active blocker | [PR #25](https://github.com/prinny/KiroCrew/pull/25) — the website iframe patch rework tracked in [Issue #26](https://github.com/prinny/KiroCrew/issues/26) is complete and validated; a fresh review has been posted and APPROVED, and the pipeline evidence is clean (23/23 claims matched); the PR remains open pending restoration of GitHub Actions on this fork |

## How this project is run

Work is done by agents under maintainer direction and approval, and that is documented rather than hidden. The project runs a defined AI development lifecycle — see [[AI-DLC-and-SDLC]] — and nothing merges directly to the default branch.

- Tasks and plan: the issue tracker and the project board.
- Decisions and open questions: the Discussions area of the repository.
- Documentation: this wiki.
- Code changes: branches and pull requests only.

## Rules that govern the fork

- Upstream is read-only. Nothing is ever pushed upstream; upstream changes arrive through reviewed sync work — see [[Upstream-Sync]].
- Only work authored under this programme is merged. Outside contributions do not change project behaviour.
- Every change is preceded by research and an independent review — see [[Workflow]].
- Scanning for leaked credentials, identifying data, and vulnerabilities runs before every merge — see [[Security-and-Scanning]].

## Pages

### Start here

- [[Roadmap]] — phases, states, and gate dates
- [[Workflow]] — how work flows from issue to merge
- [[AI-DLC-and-SDLC]] — the lifecycle, Definition of Ready, Definition of Done

### Decisions

- [[Decision-Log]] — dated record of every recorded decision
- [[ADR-Index]] — architecture decision records

### Architecture

- [[Provider-Architecture]] — the provider and backend seams as established by the Phase 1 reviews
- [[Configurable-Models]] — where each model surface is configured today
- [[Bedrock-Options]] — every route to Amazon Bedrock, evaluated
- [[Bedrock-Integration]] — Bedrock operator guide: the native provider and the OpenCode carve-out route
- [[Harness-Feature-Matrix]] — the harness evaluation summary: registry and the five sharpest divides

### Evidence

- [[Validation-Evidence-Index]] — one row per validated pull request
- [[PR-25-Validation-Evidence]] — validation evidence for PR #25

### Operations

- [[Security-and-Scanning]] — the scanning programme and CI hardening state
- [[Upstream-Sync]] — how upstream changes are adopted
- [[Development-Environment]] — the development pod: creation, inspection, teardown
- [[Retrospectives]] — phase retrospectives

---

## Preserved First Page

## Why the Fork? 

I wanted to learn more about KiroCrew because people at my $werk are using it and didn't want to pay for yet another provider to do so. I also found the lack of feature parity between the supported LLMs, including the native Kiro components, absurd. Both of those complaints drove me towards burning through my own tokens to get Meta's models implemented in a complete and reliable manner.

## What This Is

Honestly? This is more of a proof-of-concept than anything else. I have a lot of strong opinions and want to push them to their limits. This will either prove me wrong, or give me the data I need to point and laugh at others. 

## Agents, Agents Everywhere

**This one page, in its current state, is likely the only piece of human-authored content that will exist in this repo.** Every instance of intervention by me to direct or resolve something will be considered a severe failure with my llm harnesses and pipelines. That being said, I will be monitoring what's going on and making changes to fine tune agent efficacy. (So if things look weird, or vastly different from before, then just know that I've either made something better and am very happy or made it worse and am very sad.)

## Who I Am

I'm just a Labubu. Buy more of me. Be on the lookout for my future movie.

***

The block above the divider is the account holder's first wiki page for this fork, preserved verbatim.
