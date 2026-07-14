# WuzhiCMS 4.1.0 Security Advisories

Public advisory / exploit write-ups for VulDB CVE submissions.

## Push to GitHub

```bash
# Create a new public repo on GitHub, e.g. wuzhicms-advisories
git init
git add advisories/
git commit -m "Add WuzhiCMS 4.1.0 security advisories"
git remote add origin https://github.com/YOUR_USERNAME/wuzhicms-advisories.git
git push -u origin main
```

## VulDB 公告/利用 URL（替换 YOUR_USERNAME 和仓库名）

| VULN | 文件 | GitHub URL |
|------|------|------------|
| VULN-017 | [VULN-017-jsonp-xss.md](./VULN-017-jsonp-xss.md) | `https://github.com/YOUR_USERNAME/wuzhicms-advisories/blob/main/advisories/VULN-017-jsonp-xss.md` |
| VULN-018 | [VULN-018-unauth-attachment-api.md](./VULN-018-unauth-attachment-api.md) | `https://github.com/YOUR_USERNAME/wuzhicms-advisories/blob/main/advisories/VULN-018-unauth-attachment-api.md` |
| VULN-010 | [VULN-010-message-idor.md](./VULN-010-message-idor.md) | `https://github.com/YOUR_USERNAME/wuzhicms-advisories/blob/main/advisories/VULN-010-message-idor.md` |
| VULN-021 | [VULN-021-member-open-redirect.md](./VULN-021-member-open-redirect.md) | `https://github.com/YOUR_USERNAME/wuzhicms-advisories/blob/main/advisories/VULN-021-member-open-redirect.md` |
| VULN-020 | [VULN-020-feedback-open-redirect.md](./VULN-020-feedback-open-redirect.md) | `https://github.com/YOUR_USERNAME/wuzhicms-advisories/blob/main/advisories/VULN-020-feedback-open-redirect.md` |
| VULN-027 | [VULN-027-phpinfo-disclosure.md](./VULN-027-phpinfo-disclosure.md) | `https://github.com/YOUR_USERNAME/wuzhicms-advisories/blob/main/advisories/VULN-027-phpinfo-disclosure.md` |
| VULN-008 | [VULN-008-ssrf-catchimage.md](./VULN-008-ssrf-catchimage.md) | `https://github.com/YOUR_USERNAME/wuzhicms-advisories/blob/main/advisories/VULN-008-ssrf-catchimage.md` |

### 灰色地带（部分确认 / 需后台 / 已有 CVE 仍可评估）

| VULN | 文件 | 说明 |
|------|------|------|
| VULN-007 | [VULN-007-partial-upload.md](./VULN-007-partial-upload.md) | 上传接口可达，本环境 GD/路径受限 |
| VULN-004 | [VULN-004-block-rce.md](./VULN-004-block-rce.md) | 需后台；已有 CVE-2024-10505 |
| VULN-012 | [VULN-012-repair-sqli.md](./VULN-012-repair-sqli.md) | 需后台；已有 CVE-2023-46482 |
| VULN-013 | [VULN-013-synlogin-chain.md](./VULN-013-synlogin-chain.md) | synlogin + 私信 IDOR 组合链 |

队列中状态为 **灰色(可提交)**，GUI 可点「灰色地带」筛选后一并提交 VulDB。

## Auto-fill GUI queue

```bash
cd poc_verify
cp advisory_config.example.json advisory_config.json
# edit github_user / github_repo
python apply_advisory_urls.py
```

Then reload queue in the GUI or run `./run_submit.sh list`.
