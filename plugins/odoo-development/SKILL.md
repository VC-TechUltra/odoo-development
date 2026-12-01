---
name: odoo-development
description: Odoo development plugin for backend, frontend, migration, security, testing, functional, and troubleshooting. Token-budget routing with mcp-code online and full skills offline.
---

# Odoo Development

## Router (token-first, offline-safe)
1. Follow `skills/odoo-token-budget.md` + `skills/odoo-version-router.md` (pin **16–20**).
2. Prefer slim rules + `skills/odoo-invariants.md` for stable syntax.
3. **Online:** `odoo-codemode` → `codemode_search` → 1–2× `codemode_execute` (`odoo.compact.*`, pinned `version`). Keep fat skills closed unless needed.
4. **Offline:** use full local skills (≤1 versioned `*-{N}.md` + ≤1 domain pattern). Grep before whole-file Read.
5. Never invent fields, XML IDs, groups, or dependencies when MCP can confirm them.
6. Shortcut command: `/odoo-brief`.

## Skills (keep — selective Read)
- `skills/odoo-backend/SKILL.md` — Python/ORM/manifests/controllers
- `skills/odoo-functional/SKILL.md` — named apps (sale, stock, accounting, …)
- `skills/odoo-owl/SKILL.md` — OWL/JS/assets/QWeb
- `skills/odoo-migration/SKILL.md` — upgrades / deprecations
- `skills/odoo-security/SKILL.md` — ACL / rules / multi-company
- `skills/odoo-testing/SKILL.md` — tests / performance
- `skills/odoo-troubleshooting/SKILL.md` — tracebacks / load errors
- `skills/odoo-orchestrator/SKILL.md` — only when domain is ambiguous
- `skills/odoo-token-budget.md` — hard read/tool budget

## Rules (keep — globbed; token-budget always on)
- `rules/odoo-token-budget.mdc` — alwaysApply token ceiling
- `rules/odoo-core.mdc` — Python / manifests / ORM
- `rules/odoo-views-security.mdc` — XML views, ACL, `ir.rule`
- `rules/odoo-owl.mdc` — JS/OWL/assets
- `rules/odoo-http.mdc` — controllers / routes
- `rules/odoo-tests.mdc` — Python/JS tests
- `rules/odoo-upgrade.mdc` — migrations / upgrades
