---
name: odoo-troubleshooting
description: odoo troubleshooting patterns for tracebacks, runtime failures, xml issues, data-load problems, dependency mistakes, and debugging workflows. use for pasted exceptions, broken upgrades, load-order issues, and root-cause analysis.
---

# Odoo Troubleshooting

## Router (token-first, offline-safe)
1. Pin version **16–20**: `${ODOO_VERSION}` or nearest `__manifest__.py` (codemode `v16`…`v20`).
2. Read the traceback first; map to module/view/XML ID.
3. When available: `odoo-codemode` → `codemode_search` → `codemode_execute` to confirm source/schema before fixing.
4. When mcp-code unavailable: use `odoo-troubleshooting-guide.md`, `error-handling-patterns.md`, `logging-debugging-patterns.md`, `context-environment-patterns.md`.

## Token budget
Follow `skills/odoo-token-budget.md`. Online: prefer mcp-code compact helpers before opening pattern files. Offline: Grep then Read at most one versioned file + one domain pattern from this skill.

