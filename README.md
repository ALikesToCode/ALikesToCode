<h1 align="center">Abhyudaya B Tharakan</h1>

<p align="center">
  <strong>Technical Lead · Sole 0-to-1 Production Systems Builder · Agent Evaluation &amp; Guardrails · LLM Infrastructure</strong>
</p>

<p align="center">
  I build evaluation and verification tools for AI agents, multi-provider LLM infrastructure, and production teacher assessment and training systems for Himachal Pradesh's education department.
</p>

<p align="center">
  <a href="https://abhyu.in">Portfolio</a> ·
  <a href="https://linkedin.com/in/alovestocode">LinkedIn</a> ·
  <a href="mailto:talksto@abhyu.in">talksto@abhyu.in</a>
</p>

---

## AI systems, agent evaluation, and infrastructure

| Project | What it does | Built with |
|---|---|---|
| **[proof-of-done](https://github.com/ALikesToCode/proof-of-done)** *(MIT)* | Verification gate for coding agents (CLI, Claude Code hook, Atlassian Forge Jira validator) gating Done transitions on verified acceptance criteria and invalidating stale commit-linked evidence; includes 150-run (30 tasks) hidden-test and separate ControlArena benchmarks | TypeScript, Node.js, Atlassian Forge, ControlArena, Inspect AI |
| **[MultiLLM-Proxy](https://github.com/ALikesToCode/MultiLLM-Proxy)** | Self-hosted OpenAI/Anthropic-compatible LLM gateway fronting 20+ providers with scoped keys, rate limits, verified Anthropic prompt caching, outbound credential firewall, and three-arm noise-floor evaluation | Python, Flask, Cloudflare Workers, PostgreSQL, Docker |
| **[blade-kde-setup](https://github.com/ALikesToCode/blade-kde-setup)** | Runtime stability controls: recorded 46,856 coding-agent runs from Oct 4 to Nov 22, 2026 and 11,999 thread creations from Sep 17 to Nov 22, 2026; per-project MCP scoping and shared HTTP code-review server after duplicate stdio processes used ~27 GB, safe merged-worktree pruner (185 worktrees / ~210 GB first run; 1,569 worktrees and 2,094 branches through Nov 22, 2026), and flock test-slot locking | Python, Bash, Linux, MCP |
| **[CounterLab](https://github.com/ALikesToCode/CounterLab)** | Belief debugger for ML evaluation mistakes: state a claim, lock a prediction, run controlled experiments on static notebook evidence, and score with a frozen verifier | TypeScript, Cloudflare Workers |
| **[ride-demand-mlops](https://github.com/ALikesToCode/ride-demand-mlops)** | End-to-end ride-demand forecasting pipeline (solo, CI green): holdout RMSE 70.6 vs 114.8 seasonal baseline (38.5% better) | Python, MLflow, Docker, GitHub Actions |
| **[Wunder Fund Alpha Connectome](https://github.com/ALikesToCode/wnn-connectome)** | Reached 116th of 5,840 on the Nov 17, 2026 public leaderboard snapshot (top 2.0%; 0.665 vs 0.594 baseline, weighted Pearson); distilled causal 227K-param GRU exported to PyTorch-free NumPy/Numba (16 to 18 µs/row locally; the two-GRU submission scored in 37.5 min on the 39.4M-row test set within 60-min, 1-core, and 20 MB limits) | Python, PyTorch, NumPy, Numba |

**Open source:** Maintain the **[Event Calendar widget for KDE Plasma 6](https://github.com/ALikesToCode/plasma-applet-eventcalendar)** (99 stars, 11 forks, Dec 2026): merged 7 PRs from 6 external contributors (including an OAuth PKCE fix), closed 20+ issues, and shipped a Qt 6.12 fix confirmed by an outside tester.

---

## Production software for public education

Technical Lead and sole software engineer behind Kolbro Group Pvt. Ltd.'s core web and mobile platforms for Samagra Shiksha, Himachal Pradesh, whose state contract has been extended three times through FY 2026-27.

| 66,000 | 114,000+ | 4,772 | 316 / 351 |
|:---:|:---:|:---:|:---:|
| Teachers scoped across Himachal Pradesh's SAARTHI assessment platform | Submitted teacher answers on SAARTHI (Nov 2026 dashboard; Oct 2026 snapshot: 8,520 banked questions) | School heads trained in Dec 2025 (programme final report). Samarth handles participant registration and certification. | Automated security-scan findings fixed and verified across three live government apps (SAARTHI suite: 5,342 tests passing) |

- **[SAARTHI](https://saarthi.hp-projectprerna.com/):** Web (Next.js, TypeScript, Prisma, PostgreSQL/Supabase, Cloudflare Containers) and Android (Flutter, 1K+ Google Play downloads) teacher competency platform with SCERT-vetted content (777 pages, 2,544 items), 16x SQL review-allocation speedup (338 ms to 21 ms at 30 concurrent clients in local PostgreSQL), ~1,000 concurrent users on the baseline assessment in an off-production load test, and a feature-flagged multilingual AI teacher coach.
- **Samarth, Manthan, and portals:** Built Samarth (registration and certification portal), Teaching-Learning Materials (TLM) Lab, and lesson-plan portals; led technology and publishing for Manthan (STARS training-needs assessment app, 5K+ Google Play downloads).

---

## Stack

- **Languages:** Python, TypeScript, SQL, Dart
- **Web, Mobile, and Testing:** Next.js, Node.js, Flask, Flutter, WebRTC, Playwright, Jest, Vitest
- **Data and Infra:** PostgreSQL, Supabase, Prisma, Docker, Cloudflare Workers/Containers/SFU, Atlassian Forge, GitHub Actions, Linux
- **AI and Evals:** OpenAI/Anthropic APIs, Claude Code hooks, MCP, PyTorch, NumPy/Numba, Inspect AI, ControlArena

Contact: **[talksto@abhyu.in](mailto:talksto@abhyu.in)**
