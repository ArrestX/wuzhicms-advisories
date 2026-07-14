# WuzhiCMS 4.1.0 — Member Login Open Redirect (VULN-021)

| Field | Value |
|-------|-------|
| **Vendor** | WuzhiCMS / 五指 CMS |
| **Product** | WuzhiCMS |
| **Version** | 4.1.0 (and likely earlier) |
| **Type** | Open Redirect (CWE-601) |
| **Authentication** | Valid member credentials required |

## Summary

The front-end member login form accepts an arbitrary `forward` URL parameter. After successful authentication, the application redirects the user to the attacker-controlled destination via `gotourl()`.

## Affected endpoint

```
POST /index.php?m=member&v=login
Parameter: forward=https://evil.example.com/poc
```

## Proof of Concept

```http
POST /index.php?m=member&v=login HTTP/1.1
Host: TARGET
Content-Type: application/x-www-form-urlencoded
Connection: close

submit=1&username=VALID_USER&password=VALID_PASS&forward=https://evil.example.com/poc
```

**Expected:** Response HTML contains `gotourl('https://evil.example.com/poc')`.

## Impact

Phishing: attacker sends victim a link to the legitimate site login with `forward` pointing to a fake clone. After login, user is redirected to malicious site while trusting the original domain in the login step.

## Remediation

- Allow only relative paths or whitelist same-origin URLs for `forward`.
- Reject absolute URLs to external domains.

## References

- Verified on WuzhiCMS 4.1.0 (2026-05-29)
- Full PoC report: `POC_VERIFICATION_REPORT.md` §9
