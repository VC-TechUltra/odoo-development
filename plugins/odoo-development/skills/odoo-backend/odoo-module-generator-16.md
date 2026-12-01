# Odoo 16.0 Module Generator (thin)

## Manifest
- `'version': '16.0.1.0.0'` (or project convention)
- Declare `depends`, `data`, `assets` explicitly

## Skeleton rules
- Follow `skills/odoo-invariants.md` (v16 column)
- Models/views/security: one-version only; never invent XML IDs
- Security: `company_ids` in `ir.rule`; minimal ACLs

## Verify
Prefer `odoo-codemode` with `version: v16` before generating.
