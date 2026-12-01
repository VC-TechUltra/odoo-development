---
name: odoo-testing
description: odoo testing, verification, and performance patterns for unit tests, integration tests, functional checks, debugging, and optimization. use for test design, regression protection, performance review, and release validation.
---

# Odoo Testing

## Router (token-first, offline-safe)
1. Pin version **16–20**: `${ODOO_VERSION}` or nearest `__manifest__.py` (codemode `v16`…`v20`).
2. Prefer module-local tests + `skills/odoo-invariants.md`.
3. When available: `odoo-codemode` → `codemode_search` → `codemode_execute`.
4. When mcp-code unavailable: Read `odoo-test-patterns.md`, `odoo-performance-guide.md`, and `end-to-end-examples.md` as needed.
