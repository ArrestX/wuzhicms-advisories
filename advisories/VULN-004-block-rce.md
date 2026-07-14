# WuzhiCMS 4.1.0 — Admin Block Template RCE (VULN-004)

| Field | Value |
|-------|-------|
| **Vendor** | WuzhiCMS |
| **Product** | WuzhiCMS |
| **Version** | 4.1.0 (and likely earlier) |
| **Type** | Remote Code Execution (CWE-94) |
| **Authentication** | Admin session required |

## Summary

Authenticated administrators can inject PHP code via block/template management using `{php ...}` syntax, leading to remote code execution.

## Note

- **Grey zone:** Requires backend admin session; destructive PoC not executed in test environment.
- **CVE-2024-10505** may already cover this issue — verify before requesting a new CVE.

## Impact

Full server compromise via admin account or stolen admin session.

## Remediation

- Disable arbitrary PHP execution in block templates.
- Sanitize or remove `{php}` template tags in user-editable content.

## References

- WuzhiCMS 4.1.0 security audit / PoC verification report (admin-required section)
