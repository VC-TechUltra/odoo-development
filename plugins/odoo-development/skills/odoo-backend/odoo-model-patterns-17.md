# Odoo 17.0 Model Patterns (thin)

Prefer `skills/odoo-invariants.md` + `odoo-codemode` (`version: v17`).

## Series facts
- @api.model_create_multi required; ttrs/states removed
- Prefer <list> / list,form; rom odoo.tools import SQL available
- `ir.rule` company domain uses `company_ids` (not `allowed_company_ids`)

## Verify
`codemode_search` → `codemode_execute` with `odoo.compact.implementation_brief` / `field` / `method_overrides`.
