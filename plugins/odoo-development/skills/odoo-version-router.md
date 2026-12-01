# Per-version load map (token-first, offline-safe)

**Do this once per task.** Prefer one pinned version. Do not load every version file.

## 1) Pin version
1. User said a version → use it
2. Else `${ODOO_VERSION}`
3. Else nearest `__manifest__.py` (`20.0.x`→20 … `16.0.x`→16; limited files exist for 14–15)
4. Else ask (primary: **16–20**)

Codemode pin: `v16` | `v17` | `v18` | `v19` | `v20`

## 2) Cheap local facts
Read `skills/odoo-invariants.md` for stable syntax (attrs, `company_ids`, `useService`, `Command`, `SQL`).

## 3) When mcp-code is available
`odoo-codemode`: `codemode_search` → `codemode_execute` with pinned `version`
Helpers: `odoo.compact.implementation_brief` / `security` / `frontend_brief` / `compare_versions`

Still keep skills/rules as local pattern references; confirm schema/XML IDs via mcp-code when possible.

## 4) When mcp-code is unavailable (skills required)
Generate from local skills/rules. Load at most one version file plus the matching domain pattern:

| Need | Path template |
|------|----------------|
| Models / ORM | `skills/odoo-backend/odoo-model-patterns-{N}.md` |
| New module skeleton | `skills/odoo-backend/odoo-module-generator-{N}.md` |
| Security | `skills/odoo-security/odoo-security-guide-{N}.md` |
| OWL / JS | `skills/odoo-owl/odoo-owl-components-{N}.md` |
| Migration notes | `skills/odoo-migration/odoo-version-knowledge-{N}.md` |
| Domain flows | matching file under `skills/odoo-functional/` |
| Adjacent upgrade | `skills/.../*-{A}-{B}.md` (e.g. `19-20`) |

`*-all.md` = last-resort offline cross-version survey only (skip when version is pinned and mcp-code is up).

## 5) Hard stops
- Do not paste multi-version matrices when one version is pinned
- Do not invent fields / XML IDs / groups when mcp-code can confirm them
- Do not delete or empty skill/rule files to save tokens — route selectively instead
