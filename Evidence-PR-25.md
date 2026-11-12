# Evidence — KiroCrew PR #25

| Field | Value |
|---|---|
| Repository | prinny/KiroCrew |
| Pull request | [#25](https://github.com/prinny/KiroCrew/pull/25) |
| Head SHA | `6fa0a6f3d1c42b6879825e11079e19a6af4a074c` |
| Package | happy-dom |
| Bump | 20.11.6 → 21.0.4 |
| Pipeline run | 43216834852 |
| Result | **not-clean** — 19/23 claims matched |
| Generated | 2026-11-12T12:24:23.628Z |

## Verdict

| # | Claim | Result | Output |
|---|---|---|---|
| 1 | SSRF on 20.11.6 (defaults) | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-SSRF#claim-1-ssrf-on-20116-defaults) |
| 2 | SSRF on 20.11.6 (repo-settings) | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-SSRF#claim-2-ssrf-on-20116-repo-settings) |
| 3 | SSRF on 21.0.4 (defaults) | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-SSRF#claim-3-ssrf-on-2104-defaults) |
| 4 | SSRF on 21.0.4 (repo-settings) | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-SSRF#claim-4-ssrf-on-2104-repo-settings) |
| 5 | ESM alias on 20.11.6 (eval-enabled) | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-ESM#claim-5-esm-alias-on-20116-eval-enabled) |
| 6 | ESM alias on 20.11.6 (repo-settings) | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-ESM#claim-6-esm-alias-on-20116-repo-settings) |
| 7 | ESM alias on 21.0.4 (eval-enabled) | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-ESM#claim-7-esm-alias-on-2104-eval-enabled) |
| 8 | ESM alias on 21.0.4 (repo-settings) | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-ESM#claim-8-esm-alias-on-2104-repo-settings) |
| 9 | Cookie scope on 20.11.6 (defaults) | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Cookie#claim-9-cookie-scope-on-20116-defaults) |
| 10 | Cookie scope on 20.11.6 (repo-settings) | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Cookie#claim-10-cookie-scope-on-20116-repo-settings) |
| 11 | Cookie scope on 21.0.4 (defaults) | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Cookie#claim-11-cookie-scope-on-2104-defaults) |
| 12 | Cookie scope on 21.0.4 (repo-settings) | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Cookie#claim-12-cookie-scope-on-2104-repo-settings) |
| 13 | Iframe behaviour on 20.11.6 (unpatched) | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Iframe#claim-13-iframe-behaviour-on-20116-unpatched) |
| 14 | Iframe behaviour on 21.0.4 (unpatched) | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Iframe#claim-14-iframe-behaviour-on-2104-unpatched) |
| 15 | Iframe behaviour on 20.11.6 (patched) | MISMATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Iframe#claim-15-iframe-behaviour-on-20116-patched) |
| 16 | Postinstall patch on 21.0.4 (normal) | MISMATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Patch#claim-16-postinstall-patch-on-2104-normal) |
| 17 | Postinstall patch on 21.0.4 (CI) | MISMATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Patch#claim-17-postinstall-patch-on-2104-ci) |
| 18 | Postinstall patch on 20.11.6 (apply) | MISMATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Patch#claim-18-postinstall-patch-on-20116-apply) |
| 19 | CI-mode install of the PR tree | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Website#claim-19-ci-mode-install-of-the-pr-tree) |
| 20 | Affected test scope on the PR head tree | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Website#claim-20-affected-test-scope-on-the-pr-head-tree) |
| 21 | Control: frame relay on 20.11.6 (unpatched) | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Website#claim-21-control-frame-relay-on-20116-unpatched) |
| 22 | Control: frame relay on 20.11.6 (patched) | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Website#claim-22-control-frame-relay-on-20116-patched) |
| 23 | Diff scan | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Diff-Scan#claim-23-diff-scan) |

## Content pages

The captured output behind every claim is on this subject's subpages, one per claim group. Each subpage is pinned here by the SHA-256 of its content; the verification marker below covers this page, including these pins.

| Page | SHA-256 |
|---|---|
| [Evidence-PR-25-SSRF](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-SSRF) | `720129c2b61878e05207fd2077d9821434e95c7a649c907fdacba137c36ef570` |
| [Evidence-PR-25-ESM](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-ESM) | `835b27845308e7de54738fb3f8ea5b8051a974d14ee345a8ad4ab63b43a8906b` |
| [Evidence-PR-25-Cookie](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Cookie) | `c83452dfa13961ee34a68e75f35b848a69dda8554d31aeb23629ae272c4ef3b0` |
| [Evidence-PR-25-Iframe](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Iframe) | `18b90bb6f9d8349ab0bb5c2d5afd37ba0d9cfe69fcf172617216011c3bea646f` |
| [Evidence-PR-25-Patch](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Patch) | `01270b1ad38431c6a30f17c89506beddb5bdccaf64e7de2f981195205b5c625c` |
| [Evidence-PR-25-Website](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Website) | `925d4bb3bb884f45c625a48277ce5607c7dbc21442dbbecf1934df209d6530af` |
| [Evidence-PR-25-Diff-Scan](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Diff-Scan) | `f245b53397244f5dc0bd70e0c36329b19a5676dbb9e5fc6ea68237fd9a81dbb5` |

<sub>Generated by the validation pipeline from captured command output. Every claim above links to the subpage section carrying the output it rests on.</sub>
<!-- pipeline-verification: run=43216834852 head=6fa0a6f3d1c42b6879825e11079e19a6af4a074c result=not-clean digest=b9d524343ce46a8c4728776586e4b6c0161e823eb523e5abd7fc73f46677bc86 -->
