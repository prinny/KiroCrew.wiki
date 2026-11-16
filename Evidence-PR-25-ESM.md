# Evidence — KiroCrew PR #25 — ESM

Subject page: [Evidence-PR-25](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25) · Head SHA: `d2385e3c113516af4abefafbdf7a991ca048a069` · Pipeline run: 43980034240

## Claim 5: ESM alias on 20.11.6 (eval-enabled)

**Result: MATCH.** ESM import-alias probe (GHSA-834v-8h66-3h79) on happy-dom 20.11.6 with JavaScript evaluation enabled (the advisory precondition): host execution triggered in 3 of 3 delivery variants (inline=triggered, src=triggered, browser=triggered).

| | |
|---|---|
| Expected | triggered variants = 3 of 3 |
| Observed | triggered variants = 3 of 3 |

```text
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","variant":"inline","hostMarkerSet":true,"triggered":true}
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","variant":"src","hostMarkerSet":true,"triggered":true}
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","variant":"browser","hostMarkerSet":true,"triggered":true}
```

## Claim 6: ESM alias on 20.11.6 (repo-settings)

**Result: MATCH.** ESM import-alias probe (GHSA-834v-8h66-3h79) on happy-dom 20.11.6 with the project's own configuration (evaluation disabled): host execution triggered in 0 of 3 delivery variants (inline=not triggered, src=not triggered, browser=not triggered).

| | |
|---|---|
| Expected | triggered variants = 0 of 3 |
| Observed | triggered variants = 0 of 3 |

```text
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","variant":"inline","hostMarkerSet":false,"triggered":false}
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","variant":"src","hostMarkerSet":false,"triggered":false}
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","variant":"browser","hostMarkerSet":false,"triggered":false}
```

## Claim 7: ESM alias on 21.0.4 (eval-enabled)

**Result: MATCH.** ESM import-alias probe (GHSA-834v-8h66-3h79) on happy-dom 21.0.4 with JavaScript evaluation enabled (the advisory precondition): host execution triggered in 0 of 3 delivery variants (inline=not triggered, src=not triggered, browser=not triggered).

| | |
|---|---|
| Expected | triggered variants = 0 of 3 |
| Observed | triggered variants = 0 of 3 |

```text
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","variant":"inline","hostMarkerSet":false,"triggered":false}
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","variant":"src","hostMarkerSet":false,"triggered":false}
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","variant":"browser","hostMarkerSet":false,"triggered":false}
```

## Claim 8: ESM alias on 21.0.4 (repo-settings)

**Result: MATCH.** ESM import-alias probe (GHSA-834v-8h66-3h79) on happy-dom 21.0.4 with the project's own configuration (evaluation disabled): host execution triggered in 0 of 3 delivery variants (inline=not triggered, src=not triggered, browser=not triggered).

| | |
|---|---|
| Expected | triggered variants = 0 of 3 |
| Observed | triggered variants = 0 of 3 |

```text
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","variant":"inline","hostMarkerSet":false,"triggered":false}
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","variant":"src","hostMarkerSet":false,"triggered":false}
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","variant":"browser","hostMarkerSet":false,"triggered":false}
```

