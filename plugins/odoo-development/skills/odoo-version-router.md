# Per-version load map (token-first)

**Do this once per task.** Never Read `-all` files. Never load every version.

## 1) Pin version
1. User said a version → use it  
2. Else `${ODOO_VERSION}`  
3. Else nearest `__manifest__.py` (`20.0.x`→20 … `16.0.x`→16)  
4. Else ask (primary: **16–20**)

Codemode pin: `v16` | `v17` | `v18` | `v19` | `v20`

## 2) Cheap local facts
Read **only** `skills/odoo-invariants.md` for stable syntax (attrs, `company_ids`, `useService`, `Command`, `SQL`).

## 3) Offline: one version file max
| Need | Path template |
|------|----------------|
| Models / ORM | `skills/odoo-backend/odoo-model-patterns-{N}.md` |
| New module skeleton | `skills/odoo-backend/odoo-module-generator-{N}.md` |
| Security | `skills/odoo-security/odoo-security-guide-{N}.md` |
| OWL / JS | `skills/odoo-owl/odoo-owl-components-{N}.md` |
| Migration notes | `skills/odoo-migration/odoo-version-knowledge-{N}.md` |
| Adjacent upgrade | `skills/.../*-{A}-{B}.md` (e.g. `19-20`) |

`{N}` = 16…20. Thin stubs OK (especially 20) — prefer mcp-code over inventing.

## 4) Research (preferred when MCP up)
`odoo-codemode`: `codemode_search` → `codemode_execute` with pinned `version`  
Helpers: `odoo.compact.implementation_brief` / `security` / `frontend_brief` / `compare_versions`

## 5) Hard stops
- Do not recreate or Read `*-all.md` (removed)
- Do not paste multi-version matrices into answers when one version is pinned
- Do not invent fields / XML IDs / groups
