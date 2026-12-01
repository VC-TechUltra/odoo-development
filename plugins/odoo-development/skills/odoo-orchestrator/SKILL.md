---
name: odoo-orchestrator
description: odoo task-routing and planning skill that decides which odoo skill to use, gathers context, and enforces mcp-first execution for odoo 18 and 19 community and enterprise work. use for broad odoo requests, ambiguous tasks, and initial planning.
---

# Odoo Orchestrator

## Router (token-first, offline-safe)
1. Pin version **16–20**: `${ODOO_VERSION}` or nearest `__manifest__.py` (codemode `v16`…`v20`).
2. Route to the matching domain skill (backend / functional / owl / security / migration / testing / troubleshooting).
3. Prefer slim local rules + `skills/odoo-invariants.md` for stable syntax; use `odoo-codemode` for research when available.
4. When mcp-code unavailable: load the target domain skill files (full pattern libraries are kept on purpose).
5. Do not strip skills/rules for token savings — select what to Read instead.

## Token budget
Follow `skills/odoo-token-budget.md`. Online: prefer mcp-code compact helpers before opening pattern files. Offline: Grep then Read at most one versioned file + one domain pattern from this skill.

