# Odoo 20.0 Model Patterns (thin)

Prefer `skills/odoo-invariants.md` + `odoo-codemode` (`version: v20`) over large offline dumps.

## Carry forward from v19 (stable)
- `@api.model_create_multi` on `create`
- `from odoo.fields import Command` for x2many
- `_check_company_auto = True` / `check_company=True` when multi-company
- Prefer `from odoo.tools import SQL` for raw SQL
- No view `attrs`/`states`; prefer `<list>` / `list,form`

## v20 guidance
- Pin mcp-code to `v20` before inventing fields, XML IDs, or ORM APIs
- Use `odoo.compact.implementation_brief` / `field` / `method_overrides`
- For 19→20 diffs: `odoo.compact.compare_versions` with `from_version: v19`, `to_version: v20`

## Offline fallback
If mcp-code is unavailable, Read `skills/odoo-backend/odoo-model-patterns-19.md` cautiously and re-verify before shipping.
