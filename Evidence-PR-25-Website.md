# Evidence — KiroCrew PR #25 — Website

Subject page: [Evidence-PR-25](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25) · Head SHA: `d2385e3c113516af4abefafbdf7a991ca048a069` · Pipeline run: 43980034240

## Claim 19: CI-mode install of the PR tree

**Result: MISMATCH.** CI-mode install of this PR's website tree (declared happy-dom 21.0.4): exit code 0.

| | |
|---|---|
| Expected | exit 1 on this tree |
| Observed | exit 0 |

```text
npm warn deprecated whatwg-encoding@3.1.1: Use @exodus/bytes instead for a more spec-conformant and faster implementation
npm warn deprecated sliced@1.0.1: Unsupported
> kirocrew-website@1.0.0 postinstall
> node scripts/patch-happy-dom-iframe.mjs
patch-happy-dom-iframe: patched HTMLIFrameElement to respect handleDisabledFileLoadingAsSuccess.
added 1185 packages in 21s
EXIT_CODE=0
```

## Claim 20: Affected test scope on the PR head tree

**Result: MISMATCH.** Affected test scope on the PR head tree: 575 tests, 575 passed, 0 failed; failing files: none.

| | |
|---|---|
| Expected | 575 tests; failures only in src/appFrame/frameRelay.test.ts |
| Observed | 575 tests, 0 failed; failing files: none |

```text
 Test Files  28 passed (28)
      Tests  575 passed (575)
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

