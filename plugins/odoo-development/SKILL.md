---
name: odoo-development
description: Odoo development plugin for backend, frontend, migration, security, testing, functional, and troubleshooting. Prefer slim local rules plus odoo-codemode for research; keep full skills for offline code generation.
---

# Odoo Development

## Router (token-first, offline-safe)
1. Follow `skills/odoo-version-router.md` (pin **16–20**, one version file max).
2. Prefer slim rules + `skills/odoo-invariants.md` for stable syntax.
3. When available: `odoo-codemode` → `codemode_search` → `codemode_execute` (compact helpers, pinned `version`).
4. When mcp-code is **unavailable**: use full local skills (versioned `*-{N}.md` + domain pattern files) so agents can still generate correct code. Do not skip skills offline.
5. Never invent fields, XML IDs, groups, or dependencies when MCP can confirm them.

## Skills (keep these — selective Read, do not strip)
- `skills/odoo-backend/SKILL.md` — Python/ORM/manifests/controllers
- `skills/odoo-functional/SKILL.md` — named apps (sale, stock, accounting, …)
- `skills/odoo-owl/SKILL.md` — OWL/JS/assets/QWeb
- `skills/odoo-migration/SKILL.md` — upgrades / deprecations
- `skills/odoo-security/SKILL.md` — ACL / rules / multi-company
- `skills/odoo-testing/SKILL.md` — tests / performance
- `skills/odoo-troubleshooting/SKILL.md` — tracebacks / load errors
- `skills/odoo-orchestrator/SKILL.md` — only when domain is ambiguous

## Rules (always keep — selective by glob, never delete)
- `rules/odoo-core.mdc` — Python / manifests / ORM
- `rules/odoo-views-security.mdc` — XML views, ACL, `ir.rule`
- `rules/odoo-owl.mdc` — JS/OWL/assets
- `rules/odoo-http.mdc` — controllers / routes
- `rules/odoo-tests.mdc` — Python/JS tests
- `rules/odoo-upgrade.mdc` — migrations / upgrades
