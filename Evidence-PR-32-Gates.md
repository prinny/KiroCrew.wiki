# Evidence — KiroCrew PR #32 — Gates

Subject page: [Evidence-PR-32](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-32) · Head SHA: `eb4c9e103f0fc7c846739f2f49e8c6d4fe50da5d` · Pipeline run: 43383240065

## Claim 4: Python gates pass: black and isort clean on src/kiro_crew and the new Meta API test files; flake8 and mypy clean on src/kiro_crew

**Result: MISMATCH.** Python gates pass: black and isort clean on src/kiro_crew and the new Meta API test files; flake8 and mypy clean on src/kiro_crew

| | |
|---|---|
| Expected | exit 0 |
| Observed | exit 1, 0, 0, 0; counts unparseable |

```text
$ python -m black --check src/kiro_crew test/test_meta_api_rates.py test/test_meta_api_events.py test/test_meta_api_models.py test/test_meta_api_config.py test/test_meta_api_provider_contract.py test/test_meta_api_integration.py
would reformat [redacted]/target-head/src/kiro_crew/acp/worker_pool.py
would reformat [redacted]/target-head/src/kiro_crew/apps/app_storage.py
would reformat [redacted]/target-head/src/kiro_crew/apps/backend.py
would reformat [redacted]/target-head/src/kiro_crew/apps/builtins/auto_improvement/spine/gate.py
would reformat [redacted]/target-head/src/kiro_crew/apps/builtins/auto_improvement/tests/test_data_home_isolation.py
would reformat [redacted]/target-head/src/kiro_crew/apps/builtins/auto_improvement/tests/test_dogfood_learnings.py
would reformat [redacted]/target-head/src/kiro_crew/apps/builtins/auto_improvement/tests/test_finding_detail.py
would reformat [redacted]/target-head/src/kiro_crew/apps/builtins/auto_improvement/tests/test_github_profile.py
would reformat [redacted]/target-head/src/kiro_crew/apps/builtins/auto_improvement/tests/test_lint_findings.py
would reformat [redacted]/target-head/src/kiro_crew/apps/builtins/auto_improvement/tests/test_pr_checks.py
would reformat [redacted]/target-head/src/kiro_crew/apps/builtins/auto_improvement/tests/test_profile_capture.py
would reformat [redacted]/target-head/src/kiro_crew/apps/builtins/auto_improvement/tests/test_spine_scope_cov80.py
would reformat [redacted]/target-head/src/kiro_crew/apps/builtins/auto_improvement/tests/test_runner.py
```

## Claim 5: Website typecheck passes (tsc -p tsconfig.app.json, via the website package's own typecheck script)

**Result: MATCH.** Website typecheck passes (tsc -p tsconfig.app.json, via the website package's own typecheck script)

| | |
|---|---|
| Expected | exit 0 |
| Observed | exit 0; counts unparseable |

```text
$ npm run typecheck
> kirocrew-website@1.0.0 typecheck
> tsc -p tsconfig.app.json
EXIT_CODE=0
```

