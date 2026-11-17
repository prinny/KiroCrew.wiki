# Evidence — KiroCrew PR #25 — Patch

Subject page: [Evidence-PR-25](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25) · Head SHA: `d2385e3c113516af4abefafbdf7a991ca048a069` · Pipeline run: 43987914441

## Claim 16: Postinstall patch on 21.0.4 (normal)

**Result: MATCH.** The website postinstall patch against happy-dom 21.0.4 (normal mode): exit code 0, output reports "patched HTMLIFrameElement".

| | |
|---|---|
| Expected | exit 0, output contains "patched HTMLIFrameElement" |
| Observed | exit 0 |

```text
patch-happy-dom-iframe: patched HTMLIFrameElement to respect handleDisabledFileLoadingAsSuccess.
EXIT_CODE=0
```

## Claim 17: Postinstall patch on 21.0.4 (CI)

**Result: MATCH.** The website postinstall patch against happy-dom 21.0.4 (CI mode): exit code 0, output reports "already patched".

| | |
|---|---|
| Expected | exit 0, output contains "already patched" |
| Observed | exit 0 |

```text
patch-happy-dom-iframe: already patched, skipping.
EXIT_CODE=0
```

## Claim 18: Postinstall patch on 20.11.6 (apply)

**Result: MATCH.** The website postinstall patch against happy-dom 20.11.6 (fresh apply): exit code 0, output reports "patched HTMLIFrameElement".

| | |
|---|---|
| Expected | exit 0, output contains "patched HTMLIFrameElement" |
| Observed | exit 0 |

```text
patch-happy-dom-iframe: patched HTMLIFrameElement to respect handleDisabledFileLoadingAsSuccess.
EXIT_CODE=0
```

