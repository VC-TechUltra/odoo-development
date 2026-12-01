---
name: odoo-functional
description: odoo functional domain patterns covering accounting, sales, crm, hr, purchase, stock, projects, product variants, pricing, taxes, uom, reports, mail, menus, actions, wizards, workflows, and business flows. use for domain-specific module work.
---

# Odoo Functional

## Router (token-first, offline-safe)
1. Pin version **16–20**: `${ODOO_VERSION}` or nearest `__manifest__.py` (codemode `v16`…`v20`).
2. Prefer repository patterns + `skills/odoo-invariants.md`; do not invent app XML IDs.
3. When available: `odoo-codemode` → `codemode_search` → `codemode_execute` (`odoo.compact.implementation_brief` / `security`).
4. When mcp-code unavailable: Read the matching file under `skills/odoo-functional/` (full patterns kept for offline generation).

## Token budget
Follow `skills/odoo-token-budget.md`. Online: prefer mcp-code compact helpers before opening pattern files. Offline: Grep then Read at most one versioned file + one domain pattern from this skill.

