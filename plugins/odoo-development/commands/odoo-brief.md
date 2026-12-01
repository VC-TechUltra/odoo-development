# Odoo Brief (token-saving workflow)

Run a compact Odoo task with a hard token budget.

## Steps
1. Pin version (**16–20**) via user text, `${ODOO_VERSION}`, or nearest `__manifest__.py`.
2. Read `skills/odoo-token-budget.md` + `skills/odoo-invariants.md` only (plus any auto-applied rules).
3. **If mcp-code available:** one `codemode_search` then one `codemode_execute` using the smallest fitting helper (`implementation_brief` / `security` / `frontend_brief` / `field` / `compare_versions`). Pin `version`. Return compact facts only.
4. **If mcp-code unavailable:** Grep/Read at most **one** `skills/.../*-{version}.md` and **one** domain pattern file.
5. Implement the change in the repo. Do not paste encyclopedias into the reply.

## Output
- Short plan (3–5 bullets)
- Code/edits
- What you verified (mcp-code helper or offline skill path)
