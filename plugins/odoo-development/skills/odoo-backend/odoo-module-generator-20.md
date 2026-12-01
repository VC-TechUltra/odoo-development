# Odoo 20.0 Module Generator (thin)

## Manifest
- `'version': '20.0.1.0.0'` (or project convention)
- Declare `depends`, `data`, `assets` as usual

## Skeleton rules
- Follow `skills/odoo-invariants.md` (v20 column)
- Models: create-multi, Command, company checks as needed
- Views: inline modifiers, prefer `<list>`
- Security: `company_ids` in `ir.rule`; minimal ACLs

## Verify
Prefer `odoo-codemode` with `version: v20` for schema/XML IDs before generating.
Offline: start from `odoo-module-generator-19.md` patterns, then re-check.
