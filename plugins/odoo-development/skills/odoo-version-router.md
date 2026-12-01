# Per-version load map (token-first, offline-safe)

**Do this once per task.** Also follow `skills/odoo-token-budget.md`.

## 1) Pin version
1. User said a version → use it  
2. Else `${ODOO_VERSION}`  
3. Else nearest `__manifest__.py` (`20.0.x`→20 … `16.0.x`→16; limited files exist for 14–15)  
4. Else ask (primary: **16–20**)

Codemode pin: `v16` | `v17` | `v18` | `v19` | `v20`

## 2) Cheap local facts
Read **`skills/odoo-invariants.md`** (+ auto rules). Stop here for many syntax-only edits.

## 3) When mcp-code is available (keep skills closed unless needed)
1. `codemode_search` → **1–2** `codemode_execute` with pinned `version`
2. Helpers: `odoo.compact.implementation_brief` / `security` / `frontend_brief` / `field` / `compare_versions`
3. Compact results only — no Knowledge dumps in chat
4. Open a skill file only if helpers miss the pattern (then Grep / partial Read)

## 4) When mcp-code is unavailable (skills required)
Load **at most one** version file plus **one** matching domain pattern:

| Need | Path template |
|------|----------------|
| Models / ORM | `skills/odoo-backend/odoo-model-patterns-{N}.md` |
| New module skeleton | `skills/odoo-backend/odoo-module-generator-{N}.md` |
| Security | `skills/odoo-security/odoo-security-guide-{N}.md` |
| OWL / JS | `skills/odoo-owl/odoo-owl-components-{N}.md` |
| Migration notes | `skills/odoo-migration/odoo-version-knowledge-{N}.md` |
| Domain flows | matching file under `skills/odoo-functional/` |
| Adjacent upgrade | `skills/.../*-{A}-{B}.md` (e.g. `19-20`) |

`*-all.md` = last-resort offline cross-version survey only.

## 5) Hard stops
- Do not paste multi-version matrices when one version is pinned
- Do not invent fields / XML IDs / groups when mcp-code can confirm them
- Do not delete or empty skill/rule files — route selectively instead
