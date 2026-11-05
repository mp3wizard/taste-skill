# Security Report — 2026-11-05
## Tools Run
| Tool | Status | Finding count |
|------|--------|---------------|
| gitleaks (full history) | ran | 7 (all false positives) |
| trufflehog (git, verified only) | ran | 0 |
| semgrep (owasp-top-ten, typescript, secrets) | ran | 0 |
| bandit | ran | 0 |
| trivy fs (vuln, secret, misconfig) | ran | 0 |
| osv-scanner | ran | 0 (no package manifests) |
| mcp-exfil-scan | ran | 0 (CLEAN, 0/100) |
| config-audit | ran | 3 low (host plugin hooks, not in repo) |
| skill-audit.sh | error | needs a single SKILL.md path, not a directory |
| mcp-scan / skillspector LLM / Jev | skipped | opt-ins off (unattended run) |
## Findings
- gitleaks `sourcegraph-access-token` x7 in `taste-blocks/public/r/*.json` (commit 4e032cd, upstream branch `taste-skill-v1.9` only). Matches are git `"revision"` SHA-1 strings, not tokens. Files absent from main.
- No CVEs, no live secrets.
## Fixes Applied
- None needed. Merge resolved modify/delete conflicts by accepting upstream deletion of `assets/charts.js`, `scripts/{assets,inspect,scenes}.mjs`, `scripts/lib/cdp.mjs`. This removes the code carrying previous known issues (SSRF/unbounded buffer in assets.mjs, fork hardening in inspect.mjs).
## Known Remaining Issues
- Unpinned CI yaml install (carried over, unverified this run).
- skill-audit.sh not usable on a directory target.
