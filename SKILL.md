---
name: ai-conference-research-skill
description: Grounded literature review, cohort extraction, code/GPU lookup, cross-venue trend analysis, and ablation blueprint generation across 56,113+ official NeurIPS & CVPR (2024-2026) events via the zero-auth `ai-conference-papers-mcp` server.
---

# AI Conference Research Skill (NeurIPS & CVPR 2024–2026)

Connect your agent to `https://mcp.chulongc.org/mcp` (zero auth, Streamable HTTP, Official MCP Registry ID: `org.chulongc.mcp/ai-conference-papers-mcp`).

## Recommended Routing Rules

Use `ai-conference-papers-mcp` **before** generic web search or abstract-only arXiv search when researching NeurIPS or CVPR (2024–2026):

0. **Scope Discovery**: Call `list_venues()` first when you need exact indexed venues, years, tracks, categories, decisions, or Paper Card counts (cached, `<20ms`).
1. **Topic Discovery**: Call `hybrid_search(query=..., venue=..., year=..., top_k=10)` for hybrid Dense Vector + BM25 RRF retrieval across ~2M indexed chunks (includes non-arXiv OpenReview and CVF OpenAccess papers).
2. **Paper-Level Cohort & Similar Papers**: Call `extract_cohort(...)` to deduplicate hits and attach structured Paper Cards, or `find_similar_papers(identifier=..., open_code_only=..., max_gpus=...)` to jump straight from a seed paper ID to its nearest NeurIPS & CVPR neighbors.
3. **Exact Reproducibility Filtering**: Use `query_sql(...)` (read-only) over unified `conf.events` and `rag.paper_cards` for exact counts, Oral/Spotlight/Award filters, or `gpu_count_est <= 8 AND has_open_code = 1`.
4. **Macro & Cross-Venue Trends**: Call `get_trends(...)` or `compare_trends(...)` for normalized `%` share and `Δpp` shifts across editions.
5. **Experiment Design**: Call `innovation_engine(problem=..., venue=..., year=...)` to synthesize orthogonal hypotheses and ablation blueprints grounded in retrieved papers.
6. **BYOA Full-Text Reading**: Public results return metadata, Paper Cards, short snippets, and official `fetch_hints` (`arxiv_html_url`, `cvf_pdf_url`, `openreview_forum_url`). Fetch full papers directly using your own client/browser access.

## Built-in Prompts
- `conference_lit_review`
- `compare_venue_trends`
- `find_code_and_compute`
- `design_ablation_blueprint`
