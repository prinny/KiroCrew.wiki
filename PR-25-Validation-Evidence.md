# PR 25 Validation Evidence — happy-dom 20.11.6 to 21.0.4

Change under review: the website devDependency happy-dom, from 20.11.6
to 21.0.4. Environment class for all dynamic tests: local, isolated,
network-limited, with loopback-only test targets and synthetic
hostnames. Results are reported as observed behaviour — versions,
configurations, and outcomes. Test code and reproduction steps are not
published, per this project's disclosure practice.

Every dynamic test process ran under a loopback-only networking
guard; the activation line recorded in the outputs is:

```text
EGRESS-GUARD ACTIVE (v2): loopback-only networking enforced for this process
```

## 1 Scope of the change under review

The pull request changes two files and nothing else: the dependency
manifest and its lockfile. Five lines added, five removed, in a single
commit by the dependency bot. The diff itself touches only the
happy-dom version entries:

```text
"files":[{"path":"website/package-lock.json","additions":4,"deletions":4,"changeType":"MODIFIED"},{"path":"website/package.json","additions":1,"deletions":1,"changeType":"MODIFIED"}]
"additions":5  "deletions":5  "changedFiles":2
"headRefOid":"6fa0a6f3d1c42b6879825e11079e19a6af4a074c"
```

```diff
--- a/website/package.json
     "fast-check": "4.6.0",
-    "happy-dom": "^20.11.6",
+    "happy-dom": "^21.0.4",
     "jscpd": "3.5.10",
```

No install scripts, workflow files, or configuration files change.

## 2 Advisory records and severities

Severity, affected range, and first patched version as published in
the GitHub Advisory Database:

| Advisory | Severity | Vulnerable versions | First patched |
| --- | --- | --- | --- |
| GHSA-834v-8h66-3h79 | high | >= 17.0.0, <= 21.0.3 | 21.0.4 |
| GHSA-c8p4-j97h-3vg8 | high | <= 20.14.6 | 21.0.0 |
| GHSA-5fpq-26gf-qwcr | medium | <= 20.14.5 | 20.14.6 |

```text
{"ghsa_id":"GHSA-834v-8h66-3h79","severity":"high","vulnerabilities":[{"package":"happy-dom","vulnerable_version_range":">= 17.0.0, <= 21.0.3","first_patched_version":"21.0.4"}]}
{"ghsa_id":"GHSA-c8p4-j97h-3vg8","severity":"high","vulnerabilities":[{"package":"happy-dom","vulnerable_version_range":"<= 20.14.6","first_patched_version":"21.0.0"}]}
{"ghsa_id":"GHSA-5fpq-26gf-qwcr","severity":"medium","vulnerabilities":[{"package":"happy-dom","vulnerable_version_range":"<= 20.14.5","first_patched_version":"20.14.6"}]}
```

happy-dom 20.11.6 is inside all three vulnerable ranges. 21.0.4 is at
or past all three first-patched versions.

## 3 ESM import alias (GHSA-834v-8h66-3h79)

Verdict: triggered on 20.11.6 with evaluation enabled, in all three
delivery variants; not triggered under this project's settings; not
triggered on 21.0.4 in either configuration. The observable effect of
a trigger is a marker set on the host global object from inside the
module (`hostMarkerSet`).

| Version | Configuration | inline | src | browser |
| --- | --- | --- | --- | --- |
| 20.11.6 | evaluation enabled | triggered | triggered | triggered |
| 20.11.6 | project settings | not triggered | not triggered | not triggered |
| 21.0.4 | evaluation enabled | not triggered | not triggered | not triggered |
| 21.0.4 | project settings | not triggered | not triggered | not triggered |

```text
# 20.11.6, evaluation enabled
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","variant":"inline","hostMarkerSet":true,"triggered":true}
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","variant":"src","hostMarkerSet":true,"triggered":true}
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","variant":"browser","hostMarkerSet":true,"triggered":true}
# 20.11.6, project settings
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","variant":"inline","hostMarkerSet":false,"triggered":false}
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","variant":"src","hostMarkerSet":false,"triggered":false}
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","variant":"browser","hostMarkerSet":false,"triggered":false}
# 21.0.4, evaluation enabled
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","variant":"inline","hostMarkerSet":false,"triggered":false}
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","variant":"src","hostMarkerSet":false,"triggered":false}
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","variant":"browser","hostMarkerSet":false,"triggered":false}
# 21.0.4, project settings
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","variant":"inline","hostMarkerSet":false,"triggered":false}
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","variant":"src","hostMarkerSet":false,"triggered":false}
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","variant":"browser","hostMarkerSet":false,"triggered":false}
```

