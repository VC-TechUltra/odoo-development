# Odoo 20.0 Model Patterns

Prefer `skills/odoo-invariants.md` + `odoo-codemode` (`version: v20`) when available.

## Carry forward from v19 (stable)
- `@api.model_create_multi` on `create`
- `from odoo.fields import Command` for x2many
- `_check_company_auto = True` / `check_company=True` when multi-company
- Prefer `from odoo.tools import SQL` for raw SQL
- No view `attrs`/`states`; prefer `<list>` / `list,form`
- `ir.rule` company domain uses `company_ids`

## Offline fallback (mcp-code down)
Read full `odoo-model-patterns-19.md` patterns, then re-check any v20-only API before shipping.
For cross-cutting ORM concepts also see `odoo-model-patterns-all.md` (last resort).
