# Evidence — KiroCrew PR #25 — Patch

Subject page: [Evidence-PR-25](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25) · Head SHA: `6fa0a6f3d1c42b6879825e11079e19a6af4a074c` · Pipeline run: 43216834852

## Claim 16: Postinstall patch on 21.0.4 (normal)

**Result: MISMATCH.** The website postinstall patch against happy-dom 21.0.4 (normal mode): exit code 1, output reports something else.

| | |
|---|---|
| Expected | exit 0, output contains "target code not found" |
| Observed | exit 1 |

```text
    at file://[redacted]/work/probe-new/website/scripts/patch-happy-dom-iframe.mjs:22:18
EXIT_CODE=1
```

## Claim 17: Postinstall patch on 21.0.4 (CI)

**Result: MISMATCH.** The website postinstall patch against happy-dom 21.0.4 (CI mode): exit code 1, output reports something else.

| | |
|---|---|
| Expected | exit 1, output contains "target code not found" |
| Observed | exit 1 |

```text
    at file://[redacted]/work/probe-new/website/scripts/patch-happy-dom-iframe.mjs:22:18
EXIT_CODE=1
```

## Claim 18: Postinstall patch on 20.11.6 (apply)

**Result: MISMATCH.** The website postinstall patch against happy-dom 20.11.6 (fresh apply): exit code 1, output reports something else.

| | |
|---|---|
| Expected | exit 0, output contains "patched HTMLIFrameElement" |
| Observed | exit 1 |

```text
    at file://[redacted]/work/probe-old/website/scripts/patch-happy-dom-iframe.mjs:22:18
EXIT_CODE=1
```

