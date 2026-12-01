---
name: odoo-version
description: Pin the Odoo target version and load only the matching thin skill path. Use when version is unclear or before generating a module.
---

# Pin Odoo version (token-first)

1. Detect from `${ODOO_VERSION}` or nearest `__manifest__.py` (`20.0.x`→20 … `16.0.x`→16). Ask if still unclear.
2. Read: skills/odoo-version-router.md
3. Read: skills/odoo-invariants.md
4. State the pinned version and the **single** offline file you would use next (if any).
5. For research, use `odoo-codemode` with `version: v{N}` — do not load `-all` or multiple version guides.
