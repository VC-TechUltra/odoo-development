# Accounting Patterns (thin)

Token-first stub. Prefer repository code + `odoo-codemode` over encyclopedias.

## When to use
journal entries / invoices / reconciliation

## Typical depends / models (confirm via mcp-code)
- depends: `account`
- models: `account.move, account.move.line, account.payment, account.journal`

## Research
1. Pin version (16-20)
2. `codemode_search` then `codemode_execute` (`odoo.compact.implementation_brief` / `security`)
3. Never invent fields, XML IDs, or groups

## Offline
`skills/odoo-invariants.md` only for stable syntax; then Grep the target repo.
