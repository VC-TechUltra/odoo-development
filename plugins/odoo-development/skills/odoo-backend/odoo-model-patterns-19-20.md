# Odoo 19 → 20 Model Migration (thin)

## Stable across 19→20
- `Command`, `@api.model_create_multi`, `SQL()`, `_check_company_auto`, no `attrs`
- `ir.rule` domains keep `company_ids`

## How to migrate
1. Pin source `v19` and target `v20`
2. `odoo.compact.compare_versions` / `implementation_brief` for touched models
3. Prefer incremental patches; preserve XML IDs

See `skills/odoo-invariants.md` and `odoo-model-patterns-20.md`.
