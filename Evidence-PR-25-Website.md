# Evidence — KiroCrew PR #25 — Website

Subject page: [Evidence-PR-25](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25) · Head SHA: `6fa0a6f3d1c42b6879825e11079e19a6af4a074c` · Pipeline run: 43219363410

## Claim 19: CI-mode install of the PR tree

**Result: MATCH.** CI-mode install of this PR's website tree (declared happy-dom 21.0.4): exit code 1.

| | |
|---|---|
| Expected | exit 1 on this tree |
| Observed | exit 1 |

```text
npm warn deprecated sliced@1.0.1: Unsupported
> kirocrew-website@1.0.0 postinstall
> node scripts/patch-happy-dom-iframe.mjs
patch-happy-dom-iframe: target code not found — happy-dom may have been updated.
  The patch is SKIPPED. If iframe-related tests fail, update the patch to match
  the new HTMLIFrameElement.js source. See: website/scripts/patch-happy-dom-iframe.mjs
npm error code 1
npm error path [redacted]/work/ci-install/website
npm error command failed
npm error command sh -c node scripts/patch-happy-dom-iframe.mjs
npm error A complete log of this run can be found in: [redacted]/.npm/_logs/2026-11-12T12_39_19_276Z-debug-0.log
EXIT_CODE=1
```

## Claim 20: Affected test scope on the PR head tree

**Result: MATCH.** Affected test scope on the PR head tree: 575 tests, 572 passed, 3 failed; failing files: src/appFrame/frameRelay.test.ts.

| | |
|---|---|
| Expected | 575 tests; failures only in src/appFrame/frameRelay.test.ts |
| Observed | 575 tests, 3 failed; failing files: src/appFrame/frameRelay.test.ts |

```text
 FAIL  src/appFrame/frameRelay.test.ts > loadMintedFrame: by URL first, srcdoc only when the URL load is not the gateway document > a frame whose document boots stays on its URL and gets init with its relay
 FAIL  src/appFrame/frameRelay.test.ts > loadMintedFrame: by URL first, srcdoc only when the URL load is not the gateway document > a URL load that never boots (a proxy login page) falls back to srcdoc
 FAIL  src/appFrame/frameRelay.test.ts > loadMintedFrame: by URL first, srcdoc only when the URL load is not the gateway document > without a document, the frame loads its URL and never falls back
 Test Files  1 failed | 27 passed (28)
      Tests  3 failed | 572 passed (575)
```

## Claim 21: Control: frame relay on 20.11.6 (unpatched)

**Result: MATCH.** Control — frame relay suite on happy-dom 20.11.6 without the postinstall patch: 35 tests, 3 failed.

| | |
|---|---|
| Expected | 35 tests, 3 failed |
| Observed | 35 tests, 3 failed |

```text
 FAIL  src/appFrame/frameRelay.test.ts > loadMintedFrame: by URL first, srcdoc only when the URL load is not the gateway document > a frame whose document boots stays on its URL and gets init with its relay
 FAIL  src/appFrame/frameRelay.test.ts > loadMintedFrame: by URL first, srcdoc only when the URL load is not the gateway document > a URL load that never boots (a proxy login page) falls back to srcdoc
 FAIL  src/appFrame/frameRelay.test.ts > loadMintedFrame: by URL first, srcdoc only when the URL load is not the gateway document > without a document, the frame loads its URL and never falls back
 Test Files  1 failed (1)
      Tests  3 failed | 32 passed (35)
```

## Claim 22: Control: frame relay on 20.11.6 (patched)

**Result: MATCH.** Control — frame relay suite on happy-dom 20.11.6 with the postinstall patch applied: 35 tests, 0 failed.

| | |
|---|---|
| Expected | 35 tests, 0 failed |
| Observed | 35 tests, 0 failed |

```text
 Test Files  1 passed (1)
      Tests  35 passed (35)
```

