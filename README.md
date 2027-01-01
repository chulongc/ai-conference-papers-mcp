# AI Conference Papers MCP & Research Skill Kit

[![AI Conference Papers MCP connector](https://glama.ai/mcp/connectors/org.chulongc.mcp/ai-conference-papers-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/org.chulongc.mcp/ai-conference-papers-mcp)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-org.chulongc.mcp%2Fai--conference--papers--mcp-2563eb)](https://registry.modelcontextprotocol.io/v0.1/servers?search=ai-conference-papers-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-059669.svg)](LICENSE)

Zero-auth **Streamable HTTP** MCP server and MIT-licensed Agent Research Skill Kit covering official **NeurIPS & CVPR (2024–2026)** proceedings:

- **Live Endpoint**: `https://mcp.chulongc.org/mcp` (Zero-Auth · 24/7 Streamable HTTP)
- **Interactive Briefings & Paper Workbenches**: [mcp.chulongc.org/reports/](https://mcp.chulongc.org/reports/)
- **Schema & Agent Routing Guide**: [mcp.chulongc.org/llms.txt](https://mcp.chulongc.org/llms.txt)
- **Coverage**: **56,113** official events · **39,667** full-text indexed papers · **39,667** structured Paper Cards · **2,016,847** hybrid Vector + BM25 chunks
- **Official Registry ID**: `org.chulongc.mcp/ai-conference-papers-mcp`
- **Public Dataset Snapshot**: [chulongc/ai-conference-papers-mcp-data](https://huggingface.co/datasets/chulongc/ai-conference-papers-mcp-data)
- **Hugging Face Showcase**: [chulongc/ai-conference-papers-mcp](https://huggingface.co/spaces/chulongc/ai-conference-papers-mcp)

---

## 1-Click Connect

### Claude Code
```bash
claude mcp add --transport http ai-conference-papers-mcp https://mcp.chulongc.org/mcp
```

### Cursor / Antigravity / Windsurf / Cline
Drop [`mcp_config.json`](mcp_config.json) into your client's MCP configuration:
```json
{
  "mcpServers": {
    "ai-conference-papers-mcp": {
      "url": "https://mcp.chulongc.org/mcp"
    }
  }
}
```

### Drop-In Agent Instructions
Copy the matching file into your project root so your coding or research agent automatically follows the optimal tool-routing order and citation rules:
- [`SKILL.md`](SKILL.md) — Skill-aware agent routing and deep-dive protocol
- [`CLAUDE.md`](CLAUDE.md) — Claude Code conference research workflow
- [`.cursorrules`](.cursorrules) — Cursor rules for grounded conference citations

---

## Headline 2024 → 2026 Findings (39,667 Full-Text Paper Cards)

What actually shifted across 6 official editions of **NeurIPS & CVPR (2024–2026)**? Every metric below is computed directly from our structured Paper Cards and live via the MCP endpoint:

| Signal | 2024 | 2025 | 2026 | 3-Year Shift |
| --- | ---: | ---: | ---: | ---: |
| **AI Agents @ NeurIPS** | 7.3% | 14.4% | **23.5%** | **+16.2pp (3.2×)** |
| **Multimodal / VLM Backbones @ CVPR** | 35.5% | 46.6% | **56.5%** | **+21.0pp** |
| **Diffusion Transformer (DiT) @ CVPR** | 1.4% | 7.8% | **15.8%** | **+14.5pp (11.3×)** |
| **Flow Matching / Rectified Flow @ CVPR** | 0.4% | 2.6% | **9.9%** | **+9.6pp (25×)** |
| **RL (`GRPO / PPO / DPO`) in Vision @ CVPR** | 1.8% | 2.7% | **9.3%** | **+7.5pp (5.2×)** |
| **3D Gaussian Splatting @ CVPR** | 2.8% | — | **9.3%** | Overtakes NeRF (`13.6% → 8.8%`) |

### The AI Compute "GPU Barbell" (`11,841` GPU-Reported Papers)

| Compute Tier | Papers | Share | Insight |
| --- | ---: | ---: | --- |
| **Single-Node (`≤ 8 GPUs`)** | **7,115** | **60.1%** | `1 GPU: 3,546` · `2–4 GPUs: 1,960` · `5–8 GPUs: 1,609` |
| **Mid-Cluster (`9–64 GPUs`)** | 1,309 | 11.1% | Hollowed-out middle tier |
| **Mega-Cluster (`65+ GPUs`)** | **3,417** | **28.9%** | Concentrated foundation-model pretraining |

### Explore the 9 Interactive Briefings & Workbenches (Light & Dark Themes)

- **Hub**: [Research Intelligence Hub](https://mcp.chulongc.org/reports/)
- **Executive Trend Briefings** (for Founders, Investors & Research Leads):
  - [NeurIPS 2026 vs CVPR 2026 — Butterfly Chart](https://mcp.chulongc.org/reports/neurips-vs-cvpr-2026.html)
  - [The GPU Barbell & Open-Code Economy](https://mcp.chulongc.org/reports/compute-and-open-code-economy.html)
  - [NeurIPS 2024–2026 Strategic Briefing](https://mcp.chulongc.org/reports/neurips-2024-2026-trends.html)
  - [CVPR 2024–2026 Strategic Briefing](https://mcp.chulongc.org/reports/cvpr-2024-2026-trends.html)
- **Interactive Paper Workbenches** (for Working Researchers — instant search, GPU & Oral/Spotlight filters, 1-click Agent prompts):
  - [AI Agents & RL Reasoning (Open Code)](https://mcp.chulongc.org/reports/agentic-and-rl-reasoning-papers.html)
  - [Open-Source World Models](https://mcp.chulongc.org/reports/open-source-world-models.html)
  - [Few-Step Distillation (≤ 8 GPUs)](https://mcp.chulongc.org/reports/few-step-distillation-low-gpu.html)
  - [Autonomous Driving World Models](https://mcp.chulongc.org/reports/autonomous-driving-world-models.html)

---

## 11 MCP Tools & Recommended Routing

| Step | Tool(s) | Purpose |
| --- | --- | --- |
| 0. Scope Discovery | `list_venues` | Enumerate indexed venues, years, tracks, categories, decisions & Paper Card counts (cached) |
| 1. Macro Trends | `get_trends`, `compare_trends` | 3-year architecture shifts, open-code velocity, and cross-year `Δpp` deltas |
| 2. Exact Cohorts | `query_sql`, `extract_cohort` | Read-only SQL over `conf.events` and `rag.paper_cards` (filter by venue, year, GPU budget, open code) |
| 3. Hybrid Search | `hybrid_search` | Dense vector + BM25 search across **2,016,847** section-anchored chunks |
| 4. Related Work | `find_similar_papers` | Given a seed paper/event ID, return nearest NeurIPS & CVPR neighbors (`open_code_only`, `max_gpus`) |
| 5. Paper Deep-Dive | `get_paper_dossier`, `read_section`, `extract_code_urls` | Structured Paper Card, targeted grounding snippets, GitHub/HF links, and official `fetch_hints` |
| 6. Research Design | `innovation_engine` | Orthogonal ablation blueprints grounded in NeurIPS & CVPR papers |

*(Self-hosted local instances also expose `list_dossiers` for local saved markdown blueprints; it is hidden on the public endpoint.)*

See [mcp.chulongc.org/llms.txt](https://mcp.chulongc.org/llms.txt) for exact table schemas, canonical filter values, and ready-to-run SQL queries.

---

## Inspect & Test Online on Glama

Browse all 11 tool definitions, check live uptime and quality scores, or run live test calls in your browser via the [Glama MCP connector listing](https://glama.ai/mcp/connectors/org.chulongc.mcp/ai-conference-papers-mcp) or [MCP Inspector](https://glama.ai/mcp/inspector).

---

## Included Files

- `README.md` — Overview, headline findings, and 1-click setup
- `SKILL.md` — Agent routing and workflow instructions
- `CLAUDE.md` — Claude Code research protocol
- `.cursorrules` — Cursor rules for grounded conference citations
- `mcp_config.json` — Drop-in MCP client config
- `DIRECTORY_SUBMISSION_CHECKLIST.md` — Ecosystem directory tracking
- `LICENSE` — MIT

---

## BYOA Policy & Privacy

This public server follows a strict **Bring-Your-Own-Access (BYOA)** policy:
- It does **not** redistribute full paper PDFs, full Markdown, posters, or slides.
- It returns structured metadata, Paper Cards, short grounding snippets, and official `fetch_hints` URLs so your client fetches full texts directly using your own access/credentials.
- Anonymous queries (salted SHA-256 client hash, never raw IPs) are logged to improve coverage.

## Fast Node & Upcoming Venues (ICLR / ICML)

Need `<400ms` SSD-backed search, higher multi-agent RPM, or early access to **ICLR / ICML**? Reserve Founding pricing (50% off) on the waitlist: [mcp.chulongc.org/upgrade](https://mcp.chulongc.org/upgrade).
