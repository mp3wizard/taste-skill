# Security Report — 2026-12-18
## Tools Run
| Tool | Status | Finding count |
|---|---|---|
| gitleaks | run | 0 |
| trivy (vuln, secret) | run | 0 |
| osv-scanner | run (no lockfiles/package sources) | 0 |
| semgrep (OWASP + secrets) | run | 2 |
Not run (unattended, opt-ins off): mcp-scan, skillspector LLM, Jev, deep-audit, bandit, trufflehog, skill-audit/config-audit/mcp-exfil scripts.
## Findings
- semgrep github-actions-mutable-action-tag (WARNING) x2: `.github/workflows/check-skills.yml` lines 15, 18 (actions/checkout@v4, actions/setup-node@v4)
## Fixes Applied
- Pinned both actions to commit SHAs (v4). Semgrep rescan: 0.
## Known Remaining Issues
None known from the tools run.
