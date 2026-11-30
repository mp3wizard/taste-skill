# Security Report — 2026-11-27

Scope: `taste-skill` at merge commit `083ba6f` (4 upstream commits; incoming diff is `README.md` plus two sponsor SVG icons).

## Tools Run
| Tool | Status | Finding count |
|------|--------|---------------|
| gitleaks 8.30.1 (full history, 484 commits) | ran | 7 (false positives) |
| trufflehog 3.99.7 (git history) | ran | 16 unverified, 0 verified (false positives) |
| semgrep 1.180.0 (owasp-top-ten, 152 files; secrets, 1496 files) | ran | 0 |
| semgrep on `skills/taste-skill/scripts/consistency.mjs` (over the 300 KB limit) | ran | 0 |
| trivy 0.76.1 fs (vuln, secret, misconfig) | ran | 0 secrets; no files supported for vuln or misconfig |
| osv-scanner 2.7.0 | ran | no package sources (exit 128) |
| bandit 1.9.4 | ran | 0 (no `.py` files) |
| config-audit.py | ran | 0 in this repo; 94 in the scanning machine's global config (see below) |
| skill-audit.sh (`skills/taste-skill/SKILL.md`) | ran | risk 0/100, LOW |
| mcp-exfil-scan.sh | ran | risk 0/100, CLEAN |
| skillspector 2.13.0 `--no-llm` (`SKILL.md` only) | ran, partial | 0 issues, score 0/100, recommendation CAUTION |
| skillspector, whole repository | stopped | no output after about 27 minutes |
| manual check of new SVGs (script, event handlers, `javascript:`, `foreignObject`, `href`, `data:`) | ran | 0 |
| mcp-scan, Jev triage, skillspector LLM mode | skipped | opt-in, sends data to external services |
| mcps-audit | skipped | fetches an npm package at run time; not run unattended |
| CodeQL, deep-audit | skipped | no CodeQL workflow; manual audit not requested |

## Findings
- **gitleaks `sourcegraph-access-token` x7** in `taste-blocks/public/r/*.json` (lines 31-42), commit `4e032cd`. That commit is not on `main`, only on `upstream/taste-skill-v1.9`. A sampled line is a 40-hex `"revision"` value. False positive.
- **trufflehog `Circle` x16, unverified**, commits `4e032cd`, `d9473ec`, `a7c73b0`: `taste-blocks/public/r/*circle*.json`, `taste-blocks/registry/sources/carbon-icons-motion/verify.mjs:31-32`, `research/components/inventory/gap-status-sources.md:201`. All values are 40 hex characters; the three commits are only on `upstream/taste-skill-v1.9`. Sampled lines are `sha256:` content hashes and a GitHub commit SHA. False positives.
- **skill-audit, informational:** one URL (`http://localhost`) and 8 file-operation mentions in `SKILL.md`; no dangerous or prompt-injection patterns.
- **skillspector, informational:** partial inspection because relative paths referenced by `SKILL.md` are outside a single-file scan.
- **config-audit:** 15 critical, 8 high, 54 medium, 17 low, all against locally installed plugins, skills and settings outside this repository. Details are not published here.
- **README change, informational:** new sponsor entries (SerpApi, BrandPush.co) with tracking parameters, and the sponsor link changed to a `mailto:` address.
- No CVEs and no verified secrets.

## Fixes Applied
- None needed. The merge was clean. There is no `package.json`, so dependency overrides do not apply.

## Known Remaining Issues
- LOW: `.github/workflows/check-skills.yml` installs `yaml@2.6.1` at run time (version pinned, `--ignore-scripts`, no lockfile integrity hash).
- Coverage: semgrep skipped other files over 300 KB (images, `photos.json`, `demo.html`); skillspector did not complete on the whole repository.
- Business logic and runtime behavior were not reviewed.
