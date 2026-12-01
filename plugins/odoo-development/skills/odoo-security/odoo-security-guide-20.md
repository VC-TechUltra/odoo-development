# Odoo 20.0 Security Guide (thin)

## Record rules
```xml
<field name="domain_force">[('company_id', 'in', company_ids)]</field>
```
Do **not** use `allowed_company_ids` in `domain_force` (context key only).

## ACL CSV
`id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink`

## Verify
`odoo-codemode` `version: v20` → `odoo.compact.security`. See `skills/odoo-invariants.md`.
