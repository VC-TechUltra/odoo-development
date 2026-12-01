# Odoo 19.0 Model Patterns (thin)

Prefer `skills/odoo-invariants.md` + `odoo-codemode` (`version: v19`).

## Series facts
- Same as v18 ORM/view/security rules; OWL 3.x-era on frontend
- Prefer SQL(); confirm new APIs via mcp-code before inventing
- `ir.rule` company domain uses `company_ids` (not `allowed_company_ids`)

## Verify
`codemode_search` → `codemode_execute` with `odoo.compact.implementation_brief` / `field` / `method_overrides`.
