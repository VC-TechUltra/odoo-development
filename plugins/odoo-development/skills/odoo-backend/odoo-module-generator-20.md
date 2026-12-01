# Odoo 20.0 Module Generator

## Manifest
- `'version': '20.0.1.0.0'` (or project convention)
- Declare `depends`, `data`, `assets` as usual

## Skeleton rules
- Follow `skills/odoo-invariants.md` (v20 column)
- Models: create-multi, Command, company checks as needed
- Views: inline modifiers, prefer `<list>`
- Security: `company_ids` in `ir.rule`; minimal ACLs

## Offline fallback (mcp-code down)
Use full `odoo-module-generator-19.md` + `module-generation-example.md` / `common-module-templates.md`, then adjust manifest version to 20.0.
