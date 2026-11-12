# Evidence — KiroCrew PR #25 — Cookie

Subject page: [Evidence-PR-25](https://github.com/prinny/KiroCrew/wiki/Evidence-PR-25) · Head SHA: `6fa0a6f3d1c42b6879825e11079e19a6af4a074c` · Pipeline run: 43216834852

## Claim 9: Cookie scope on 20.11.6 (defaults)

**Result: MATCH.** Cookie-scope probe (GHSA-5fpq-26gf-qwcr) on happy-dom 20.11.6 with default settings: forgery observed in 4 checks (acceptance-public-suffix, acceptance-unrelated-domain, document-cookie-cross-origin-domain, matching-suffix-host-no-label-boundary); host-only cookie delivered to own host: true, to subdomain: true.

| | |
|---|---|
| Expected | forgery in 4 checks; host-only cookie leaks to subdomain |
| Observed | forgery in 4 checks; host-only cookie delivered to own host: true, to subdomain: true |

```text
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"acceptance-unrelated-domain","level":"container","settingOrigin":"https://attacker.test/","cookieDomain":"victim.test","stored":true,"deliveredToVictimOrigin":true,"forged":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"acceptance-public-suffix","level":"container","settingOrigin":"https://attacker.test/","cookieDomain":"test","stored":true,"deliveredToOtherTestOrigin":true,"forged":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"matching-suffix-host-no-label-boundary","level":"container","cookieDomain":"example.com","requestURL":"https://notexample.com/","delivered":true,"forged":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"control-exact-host","level":"container","cookieDomain":"example.com","requestURL":"https://example.com/","delivered":true,"expected":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"control-subdomain","level":"container","cookieDomain":"example.com","requestURL":"https://sub.example.com/","delivered":true,"expected":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"control-unrelated-host","level":"container","cookieDomain":"example.com","requestURL":"https://example.org/","delivered":false,"expected":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"control-host-only-cookie","level":"container","deliveredToOwnHost":true,"deliveredToSubdomain":true,"expectedOwn":true,"expectedSubdomain":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"document-cookie-cross-origin-domain","level":"document","mode":"defaults","setFromOrigin":"https://notexample.com/","cookieDomain":"example.com","visibleAtVictimOrigin":true,"documentCookieAtVictimOrigin":"docforged=FORGED","forged":true}
```

## Claim 10: Cookie scope on 20.11.6 (repo-settings)

**Result: MATCH.** Cookie-scope probe (GHSA-5fpq-26gf-qwcr) on happy-dom 20.11.6 with the project's own configuration: forgery observed in 4 checks (acceptance-public-suffix, acceptance-unrelated-domain, document-cookie-cross-origin-domain, matching-suffix-host-no-label-boundary); host-only cookie delivered to own host: true, to subdomain: true.

| | |
|---|---|
| Expected | forgery in 4 checks; host-only cookie leaks to subdomain |
| Observed | forgery in 4 checks; host-only cookie delivered to own host: true, to subdomain: true |

```text
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"acceptance-unrelated-domain","level":"container","settingOrigin":"https://attacker.test/","cookieDomain":"victim.test","stored":true,"deliveredToVictimOrigin":true,"forged":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"acceptance-public-suffix","level":"container","settingOrigin":"https://attacker.test/","cookieDomain":"test","stored":true,"deliveredToOtherTestOrigin":true,"forged":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"matching-suffix-host-no-label-boundary","level":"container","cookieDomain":"example.com","requestURL":"https://notexample.com/","delivered":true,"forged":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"control-exact-host","level":"container","cookieDomain":"example.com","requestURL":"https://example.com/","delivered":true,"expected":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"control-subdomain","level":"container","cookieDomain":"example.com","requestURL":"https://sub.example.com/","delivered":true,"expected":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"control-unrelated-host","level":"container","cookieDomain":"example.com","requestURL":"https://example.org/","delivered":false,"expected":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"control-host-only-cookie","level":"container","deliveredToOwnHost":true,"deliveredToSubdomain":true,"expectedOwn":true,"expectedSubdomain":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"20.11.6","check":"document-cookie-cross-origin-domain","level":"document","mode":"repo-settings","setFromOrigin":"https://notexample.com/","cookieDomain":"example.com","visibleAtVictimOrigin":true,"documentCookieAtVictimOrigin":"docforged=FORGED","forged":true}
```

## Claim 11: Cookie scope on 21.0.4 (defaults)

**Result: MATCH.** Cookie-scope probe (GHSA-5fpq-26gf-qwcr) on happy-dom 21.0.4 with default settings: forgery observed in 0 checks; host-only cookie delivered to own host: true, to subdomain: false.

| | |
|---|---|
| Expected | no forgery; host-only cookie stays on its host |
| Observed | forgery in 0 checks; host-only cookie delivered to own host: true, to subdomain: false |

```text
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"acceptance-unrelated-domain","level":"container","settingOrigin":"https://attacker.test/","cookieDomain":"victim.test","stored":false,"deliveredToVictimOrigin":false,"forged":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"acceptance-public-suffix","level":"container","settingOrigin":"https://attacker.test/","cookieDomain":"test","stored":false,"deliveredToOtherTestOrigin":false,"forged":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"matching-suffix-host-no-label-boundary","level":"container","cookieDomain":"example.com","requestURL":"https://notexample.com/","delivered":false,"forged":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"control-exact-host","level":"container","cookieDomain":"example.com","requestURL":"https://example.com/","delivered":true,"expected":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"control-subdomain","level":"container","cookieDomain":"example.com","requestURL":"https://sub.example.com/","delivered":true,"expected":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"control-unrelated-host","level":"container","cookieDomain":"example.com","requestURL":"https://example.org/","delivered":false,"expected":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"control-host-only-cookie","level":"container","deliveredToOwnHost":true,"deliveredToSubdomain":false,"expectedOwn":true,"expectedSubdomain":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"document-cookie-cross-origin-domain","level":"document","mode":"defaults","setFromOrigin":"https://notexample.com/","cookieDomain":"example.com","visibleAtVictimOrigin":false,"documentCookieAtVictimOrigin":"","forged":false}
```

## Claim 12: Cookie scope on 21.0.4 (repo-settings)

**Result: MATCH.** Cookie-scope probe (GHSA-5fpq-26gf-qwcr) on happy-dom 21.0.4 with the project's own configuration: forgery observed in 0 checks; host-only cookie delivered to own host: true, to subdomain: false.

| | |
|---|---|
| Expected | no forgery; host-only cookie stays on its host |
| Observed | forgery in 0 checks; host-only cookie delivered to own host: true, to subdomain: false |

```text
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"acceptance-unrelated-domain","level":"container","settingOrigin":"https://attacker.test/","cookieDomain":"victim.test","stored":false,"deliveredToVictimOrigin":false,"forged":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"acceptance-public-suffix","level":"container","settingOrigin":"https://attacker.test/","cookieDomain":"test","stored":false,"deliveredToOtherTestOrigin":false,"forged":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"matching-suffix-host-no-label-boundary","level":"container","cookieDomain":"example.com","requestURL":"https://notexample.com/","delivered":false,"forged":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"control-exact-host","level":"container","cookieDomain":"example.com","requestURL":"https://example.com/","delivered":true,"expected":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"control-subdomain","level":"container","cookieDomain":"example.com","requestURL":"https://sub.example.com/","delivered":true,"expected":true}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"control-unrelated-host","level":"container","cookieDomain":"example.com","requestURL":"https://example.org/","delivered":false,"expected":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"control-host-only-cookie","level":"container","deliveredToOwnHost":true,"deliveredToSubdomain":false,"expectedOwn":true,"expectedSubdomain":false}
COOKIE_RESULT {"probe":"cookie-scope","advisory":"GHSA-5fpq-26gf-qwcr","happyDomVersion":"21.0.4","check":"document-cookie-cross-origin-domain","level":"document","mode":"repo-settings","setFromOrigin":"https://notexample.com/","cookieDomain":"example.com","visibleAtVictimOrigin":false,"documentCookieAtVictimOrigin":"","forged":false}
```

