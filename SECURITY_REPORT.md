# Security Report — 2026-11-23
## Tools Run
| Tool | Status | Finding count |
|------|--------|---------------|
| gitleaks (full history) | ran | 7 (all false positives) |
| semgrep (owasp-top-ten, secrets) | ran | 0 |
| bandit | ran | 0 |
| trivy fs (vuln, secret, misconfig) | ran | 0 |
| osv-scanner | ran | 0 (no package manifests) |
| manual review of new scripts (gate.mjs, copy-lint.mjs, tests/kit-clean.mjs) | ran | 0 (child_process uses fixed argv, no shell) |
| trufflehog, mcp-exfil-scan, config-audit, mcp-scan, skillspector, Jev | skipped | unattended run, subagents/opt-ins off |
## Findings
- gitleaks sourcegraph-access-token x7 in taste-blocks/public/r/*.json (commit 4e032cd, old upstream branch only). Matches are git revision SHA-1 strings, not tokens.
- No CVEs, no live secrets.
## Fixes Applied
- None needed. Merge of upstream tasteskill 2.5.1 (5 commits) was clean.
## Known Remaining Issues
- Unpinned CI yaml install (carried over, unverified).
- Reduced tool set this run (see skipped row).
