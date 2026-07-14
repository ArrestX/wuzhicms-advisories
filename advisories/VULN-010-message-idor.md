# WuzhiCMS 4.1.0 — Private Message IDOR (VULN-010)

| Field | Value |
|-------|-------|
| **Vendor** | WuzhiCMS / 五指 CMS |
| **Product** | WuzhiCMS |
| **Version** | 4.1.0 (and likely earlier) |
| **Type** | Improper Access Control (CWE-639) |
| **Authentication** | Low — requires forged member cookie via UC synlogin chain |

## Summary

The `get_newmessage` JSON endpoint returns private messages for the user identified by the `oiO__uid` cookie without verifying that the session was legitimately established. Combined with UC API synlogin forgery (separate CVE), an attacker can read arbitrary members' private messages.

## Affected endpoint

```
GET /index.php?m=member&f=json&v=get_newmessage
```

## Proof of Concept

**Step 1:** Obtain member cookie via UC synlogin (see VULN-001 / CVE-2018-11722 chain).

**Step 2:** Read private messages:

```http
GET /index.php?m=member&f=json&v=get_newmessage HTTP/1.1
Host: TARGET
Cookie: oiO__uid=VALUE_FROM_SYNLOGIN
Accept: application/json, text/plain, */*
Connection: close
```

**Expected:** JSON body containing `my_data` with private message content.

## Impact

Unauthorized read of user private messages (IDOR). Privacy breach; may expose credentials, tokens, or personal data sent via internal messaging.

## Remediation

- Validate session integrity server-side; do not trust cookie alone.
- Bind message access to authenticated session established through proper login flow.
- Fix underlying UC API authentication (CVE-2018-11722).

## References

- Verified on WuzhiCMS 4.1.0 (2026-05-29)
- Full PoC report: `POC_VERIFICATION_REPORT.md` §8
