# Maintainer-only (not agent context)

This folder and related scripts are for plugin authors running skill benchmarks / knowledge reviews.

**Agents must not Read or load these files during normal Odoo development tasks.**

Contents:
- `evaluation/` — golden benchmarks and runners
- `WEEKLY_KNOWLEDGE_REVIEW.md` — generated gap report (optional)
- `scripts/knowledge_gap_analyzer.py` — maintainer analysis

Runtime plugin path for agents: skills/, rules/, commands/, agents/, hooks/, mcp.json.
