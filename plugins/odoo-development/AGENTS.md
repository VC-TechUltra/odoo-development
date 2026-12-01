# Odoo Project Instructions

- Detect target Odoo version before generating code (`${ODOO_VERSION}` or nearest `__manifest__.py`). Primary support: **16–20**.
- Follow `skills/odoo-token-budget.md` (and always-on `rules/odoo-token-budget.mdc`): selective Reads; compact mcp-code online.
- Prefer local rules (`odoo-core`, `odoo-views-security`, `odoo-owl`, `odoo-http`, `odoo-tests`, `odoo-upgrade`) + `skills/odoo-invariants.md` (verified on v16–v20) for stable syntax (cheaper than an MCP roundtrip).
- For schema, XML IDs, dependencies, and multi-fact research: use `odoo-codemode` with pinned `version` (`v16`|`v17`|`v18`|`v19`|`v20`) — `codemode_search` → 1–2× `codemode_execute`, prefer `odoo.compact.*` helpers (no Knowledge dumps).
- Reuse repository patterns before introducing new abstractions.
- Keep changes minimal, upgrade-safe, and security-aware.
- Do not invent fields, XML IDs, groups, or dependencies when MCP can confirm them.
