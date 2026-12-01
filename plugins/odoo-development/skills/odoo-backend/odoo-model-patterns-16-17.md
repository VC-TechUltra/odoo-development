# Odoo 16 → 17 upgrade delta (thin)

attrs/states removed; prefer list; SQL() appears; create-multi mandatory

Prefer `odoo.compact.compare_versions` with `from_version: v16`, `to_version: v17`.
Offline: `skills/odoo-invariants.md` columns 16 and 17 only.
