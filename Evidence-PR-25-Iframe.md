# Evidence — KiroCrew PR #25 — Iframe

Subject page: [Evidence-PR-25](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25) · Head SHA: `6fa0a6f3d1c42b6879825e11079e19a6af4a074c` · Pipeline run: 43216834852

## Claim 13: Iframe behaviour on 20.11.6 (unpatched)

**Result: MATCH.** Disabled-iframe behaviour on happy-dom 20.11.6, unpatched: iframe error events = 1, load events = 0, console reports the failure: true.

| | |
|---|---|
| Expected | error events 1, load events 0 |
| Observed | error events 1, load events 0 |

```text
IFRAME_RESULT {"probe":"iframe-disabled-load","happyDomVersion":"20.11.6","settings":"repo-settings (disableIframePageLoading + handleDisabledFileLoadingAsSuccess)","iframeErrorEvents":1,"iframeLoadEvents":0,"consoleMentionsIframeFailure":true,"consoleExcerpt":"NotSupportedError: Failed to load iframe page \"http://localhost:6778/frame.html\". Iframe page loading is disabled.\n    at #loadPage (fi
```

## Claim 14: Iframe behaviour on 21.0.4 (unpatched)

**Result: MATCH.** Disabled-iframe behaviour on happy-dom 21.0.4, unpatched: iframe error events = 1, load events = 0, console reports the failure: true.

| | |
|---|---|
| Expected | error events 1, load events 0 |
| Observed | error events 1, load events 0 |

```text
IFRAME_RESULT {"probe":"iframe-disabled-load","happyDomVersion":"21.0.4","settings":"repo-settings (disableIframePageLoading + handleDisabledFileLoadingAsSuccess)","iframeErrorEvents":1,"iframeLoadEvents":0,"consoleMentionsIframeFailure":true,"consoleExcerpt":"NotSupportedError: Failed to load iframe page \"http://localhost:6778/frame.html\". Iframe page loading is disabled.\n    at #loadPage (fil
```

## Claim 15: Iframe behaviour on 20.11.6 (patched)

**Result: MISMATCH.** Disabled-iframe behaviour on happy-dom 20.11.6 with the postinstall patch applied: iframe error events = 1, load events = 0, console reports the failure: true.

| | |
|---|---|
| Expected | error events 0, load events 1 |
| Observed | error events 1, load events 0 |

```text
IFRAME_RESULT {"probe":"iframe-disabled-load","happyDomVersion":"20.11.6","settings":"repo-settings (disableIframePageLoading + handleDisabledFileLoadingAsSuccess)","iframeErrorEvents":1,"iframeLoadEvents":0,"consoleMentionsIframeFailure":true,"consoleExcerpt":"NotSupportedError: Failed to load iframe page \"http://localhost:6778/frame.html\". Iframe page loading is disabled.\n    at #loadPage (fi
```

