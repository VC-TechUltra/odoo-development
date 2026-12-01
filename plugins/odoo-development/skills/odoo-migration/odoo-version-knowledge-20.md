# Odoo 20.0 Version Knowledge (thin)

## Status
Community index available via `odoo-codemode` (`version: v20`). Prefer live verification over offline encyclopedias.

## Carry forward from v19
- No `attrs`/`states`; prefer `<list>` / `list,form`
- `Command`, create-multi, `SQL()`, `_check_company_auto`
- `ir.rule` uses `company_ids`
- `useService` from `@web/core/utils/hooks`

## 19 → 20
Use `odoo.compact.compare_versions` (`from_version: v19`, `to_version: v20`) for touched symbols. See `skills/odoo-invariants.md`.
