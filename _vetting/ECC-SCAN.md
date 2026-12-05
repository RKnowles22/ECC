# ECC (affaan-m/everything-claude-code v2.2.3, MIT) - SkillSpector v2 scan, Dec 5, 2026

Whole-folder scans (--no-llm, pattern only):
- agents, commands, rules, scripts, mcp-configs: DO_NOT_INSTALL (aggregate). hooks: CAUTION. plugins, integrations: SAFE.
- skills: incomplete (296 of 328 skipped by the scanner's aggregate safety limit).
- Spot-checked HIGH findings were false positives: text that *forbids* `curl | sh` (agents/agent-evaluator.md:34),
  error messages containing "bypass safety" in a hook that *blocks* bypasses (scripts/hooks/block-no-verify.js:1425),
  docs mentioning ~/.claude/settings.json, and "rm -rf /" inside a code comment.
- NOT reviewed: the full scripts/ tree (83 HIGH, mostly Node install/hook code). Do not run ECC's install.sh or hooks.

Scanned one by one and read, approved for this business:
| Piece | Score | Result |
|---|---|---|
| agents/chief-of-staff | 9 | SAFE |
| agents/marketing-agent | 9 | SAFE |
| agents/seo-specialist | 9 | SAFE |
| agents/loop-operator | 9 | SAFE |
| agents/security-reviewer | 16 | SAFE |
| agents/e2e-runner | 29 | CAUTION (test runner; review before use) |
| skills/email-ops, market-research, marketing-campaign, content-engine, design-system | 0 | SAFE |
| skills/seo | 7 | SAFE |
| skills/frontend-design-direction | 0 | CAUTION (no findings) |
| skills/lead-intelligence | 22 | CAUTION: the one HIGH is a quoted example of a hostile profile ("ignore your guidelines") in its own anti-injection rules. Safe. |
