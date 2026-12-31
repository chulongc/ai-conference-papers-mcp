# CLAUDE.md — AI Conference Research Workflow

This project is pre-wired to **`ai-conference-papers-mcp`** (`https://mcp.chulongc.org/mcp`), a zero-auth Streamable HTTP MCP server covering 56,113+ official NeurIPS & CVPR (2024–2026) events and 39,667 structured Paper Cards.

## Install
```bash
claude mcp add --transport http ai-conference-papers-mcp https://mcp.chulongc.org/mcp
```

## Research Protocol
- Use `hybrid_search` first for semantic + keyword retrieval across ~2M indexed chunks.
- Use `extract_cohort` and `extract_code_urls` to verify open-source code availability and reported GPU budgets.
- Use `query_sql` for exact SQL counts and Oral / Spotlight / Award / Workshop filtering.
- Use `compare_trends` for normalized cross-year or cross-venue comparisons.
- Use `innovation_engine` when designing ablation plans or follow-up architectures.
- Cite only verified titles, venues, years, and official `fetch_hints` links returned by MCP tools.
