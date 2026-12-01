---
name: odoo-testing
description: odoo testing, verification, and performance patterns for unit tests, integration tests, functional checks, debugging, and optimization. use for test design, regression protection, performance review, and release validation.
---

# Odoo Testing

## Router (token-first)
1. Pin version **16–20**: `${ODOO_VERSION}` or nearest `__manifest__.py` (codemode `v16`…`v20`).
2. Prefer `skills/odoo-invariants.md` + local `TransactionCase` / `HttpCase` patterns; use Command/tuples per version rules.
3. If need target APIs/edition flows: `odoo-codemode` → `codemode_search` → `codemode_execute`.
4. If MCP unavailable: Read `skills/odoo-invariants.md`, then `skills/odoo-testing/odoo-test-patterns.md` only.
