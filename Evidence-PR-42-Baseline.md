# Evidence — KiroCrew PR #42 — Baseline

Subject page: [Evidence-PR-42](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-42) · Head SHA: `07bc23b384c480ba5e4ca7729c1a339830c5c381` · Pipeline run: 43983551237

## Claim 1: Baseline selection passes on the merged tree: 377 tests (agent-SDK capabilities, harness parity, backend cards, backend-editable pins, backend install)

**Result: MATCH.** Baseline selection passes on the merged tree: 377 tests (agent-SDK capabilities, harness parity, backend cards, backend-editable pins, backend install)

| | |
|---|---|
| Expected | exit 0, passed 377, failed 0, skipped 0 |
| Observed | exit 0; passed 377, failed 0, skipped 0 |

```text
$ python -m pytest -q -p no:cacheprovider --timeout=120 test/test_agent_sdk_capabilities.py test/test_harness_parity.py test/test_backend_cards.py test/test_agent_backend_editable.py test/test_agent_sdk_backend_install.py
[redacted]/target-head/xdist_budget.py:475: UserWarning: xdist worker budget: 1 of 2 workers (6.6 GiB free, 7 GiB installed). Each worker needs about 5 GiB, mostly to collect the suite. A run this narrow is slow, not stuck -- free some memory, or run a subset (pytest test/test_thing.py).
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

