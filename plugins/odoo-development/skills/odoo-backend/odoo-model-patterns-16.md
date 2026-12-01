# Odoo 16.0 Model Patterns (thin)

Prefer `skills/odoo-invariants.md` + `odoo-codemode` (`version: v16`).

## Series facts
- Command preferred for x2many; @api.model_create_multi recommended
- View ttrs/states still allowed; <tree> / 	ree,form normal
- No odoo.tools.SQL — avoid inventing that API on v16
- `ir.rule` company domain uses `company_ids` (not `allowed_company_ids`)

## Verify
`codemode_search` → `codemode_execute` with `odoo.compact.implementation_brief` / `field` / `method_overrides`.
