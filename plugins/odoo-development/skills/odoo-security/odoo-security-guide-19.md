# Odoo 19.0 Security Guide (thin)

Prefer `skills/odoo-invariants.md` + `odoo-codemode` (`version: v19`, `odoo.compact.security`).

## Hard rules
- `ir.rule` domain: `[('company_id', 'in', company_ids)]` (shareable: `'|', ('company_id', '=', False), ...`)
- Never put `allowed_company_ids` in `domain_force` (context key only)
- ACL CSV: `id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink`
- Do not grant write/create/unlink to `base.group_user` by default

## Verify
Confirm groups/XML IDs/record rules via mcp-code; do not invent them.
