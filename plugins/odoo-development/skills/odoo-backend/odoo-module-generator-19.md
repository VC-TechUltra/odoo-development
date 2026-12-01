# Odoo 19.0 Module Generator (thin)

## Manifest
- `'version': '19.0.1.0.0'` (or project convention)
- Declare `depends`, `data`, `assets` explicitly

## Skeleton rules
- Follow `skills/odoo-invariants.md` (v19 column)
- Models/views/security: one-version only; never invent XML IDs
- Security: `company_ids` in `ir.rule`; minimal ACLs

## Verify
Prefer `odoo-codemode` with `version: v19` before generating.
