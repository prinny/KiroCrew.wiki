# Evidence — KiroCrew PR #32 — Regression

Subject page: [Evidence-PR-32](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-32) · Head SHA: `eb4c9e103f0fc7c846739f2f49e8c6d4fe50da5d` · Pipeline run: 43383240065

## Claim 1: Affected regression set passes: 707 tests (harness parity, turn profile, ACP provider, config baseline and loader sections, the new Meta API suites, agent-config API, doctor)

**Result: MATCH.** Affected regression set passes: 707 tests (harness parity, turn profile, ACP provider, config baseline and loader sections, the new Meta API suites, agent-config API, doctor)

| | |
|---|---|
| Expected | exit 0, passed 707, failed 0, skipped 0 |
| Observed | exit 0; passed 707, failed 0, skipped 0 |

```text
$ python -m pytest -q -p no:cacheprovider --timeout=120 test/test_harness_parity.py test/metrics/test_turn_profile.py test/test_acp_provider.py test/test_config_baseline.py test/test_config_loader_sections.py test/test_meta_api_rates.py test/test_meta_api_events.py test/test_meta_api_models.py test/test_meta_api_config.py test/test_meta_api_provider_contract.py test/test_api_agent_config_get.py te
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

