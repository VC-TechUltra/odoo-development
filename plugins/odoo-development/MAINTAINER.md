# Maintainer-only extras

These paths are for plugin authors (benchmarks / knowledge reviews), not default agent reads:

- `evaluation/` — golden benchmarks and runners
- `WEEKLY_KNOWLEDGE_REVIEW.md` — generated gap report (optional)
- `scripts/knowledge_gap_analyzer.py` — maintainer analysis

**Do not delete or empty `skills/` or `rules/`.** Agents need them when mcp-code is unavailable.
Runtime agent paths: `skills/`, `rules/`, `commands/`, `agents/`, `hooks/`, `mcp.json`.
