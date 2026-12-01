# Odoo Editions (thin)

CE vs EE differs by module set and some models/views.

1. Pin version 16-20
2. Prefer `odoo-codemode` (`odoo.compact.compare_versions` / `implementation_brief`) with edition context
3. Never assume Enterprise XML IDs exist on Community

Offline: Grep installed addons only; do not invent EE-only features.
