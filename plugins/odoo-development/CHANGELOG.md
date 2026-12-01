# Changelog

## 1.1.0
- MCP-code-first: active `odoo-codemode` (`/mcp-code`); full `odoo-knowledge` (`/mcp`) disabled by default
- Slim rules/skills routers; stable invariants verified via codemode (company_ids, useService import)
- Added `skills/odoo-invariants.md` micro cheat-sheet verified on **v16–v20** (company_ids, useService, SQL from v17+, list/attrs matrix)
- Added thin Odoo **20** offline hop files (`*-20.md`, `*-19-20.md`) — prefer mcp-code for v20 details
- Added `skills/odoo-version-router.md` + `/odoo-version`; thinned fat `*-all` dispatchers; session hook enforces one-version load
- Plugin vars: `ODOO_VERSION` (16–20 primary), `ODOO_MCP_CODE_URL`, `ODOO_MCP_URL`

## 1.0.0
- First Cursor marketplace-oriented build
- Added `.cursor-plugin/plugin.json`
- Added plugin-local `hooks/hooks.json`
- Added marketplace manifest at `plugins/.cursor-plugin/marketplace.json`
- Added command frontmatter
- Embedded MCP-first policy for Odoo 18/19 Community and Enterprise
