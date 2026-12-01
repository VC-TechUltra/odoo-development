# Odoo 18.0 Module Generator (thin)

## Manifest
- `'version': '18.0.1.0.0'` (or project convention)
- Declare `depends`, `data`, `assets` explicitly

## Skeleton rules
- Follow `skills/odoo-invariants.md` (v18 column)
- Models/views/security: one-version only; never invent XML IDs
- Security: `company_ids` in `ir.rule`; minimal ACLs

## Verify
Prefer `odoo-codemode` with `version: v18` before generating.
