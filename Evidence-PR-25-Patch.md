# Evidence — KiroCrew PR #25 — Patch

Subject page: [Evidence-PR-25](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25) · Head SHA: `6fa0a6f3d1c42b6879825e11079e19a6af4a074c` · Pipeline run: 43219363410

## Claim 16: Postinstall patch on 21.0.4 (normal)

**Result: MATCH.** The website postinstall patch against happy-dom 21.0.4 (normal mode): exit code 0, output reports "target code not found".

| | |
|---|---|
| Expected | exit 0, output contains "target code not found" |
| Observed | exit 0 |

```text
patch-happy-dom-iframe: target code not found — happy-dom may have been updated.
  the new HTMLIFrameElement.js source. See: website/scripts/patch-happy-dom-iframe.mjs
EXIT_CODE=0
```

## Claim 17: Postinstall patch on 21.0.4 (CI)

**Result: MATCH.** The website postinstall patch against happy-dom 21.0.4 (CI mode): exit code 1, output reports "target code not found".

| | |
|---|---|
| Expected | exit 1, output contains "target code not found" |
| Observed | exit 1 |

```text
patch-happy-dom-iframe: target code not found — happy-dom may have been updated.
  the new HTMLIFrameElement.js source. See: website/scripts/patch-happy-dom-iframe.mjs
EXIT_CODE=1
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

