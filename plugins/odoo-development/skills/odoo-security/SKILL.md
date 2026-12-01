---
name: odoo-security
description: odoo security patterns for acl, record rules, groups, portal access, validation, multi-company, and secure implementation review. use for access control, record rules, permissions, portal exposure, secure coding, and edition-aware security checks.
---

# Odoo Security

## Router (token-first, offline-safe)
1. Follow `skills/odoo-version-router.md` (pin **16–20**).
2. Prefer slim rules + `skills/odoo-invariants.md` — `ir.rule` uses `company_ids` on **16–20** (not `allowed_company_ids`).
3. When available: `odoo-codemode` → `codemode_search` → `codemode_execute` (`odoo.compact.security`).
4. When mcp-code unavailable: Read `odoo-security-guide-{version}.md` plus helpers (`multi-company-patterns.md`, `portal-access-patterns.md`, `input-validation-schema.md`).
5. Never invent groups, ACLs, or XML IDs when MCP can confirm them.

## Token budget
Follow `skills/odoo-token-budget.md`. Online: prefer mcp-code compact helpers before opening pattern files. Offline: Grep then Read at most one versioned file + one domain pattern from this skill.

