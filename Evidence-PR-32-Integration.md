# Evidence — KiroCrew PR #32 — Integration

Subject page: [Evidence-PR-32](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-32) · Head SHA: `eb4c9e103f0fc7c846739f2f49e8c6d4fe50da5d` · Pipeline run: 43383240065

## Claim 2: Integration suite against the pinned codex 0.167.2 app-server binary, driven against a stub Meta API: 6 tests pass, none skipped (forced-config read-back, approval semantics, plain and tool turns, cancel and resume, explicit compaction, MCP server registration)

**Result: MATCH.** Integration suite against the pinned codex 0.167.2 app-server binary, driven against a stub Meta API: 6 tests pass, none skipped (forced-config read-back, approval semantics, plain and tool turns, cancel and resume, explicit compaction, MCP server registration)

| | |
|---|---|
| Expected | exit 0, passed 6, failed 0, skipped 0 |
| Observed | exit 0; passed 6, failed 0, skipped 0 |

```text
$ python -m pytest -q -p no:cacheprovider --timeout=120 test/test_meta_api_integration.py
[redacted]/target-head/xdist_budget.py:475: UserWarning: xdist worker budget: 1 of 2 workers (6.7 GiB free, 7 GiB installed). Each worker needs about 5 GiB, mostly to collect the suite. A run this narrow is slow, not stuck -- free some memory, or run a subset (pytest test/test_thing.py).
  warnings.warn(
============================= test session starts ==============================
platform linux -- Python 3.12.16, pytest-9.0.3, pluggy-1.7.0
time zone: UTC/UTC (TZ=None, utcoffset=0s)
rootdir: [redacted]/target-head
configfile: setup.cfg
plugins: cov-7.1.0, asyncio-0.21.2, hypothesis-6.98.10, timeout-2.2.0, anyio-4.16.0, split-0.11.0, xdist-3.5.0
asyncio: mode=Mode.STRICT
timeout: 120.0s
timeout method: signal
timeout func_only: False
created: 1/1 worker
```

