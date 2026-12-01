# Odoo token budget (online + offline)

Hard limits for every Odoo task. Full skills/rules stay on disk — **selective Read** saves tokens.

## Budget (per task)
| Step | Max |
|------|-----|
| Version pin | once |
| Local reads before coding | **invariants** + **≤1** versioned skill + **≤1** domain pattern |
| mcp-code tool rounds | prefer **1–2** `codemode_execute` with `odoo.compact.*` |
| `*-all.md` / every version file | **0** unless user asks cross-version survey |
| Answer paste | no multi-version matrices when one version is pinned |

## Online (mcp-code up)
1. `skills/odoo-invariants.md` + matching glob **rules** (already cheap).
2. `codemode_search` (schema) → `codemode_execute` pinned `v16`…`v20`.
3. Prefer helpers: `implementation_brief`, `security`, `frontend_brief`, `field`, `compare_versions`.
4. Return **compact JSON** from codemode; never dump full Knowledge payloads into chat.
5. Open a fat skill file only if mcp-code misses the pattern — then **Grep** or `Read` with offset/limit.

## Offline (mcp-code down)
1. Same: invariants + **one** `*-{N}.md` + **one** domain file under the relevant skill folder.
2. Prefer **Grep** for symbols/XML IDs inside that file before reading it whole.
3. Full pattern libraries exist so you can still generate correct code — do not skip them offline; do not load them all.

## Never do
- Read every `skills/**` file “just in case”
- Call mcp-code once per field when one `implementation_brief` / `security` would do
- Recreate encyclopedias into the answer
- Delete/empty skills or rules to save tokens
