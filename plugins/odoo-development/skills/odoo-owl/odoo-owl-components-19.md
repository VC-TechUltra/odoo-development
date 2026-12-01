# Odoo 19.0 OWL Components (thin)

Prefer `skills/odoo-invariants.md` + `odoo-codemode` (`version: v19`, `odoo.compact.frontend_brief` / `owl_components`).

## Series facts
- OWL 3.x-era (stricter static props)
- `import { useService } from "@web/core/utils/hooks"`
- `import { registry } from "@web/core/registry"`
- `/** @odoo-module **/`; typical backend assets: `web.assets_backend`

## Verify
Never invent hooks/services; confirm via mcp-code when unsure.
