---
name: odoo-owl
description: odoo frontend and owl patterns for components, assets, qweb, widgets, website integration, and javascript behavior. use for web client, owl, qweb, frontend assets, dashboards, and user-interface development across supported odoo versions.
---

# Odoo Owl

## Router (token-first, offline-safe)
1. Follow `skills/odoo-version-router.md` (pin **16–20**; OWL 2.x on 16–18, 3.x-era on 19–20).
2. Prefer slim rules + `skills/odoo-invariants.md` (`useService` / `registry` imports verified on v16–v20).
3. When available: `odoo-codemode` → `codemode_search` → `codemode_execute` (`odoo.compact.frontend_brief` / `owl_components`).
4. When mcp-code unavailable: Read `odoo-owl-components-{version}.md` plus helpers (`assets-bundling-patterns.md`, `qweb-template-patterns.md`, `widget-field-patterns.md`).
5. Never invent OWL hooks or service names when MCP can confirm them.

## Token budget
Follow `skills/odoo-token-budget.md`. Online: prefer mcp-code compact helpers before opening pattern files. Offline: Grep then Read at most one versioned file + one domain pattern from this skill.

