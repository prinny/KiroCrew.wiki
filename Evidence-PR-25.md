# Evidence — KiroCrew PR #25

| Field | Value |
|---|---|
| Repository | https://github.com/prinny/KiroCrew |
| Pull request | [#25](https://github.com/prinny/KiroCrew/pull/25) |
| Head SHA | `d2385e3c113516af4abefafbdf7a991ca048a069` |
| Package | happy-dom |
| Bump | 20.11.6 → 21.0.4 |
| Pipeline run | 43980034240 |
| Result | **not-clean** — 19/23 claims matched |
| Generated | 2026-11-16T23:35:47.786Z |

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
| 15 | Iframe behaviour on 20.11.6 (patched) | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Iframe#claim-15-iframe-behaviour-on-20116-patched) |
| 16 | Postinstall patch on 21.0.4 (normal) | MISMATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Patch#claim-16-postinstall-patch-on-2104-normal) |
| 17 | Postinstall patch on 21.0.4 (CI) | MISMATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Patch#claim-17-postinstall-patch-on-2104-ci) |
| 18 | Postinstall patch on 20.11.6 (apply) | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Patch#claim-18-postinstall-patch-on-20116-apply) |
| 19 | CI-mode install of the PR tree | MISMATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Website#claim-19-ci-mode-install-of-the-pr-tree) |
| 20 | Affected test scope on the PR head tree | MISMATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Website#claim-20-affected-test-scope-on-the-pr-head-tree) |
| 21 | Control: frame relay on 20.11.6 (unpatched) | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Website#claim-21-control-frame-relay-on-20116-unpatched) |
| 22 | Control: frame relay on 20.11.6 (patched) | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Website#claim-22-control-frame-relay-on-20116-patched) |
| 23 | Diff scan | MATCH | [evidence](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Diff-Scan#claim-23-diff-scan) |

## Content pages

The captured output behind every claim is on this subject's subpages, one per claim group. Each subpage is pinned here by the SHA-256 of its content; the verification marker below covers this page, including these pins.

| Page | SHA-256 |
|---|---|
| [Evidence-PR-25-SSRF](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-SSRF) | `a4ffba40600dc42b0e07b933eb121420dabbbf85f4a8fc0b928355fda4148aae` |
| [Evidence-PR-25-ESM](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-ESM) | `f9c3244e72fe9765cf3b13a2327953ea690b7abc17a18f09c67e056898cb5eb4` |
| [Evidence-PR-25-Cookie](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Cookie) | `4df8d73e8569db6147e2862b57c31c8a5b30575d7b10b24768fd0823a4bb52f5` |
| [Evidence-PR-25-Iframe](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Iframe) | `9d88e8970c01b6f4a3975e49befc28908353239dd111bca90ae4f660f2bcf337` |
| [Evidence-PR-25-Patch](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Patch) | `137e843b634557360190faeefc005f2a1e18df17c6d2f8c21b4871f2f5992c83` |
| [Evidence-PR-25-Website](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Website) | `0bb103811a8adfcfa76287dbfe855a6c05a74860296cae8e4b7a64d85a0ad676` |
| [Evidence-PR-25-Diff-Scan](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25-Diff-Scan) | `3fb7afa25376415ebdba6d788871b57b802fdb30548a24649d37851c800b5bc0` |

<sub>Generated by the validation pipeline from captured command output. Every claim above links to the subpage section carrying the output it rests on.</sub>
<!-- pipeline-verification: run=43980034240 head=d2385e3c113516af4abefafbdf7a991ca048a069 result=not-clean digest=3d4c5afaa7534024ab09988806d5398f7c4ad74645a6904e0cf95935310ac4a9 -->
