# WuzhiCMS 4.1.0 — Admin phpinfo Disclosure (VULN-027)

| Field | Value |
|-------|-------|
| **Vendor** | WuzhiCMS / 五指 CMS |
| **Product** | WuzhiCMS |
| **Version** | 4.1.0 (and likely earlier) |
| **Type** | Information Disclosure (CWE-200) |
| **Authentication** | Admin session required |

## Summary

The admin backend exposes a `phpinfo()` page at a predictable URL. Any authenticated administrator (or attacker with stolen admin session) can view full PHP configuration, paths, extensions, and environment variables.

## Affected endpoint

```
GET /index.php?m=core&f=index&v=phpinfo&_su=wuzhicms
```

## Proof of Concept

```http
GET /index.php?m=core&f=index&v=phpinfo&_su=wuzhicms HTTP/1.1
Host: TARGET
Cookie: ADMIN_SESSION=REPLACE
Accept: text/html,application/xhtml+xml
Connection: close
```

**Expected:** Response contains `phpinfo()` output and `PHP Version`.

## Impact

Disclosure of server configuration aids further attacks (path disclosure, module versions, `disable_functions`, database-related settings).

## Remediation

- Remove phpinfo route from production builds.
- Restrict diagnostic pages to CLI or IP-whitelisted maintenance mode.

## References

- Verified on WuzhiCMS 4.1.0 (2026-05-29)
- Full PoC report: `POC_VERIFICATION_REPORT.md` §11
