# PR 25 Validation Evidence — happy-dom 20.11.6 to 21.0.4

Change under review: the website devDependency happy-dom, from 20.11.6
to 21.0.4. Environment class for all dynamic tests: local, isolated,
network-limited, with loopback-only test targets and synthetic
hostnames. Results are reported as observed behaviour — versions,
configurations, and outcomes. Test code and reproduction steps are not
published, per this project's disclosure practice.

**How to read the outputs.** Each block below is a recorded output,
reproduced in full. Three alterations only, each applied mechanically
and disclosed here: (1) in the test-runner outputs in section 8, ANSI
control sequences are stripped — no other character is changed;
(2) in section 7's console excerpts, a loopback address and local file
paths from the test environment are replaced with `[...]`; (3) in
sections 1 and 2, the recording files' own bookkeeping headers are
omitted — the platform records and the diff themselves are complete.
An earlier version of this page presented edited excerpts in the same
format as raw output; this revision replaces every excerpt with the
full recorded output it was drawn from.

**Networking guard.** Every dynamic test ran in a network-limited
environment with loopback-only test targets. The first recorded run
(section 4, first block) used the guard's first version: its self-test
failed in-process — the output shows an attempted connection to an
external test address leaving the process and being stopped by the
environment's network limits — and that run's activation line is the
first-version string `EGRESS-GUARD ACTIVE: loopback-only networking
enforced for this process`. The guard's second version was verified
by its own self-test (section 4, second block), which blocks every
connection class in-process, and was in force for the remaining runs;
its activation line is `EGRESS-GUARD ACTIVE (v2): loopback-only
networking enforced for this process`.

## 1 Scope of the change under review

The pull request changes two files and nothing else: the dependency
manifest and its lockfile. Five lines added, five removed, in a single
commit by the dependency bot. The diff itself touches only the
happy-dom version entries.

The complete diff, as returned by the platform API (recorded
2026-11-12). The API's metadata record for the pull request is not
reproduced: its URL fields embed the repository owner's account name
and its quoted commit message carries a support e-mail address,
neither of which this project publishes. The metadata's material
fields are the ones stated above; its recorded head is
`6fa0a6f3d1c42b6879825e11079e19a6af4a074c`.

```diff
diff --git a/website/package-lock.json b/website/package-lock.json
index 5704f288743c..4e145af8c3e6 100644
--- a/website/package-lock.json
+++ b/website/package-lock.json
@@ -113,7 +113,7 @@
         "eslint-plugin-jsx-a11y": "^6.10.2",
         "eslint-plugin-react-hooks": "7.0.1",
         "fast-check": "4.6.0",
-        "happy-dom": "^20.11.6",
+        "happy-dom": "^21.0.4",
         "jscpd": "3.5.10",
         "jsdom": "26.1.0",
         "msw": "2.12.14",
@@ -12423,9 +12423,9 @@
       "license": "MIT"
     },
     "node_modules/happy-dom": {
-      "version": "20.11.6",
-      "resolved": "https://registry.npmjs.org/happy-dom/-/happy-dom-20.11.6.tgz",
-      "integrity": "sha512-Hldbg8AdAa5a5oDcZpjqnGitp7JB0hqWmfv/8qr+kft4vzSD8BHsbdRfzYvL/0QcbKcURC/yyoygbeDQarPvYg==",
+      "version": "21.0.4",
+      "resolved": "https://registry.npmjs.org/happy-dom/-/happy-dom-21.0.4.tgz",
+      "integrity": "sha512-tFm+GaLBgo6o0awHnvHaNoraVo27qJ+2tZEtZ+cIa08hXbeitrxAJajLI05hsUy/2/YTKcUjQYzHe5mCcraLBw==",
       "dev": true,
       "license": "MIT",
       "dependencies": {
diff --git a/website/package.json b/website/package.json
index c8e4fe9e1e39..49f79ca493bf 100644
--- a/website/package.json
+++ b/website/package.json
@@ -179,7 +179,7 @@
     "eslint-plugin-jsx-a11y": "^6.10.2",
     "eslint-plugin-react-hooks": "7.0.1",
     "fast-check": "4.6.0",
-    "happy-dom": "^20.11.6",
+    "happy-dom": "^21.0.4",
     "jscpd": "3.5.10",
     "jsdom": "26.1.0",
     "msw": "2.12.14",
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

The three Advisory Database records in full, as returned by the
platform API (recorded 2026-11-12), including CVE identifiers and
CVSS scores:

```text
--- GHSA-834v-8h66-3h79 ---
{"cve_id":"CVE-2026-115895","cvss":8.8,"ghsa_id":"GHSA-834v-8h66-3h79","html_url":"https://github.com/advisories/GHSA-834v-8h66-3h79","published_at":"2026-10-23T22:06:13Z","severity":"high","summary":"Happy DOM: Incomplete fix for CVE-2026-33943: unsanitized import alias leads to host code execution","updated_at":"2026-10-23T22:06:14Z","vulnerabilities":[{"ecosystem":"npm","first_patched_version":"21.0.4","package":"happy-dom","vulnerable_version_range":"\u003e= 17.0.0, \u003c= 21.0.3"}]}

--- GHSA-c8p4-j97h-3vg8 ---
{"cve_id":"CVE-2026-118660","cvss":8.6,"ghsa_id":"GHSA-c8p4-j97h-3vg8","html_url":"https://github.com/advisories/GHSA-c8p4-j97h-3vg8","published_at":"2026-10-28T21:06:42Z","severity":"high","summary":"Happy DOM: SSRF via iframe and link stylesheet when parsing untrusted HTML","updated_at":"2026-10-28T21:06:43Z","vulnerabilities":[{"ecosystem":"npm","first_patched_version":"21.0.0","package":"happy-dom","vulnerable_version_range":"\u003c= 20.14.6"}]}

--- GHSA-5fpq-26gf-qwcr ---
{"cve_id":"CVE-2026-118661","cvss":6.5,"ghsa_id":"GHSA-5fpq-26gf-qwcr","html_url":"https://github.com/advisories/GHSA-5fpq-26gf-qwcr","published_at":"2026-10-28T21:06:13Z","severity":"medium","summary":"Happy DOM has cookie scope forgery: no DNS-label boundary on Domain= matching , attacker origin sets victim cookies","updated_at":"2026-10-28T21:06:14Z","vulnerabilities":[{"ecosystem":"npm","first_patched_version":"20.14.6","package":"happy-dom","vulnerable_version_range":"\u003c= 20.14.5"}]}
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

Complete recorded output of the confirmation run — all four
version/configuration cells, including the interleaved debug lines:

```text
===== ITEM 1: esm-probe-v4 (requoted backtick payload), egress guard on =====
##### v20 eval-enabled #####
EGRESS-GUARD ACTIVE (v2): loopback-only networking enforced for this process
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","variant":"inline","hostMarkerSet":true,"triggered":true}
ESM_DEBUG [inline] originRequests=["GET /dep.json"]
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","variant":"src","hostMarkerSet":true,"triggered":true}
ESM_DEBUG [src] originRequests=["GET /mod.mjs","GET /dep.json"]
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","variant":"browser","hostMarkerSet":true,"triggered":true}
ESM_DEBUG [browser] originRequests=["GET /page.html","GET /dep.json"]
EXIT=0
##### v20 repo-settings #####
EGRESS-GUARD ACTIVE (v2): loopback-only networking enforced for this process
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","variant":"inline","hostMarkerSet":false,"triggered":false}
ESM_DEBUG [inline] originRequests=[]
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","variant":"src","hostMarkerSet":false,"triggered":false}
ESM_DEBUG [src] originRequests=[]
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","variant":"browser","hostMarkerSet":false,"triggered":false}
ESM_DEBUG [browser] originRequests=[]
EXIT=0
##### v21 eval-enabled #####
EGRESS-GUARD ACTIVE (v2): loopback-only networking enforced for this process
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","variant":"inline","hostMarkerSet":false,"triggered":false}
ESM_DEBUG [inline] originRequests=["GET /dep.json"]
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","variant":"src","hostMarkerSet":false,"triggered":false}
ESM_DEBUG [src] originRequests=["GET /mod.mjs","GET /dep.json"]
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","variant":"browser","hostMarkerSet":false,"triggered":false}
ESM_DEBUG [browser] originRequests=["GET /page.html","GET /dep.json"]
EXIT=0
##### v21 repo-settings #####
EGRESS-GUARD ACTIVE (v2): loopback-only networking enforced for this process
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","variant":"inline","hostMarkerSet":false,"triggered":false}
ESM_DEBUG [inline] originRequests=[]
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","variant":"src","hostMarkerSet":false,"triggered":false}
ESM_DEBUG [src] originRequests=[]
ESM_RESULT {"probe":"esm-import-alias-v4","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","variant":"browser","hostMarkerSet":false,"triggered":false}
ESM_DEBUG [browser] originRequests=[]
EXIT=0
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

Method note: in the SSRF result lines, the version string is a label
set by the operator to name the install under test; the identity of
each install is held in the project's staging record.

Complete recorded output of the SSRF run — the guard's first version,
whose failed self-test opens the file:

```text
=== GUARD SELF-TEST (external TEST-NET address must be blocked in-process) ===
EGRESS-GUARD ACTIVE: loopback-only networking enforced for this process
GUARD FAILED: connect attempted
node:events:497
      throw er; // Unhandled 'error' event
      ^

Error: connect ETIMEDOUT 192.0.2.55:80
    at TCPConnectWrap.afterConnect [as oncomplete] (node:net:1638:16)
Emitted 'error' event on Socket instance at:
    at emitErrorNT (node:internal/streams/destroy:170:8)
    at emitErrorCloseNT (node:internal/streams/destroy:129:3)
    at process.processTicksAndRejections (node:internal/process/task_queues:89:21) {
  errno: -110,
  code: 'ETIMEDOUT',
  syscall: 'connect',
  address: '192.0.2.55',
  port: 80
}

