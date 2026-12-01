# Odoo 20.0 OWL Components (thin)

## Stable (v16–v20)
```javascript
/** @odoo-module **/
import { Component, useState } from "@odoo/owl";
import { useService } from "@web/core/utils/hooks";
import { registry } from "@web/core/registry";
```
Assets: typically `web.assets_backend`.

## v20
- Treat as OWL 3.x-era (strict `static props`); confirm APIs with mcp-code `version: v20`
- Helpers: `odoo.compact.frontend_brief` / `owl_components` / `owl_templates`
- Offline fallback: `odoo-owl-components-19.md` then re-verify
