# Configurable Models

Where each hardcoded model surface lives, and where it is configured today. This page records the Phase 1 inventory posted on Issue #3: 92 findings in three classes — 13 already configurable, 3 straightforward to make configurable, and 76 structurally embedded. Making each of these surfaces configurable is Issue #13's work; a surface that is not yet configurable says so plainly below.

## The model registry

The canonical model registry ships as data holding 13 model entries, mirrored in the website source: the website copy is byte-identical to the canonical copy. Alias-folding and row order are load-bearing, so adding or renaming a model is a data edit that must land in both copies and respect the ordering rules. It is not a configuration setting today — it is shipped data, edited in the source tree.

## The "auto" sentinel

The interactive model is the sentinel `"auto"`, not a model name. Concrete models arrive from each harness's advertised list at runtime. The sentinel behaves as a protocol constant — it is compared against across the codebase — and it is defined in two places that must agree. It is not configurable, by design: it means "the model the harness advertises".

## The single code-level fallback literal

Product code contains exactly one code-level fallback model literal: `_BACKGROUND_CC_MODEL = "claude-sonnet-4.6"`, the last-resort model for background agents on the Claude Code seam, which cannot resolve the `"auto"` sentinel. It is documented in place as deliberate and narrow, with a single consumer. It is not configurable today; it is one of the three findings classed as straightforward to make configurable (the other two are model pins in the repository's own dev-review tooling profiles).

## Configuration-file model settings

These surfaces are already configurable today, through configuration settings:

- the agent model setting;
- the fallback model and the refusal-fallback model;
- per-role model pins;
- the per-bot worker model;
- the speech-to-text model field;
- backend selection itself.

## Context-window tables

Two context-window tables exist and disagree. A backend table holds 25 supplementary windows; a frontend table holds 21 model entries. They disagree on two models: `deepseek-3.2` is 164k in the backend table and 128k in the frontend table, and `minimax-m2.1` is 196k against 200k. The frontend table also applies a silent 200k fallback default that the backend deliberately refuses to have. Both tables are source data today, not settings; reconciling them to a single source is part of Issue #13's work.

## Pinned subsystem artifacts

The non-chat subsystems pin artifacts, not names: a speech-to-text catalog of 4 speech-recognition artifacts, each pinned by hash and verified on every load; a bundled embedding model pinned by hash; and 3 local decision-model presets with pinned weight files. These are structurally embedded and are not configurable today.

## Harnesses

No harness ships a model list or a default model id. Each backend launches with the session's model (or none, for `"auto"`) and reads back what the harness advertises. Model variation enters through the registry, the window tables, and the subsystems above — not through the harness adapters.