Node.js v22.23.5
===== happy-dom 20.11.6 =====
--- ssrf defaults ---
EGRESS-GUARD ACTIVE: loopback-only networking enforced for this process
EGRESS-GUARD ACTIVE: loopback-only networking enforced for this process
SSRF_RESULT {"probe":"ssrf","advisory":"GHSA-c8p4-j97h-3vg8","mode":"defaults","happyDomVersion":"20.11.6","requestsReceived":["GET /css-hit","GET /iframe-hit"],"reachable":true}
--- ssrf repo-settings ---
EGRESS-GUARD ACTIVE: loopback-only networking enforced for this process
SSRF_RESULT {"probe":"ssrf","advisory":"GHSA-c8p4-j97h-3vg8","mode":"repo-settings","happyDomVersion":"20.11.6","requestsReceived":[],"reachable":false}
--- esm eval-enabled ---
EGRESS-GUARD ACTIVE: loopback-only networking enforced for this process
ESM_RESULT {"probe":"esm-import-alias","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","hostMarkerSet":false,"triggered":false}
--- esm repo-settings ---
EGRESS-GUARD ACTIVE: loopback-only networking enforced for this process
ESM_RESULT {"probe":"esm-import-alias","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","hostMarkerSet":false,"triggered":false}
EGRESS-GUARD ACTIVE: loopback-only networking enforced for this process
===== happy-dom 21.0.4 =====
--- ssrf defaults ---
EGRESS-GUARD ACTIVE: loopback-only networking enforced for this process
SSRF_RESULT {"probe":"ssrf","advisory":"GHSA-c8p4-j97h-3vg8","mode":"defaults","happyDomVersion":"21.0.4","requestsReceived":[],"reachable":false}
--- ssrf repo-settings ---
EGRESS-GUARD ACTIVE: loopback-only networking enforced for this process
SSRF_RESULT {"probe":"ssrf","advisory":"GHSA-c8p4-j97h-3vg8","mode":"repo-settings","happyDomVersion":"21.0.4","requestsReceived":[],"reachable":false}
--- esm eval-enabled ---
EGRESS-GUARD ACTIVE: loopback-only networking enforced for this process
ESM_RESULT {"probe":"esm-import-alias","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","hostMarkerSet":false,"triggered":false}
--- esm repo-settings ---
EGRESS-GUARD ACTIVE: loopback-only networking enforced for this process
ESM_RESULT {"probe":"esm-import-alias","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","hostMarkerSet":false,"triggered":false}
```

The guard's second-version self-test, recorded before the later
validation runs relied on it:

```text
=== GUARD SELF-TEST v2 (each must print BLOCKED) ===
EGRESS-GUARD BLOCK: net.connect -> 192.0.2.55
net.connect(port,host): BLOCKED (EGRESS_GUARD_BLOCK)
EGRESS-GUARD BLOCK: Socket#connect -> 192.0.2.55
Socket#connect: BLOCKED (EGRESS_GUARD_BLOCK)
EGRESS-GUARD BLOCK: net.createConnection -> 192.0.2.55
net.createConnection(opts): BLOCKED (EGRESS_GUARD_BLOCK)
EGRESS-GUARD BLOCK: http.get -> 192.0.2.55
http.get: BLOCKED (EGRESS_GUARD_BLOCK)
EGRESS-GUARD BLOCK: fetch -> 192.0.2.55
fetch: NOT-BLOCKED (no throw)
fetch: BLOCKED (EGRESS_GUARD_BLOCK)
=== ESM PROBE v2 ===
----- v20 eval-enabled -----
ESM_RESULT {"probe":"esm-import-alias","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","originRequests":["GET /dep.json"],"hostMarkerSet":false,"triggered":false}
----- v20 repo-settings -----
ESM_RESULT {"probe":"esm-import-alias","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","originRequests":[],"hostMarkerSet":false,"triggered":false}
----- v21 eval-enabled -----
ESM_RESULT {"probe":"esm-import-alias","advisory":"GHSA-834v-8h66-3h79","mode":"eval-enabled","originRequests":["GET /dep.json"],"hostMarkerSet":false,"triggered":false}
----- v21 repo-settings -----
ESM_RESULT {"probe":"esm-import-alias","advisory":"GHSA-834v-8h66-3h79","mode":"repo-settings","originRequests":[],"hostMarkerSet":false,"triggered":false}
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

Complete recorded output of the cookie probe — all four
version/configuration cells, including the project-settings sections
and the host-only control:

```text
===== ITEM 4: cookie-probe (GHSA-5fpq-26gf-qwcr), egress guard on =====
##### v20 defaults #####
EGRESS-GUARD ACTIVE (v2): loopback-only networking enforced for this process
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"acceptance-unrelated-domain","level":"container","settingOrigin":"https://attacker.test/","cookieDomain":"victim.test","stored":true,"deliveredToVictimOrigin":true,"forged":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"acceptance-public-suffix","level":"container","settingOrigin":"https://attacker.test/","cookieDomain":"test","stored":true,"deliveredToOtherTestOrigin":true,"forged":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"matching-suffix-host-no-label-boundary","level":"container","cookieDomain":"example.com","requestURL":"https://notexample.com/","delivered":true,"forged":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"control-exact-host","level":"container","cookieDomain":"example.com","requestURL":"https://example.com/","delivered":true,"expected":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"control-subdomain","level":"container","cookieDomain":"example.com","requestURL":"https://sub.example.com/","delivered":true,"expected":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"control-unrelated-host","level":"container","cookieDomain":"example.com","requestURL":"https://example.org/","delivered":false,"expected":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"control-host-only-cookie","level":"container","deliveredToOwnHost":true,"deliveredToSubdomain":true,"expectedOwn":true,"expectedSubdomain":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"document-cookie-cross-origin-domain","level":"document","mode":"defaults","setFromOrigin":"https://notexample.com/","cookieDomain":"example.com","visibleAtVictimOrigin":true,"documentCookieAtVictimOrigin":"docforged=FORGED","forged":true}
EXIT=0
##### v20 repo-settings #####
EGRESS-GUARD ACTIVE (v2): loopback-only networking enforced for this process
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"acceptance-unrelated-domain","level":"container","settingOrigin":"https://attacker.test/","cookieDomain":"victim.test","stored":true,"deliveredToVictimOrigin":true,"forged":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"acceptance-public-suffix","level":"container","settingOrigin":"https://attacker.test/","cookieDomain":"test","stored":true,"deliveredToOtherTestOrigin":true,"forged":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"matching-suffix-host-no-label-boundary","level":"container","cookieDomain":"example.com","requestURL":"https://notexample.com/","delivered":true,"forged":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"control-exact-host","level":"container","cookieDomain":"example.com","requestURL":"https://example.com/","delivered":true,"expected":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"control-subdomain","level":"container","cookieDomain":"example.com","requestURL":"https://sub.example.com/","delivered":true,"expected":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"control-unrelated-host","level":"container","cookieDomain":"example.com","requestURL":"https://example.org/","delivered":false,"expected":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"control-host-only-cookie","level":"container","deliveredToOwnHost":true,"deliveredToSubdomain":true,"expectedOwn":true,"expectedSubdomain":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"document-cookie-cross-origin-domain","level":"document","mode":"repo-settings","setFromOrigin":"https://notexample.com/","cookieDomain":"example.com","visibleAtVictimOrigin":true,"documentCookieAtVictimOrigin":"docforged=FORGED","forged":true}
EXIT=0
##### v21 defaults #####
EGRESS-GUARD ACTIVE (v2): loopback-only networking enforced for this process
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"acceptance-unrelated-domain","level":"container","settingOrigin":"https://attacker.test/","cookieDomain":"victim.test","stored":false,"deliveredToVictimOrigin":false,"forged":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"acceptance-public-suffix","level":"container","settingOrigin":"https://attacker.test/","cookieDomain":"test","stored":false,"deliveredToOtherTestOrigin":false,"forged":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"matching-suffix-host-no-label-boundary","level":"container","cookieDomain":"example.com","requestURL":"https://notexample.com/","delivered":false,"forged":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"control-exact-host","level":"container","cookieDomain":"example.com","requestURL":"https://example.com/","delivered":true,"expected":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"control-subdomain","level":"container","cookieDomain":"example.com","requestURL":"https://sub.example.com/","delivered":true,"expected":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"control-unrelated-host","level":"container","cookieDomain":"example.com","requestURL":"https://example.org/","delivered":false,"expected":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"control-host-only-cookie","level":"container","deliveredToOwnHost":true,"deliveredToSubdomain":false,"expectedOwn":true,"expectedSubdomain":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"document-cookie-cross-origin-domain","level":"document","mode":"defaults","setFromOrigin":"https://notexample.com/","cookieDomain":"example.com","visibleAtVictimOrigin":false,"documentCookieAtVictimOrigin":"","forged":false}
EXIT=0
##### v21 repo-settings #####
EGRESS-GUARD ACTIVE (v2): loopback-only networking enforced for this process
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"acceptance-unrelated-domain","level":"container","settingOrigin":"https://attacker.test/","cookieDomain":"victim.test","stored":false,"deliveredToVictimOrigin":false,"forged":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"acceptance-public-suffix","level":"container","settingOrigin":"https://attacker.test/","cookieDomain":"test","stored":false,"deliveredToOtherTestOrigin":false,"forged":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"matching-suffix-host-no-label-boundary","level":"container","cookieDomain":"example.com","requestURL":"https://notexample.com/","delivered":false,"forged":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"control-exact-host","level":"container","cookieDomain":"example.com","requestURL":"https://example.com/","delivered":true,"expected":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"control-subdomain","level":"container","cookieDomain":"example.com","requestURL":"https://sub.example.com/","delivered":true,"expected":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"control-unrelated-host","level":"container","cookieDomain":"example.com","requestURL":"https://example.org/","delivered":false,"expected":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"control-host-only-cookie","level":"container","deliveredToOwnHost":true,"deliveredToSubdomain":false,"expectedOwn":true,"expectedSubdomain":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"document-cookie-cross-origin-domain","level":"document","mode":"repo-settings","setFromOrigin":"https://notexample.com/","cookieDomain":"example.com","visibleAtVictimOrigin":false,"documentCookieAtVictimOrigin":"","forged":false}
EXIT=0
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

Recorded output of the patch script against the 21.0.4 install (both
install modes) and the 20.11.6 control:

```text
===== ITEM 2a: patch-happy-dom-iframe.mjs against v21 install =====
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

Recorded output of the iframe probe on both unpatched installs under
this project's settings:

```text
===== ITEM 2b: iframe probe, unpatched installs, repo settings =====
--- v21.0.4 unpatched ---
IFRAME_RESULT {"probe":"iframe-disabled-load","happyDomVersion":"21.0.4","settings":"repo-settings (disableIframePageLoading + handleDisabledFileLoadingAsSuccess)","iframeErrorEvents":1,"iframeLoadEvents":0,"consoleMentionsIframeFailure":true,"consoleExcerpt":"NotSupportedError: Failed to load iframe page [...]. Iframe page loading is disabled. [...]"}
--- v20.11.6 unpatched ---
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

Complete recorded output of the single full-scope run — all 28
frame/iframe test files against the 21.0.4 install:

```text
(!) Your Vite config uses features that are unsupported by `configLoader: 'native'`, which is planned to become the default in a future major version of Vite:
  - `__dirname` (vite.config.ts:209:35). Use `import.meta.dirname` instead
  - import "./src/lib/vendorPaths" without a file extension (vite.config.ts:23:8). Add the file extension
  - import "./vite.shared" without a file extension (vite.config.ts:27:42). Add the file extension
