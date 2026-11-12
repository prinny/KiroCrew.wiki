# Evidence — KiroCrew PR #25 — SSRF

Subject page: [Evidence-PR-25](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25) · Head SHA: `6fa0a6f3d1c42b6879825e11079e19a6af4a074c` · Pipeline run: 43216834852

## Claim 1: SSRF on 20.11.6 (defaults)

**Result: MATCH.** SSRF probe (GHSA-c8p4-j97h-3vg8) on happy-dom 20.11.6 with default settings: the loopback target was reached (requests received: GET /css-hit, GET /iframe-hit).

| | |
|---|---|
| Expected | reachable = true |
| Observed | reachable = true |

```text
SSRF_RESULT {"probe":"ssrf","advisory":"GHSA-c8p4-j97h-3vg8","mode":"defaults","happyDomVersion":"20.11.6","requestsReceived":["GET /css-hit","GET /iframe-hit"],"reachable":true}
```

## Claim 2: SSRF on 20.11.6 (repo-settings)

**Result: MATCH.** SSRF probe (GHSA-c8p4-j97h-3vg8) on happy-dom 20.11.6 with the project's own configuration: the loopback target was not reached (no requests received).

| | |
|---|---|
| Expected | reachable = false |
| Observed | reachable = false |

```text
SSRF_RESULT {"probe":"ssrf","advisory":"GHSA-c8p4-j97h-3vg8","mode":"repo-settings","happyDomVersion":"20.11.6","requestsReceived":[],"reachable":false}
```

## Claim 3: SSRF on 21.0.4 (defaults)

**Result: MATCH.** SSRF probe (GHSA-c8p4-j97h-3vg8) on happy-dom 21.0.4 with default settings: the loopback target was not reached (no requests received).

| | |
|---|---|
| Expected | reachable = false |
| Observed | reachable = false |

```text
SSRF_RESULT {"probe":"ssrf","advisory":"GHSA-c8p4-j97h-3vg8","mode":"defaults","happyDomVersion":"21.0.4","requestsReceived":[],"reachable":false}
```

## Claim 4: SSRF on 21.0.4 (repo-settings)

**Result: MATCH.** SSRF probe (GHSA-c8p4-j97h-3vg8) on happy-dom 21.0.4 with the project's own configuration: the loopback target was not reached (no requests received).

| | |
|---|---|
| Expected | reachable = false |
| Observed | reachable = false |

```text
SSRF_RESULT {"probe":"ssrf","advisory":"GHSA-c8p4-j97h-3vg8","mode":"repo-settings","happyDomVersion":"21.0.4","requestsReceived":[],"reachable":false}
```

