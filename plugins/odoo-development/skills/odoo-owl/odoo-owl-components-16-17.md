# Odoo 16 → 17 OWL / web client delta

## Breaking / important
- View `attrs` / `states` removed (affects XML that OWL views inherit)
- Keep OWL 2.x component patterns on both 16 and 17
- Prefer `@web/core/utils/hooks` `useService` (unchanged)

## Offline
Read `odoo-owl-components-16.md` then `odoo-owl-components-17.md` only if needed.
Prefer `odoo.compact.compare_versions` when mcp-code is available.
