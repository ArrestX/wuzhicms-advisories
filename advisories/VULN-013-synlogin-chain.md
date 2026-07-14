# WuzhiCMS 4.1.0 — UC synlogin Session Hijack Chain (VULN-010 + VULN-024)

| Field | Value |
|-------|-------|
| **Vendor** | WuzhiCMS |
| **Product** | WuzhiCMS |
| **Version** | 4.1.0 |
| **Type** | Improper Access Control / Authentication Bypass chain |
| **Authentication** | None (UC API forgery) |

## Summary

Combined exploitation chain:

1. **UC synlogin forgery** (VULN-001/024) — forge `code`, receive `Set-Cookie: oiO__uid` without password.
2. **Private message IDOR** (VULN-010) — use forged cookie to read victim DMs via `get_newmessage`.

## Chain Steps

1. Send UC synlogin PoC → capture `oiO__uid` / `oiO_auth` from response.
2. `GET /index.php?m=member&f=json&v=get_newmessage` with forged cookie.

## Note

- **Grey zone:** Combination of issues; individual CVEs may exist (CVE-2018-11722).
- Submit as chained impact narrative if filing a new entry.

## References

- PoC verification report §13
