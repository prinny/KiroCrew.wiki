# Evidence — KiroCrew PR #30 — Checker-Behaviour

Subject page: [Evidence-PR-30](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-30) · Head SHA: `0bb3f208702d8401ca3d030280d4c480242e82e4` · Pipeline run: 43397890850

## Claim 1: Checker behaviour on synthetic evidence: a self-consistent evidence pair authored by another account is rejected (exit 1, no pipeline evidence comment); the identical pair authored by the pipeline account verifies (exit 0); with EMIT_CHECK it also records a check run

**Result: MATCH.** Checker behaviour on synthetic evidence: a self-consistent evidence pair authored by another account is rejected (exit 1, no pipeline evidence comment); the identical pair authored by the pipeline account verifies (exit 0); with EMIT_CHECK it also records a check run

| | |
|---|---|
| Expected | exit 0 |
| Observed | exit 0; counts unparseable |

```text
$ node ../pipeline/scripts/check-evidence-harness.mjs
case wrong-author: PASS (checker exit 1 as expected)
case pipeline-author: PASS (checker exit 0 as expected)
case pipeline-author-emit-check: PASS (checker exit 0 as expected)
check-evidence-harness: all 3 cases passed
EXIT_CODE=0
```