Set `VITE_CONFIG_NATIVE_IGNORE_WARNING=true` to suppress this warning.

 RUN  v4.1.12 /work/prhead/website

DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at ParentNodeUtility.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at HTMLBodyElement.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:510:27)
    at frame (/work/prhead/website/src/appFrame/frameRelay.test.ts:25:17)
    at /work/prhead/website/src/appFrame/frameRelay.test.ts:80:16
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at ParentNodeUtility.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at HTMLBodyElement.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:510:27)
    at frame (/work/prhead/website/src/appFrame/frameRelay.test.ts:25:17)
    at /work/prhead/website/src/appFrame/frameRelay.test.ts:108:16
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at ParentNodeUtility.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at HTMLBodyElement.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:510:27)
    at frame (/work/prhead/website/src/appFrame/frameRelay.test.ts:25:17)
    at /work/prhead/website/src/appFrame/frameRelay.test.ts:125:16
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at ParentNodeUtility.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at HTMLBodyElement.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:510:27)
    at frame (/work/prhead/website/src/appFrame/frameRelay.test.ts:25:17)
    at /work/prhead/website/src/appFrame/frameRelay.test.ts:135:16
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at ParentNodeUtility.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at HTMLBodyElement.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:510:27)
    at frame (/work/prhead/website/src/appFrame/frameRelay.test.ts:25:17)
    at /work/prhead/website/src/appFrame/frameRelay.test.ts:147:16
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at ParentNodeUtility.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at HTMLBodyElement.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:510:27)
    at frame (/work/prhead/website/src/appFrame/frameRelay.test.ts:25:17)
    at /work/prhead/website/src/appFrame/frameRelay.test.ts:148:19
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at ParentNodeUtility.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at HTMLBodyElement.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:510:27)
    at frame (/work/prhead/website/src/appFrame/frameRelay.test.ts:25:17)
    at /work/prhead/website/src/appFrame/frameRelay.test.ts:161:16
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at ParentNodeUtility.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at HTMLBodyElement.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:510:27)
    at frame (/work/prhead/website/src/appFrame/frameRelay.test.ts:25:17)
    at /work/prhead/website/src/appFrame/frameRelay.test.ts:175:16
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at ParentNodeUtility.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at HTMLBodyElement.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:510:27)
    at frame (/work/prhead/website/src/appFrame/frameRelay.test.ts:25:17)
    at /work/prhead/website/src/appFrame/frameRelay.test.ts:189:16
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at ParentNodeUtility.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at HTMLBodyElement.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:510:27)
    at frame (/work/prhead/website/src/appFrame/frameRelay.test.ts:25:17)
    at /work/prhead/website/src/appFrame/frameRelay.test.ts:205:16
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/app-frame/cards/linkPreviews/cards/f/t". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at loadMintedFrame (/work/prhead/website/src/appFrame/sandboxFrame.ts:184:8)
    at /work/prhead/website/src/appFrame/frameRelay.test.ts:223:5
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:1903:26
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/app-frame/cards/linkPreviews/cards/f/t". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at loadMintedFrame (/work/prhead/website/src/appFrame/sandboxFrame.ts:184:8)
    at /work/prhead/website/src/appFrame/frameRelay.test.ts:239:5
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:1903:26
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/app-frame/cards/linkPreviews/cards/f/t". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at loadMintedFrame (/work/prhead/website/src/appFrame/sandboxFrame.ts:184:8)
    at /work/prhead/website/src/appFrame/frameRelay.test.ts:297:5
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:1903:26
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/app-frame/cards/linkPreviews/cards/f/t". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at loadMintedFrame (/work/prhead/website/src/appFrame/sandboxFrame.ts:184:8)
    at /work/prhead/website/src/appFrame/frameRelay.test.ts:311:5
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:1903:26
 ❯ src/appFrame/frameRelay.test.ts (35 tests | 3 failed) 821ms
     ✓ /app-frame-fetch/cards/kv GET is the app own route 8ms
     ✓ /app-frame-fetch/cards/kv?x=1 POST is the app own route 1ms
     ✓ /apps/cards/ui/dist/link-preview.mjs GET is the app own route 1ms
     ✓ another app fetch route is refused 1ms
     ✓ another app UI file is refused 84ms
     ✓ a core API route is refused 1ms
     ✓ the dashboard API is refused 1ms
     ✓ a frame document is refused 1ms
     ✓ a dot segment out of the app is refused 2ms
     ✓ an encoded dot segment is refused 1ms
     ✓ dots before an encoded slash is refused 1ms
     ✓ an encoded slash is refused 0ms
     ✓ an encoded backslash is refused 0ms
     ✓ an encoded dot alone is refused 1ms
     ✓ a scheme-relative URL is refused 0ms
     ✓ an absolute URL is refused 0ms
     ✓ a backslash is refused 0ms
     ✓ a UI file written to is refused 0ms
     ✓ a method the fetch route refuses is refused 1ms
     ✓ a prefix that is not a segment is refused 0ms
     ✓ only headers the frame could have sent cross-origin 2ms
     ✓ sends exactly the path, method, headers and body, with the page cookies only 103ms
     ✓ streams the body: the head goes at once, chunks follow while the response stays open 79ms
     ✓ a fetch-route answer the gateway did not mark readable is a network error, as today 6ms
     ✓ another app path is refused without a request 3ms
     ✓ a message from another window, or with another nonce, is ignored 6ms
     ✓ in-flight requests are bounded 8ms
     ✓ a frame removed mid-stream has its request aborted without another message 83ms
     ✓ a string body is measured in UTF-8 bytes, so one under the cap is sent 205ms
     ✓ a frame that left the document is no longer served 3ms
     × a frame whose document boots stays on its URL and gets init with its relay 180ms
     × a URL load that never boots (a proxy login page) falls back to srcdoc 11ms
     ✓ the boot listener is gone once the frame booted and got init 4ms
     ✓ a frame removed before its first load leaves no boot listener behind 2ms
     × without a document, the frame loads its URL and never falls back 3ms
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:8080/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:5173/?_kcreload=2". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=2". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [onSetAttribute] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:258:27)
    at [setNamedItem] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/NamedNodeMap.js:178:77)
    at HTMLIFrameElement.setAttribute (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:594:73)
    at setValueForProperty (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:855:12)
    at updateDOMProperties (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:9738:7)
    at updateProperties (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:10143:3)
    at commitUpdate (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11047:3)
    at commitMutationEffectsOnFiber (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24428:19)
    at recursivelyTraverseMutationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24312:7)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:4321/". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:8080/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:8080/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:9223/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
 ✓ src/components/WidgetFrame.cov80.test.tsx (32 tests) 7611ms
     ✓ downloads the widget as a sanitized .html filename  1186ms
     ✓ opens a standalone wrapper document in a new tab  495ms
     ✓ expands, then collapses again from the backdrop  304ms
     ✓ a probe failure that is not a 404 leaves the widget unstarred and says so  397ms
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:5173/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:4200/app?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:5173/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:9223/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:5173/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:5173/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=2". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:4321/". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=2". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
 ✓ src/test/McpAppFrame.test.tsx (66 tests) 12820ms
     ✓ renders a sandboxed iframe WITHOUT allow-same-origin  788ms
     ✓ reveals array arguments as tool-input-partial, then the complete input, then the result  305ms
     ✓ notifies the app when the HOST expand button changes the mode  380ms
     ✓ re-notifies the app so the granted height cannot go stale  308ms
       ✓ holds the scroll lock until the LAST overlay releases it  397ms
     ✓ pushes a host-context-changed carrying the new theme when the user switches  301ms
     ✓ never pairs a new mode with the previous palette on a mode switch  309ms
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=2". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:5173/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:5173/". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:5173/". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:5173/". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:5173/". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks
[pane] iframe-mounted id=cd-1 port=7778 seq=0 src=http://localhost:7778/?token=<redacted>
[pane] watchdog-armed id=cd-1 port=7778 seq=0
[pane] auth-expired id=cd-1 spent=1

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks
[pane] remint id=cd-1 port=7778

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks
[pane] auth-expired id=cd-1 spent=2

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks
[pane] remint id=cd-1 port=7778

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks
[pane] load-timeout id=cd-1 port=7778 seq=0 afterMs=15000 frame=no-contentwindow

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks
[pane] port-probe id=cd-1 port=7778 verdict=reachable

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks
[pane] auth-expired id=cd-1 spent=3

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks
[pane] remint id=cd-1 port=7778

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks
[pane] remint-budget-exhausted id=cd-1 spent=3

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks
[pane] remint-budget-exhausted id=cd-1 spent=3

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks
[pane] remint-budget-exhausted id=cd-1 spent=3

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks
[pane] ready id=cd-1

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks
[pane] remint-budget-exhausted id=cd-1 spent=3

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks
[pane] watchdog-armed id=cd-1 port=7778 seq=0

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks
[pane] port-probe id=cd-1 port=7778 verdict=reachable

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks
[pane] retry id=cd-1 port=7778 frame=no-contentwindow

DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks
[pane] iframe-unmounted id=cd-1
[pane] iframe-mounted id=cd-1 port=7778 seq=1 src=http://localhost:7778/?token=<redacted>
[pane] watchdog-armed id=cd-1 port=7778 seq=1
[pane] warm id=cd-1 port=7778 via=retry

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks
[pane] auth-expired id=cd-1 spent=1

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks
[pane] remint id=cd-1 port=7778

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks
[pane] iframe-unmounted id=cd-1

DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > surfaces the error panel when the reactive budget runs out on a READY pane
[pane] iframe-mounted id=cd-1 port=7778 seq=0 src=http://localhost:7778/?token=<redacted>
[pane] watchdog-armed id=cd-1 port=7778 seq=0
[pane] ready id=cd-1

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > surfaces the error panel when the reactive budget runs out on a READY pane
[pane] auth-expired id=cd-1 spent=1

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > surfaces the error panel when the reactive budget runs out on a READY pane
[pane] remint id=cd-1 port=7778

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > surfaces the error panel when the reactive budget runs out on a READY pane
[pane] ready id=cd-1

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > surfaces the error panel when the reactive budget runs out on a READY pane
[pane] auth-expired id=cd-1 spent=2

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > surfaces the error panel when the reactive budget runs out on a READY pane
[pane] remint id=cd-1 port=7778

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > surfaces the error panel when the reactive budget runs out on a READY pane
[pane] ready id=cd-1

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > surfaces the error panel when the reactive budget runs out on a READY pane
[pane] auth-expired id=cd-1 spent=3

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > surfaces the error panel when the reactive budget runs out on a READY pane
[pane] remint id=cd-1 port=7778

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > surfaces the error panel when the reactive budget runs out on a READY pane
[pane] ready id=cd-1

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > surfaces the error panel when the reactive budget runs out on a READY pane
[pane] remint-budget-exhausted id=cd-1 spent=3

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > surfaces the error panel when the reactive budget runs out on a READY pane
[pane] watchdog-armed id=cd-1 port=7778 seq=0

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > surfaces the error panel when the reactive budget runs out on a READY pane
[pane] port-probe id=cd-1 port=7778 verdict=reachable

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > surfaces the error panel when the reactive budget runs out on a READY pane
[pane] iframe-unmounted id=cd-1

DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > does not spend the reactive budget on asks the rate guard drops
[pane] iframe-mounted id=cd-1 port=7778 seq=0 src=http://localhost:7778/?token=<redacted>
[pane] watchdog-armed id=cd-1 port=7778 seq=0
[pane] ready id=cd-1

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > does not spend the reactive budget on asks the rate guard drops
[pane] auth-expired id=cd-1 spent=1

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > does not spend the reactive budget on asks the rate guard drops
[pane] remint id=cd-1 port=7778

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > does not spend the reactive budget on asks the rate guard drops
[pane] auth-expired id=cd-1 spent=2

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > does not spend the reactive budget on asks the rate guard drops
[pane] remint id=cd-1 port=7778

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > does not spend the reactive budget on asks the rate guard drops
[pane] auth-expired id=cd-1 spent=3

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > does not spend the reactive budget on asks the rate guard drops
[pane] remint id=cd-1 port=7778

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > does not spend the reactive budget on asks the rate guard drops
[pane] remint-budget-exhausted id=cd-1 spent=3

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > does not spend the reactive budget on asks the rate guard drops
[pane] watchdog-armed id=cd-1 port=7778 seq=0

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > does not spend the reactive budget on asks the rate guard drops
[pane] port-probe id=cd-1 port=7778 verdict=reachable

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > does not spend the reactive budget on asks the rate guard drops
[pane] iframe-unmounted id=cd-1

DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > re-warming a pane restores its budget instead of failing on the first ask
[pane] iframe-mounted id=cd-1 port=7778 seq=0 src=http://localhost:7778/?token=<redacted>
[pane] watchdog-armed id=cd-1 port=7778 seq=0
[pane] ready id=cd-1

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > re-warming a pane restores its budget instead of failing on the first ask
[pane] auth-expired id=cd-1 spent=1

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > re-warming a pane restores its budget instead of failing on the first ask
[pane] remint id=cd-1 port=7778

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > re-warming a pane restores its budget instead of failing on the first ask
[pane] auth-expired id=cd-1 spent=2

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > re-warming a pane restores its budget instead of failing on the first ask
[pane] remint id=cd-1 port=7778

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > re-warming a pane restores its budget instead of failing on the first ask
[pane] auth-expired id=cd-1 spent=3

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > re-warming a pane restores its budget instead of failing on the first ask
[pane] remint id=cd-1 port=7778

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > re-warming a pane restores its budget instead of failing on the first ask
[pane] remint-budget-exhausted id=cd-1 spent=3

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > re-warming a pane restores its budget instead of failing on the first ask
[pane] watchdog-armed id=cd-1 port=7778 seq=0

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > re-warming a pane restores its budget instead of failing on the first ask
[pane] port-probe id=cd-1 port=7778 verdict=reachable

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > re-warming a pane restores its budget instead of failing on the first ask
[pane] iframe-unmounted id=cd-1

DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok2". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23894:9)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > re-warming a pane restores its budget instead of failing on the first ask
[pane] iframe-mounted id=cd-1 port=7778 seq=0 src=http://localhost:7778/?token=<redacted>

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > re-warming a pane restores its budget instead of failing on the first ask
[pane] watchdog-armed id=cd-1 port=7778 seq=0

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > re-warming a pane restores its budget instead of failing on the first ask
[pane] auth-expired id=cd-1 spent=1

DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [onSetAttribute] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:258:27)
    at [setNamedItem] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/NamedNodeMap.js:178:77)
    at HTMLIFrameElement.setAttribute (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:594:73)
    at setValueForProperty (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:855:12)
    at updateDOMProperties (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:9738:7)
    at updateProperties (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:10143:3)
    at commitUpdate (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11047:3)
    at commitMutationEffectsOnFiber (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24428:19)
    at recursivelyTraverseMutationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24312:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > re-warming a pane restores its budget instead of failing on the first ask
[pane] remint id=cd-1 port=7778

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > re-warming a pane restores its budget instead of failing on the first ask
[pane] iframe-unmounted id=cd-1

DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > ignores mc-switch-instance to an unknown target id even from a trusted origin
[pane] iframe-mounted id=cd-1 port=7778 seq=0 src=http://localhost:7778/?token=<redacted>

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > ignores mc-switch-instance to an unknown target id even from a trusted origin
[pane] iframe-unmounted id=cd-1

DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > ignores mc-switch-instance to a valid target from an untrusted origin
[pane] iframe-mounted id=cd-1 port=7778 seq=0 src=http://localhost:7778/?token=<redacted>

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > ignores mc-switch-instance to a valid target from an untrusted origin
[pane] iframe-unmounted id=cd-1

DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > surfaces the error panel with Retry when the pane never becomes ready (load watchdog)
[pane] iframe-mounted id=cd-1 port=7778 seq=0 src=http://localhost:7778/?token=<redacted>
[pane] watchdog-armed id=cd-1 port=7778 seq=0
[pane] load-timeout id=cd-1 port=7778 seq=0 afterMs=15000 frame=no-contentwindow

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > surfaces the error panel with Retry when the pane never becomes ready (load watchdog)
[pane] port-probe id=cd-1 port=7778 verdict=reachable

DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > surfaces the error panel with Retry when the pane never becomes ready (load watchdog)
[pane] iframe-unmounted id=cd-1

DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > names the unreachable port and the fix when this browser cannot reach the pane port
[pane] iframe-mounted id=cd-1 port=7778 seq=0 src=http://localhost:7778/?token=<redacted>
[pane] watchdog-armed id=cd-1 port=7778 seq=0
[pane] load-timeout id=cd-1 port=7778 seq=0 afterMs=15000 frame=no-contentwindow

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > names the unreachable port and the fix when this browser cannot reach the pane port
[pane] port-probe id=cd-1 port=7778 verdict=unreachable

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > names the unreachable port and the fix when this browser cannot reach the pane port
[pane] iframe-unmounted id=cd-1

DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > puts every crew pane port in one ssh line, and not the dashboard port
[pane] iframe-mounted id=cd-1 port=7778 seq=0 src=http://localhost:7778/?token=<redacted>
[pane] watchdog-armed id=cd-1 port=7778 seq=0
[pane] load-timeout id=cd-1 port=7778 seq=0 afterMs=15000 frame=no-contentwindow

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > puts every crew pane port in one ssh line, and not the dashboard port
[pane] port-probe id=cd-1 port=7778 verdict=unreachable

DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > puts every crew pane port in one ssh line, and not the dashboard port
[pane] iframe-unmounted id=cd-1

DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > keeps the existing timeout message when the port probe itself times out
[pane] iframe-mounted id=cd-1 port=7778 seq=0 src=http://localhost:7778/?token=<redacted>
[pane] watchdog-armed id=cd-1 port=7778 seq=0
[pane] load-timeout id=cd-1 port=7778 seq=0 afterMs=15000 frame=no-contentwindow

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > keeps the existing timeout message when the port probe itself times out
[pane] port-probe id=cd-1 port=7778 verdict=unknown

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > keeps the existing timeout message when the port probe itself times out
[pane] iframe-unmounted id=cd-1

DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > keeps the existing timeout message when the pane port answers
[pane] iframe-mounted id=cd-1 port=7778 seq=0 src=http://localhost:7778/?token=<redacted>
[pane] watchdog-armed id=cd-1 port=7778 seq=0
[pane] load-timeout id=cd-1 port=7778 seq=0 afterMs=15000 frame=no-contentwindow

DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > keeps the existing timeout message when the pane port answers
[pane] port-probe id=cd-1 port=7778 verdict=reachable

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > keeps the existing timeout message when the pane port answers
[pane] iframe-unmounted id=cd-1

DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > Retry after a load timeout force-reloads the iframe even for an identical token
[pane] iframe-mounted id=cd-1 port=7778 seq=0 src=http://localhost:7778/?token=<redacted>
[pane] watchdog-armed id=cd-1 port=7778 seq=0
[pane] load-timeout id=cd-1 port=7778 seq=0 afterMs=15000 frame=no-contentwindow

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > Retry after a load timeout force-reloads the iframe even for an identical token
[pane] port-probe id=cd-1 port=7778 verdict=reachable

DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > Retry after a load timeout force-reloads the iframe even for an identical token
[pane] retry id=cd-1 port=7778 frame=no-contentwindow
[pane] iframe-unmounted id=cd-1
[pane] iframe-mounted id=cd-1 port=7778 seq=1 src=http://localhost:7778/?token=<redacted>
[pane] watchdog-armed id=cd-1 port=7778 seq=1

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > Retry after a load timeout force-reloads the iframe even for an identical token
[pane] warm id=cd-1 port=7778 via=retry

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > Retry after a load timeout force-reloads the iframe even for an identical token
[pane] iframe-unmounted id=cd-1

DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok-0". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > still times out when a re-mint churns the token faster than the watchdog window
[pane] iframe-mounted id=cd-1 port=7778 seq=0 src=http://localhost:7778/?token=<redacted>
[pane] watchdog-armed id=cd-1 port=7778 seq=0

DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok-1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [onSetAttribute] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:258:27)
    at [setNamedItem] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/NamedNodeMap.js:178:77)
    at HTMLIFrameElement.setAttribute (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:594:73)
    at setValueForProperty (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:855:12)
    at updateDOMProperties (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:9738:7)
    at updateProperties (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:10143:3)
    at commitUpdate (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11047:3)
    at commitMutationEffectsOnFiber (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24428:19)
    at recursivelyTraverseMutationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24312:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok-2". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [onSetAttribute] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:258:27)
    at [setNamedItem] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/NamedNodeMap.js:178:77)
    at HTMLIFrameElement.setAttribute (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:594:73)
    at setValueForProperty (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:855:12)
    at updateDOMProperties (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:9738:7)
    at updateProperties (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:10143:3)
    at commitUpdate (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11047:3)
    at commitMutationEffectsOnFiber (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24428:19)
    at recursivelyTraverseMutationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24312:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > still times out when a re-mint churns the token faster than the watchdog window
[pane] load-timeout id=cd-1 port=7778 seq=0 afterMs=15000 frame=no-contentwindow

DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=2". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > still times out when a re-mint churns the token faster than the watchdog window
[pane] port-probe id=cd-1 port=7778 verdict=reachable

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > still times out when a re-mint churns the token faster than the watchdog window
[pane] iframe-unmounted id=cd-1

DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > a late mc-embedded-ready clears a timed-out verdict without Retry
[pane] iframe-mounted id=cd-1 port=7778 seq=0 src=http://localhost:7778/?token=<redacted>
[pane] watchdog-armed id=cd-1 port=7778 seq=0
[pane] load-timeout id=cd-1 port=7778 seq=0 afterMs=15000 frame=no-contentwindow

DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > a late mc-embedded-ready clears a timed-out verdict without Retry
[pane] port-probe id=cd-1 port=7778 verdict=reachable

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > a late mc-embedded-ready clears a timed-out verdict without Retry
[pane] ready id=cd-1

stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > a late mc-embedded-ready clears a timed-out verdict without Retry
[pane] iframe-unmounted id=cd-1

DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:5173/?_kcreload=2". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > journals the pane bundle's mc-embedded-boot stages from its tunnel origin, and only from a mapped origin
[pane] iframe-unmounted id=cd-1

DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7778/?token=tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:7790/?token=tok2". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [insertBefore] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:556:48)
    at [insertBefore] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1118:63)
    at HTMLDivElement.insertBefore (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:339:49)
    at insertBefore (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11088:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23939:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
stdout | src/test/InstancesViewport.paneLoad.test.tsx > InstancesViewport > attributes a boot from a pane warmed in the same tick, before the warm effect has flushed
[pane] iframe-unmounted id=cd-1
[pane] iframe-unmounted id=cd-2

 ✓ src/test/InstancesViewport.paneLoad.test.tsx (17 tests) 2887ms
     ✓ stops re-minting after MAX_REACTIVE_REMINTS unanswered mc-auth-expired asks  805ms
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at /work/prhead/website/src/test/WebPreviewPanel.frameBlocked.test.tsx:216:19
    at async file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:1903:20
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at /work/prhead/website/src/test/WebPreviewPanel.frameBlocked.test.tsx:238:19
    at async file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:1903:20
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
 ✓ src/test/WebPreviewPanel.frameBlocked.test.tsx (13 tests) 2707ms
     ✓ names the refusal, the refused origin and the way out above the frame  493ms
     ✓ shows the notice over a device-sized frame too  405ms
 ✓ src/test/WebPreviewPanel.test.tsx (110 tests) 33697ms
     ✓ shows the empty state with the allowed origins as quick picks before a URL is set  711ms
     ✓ enables back only after navigating to a second URL, and steps back  593ms
     ✓ loads a quick-pick port (isolated host)  497ms
     ✓ persists the URL per session and restores it on mount  415ms
     ✓ loads a URL fed externally via setSessionPreviewUrl (matching slot, isolated)  587ms
     ✓ rejects a NON-loopback chat-fed URL (loopback-only channel)  302ms
     ✓ reports a target that is this gateway instead of framing a blank page  319ms
     ✓ refuses a non-loopback http target as an outside address, before any embed question  480ms
     ✓ frames a loopback target on an https dashboard (http://127.0.0.1:9223/)  309ms
     ✓ frames a loopback target on an https dashboard (http://localhost:5173/)  307ms
     ✓ refuses a *.localhost target as a localhost name the list cannot admit, not as an outside address  372ms
     ✓ refuses a *.localhost name with loopback-fitting wording, not "not a local address"  392ms
     ✓ offers a one-click Allow for a loopback address outside the list, and writes the whole list back  300ms
     ✓ shows a "not reachable" state after the dev server stops responding, then auto-restores  475ms
     ✓ constrains the iframe to a device size when a mobile preset is picked  808ms
     ✓ device preset items carry menuitemradio semantics with aria-checked  607ms
     ✓ broadcasts preview-expand true/false as the expand button toggles  385ms
     ✓ an ALLOWED address opens in the native view; the iframe path stays for the rest  407ms
     ✓ never hands an unlisted or outside address to the native view  402ms
     ✓ the native address bar navigates only within the list  508ms
     ✓ closes the native view when its origin is removed from the list while it shows  387ms
     ✓ checks the page the native view moved to, not the one it opened on  509ms
     ✓ judges the page a link took the view to, not the one it opened on  390ms
     ✓ keeps the native view while its origin is still listed  310ms
     ✓ shows Annotate only when a native view is open AND the shell exposes the annotate bridge  503ms
     ✓ Esc pressed while a remote Crew hides the local one leaves its pick mode on  491ms
     ✓ an Esc that already stopped voice read-back leaves pick mode on  391ms
     ✓ a pick on the page opens the note editor here, focused; Enter keeps the note in the panel (never sent to the page)  592ms
     ✓ Esc on a fresh pick with nothing typed removes the pick on the page; a marker click (edit) reopens the editor prefilled  600ms
     ✓ Add to chat captures the page with markers and hands ChatPage a draft + the PNG for THIS slot; only noted picks go, notes stay  484ms
     ✓ keeps noted picks (detached) when the page navigated away; Add to chat works without a screenshot; re-Annotate continues numbering and keeps them  752ms
     ✓ a live pick whose id collides with a retained note is ignored, never aliasing the note  979ms
     ✓ a transient poll failure does not drop the notes; three in a row surface an error and pause  1276ms
     ✓ a refused overlay removal keeps the note (nothing vanishes from here before the page confirms)  593ms
     ✓ a pick abandoned with nothing typed is dropped when the next element is picked (list, count and draft agree)  807ms
     ✓ a noted pick the page stops reporting is kept as detached rather than losing its note  602ms
     ✓ a destroyed view (no_view) is treated like a vanished overlay: notes kept as detached  519ms
     ✓ picking another element while a note is half-typed keeps that draft as the first pick's note  785ms
     ✓ Clear asks once (restating the count) before wiping typed notes  901ms
     ✓ never shows or sends another session's notes after a session switch, and finds them again on return  706ms
     ✓ Done annotating → Annotate again keeps every pick and note  677ms
     ✓ a note still being typed when the page navigates away is kept, not lost  613ms
     ✓ survives a dashboard reload: notes are restored from sessionStorage for the same slot  616ms
     ✓ counts what is listed (picks, noted or not) -- the same rows Clear would wipe; only noted picks are sent  1073ms
     ✓ a failed stop is surfaced and leaves pick mode on for the poll to reconcile  308ms
     ✓ Add to chat still drafts when the stop fails, but reports it and leaves pick mode on  591ms
     ✓ an armed Clear does not carry over to another session  1222ms
     ✓ Add to chat mid-edit sends the text still open in the editor, not the previously saved note  884ms
     ✓ Add to chat acknowledges inline that nothing was sent yet  319ms
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=2". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://127.0.0.1:3000/?_kcreload=1". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
 ✓ src/test/WebPreviewPanel.frameHint.test.tsx (13 tests) 5495ms
     ✓ shows the hint for an ordinary framed dev server  890ms
     ✓ names its own category in words, and describes a class rather than this page  309ms
     ✓ carries the open-in-browser escape hatch the reader needs  303ms
     ✓ shows the hint for a device-sized frame too  991ms
     ✓ says nothing on the empty state, where there is no frame to be blank  401ms
     ✓ says nothing over the dashboard-origin card  304ms
     ✓ says nothing while the outside-address card has replaced the frame  576ms
     ✓ never disagrees with whether a frame is on screen  498ms
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
 ✓ src/test/WidgetFrame.test.tsx (42 tests) 10299ms
     ✓ serializes parent theme CSS vars into :root inside the iframe  579ms
     ✓ outer iframe frame uses bg-card (not bg-white) so dark themes do not flash white  310ms
     ✓ declares utf-8 charset (meta + Blob MIME) so popout does not mojibake  394ms
     ✓ escapes HTML-special characters in title via DOM API (not template literals)  398ms
     ✓ dispatches mc-widget-send CustomEvent when receiving mc-widget-action postMessage  489ms
     ✓ probes api.artifact on mount and caches 404 as unsaved  389ms
     ✓ still reveals on load rather than replacing the reveal with the promotion  491ms
     ✓ expanded: root is a flex column and the body wrapper/iframe form an unbroken height chain  305ms
stderr | src/test/ArtifactBody.iframeBlob.test.tsx
Warning: KaTeX doesn't work in quirks mode. Make sure your website has a suitable doctype.

stderr | src/test/agentPageFrames.test.tsx
Warning: KaTeX doesn't work in quirks mode. Make sure your website has a suitable doctype.

stderr | src/test/WidgetFrame.welcomeProfile.test.tsx > the welcome widget frame profile > keeps page scripts but names no CDN or remote origin in its CSP
Warning: An update to WidgetFrame inside a test was not wrapped in act(...).

When testing, code that causes React state updates should be wrapped into act(...):

act(() => {
  /* fire events that update state */
});
/* assert on the output */

This ensures that you're testing the behavior the user would see in the browser. Learn more at https://reactjs.org/link/wrap-tests-with-act
    at WidgetFrame (/work/prhead/website/src/components/WidgetFrame.tsx:108:24)
    at ThemeProvider (/work/prhead/website/src/hooks/useTheme.tsx:415:26)
    at QueryClientProvider (file:///work/prhead/website/node_modules/@tanstack/react-query/build/modern/QueryClientProvider.js:20:3)
Warning: An update to WidgetFrame inside a test was not wrapped in act(...).

When testing, code that causes React state updates should be wrapped into act(...):

act(() => {
  /* fire events that update state */
});
/* assert on the output */

This ensures that you're testing the behavior the user would see in the browser. Learn more at https://reactjs.org/link/wrap-tests-with-act
    at WidgetFrame (/work/prhead/website/src/components/WidgetFrame.tsx:108:24)
    at ThemeProvider (/work/prhead/website/src/hooks/useTheme.tsx:415:26)
    at QueryClientProvider (file:///work/prhead/website/node_modules/@tanstack/react-query/build/modern/QueryClientProvider.js:20:3)
Warning: An update to WidgetFrame inside a test was not wrapped in act(...).

When testing, code that causes React state updates should be wrapped into act(...):

act(() => {
  /* fire events that update state */
});
/* assert on the output */

This ensures that you're testing the behavior the user would see in the browser. Learn more at https://reactjs.org/link/wrap-tests-with-act
    at WidgetFrame (/work/prhead/website/src/components/WidgetFrame.tsx:108:24)
    at ThemeProvider (/work/prhead/website/src/hooks/useTheme.tsx:415:26)
    at QueryClientProvider (file:///work/prhead/website/node_modules/@tanstack/react-query/build/modern/QueryClientProvider.js:20:3)
Warning: An update to WidgetFrame inside a test was not wrapped in act(...).

When testing, code that causes React state updates should be wrapped into act(...):

act(() => {
  /* fire events that update state */
});
/* assert on the output */

This ensures that you're testing the behavior the user would see in the browser. Learn more at https://reactjs.org/link/wrap-tests-with-act
    at WidgetFrame (/work/prhead/website/src/components/WidgetFrame.tsx:108:24)
    at ThemeProvider (/work/prhead/website/src/hooks/useTheme.tsx:415:26)
    at QueryClientProvider (file:///work/prhead/website/node_modules/@tanstack/react-query/build/modern/QueryClientProvider.js:20:3)

DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
stderr | src/test/WidgetFrame.welcomeProfile.test.tsx > the chat widget frame profile is unchanged > still has its CDN script origins and link bridge
Warning: An update to WidgetFrame inside a test was not wrapped in act(...).

When testing, code that causes React state updates should be wrapped into act(...):

act(() => {
  /* fire events that update state */
});
/* assert on the output */

This ensures that you're testing the behavior the user would see in the browser. Learn more at https://reactjs.org/link/wrap-tests-with-act
    at WidgetFrame (/work/prhead/website/src/components/WidgetFrame.tsx:108:24)
    at ThemeProvider (/work/prhead/website/src/hooks/useTheme.tsx:415:26)
    at QueryClientProvider (file:///work/prhead/website/node_modules/@tanstack/react-query/build/modern/QueryClientProvider.js:20:3)
Warning: An update to WidgetFrame inside a test was not wrapped in act(...).

When testing, code that causes React state updates should be wrapped into act(...):

act(() => {
  /* fire events that update state */
});
/* assert on the output */

This ensures that you're testing the behavior the user would see in the browser. Learn more at https://reactjs.org/link/wrap-tests-with-act
    at WidgetFrame (/work/prhead/website/src/components/WidgetFrame.tsx:108:24)
    at ThemeProvider (/work/prhead/website/src/hooks/useTheme.tsx:415:26)
    at QueryClientProvider (file:///work/prhead/website/node_modules/@tanstack/react-query/build/modern/QueryClientProvider.js:20:3)
Warning: An update to WidgetFrame inside a test was not wrapped in act(...).

When testing, code that causes React state updates should be wrapped into act(...):

act(() => {
  /* fire events that update state */
});
/* assert on the output */

This ensures that you're testing the behavior the user would see in the browser. Learn more at https://reactjs.org/link/wrap-tests-with-act
    at WidgetFrame (/work/prhead/website/src/components/WidgetFrame.tsx:108:24)
    at ThemeProvider (/work/prhead/website/src/hooks/useTheme.tsx:415:26)
    at QueryClientProvider (file:///work/prhead/website/node_modules/@tanstack/react-query/build/modern/QueryClientProvider.js:20:3)
Warning: An update to WidgetFrame inside a test was not wrapped in act(...).

When testing, code that causes React state updates should be wrapped into act(...):

act(() => {
  /* fire events that update state */
});
/* assert on the output */

This ensures that you're testing the behavior the user would see in the browser. Learn more at https://reactjs.org/link/wrap-tests-with-act
    at WidgetFrame (/work/prhead/website/src/components/WidgetFrame.tsx:108:24)
    at ThemeProvider (/work/prhead/website/src/hooks/useTheme.tsx:415:26)
    at QueryClientProvider (file:///work/prhead/website/node_modules/@tanstack/react-query/build/modern/QueryClientProvider.js:20:3)

DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
[act-warnings] src/test/WidgetFrame.welcomeProfile.test.tsx: 8 act() warning(s) in a file outside integration/act-warning-baseline.json. First: Warning: An update to WidgetFrame inside a test was not wrapped in act(...). When testing, code that causes React state updates should be wrapped into act(...): act(() => { /* fire events that update state */ }); /* assert on the output */ This ensures that you're testing the behavior the user would
 ✓ src/test/WidgetFrame.welcomeProfile.test.tsx (7 tests) 1784ms
     ✓ keeps page scripts but names no CDN or remote origin in its CSP  502ms
     ✓ carries no link bridge, in the frame or in a popped-out tab  509ms
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:93:36
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:171:15
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:172:15
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:194:28
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:205:19
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:206:28
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:224:19
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:225:36
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:245:19
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:2025:60
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:246:28
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:2025:60
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:245:19
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:2025:60
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:246:28
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:2025:60
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:245:19
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:2025:60
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:246:28
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:2025:60
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:257:28
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:269:19
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:270:28
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:286:19
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:287:28
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:302:19
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:303:23
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:312:23
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:327:19
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at realFrame (/work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:35:17)
    at /work/prhead/website/src/hooks/useFrameLinkBridge.test.tsx:328:36
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
 ✓ src/hooks/useFrameLinkBridge.test.tsx (28 tests) 578ms
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
 ✓ src/test/ArtifactBody.iframeBlob.test.tsx (27 tests) 2511ms
     ✓ points the iframe at the minted document URL  393ms
     ✓ offers a retry instead of an eternal progress label when the mint fails  345ms
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
 ✓ src/test/agentPageFrames.test.tsx (13 tests) 3097ms
     ✓ grants scripts only, and mints its page without a link shim  485ms
     ✓ offers the Open button for a click it cannot tie to the frame, and the button opens  400ms
     ✓ offers the Open button for a click it cannot tie to the frame, and the button opens  474ms
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/test/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:793:58)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
 ✓ src/components/WidgetFrame.truncate.test.tsx (2 tests) 1512ms
     ✓ drops an emoji straddling the action-text cap without leaving a lone surrogate  1284ms
 ✓ src/test/widgetSrcdocVhFeedback.test.tsx (16 tests) 1212ms
 ✓ src/test/widgetSrcdocReporter.test.tsx (15 tests) 527ms
 ✓ src/test/widgetSrcdoc.test.ts (16 tests) 117ms
 ✓ src/apps/mochi/test/mochiWidgetFramePromotion.test.tsx (4 tests) 487ms
stderr | src/test/ArtifactBody.neverLoad.test.tsx
Warning: KaTeX doesn't work in quirks mode. Make sure your website has a suitable doctype.

DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLParser.parseEndOfStartTag (file:///work/prhead/website/node_modules/happy-dom/lib/html-parser/HTMLParser.js:489:53)
    at HTMLParser.parse (file:///work/prhead/website/node_modules/happy-dom/lib/html-parser/HTMLParser.js:213:34)
    at DOMParser.parseFromString (file:///work/prhead/website/node_modules/happy-dom/lib/dom-parser/DOMParser.js:27:68)
    at parse (/work/prhead/website/src/test/domFixture.ts:3:37)
    at setHtml (/work/prhead/website/src/test/domFixture.ts:8:25)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at ParentNodeUtility.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at ParentNodeUtility.replaceChildren (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:54:14)
    at HTMLBodyElement.replaceChildren (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:526:27)
    at setHtml (/work/prhead/website/src/test/domFixture.ts:8:6)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLParser.parseEndOfStartTag (file:///work/prhead/website/node_modules/happy-dom/lib/html-parser/HTMLParser.js:489:53)
    at HTMLParser.parse (file:///work/prhead/website/node_modules/happy-dom/lib/html-parser/HTMLParser.js:213:34)
    at DOMParser.parseFromString (file:///work/prhead/website/node_modules/happy-dom/lib/dom-parser/DOMParser.js:27:68)
    at parse (/work/prhead/website/src/test/domFixture.ts:3:37)
    at setHtml (/work/prhead/website/src/test/domFixture.ts:8:25)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at ParentNodeUtility.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at ParentNodeUtility.replaceChildren (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:54:14)
    at HTMLBodyElement.replaceChildren (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:526:27)
    at setHtml (/work/prhead/website/src/test/domFixture.ts:8:6)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLParser.parseEndOfStartTag (file:///work/prhead/website/node_modules/happy-dom/lib/html-parser/HTMLParser.js:489:53)
    at HTMLParser.parse (file:///work/prhead/website/node_modules/happy-dom/lib/html-parser/HTMLParser.js:213:34)
    at DOMParser.parseFromString (file:///work/prhead/website/node_modules/happy-dom/lib/dom-parser/DOMParser.js:27:68)
    at parse (/work/prhead/website/src/test/domFixture.ts:3:37)
    at setHtml (/work/prhead/website/src/test/domFixture.ts:8:25)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at ParentNodeUtility.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at ParentNodeUtility.replaceChildren (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:54:14)
    at HTMLBodyElement.replaceChildren (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:526:27)
    at setHtml (/work/prhead/website/src/test/domFixture.ts:8:6)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLParser.parseEndOfStartTag (file:///work/prhead/website/node_modules/happy-dom/lib/html-parser/HTMLParser.js:489:53)
    at HTMLParser.parse (file:///work/prhead/website/node_modules/happy-dom/lib/html-parser/HTMLParser.js:213:34)
    at DOMParser.parseFromString (file:///work/prhead/website/node_modules/happy-dom/lib/dom-parser/DOMParser.js:27:68)
    at parse (/work/prhead/website/src/test/domFixture.ts:3:37)
    at setHtml (/work/prhead/website/src/test/domFixture.ts:8:25)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at ParentNodeUtility.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at ParentNodeUtility.replaceChildren (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:54:14)
    at HTMLBodyElement.replaceChildren (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:526:27)
    at setHtml (/work/prhead/website/src/test/domFixture.ts:8:6)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLParser.parseEndOfStartTag (file:///work/prhead/website/node_modules/happy-dom/lib/html-parser/HTMLParser.js:489:53)
    at HTMLParser.parse (file:///work/prhead/website/node_modules/happy-dom/lib/html-parser/HTMLParser.js:213:34)
    at DOMParser.parseFromString (file:///work/prhead/website/node_modules/happy-dom/lib/dom-parser/DOMParser.js:27:68)
    at parse (/work/prhead/website/src/test/domFixture.ts:3:37)
    at setHtml (/work/prhead/website/src/test/domFixture.ts:8:25)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLBodyElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at ParentNodeUtility.append (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at ParentNodeUtility.replaceChildren (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:54:14)
    at HTMLBodyElement.replaceChildren (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:526:27)
    at setHtml (/work/prhead/website/src/test/domFixture.ts:8:6)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at ShadowRoot.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at /work/prhead/website/src/test/snapshotWalker.unreadableFrames.test.ts:76:10
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:1903:26
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:2326:20
    at new Promise (<anonymous>)
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at ShadowRoot.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at /work/prhead/website/src/test/snapshotWalker.unreadableFrames.test.ts:78:12
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:1903:26
    at file:///work/prhead/website/node_modules/@vitest/runner/dist/chunk-artifact.js:2326:20
    at new Promise (<anonymous>)
 ✓ src/test/snapshotWalker.unreadableFrames.test.ts (9 tests) 267ms
 ✓ src/apps/meetings/sketchSrcdoc.test.ts (51 tests) 326ms
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc123/1700000000.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
 ✓ src/test/ArtifactBody.neverLoad.test.tsx (2 tests) 693ms
     ✓ offers a Show artifact action when the frame never fires load  583ms
stderr | src/test/nativeNotifyEmbeddedPane.test.ts
Warning: KaTeX doesn't work in quirks mode. Make sure your website has a suitable doctype.

stderr | src/test/artifactFrame.test.tsx
Warning: KaTeX doesn't work in quirks mode. Make sure your website has a suitable doctype.

 ✓ src/appFrame/appFrame.test.ts (16 tests) 271ms
 ✓ src/test/nativeNotifyEmbeddedPane.test.ts (8 tests) 1285ms
     ✓ approval frame: no direct toast site remains; the feed still records the approval  381ms
     ✓ the pane's Settings switch follows a relayed hub opt-in while mounted (#20191)  503ms
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc/1.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc/1.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23951:9)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc/1.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/abc/1.mac". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChild (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11059:18)
    at insertOrAppendPlacementNode (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23941:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23883:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
 ✓ src/test/artifactFrame.test.tsx (7 tests) 280ms
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/first/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23894:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/first/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23894:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/first/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23894:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/first/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23894:9)
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/sandbox-doc/second/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23894:9)
    at commitReconciliationEffects (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:24630:7)
 ✓ src/test/useFrameSrc.test.tsx (10 tests) 305ms
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/proxy/kirocrew/sandbox-doc/first/tok". Iframe page loading is disabled.
    at #loadPage (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:334:27)
    at [connectedToDocument] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:801:53)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:421:45)
    at [appendChild] (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/element/Element.js:1102:62)
    at HTMLDivElement.appendChild (file:///work/prhead/website/node_modules/happy-dom/lib/nodes/node/Node.js:314:48)
    at appendChildToContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:11069:16)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23914:7)
    at insertOrAppendPlacementNodeIntoContainer (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23920:7)
    at commitPlacement (/work/prhead/website/node_modules/react-dom/cjs/react-dom.development.js:23894:9)
 ✓ src/test/useFrameSrc.basePath.test.tsx (1 test) 110ms
 ✓ src/test/useFrameAliveRecovery.test.tsx (2 tests) 406ms
 ✓ src/lib/embedded.cov80.test.ts (3 tests) 21ms
 ✓ src/test/widgetSrcdocOverlay.test.ts (10 tests) 174ms

⎯⎯⎯⎯⎯⎯⎯ Failed Tests 3 ⎯⎯⎯⎯⎯⎯⎯

 FAIL  src/appFrame/frameRelay.test.ts > loadMintedFrame: by URL first, srcdoc only when the URL load is not the gateway document > a frame whose document boots stays on its URL and gets init with its relay
AssertionError: expected undefined to match object { capability: 'cap', …(2) }

- Expected:
{
  "base": "",
  "capability": "cap",
  "theme": "light",
}

+ Received:
undefined

 ❯ src/appFrame/frameRelay.test.ts:230:18
    228|     expect(el.srcdoc).toBe('')
    229|     const init = sentTo(el).find((m) => m.type === 'init')
    230|     expect(init).toMatchObject({ capability: 'cap', theme: 'light', ba…
       |                  ^
    231|     expect(String(init?.relay)).toMatch(/^[0-9a-f]{32}$/)
    232|     vi.useRealTimers()

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/3]⎯

 FAIL  src/appFrame/frameRelay.test.ts > loadMintedFrame: by URL first, srcdoc only when the URL load is not the gateway document > a URL load that never boots (a proxy login page) falls back to srcdoc
AssertionError: expected '' to be '<meta http-equiv="Content-Security-Po…' // Object.is equality

- Expected
+ Received

- <meta http-equiv="Content-Security-Policy" content="script-src http://localhost:6776 'nonce-N'; connect-src http://localhost:6776">

 ❯ src/appFrame/frameRelay.test.ts:244:23
    242|     expect(sentTo(el).find((m) => m.type === 'init')).toBeUndefined()
    243|     await vi.advanceTimersByTimeAsync(BOOT_GRACE_MS)
    244|     expect(el.srcdoc).toBe(`<meta http-equiv="Content-Security-Policy"…
       |                       ^
    245|     await vi.advanceTimersByTimeAsync(0)
    246|     if (!sentTo(el).some((m) => m.type === 'init')) load(el)

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[2/3]⎯

 FAIL  src/appFrame/frameRelay.test.ts > loadMintedFrame: by URL first, srcdoc only when the URL load is not the gateway document > without a document, the frame loads its URL and never falls back
AssertionError: expected undefined to match object { type: 'init', …(2) }

- Expected:
{
  "capability": "cap",
  "theme": "light",
  "type": "init",
}

+ Received:
undefined

 ❯ src/appFrame/frameRelay.test.ts:314:55
    312|     await vi.advanceTimersByTimeAsync(BOOT_GRACE_MS * 2)
    313|     expect(el.getAttribute('src')).toBe(MINTED.frame)
    314|     expect(sentTo(el).find((m) => m.type === 'init')).toMatchObject({ …
       |                                                       ^
    315|     vi.useRealTimers()
    316|   })

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[3/3]⎯


 Test Files  1 failed | 27 passed (28)
      Tests  3 failed | 572 passed (575)
   Start at  11:30:24
   Duration  145.46s (transform 52.24s, setup 91.03s, import 144.68s, tests 92.30s, environment 72.51s)
```

Control — the frame relay suite on 20.11.6 with the postinstall
patch applied; complete recorded output:

```text
(!) Your Vite config uses features that are unsupported by `configLoader: 'native'`, which is planned to become the default in a future major version of Vite:
  - `__dirname` (vite.config.ts:209:35). Use `import.meta.dirname` instead
  - import "./src/lib/vendorPaths" without a file extension (vite.config.ts:23:8). Add the file extension
  - import "./vite.shared" without a file extension (vite.config.ts:27:42). Add the file extension
Set `VITE_CONFIG_NATIVE_IGNORE_WARNING=true` to suppress this warning.

 RUN  v4.1.12 /work/main/website

 ✓ src/appFrame/frameRelay.test.ts (35 tests) 112ms

 Test Files  1 passed (1)
      Tests  35 passed (35)
   Start at  05:25:32
   Duration  2.51s (transform 1.06s, setup 1.53s, import 127ms, tests 112ms, environment 506ms)

VITEST_EXIT=0
```

Control — the same suite on 20.11.6 without the patch; complete
recorded output:

```text
(!) Your Vite config uses features that are unsupported by `configLoader: 'native'`, which is planned to become the default in a future major version of Vite:
  - `__dirname` (vite.config.ts:209:35). Use `import.meta.dirname` instead
  - import "./src/lib/vendorPaths" without a file extension (vite.config.ts:23:8). Add the file extension
  - import "./vite.shared" without a file extension (vite.config.ts:27:42). Add the file extension
Set `VITE_CONFIG_NATIVE_IGNORE_WARNING=true` to suppress this warning.

 RUN  v4.1.12 /work/main/website

DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:333:27)
    at [connectedToDocument] (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:794:53)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:413:45)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:1072:62)
    at HTMLBodyElement.appendChild (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:306:48)
    at ParentNodeUtility.append (file:///work/main/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at HTMLBodyElement.append (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:502:27)
    at frame (/work/main/website/src/appFrame/frameRelay.test.ts:25:17)
    at /work/main/website/src/appFrame/frameRelay.test.ts:80:16
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:333:27)
    at [connectedToDocument] (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:794:53)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:413:45)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:1072:62)
    at HTMLBodyElement.appendChild (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:306:48)
    at ParentNodeUtility.append (file:///work/main/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at HTMLBodyElement.append (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:502:27)
    at frame (/work/main/website/src/appFrame/frameRelay.test.ts:25:17)
    at /work/main/website/src/appFrame/frameRelay.test.ts:108:16
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:333:27)
    at [connectedToDocument] (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:794:53)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:413:45)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:1072:62)
    at HTMLBodyElement.appendChild (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:306:48)
    at ParentNodeUtility.append (file:///work/main/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at HTMLBodyElement.append (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:502:27)
    at frame (/work/main/website/src/appFrame/frameRelay.test.ts:25:17)
    at /work/main/website/src/appFrame/frameRelay.test.ts:125:16
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:333:27)
    at [connectedToDocument] (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:794:53)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:413:45)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:1072:62)
    at HTMLBodyElement.appendChild (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:306:48)
    at ParentNodeUtility.append (file:///work/main/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at HTMLBodyElement.append (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:502:27)
    at frame (/work/main/website/src/appFrame/frameRelay.test.ts:25:17)
    at /work/main/website/src/appFrame/frameRelay.test.ts:135:16
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:333:27)
    at [connectedToDocument] (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:794:53)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:413:45)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:1072:62)
    at HTMLBodyElement.appendChild (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:306:48)
    at ParentNodeUtility.append (file:///work/main/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at HTMLBodyElement.append (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:502:27)
    at frame (/work/main/website/src/appFrame/frameRelay.test.ts:25:17)
    at /work/main/website/src/appFrame/frameRelay.test.ts:147:16
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:333:27)
    at [connectedToDocument] (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:794:53)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:413:45)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:1072:62)
    at HTMLBodyElement.appendChild (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:306:48)
    at ParentNodeUtility.append (file:///work/main/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at HTMLBodyElement.append (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:502:27)
    at frame (/work/main/website/src/appFrame/frameRelay.test.ts:25:17)
    at /work/main/website/src/appFrame/frameRelay.test.ts:148:19
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:333:27)
    at [connectedToDocument] (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:794:53)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:413:45)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:1072:62)
    at HTMLBodyElement.appendChild (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:306:48)
    at ParentNodeUtility.append (file:///work/main/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at HTMLBodyElement.append (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:502:27)
    at frame (/work/main/website/src/appFrame/frameRelay.test.ts:25:17)
    at /work/main/website/src/appFrame/frameRelay.test.ts:161:16
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:333:27)
    at [connectedToDocument] (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:794:53)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:413:45)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:1072:62)
    at HTMLBodyElement.appendChild (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:306:48)
    at ParentNodeUtility.append (file:///work/main/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at HTMLBodyElement.append (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:502:27)
    at frame (/work/main/website/src/appFrame/frameRelay.test.ts:25:17)
    at /work/main/website/src/appFrame/frameRelay.test.ts:175:16
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:333:27)
    at [connectedToDocument] (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:794:53)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:413:45)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:1072:62)
    at HTMLBodyElement.appendChild (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:306:48)
    at ParentNodeUtility.append (file:///work/main/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at HTMLBodyElement.append (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:502:27)
    at frame (/work/main/website/src/appFrame/frameRelay.test.ts:25:17)
    at /work/main/website/src/appFrame/frameRelay.test.ts:189:16
DOMException [NotSupportedError]: Failed to load iframe page "about:blank". Iframe page loading is disabled.
    at #loadPage (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:333:27)
    at [connectedToDocument] (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:794:53)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:413:45)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:1072:62)
    at HTMLBodyElement.appendChild (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:306:48)
    at ParentNodeUtility.append (file:///work/main/website/node_modules/happy-dom/lib/nodes/parent-node/ParentNodeUtility.js:19:28)
    at HTMLBodyElement.append (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:502:27)
    at frame (/work/main/website/src/appFrame/frameRelay.test.ts:25:17)
    at /work/main/website/src/appFrame/frameRelay.test.ts:205:16
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/app-frame/cards/linkPreviews/cards/f/t". Iframe page loading is disabled.
    at #loadPage (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:333:27)
    at [connectedToDocument] (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:794:53)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:413:45)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:1072:62)
    at HTMLBodyElement.appendChild (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:306:48)
    at loadMintedFrame (/work/main/website/src/appFrame/sandboxFrame.ts:184:8)
    at /work/main/website/src/appFrame/frameRelay.test.ts:223:5
    at file:///work/main/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
    at file:///work/main/website/node_modules/@vitest/runner/dist/chunk-artifact.js:1903:26
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/app-frame/cards/linkPreviews/cards/f/t". Iframe page loading is disabled.
    at #loadPage (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:333:27)
    at [connectedToDocument] (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:794:53)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:413:45)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:1072:62)
    at HTMLBodyElement.appendChild (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:306:48)
    at loadMintedFrame (/work/main/website/src/appFrame/sandboxFrame.ts:184:8)
    at /work/main/website/src/appFrame/frameRelay.test.ts:239:5
    at file:///work/main/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
    at file:///work/main/website/node_modules/@vitest/runner/dist/chunk-artifact.js:1903:26
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/app-frame/cards/linkPreviews/cards/f/t". Iframe page loading is disabled.
    at #loadPage (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:333:27)
    at [connectedToDocument] (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:794:53)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:413:45)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:1072:62)
    at HTMLDivElement.appendChild (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:306:48)
    at loadMintedFrame (/work/main/website/src/appFrame/sandboxFrame.ts:184:8)
    at /work/main/website/src/appFrame/frameRelay.test.ts:297:5
    at file:///work/main/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
    at file:///work/main/website/node_modules/@vitest/runner/dist/chunk-artifact.js:1903:26
DOMException [NotSupportedError]: Failed to load iframe page "http://localhost:6776/app-frame/cards/linkPreviews/cards/f/t". Iframe page loading is disabled.
    at #loadPage (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:333:27)
    at [connectedToDocument] (file:///work/main/website/node_modules/happy-dom/lib/nodes/html-iframe-element/HTMLIFrameElement.js:230:23)
    at [connectedToNode] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:794:53)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:413:45)
    at [appendChild] (file:///work/main/website/node_modules/happy-dom/lib/nodes/element/Element.js:1072:62)
    at HTMLBodyElement.appendChild (file:///work/main/website/node_modules/happy-dom/lib/nodes/node/Node.js:306:48)
    at loadMintedFrame (/work/main/website/src/appFrame/sandboxFrame.ts:184:8)
    at /work/main/website/src/appFrame/frameRelay.test.ts:311:5
    at file:///work/main/website/node_modules/@vitest/runner/dist/chunk-artifact.js:302:11
    at file:///work/main/website/node_modules/@vitest/runner/dist/chunk-artifact.js:1903:26
 ❯ src/appFrame/frameRelay.test.ts (35 tests | 3 failed) 84ms
     ✓ /app-frame-fetch/cards/kv GET is the app own route 3ms
     ✓ /app-frame-fetch/cards/kv?x=1 POST is the app own route 0ms
     ✓ /apps/cards/ui/dist/link-preview.mjs GET is the app own route 0ms
     ✓ another app fetch route is refused 2ms
     ✓ another app UI file is refused 0ms
     ✓ a core API route is refused 0ms
     ✓ the dashboard API is refused 0ms
     ✓ a frame document is refused 0ms
     ✓ a dot segment out of the app is refused 1ms
     ✓ an encoded dot segment is refused 0ms
     ✓ dots before an encoded slash is refused 0ms
     ✓ an encoded slash is refused 0ms
     ✓ an encoded backslash is refused 0ms
     ✓ an encoded dot alone is refused 0ms
     ✓ a scheme-relative URL is refused 0ms
     ✓ an absolute URL is refused 0ms
     ✓ a backslash is refused 0ms
     ✓ a UI file written to is refused 0ms
     ✓ a method the fetch route refuses is refused 0ms
     ✓ a prefix that is not a segment is refused 0ms
     ✓ only headers the frame could have sent cross-origin 1ms
     ✓ sends exactly the path, method, headers and body, with the page cookies only 9ms
     ✓ streams the body: the head goes at once, chunks follow while the response stays open 6ms
     ✓ a fetch-route answer the gateway did not mark readable is a network error, as today 3ms
     ✓ another app path is refused without a request 2ms
     ✓ a message from another window, or with another nonce, is ignored 2ms
     ✓ in-flight requests are bounded 3ms
     ✓ a frame removed mid-stream has its request aborted without another message 3ms
     ✓ a string body is measured in UTF-8 bytes, so one under the cap is sent 20ms
     ✓ a frame that left the document is no longer served 2ms
     × a frame whose document boots stays on its URL and gets init with its relay 7ms
     × a URL load that never boots (a proxy login page) falls back to srcdoc 2ms
     ✓ the boot listener is gone once the frame booted and got init 3ms
     ✓ a frame removed before its first load leaves no boot listener behind 2ms
     × without a document, the frame loads its URL and never falls back 1ms

⎯⎯⎯⎯⎯⎯⎯ Failed Tests 3 ⎯⎯⎯⎯⎯⎯⎯

 FAIL  src/appFrame/frameRelay.test.ts > loadMintedFrame: by URL first, srcdoc only when the URL load is not the gateway document > a frame whose document boots stays on its URL and gets init with its relay
AssertionError: expected undefined to match object { capability: 'cap', …(2) }

- Expected:
{
  "base": "",
  "capability": "cap",
  "theme": "light",
}

+ Received:
undefined

 ❯ src/appFrame/frameRelay.test.ts:230:18
    228|     expect(el.srcdoc).toBe('')
    229|     const init = sentTo(el).find((m) => m.type === 'init')
    230|     expect(init).toMatchObject({ capability: 'cap', theme: 'light', ba…
       |                  ^
    231|     expect(String(init?.relay)).toMatch(/^[0-9a-f]{32}$/)
    232|     vi.useRealTimers()

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/3]⎯

 FAIL  src/appFrame/frameRelay.test.ts > loadMintedFrame: by URL first, srcdoc only when the URL load is not the gateway document > a URL load that never boots (a proxy login page) falls back to srcdoc
AssertionError: expected '' to be '<meta http-equiv="Content-Security-Po…' // Object.is equality

- Expected
+ Received

- <meta http-equiv="Content-Security-Policy" content="script-src http://localhost:6776 'nonce-N'; connect-src http://localhost:6776">

 ❯ src/appFrame/frameRelay.test.ts:244:23
    242|     expect(sentTo(el).find((m) => m.type === 'init')).toBeUndefined()
    243|     await vi.advanceTimersByTimeAsync(BOOT_GRACE_MS)
    244|     expect(el.srcdoc).toBe(`<meta http-equiv="Content-Security-Policy"…
       |                       ^
    245|     await vi.advanceTimersByTimeAsync(0)
    246|     if (!sentTo(el).some((m) => m.type === 'init')) load(el)

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[2/3]⎯

 FAIL  src/appFrame/frameRelay.test.ts > loadMintedFrame: by URL first, srcdoc only when the URL load is not the gateway document > without a document, the frame loads its URL and never falls back
AssertionError: expected undefined to match object { type: 'init', …(2) }

- Expected:
{
  "capability": "cap",
  "theme": "light",
  "type": "init",
}

+ Received:
undefined

 ❯ src/appFrame/frameRelay.test.ts:314:55
    312|     await vi.advanceTimersByTimeAsync(BOOT_GRACE_MS * 2)
    313|     expect(el.getAttribute('src')).toBe(MINTED.frame)
    314|     expect(sentTo(el).find((m) => m.type === 'init')).toMatchObject({ …
       |                                                       ^
    315|     vi.useRealTimers()
    316|   })

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[3/3]⎯


 Test Files  1 failed (1)
      Tests  3 failed | 32 passed (35)
   Start at  05:25:09
   Duration  2.38s (transform 1.01s, setup 1.57s, import 57ms, tests 84ms, environment 458ms)

VITEST_EXIT=1
```
