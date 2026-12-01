---
name: odoo-migration
description: odoo migration and version-routing guidance for version-specific model, module, security, and frontend changes across odoo 14 to 19. use for upgrades, deprecated pattern replacement, target-version planning, and release-specific implementation choices.
---

# Odoo Migration

## Router (token-first, offline-safe)
1. Follow `skills/odoo-version-router.md` (pin target **16–20**; 14–15 supported via legacy skill files).
2. Prefer `skills/odoo-invariants.md` for stable syntax deltas.
3. When available: `odoo-codemode` → `codemode_search` → `codemode_execute` (`odoo.compact.compare_versions`).
4. When mcp-code unavailable: Read `odoo-version-knowledge-{version}.md` and hop files `{from}-{to}.md`, plus `data-migration-patterns.md` / `odoo-editions.md`.

## Token budget
Follow `skills/odoo-token-budget.md`. Online: prefer mcp-code compact helpers before opening pattern files. Offline: Grep then Read at most one versioned file + one domain pattern from this skill.

