# Odoo 18.0 Model Patterns (thin)

Prefer `skills/odoo-invariants.md` + `odoo-codemode` (`version: v18`).

## Series facts
- Same as v17 view/ORM rules; prefer _check_company_auto / check_company=True
- Prefer SQL() for raw SQL; type hints recommended
- `ir.rule` company domain uses `company_ids` (not `allowed_company_ids`)

## Verify
`codemode_search` → `codemode_execute` with `odoo.compact.implementation_brief` / `field` / `method_overrides`.
