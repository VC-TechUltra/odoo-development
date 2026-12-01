# Odoo 19 → 20 upgrade delta (thin)

confirm APIs with mcp-code (v20); keep v19 ORM/view/security invariants

Prefer `odoo.compact.compare_versions` with `from_version: v19`, `to_version: v20`.
Offline: `skills/odoo-invariants.md` columns 19 and 20 only.
