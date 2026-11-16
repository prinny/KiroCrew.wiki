# Evidence — KiroCrew PR #25 — Iframe

Subject page: [Evidence-PR-25](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25) · Head SHA: `d2385e3c113516af4abefafbdf7a991ca048a069` · Pipeline run: 43980034240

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

**Result: MATCH.** Disabled-iframe behaviour on happy-dom 20.11.6 with the postinstall patch applied: iframe error events = 0, load events = 1, console reports the failure: false.

| | |
|---|---|
| Expected | error events 0, load events 1 |
| Observed | error events 0, load events 1 |

```text
IFRAME_RESULT {"probe":"iframe-disabled-load","happyDomVersion":"20.11.6","settings":"repo-settings (disableIframePageLoading + handleDisabledFileLoadingAsSuccess)","iframeErrorEvents":0,"iframeLoadEvents":1,"consoleMentionsIframeFailure":false,"consoleExcerpt":""}
```