## 4 SSRF (GHSA-c8p4-j97h-3vg8)

Verdict: triggered on 20.11.6 under library defaults — a loopback test
server received both predicted requests; not triggered under this
project's settings; not triggered on 21.0.4 in either configuration.

| Version | Configuration | Requests received | Reachable |
| --- | --- | --- | --- |
| 20.11.6 | defaults | stylesheet + iframe | yes |
| 20.11.6 | project settings | none | no |
| 21.0.4 | defaults | none | no |
| 21.0.4 | project settings | none | no |

```text
SSRF_RESULT {"probe":"ssrf","advisory":"GHSA-c8p4-j97h-3vg8","mode":"defaults","happyDomVersion":"20.11.6","requestsReceived":["GET /css-hit","GET /iframe-hit"],"reachable":true}
SSRF_RESULT {"probe":"ssrf","advisory":"GHSA-c8p4-j97h-3vg8","mode":"repo-settings","happyDomVersion":"20.11.6","requestsReceived":[],"reachable":false}
SSRF_RESULT {"probe":"ssrf","advisory":"GHSA-c8p4-j97h-3vg8","mode":"defaults","happyDomVersion":"21.0.4","requestsReceived":[],"reachable":false}
SSRF_RESULT {"probe":"ssrf","advisory":"GHSA-c8p4-j97h-3vg8","mode":"repo-settings","happyDomVersion":"21.0.4","requestsReceived":[],"reachable":false}
```

## 5 Cookie scope forgery (GHSA-5fpq-26gf-qwcr)

Verdict: dynamically tested. On 20.11.6 every forgery check fires in
both configurations — including this project's own settings, which do
not mitigate this flaw (unlike findings 3 and 4). On 21.0.4 no forgery
check fires in either configuration, and all controls behave.

| Check | 20.11.6 defaults | 20.11.6 project settings | 21.0.4 defaults | 21.0.4 project settings |
| --- | --- | --- | --- | --- |
| Unrelated Domain accepted and delivered to the victim origin | forged | forged | rejected | rejected |
| Public-suffix Domain accepted | forged | forged | rejected | rejected |
| Suffix match with no DNS-label boundary | forged | forged | not delivered | not delivered |
| document.cookie set cross-origin, visible at victim origin | forged | forged | not visible | not visible |

```text
# 20.11.6, defaults — forgery checks
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"acceptance-unrelated-domain","level":"container","settingOrigin":"https://attacker.test/","cookieDomain":"victim.test","stored":true,"deliveredToVictimOrigin":true,"forged":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"acceptance-public-suffix","level":"container","settingOrigin":"https://attacker.test/","cookieDomain":"test","stored":true,"deliveredToOtherTestOrigin":true,"forged":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"matching-suffix-host-no-label-boundary","level":"container","cookieDomain":"example.com","requestURL":"https://notexample.com/","delivered":true,"forged":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"document-cookie-cross-origin-domain","level":"document","mode":"defaults","setFromOrigin":"https://notexample.com/","cookieDomain":"example.com","visibleAtVictimOrigin":true,"documentCookieAtVictimOrigin":"docforged=FORGED","forged":true}
# 20.11.6, project settings — document-level check (container checks identical to defaults)
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"document-cookie-cross-origin-domain","level":"document","mode":"repo-settings","setFromOrigin":"https://notexample.com/","cookieDomain":"example.com","visibleAtVictimOrigin":true,"documentCookieAtVictimOrigin":"docforged=FORGED","forged":true}
# 21.0.4, defaults — forgery checks
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"acceptance-unrelated-domain","level":"container","settingOrigin":"https://attacker.test/","cookieDomain":"victim.test","stored":false,"deliveredToVictimOrigin":false,"forged":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"acceptance-public-suffix","level":"container","settingOrigin":"https://attacker.test/","cookieDomain":"test","stored":false,"deliveredToOtherTestOrigin":false,"forged":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"matching-suffix-host-no-label-boundary","level":"container","cookieDomain":"example.com","requestURL":"https://notexample.com/","delivered":false,"forged":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"document-cookie-cross-origin-domain","level":"document","mode":"defaults","setFromOrigin":"https://notexample.com/","cookieDomain":"example.com","visibleAtVictimOrigin":false,"documentCookieAtVictimOrigin":"","forged":false}
# host-only cookie control
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"control-host-only-cookie","level":"container","deliveredToOwnHost":true,"deliveredToSubdomain":true,"expectedOwn":true,"expectedSubdomain":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"control-host-only-cookie","level":"container","deliveredToOwnHost":true,"deliveredToSubdomain":false,"expectedOwn":true,"expectedSubdomain":false}
```

