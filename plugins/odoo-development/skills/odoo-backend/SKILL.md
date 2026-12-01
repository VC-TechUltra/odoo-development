---
name: odoo-backend
description: odoo backend patterns for models, fields, computed logic, onchange, inheritance, controllers, imports, automation, xml views, and module generation. use for python, manifests, orm logic, data models, api, cron, form/tree/kanban/search view definitions, view inheritance and xpath, and backend architecture tasks across odoo versions, especially when generating or extending modules.
---

# Odoo Backend

## Router (token-first, offline-safe)
1. Follow `skills/odoo-version-router.md` (pin **16–20**).
2. Prefer slim rules + `skills/odoo-invariants.md` (`Command`, create-multi, tracking, `_check_company_auto`, `SQL` from v17+).
3. When available: `odoo-codemode` → `codemode_search` → `codemode_execute` (`odoo.compact.implementation_brief` / `field`).
4. When mcp-code unavailable: Read versioned skills under `skills/odoo-backend/` (`odoo-model-patterns-{N}.md`, `odoo-module-generator-{N}.md`, plus pattern files below) so code generation still works.
5. Never invent fields, comodels, XML IDs, or dependencies when MCP can confirm them.

## Offline pattern library (keep — Read selectively)
- `skills/odoo-backend/field-type-reference.md`
- `skills/odoo-backend/computed-field-patterns.md`
- `skills/odoo-backend/constraint-patterns.md`
- `skills/odoo-backend/onchange-dynamic-patterns.md`
- `skills/odoo-backend/inheritance-patterns.md`
- `skills/odoo-backend/controller-api-patterns.md`
- `skills/odoo-backend/cron-automation-patterns.md`
- `skills/odoo-backend/xml-view-patterns.md`
- `skills/odoo-backend/module-generation-example.md`
- `skills/odoo-backend/common-module-templates.md`

## Token budget
Follow `skills/odoo-token-budget.md`. Online: prefer mcp-code compact helpers before opening pattern files. Offline: Grep then Read at most one versioned file + one domain pattern from this skill.