The project-settings run on 20.11.6 produced the same four `forged`
outcomes as the defaults run above; the project-settings run on
21.0.4 produced the same four non-forged outcomes. One control
deviation was also observed on 20.11.6: a host-only cookie (no Domain
attribute) was delivered to a subdomain, which it should not be;
21.0.4 keeps it on its own host. All other controls (exact host,
subdomain, unrelated host) behaved as expected on both versions.

## 6 Postinstall patch against 21.0.4

Verdict: the project's own postinstall patch cannot find its target
in 21.0.4. A normal install skips it and exits 0; a CI-mode install
exits 1 and fails. Against the 20.11.6 layout the same script reports
the target already patched and exits 0.

```text
--- local mode (CI unset) ---
patch-happy-dom-iframe: target code not found — happy-dom may have been updated.
  The patch is SKIPPED. If iframe-related tests fail, update the patch to match
  the new HTMLIFrameElement.js source. See: website/scripts/patch-happy-dom-iframe.mjs
EXIT_CODE=0
--- CI mode (CI=true) ---
patch-happy-dom-iframe: target code not found — happy-dom may have been updated.
  The patch is SKIPPED. If iframe-related tests fail, update the patch to match
  the new HTMLIFrameElement.js source. See: website/scripts/patch-happy-dom-iframe.mjs
EXIT_CODE=1
===== control: same script against v20 layout =====
patch-happy-dom-iframe: already patched, skipping.
EXIT_CODE=0
```

## 7 Disabled iframe behaviour

Verdict: the behaviour the patch exists to suppress is unchanged in
21.0.4. Under this project's settings, a disabled iframe load on the
unpatched new version emits exactly one error event and no load
event — identical to the unpatched old version.

```text
IFRAME_RESULT {"probe":"iframe-disabled-load","happyDomVersion":"21.0.4","settings":"repo-settings (disableIframePageLoading + handleDisabledFileLoadingAsSuccess)","iframeErrorEvents":1,"iframeLoadEvents":0,"consoleMentionsIframeFailure":true,"consoleExcerpt":"NotSupportedError: Failed to load iframe page [...]. Iframe page loading is disabled. [...]"}
IFRAME_RESULT {"probe":"iframe-disabled-load","happyDomVersion":"20.11.6","settings":"repo-settings (disableIframePageLoading + handleDisabledFileLoadingAsSuccess)","iframeErrorEvents":1,"iframeLoadEvents":0,"consoleMentionsIframeFailure":true,"consoleExcerpt":"NotSupportedError: Failed to load iframe page [...]. Iframe page loading is disabled. [...]"}
```

## 8 Frame iframe test scope

Verdict: the frame/iframe test scope — 28 files, 575 tests — run in
a single pass against the 21.0.4 install gives 572 passed and 3
failed. All 3 failures are in the frame relay suite
(`src/appFrame/frameRelay.test.ts`). As recorded in the run output:
in 'a frame whose document boots stays on its URL and gets init with
its relay' and in 'without a document, the frame loads its URL and
never falls back', the init message expected at the frame was never
sent (the assertions found `undefined`); in 'a URL load that never
boots (a proxy login page) falls back to srcdoc', the srcdoc
fallback was never set (the element's srcdoc stayed empty). The
mechanism is the §7 behaviour: on the unpatched library under this
project's settings, a disabled iframe load emits an error event and
no load event, so the load these tests wait on never completes as a
load. Controls on 20.11.6 attribute the failures to the missing
postinstall patch, not to the new version: with the patch applied the
same suite passes 35/35, and without it the same 3 tests fail
identically.

```text
 Test Files  1 failed | 27 passed (28)
      Tests  3 failed | 572 passed (575)
```

Recorded failure lines from the scope run (ANSI codes stripped):

```text
× a frame whose document boots stays on its URL and gets init with its relay 180ms
× a URL load that never boots (a proxy login page) falls back to srcdoc 11ms
× without a document, the frame loads its URL and never falls back 3ms
AssertionError: expected undefined to match object { capability: 'cap', …(2) }
AssertionError: expected '' to be '<meta http-equiv="Content-Security-Po…' // Object.is equality
AssertionError: expected undefined to match object { type: 'init', …(2) }
```

Controls, frame relay suite on 20.11.6:

```text
with the postinstall patch applied:
 Test Files  1 passed (1)
      Tests  35 passed (35)

without the patch:
 Test Files  1 failed (1)
      Tests  3 failed | 32 passed (35)
```

Literal result tokens from the scope run, as they appear in the
recorded output: `1 failed`, `27 passed`, `3 failed`, `572 passed`,
`(575)`; from the controls: `35 passed`, `32 passed`.
