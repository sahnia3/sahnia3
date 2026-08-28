<div align="center">

# Aditya Sahni

**Software Engineer building AI-powered systems and full-stack platforms.**

Toronto, Canada | [adityasahni.com](https://www.adityasahni.com) | [LinkedIn](https://www.linkedin.com/in/sahniaditya)

</div>

---

I build software that solves real problems — autonomous trading systems, rewards optimization platforms, audio fingerprinting engines, and machine-learning interpretability tools. I care about clean architecture, rigorous testing, and shipping things that actually work.

Currently studying Computer Science + Statistics at McMaster University. Previously a Software Engineer Co-op at TD Bank, where I automated ETL pipelines and built data infrastructure.

---

### What I'm Working On

<table>
<tr>
<td width="50%" valign="top">

**[MapleRewards](https://github.com/sahnia3/maplerewards)**

Canada's first native credit card rewards optimizer. 92 cards, 19 loyalty programs, AI-powered recommendations via Claude API.

`Go` `Next.js` `PostgreSQL` `Redis`

27,760 lines of code

</td>
<td width="50%" valign="top">

**[Polymarket Agent](https://github.com/sahnia3/polymarket-agent)**

Autonomous prediction-market trading bot. Two pipelines: 139-member weather ensemble + macro / Fed-rate. Net-positive P&L since V3 cutover.

`Python` `Polymarket CLOB` `Open-Meteo` `FRED`

11,800+ lines of code

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Flux Trading](https://github.com/sahnia3/Flux-Trading)**

Institutional-grade paper trading platform with real-time market data. 2,100+ assets across stocks, crypto, forex, indices. WebSocket price feeds, candlestick charts, four modules of trading education.

`Go` `Next.js` `PostgreSQL` `WebSocket`

12,400 lines of code

</td>
<td width="50%" valign="top">

**[SonicID](https://github.com/sahnia3/sonicid)**

Shazam-style audio fingerprinting engine, built from scratch. Wang 2003 algorithm. 141 ms median query latency. Browser captures raw PCM via AudioWorklet to bypass MediaRecorder quirks.

`Go` `Python` `FastAPI` `Next.js` `PostgreSQL`

3,400 lines of code

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[raft-go](https://github.com/sahnia3/raft-go)**

A from-scratch implementation of the Raft consensus algorithm. Three-node replicated KV store with leader election, log replication, and 300 ms failover. Standard library only — zero dependencies.

`Go` `HTTP/JSON RPC` `Distributed Systems`

1,300 lines of code

</td>
<td width="50%" valign="top">

**[sae-gpt2](https://github.com/sahnia3/sae-gpt2)**

Sparse Autoencoder trained on GPT-2 residual-stream activations. Reproduces the Anthropic / Bricken 2023 SAE recipe. Decomposes dense polysemantic activations into interpretable monosemantic features.

`PyTorch` `HuggingFace` `Apple Silicon MPS`

630 lines of code

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Polymarket Analytics](https://github.com/sahnia3/polymarket-analytics)**

Modern data-stack analytics over the Polymarket trading bot. dbt models 145 trades into 10 marts; Streamlit renders calibration diagrams, P&L attribution, and decision-funnel breakdowns.

`dbt` `DuckDB` `Streamlit` `Python`

1,000 lines of code

</td>
<td width="50%" valign="top">

**[Life-OS](https://github.com/sahnia3/life-os)**

Personal operating system dashboard for academics, fitness, habits, and productivity. 8 interconnected modules with gamification.

`Next.js` `React` `Supabase` `Tailwind`

</td>
</tr>
</table>

---

### Experience

**TD Bank** — Software Engineer Co-op  *(Sept 2025 – Dec 2025)*

- Built ETL pipeline automation that eliminated 90% of manual data processing
- Designed SQL stored procedures for enterprise user security categorization
- Created Power BI dashboards serving cross-functional teams

**Axesouar Jewellery** — Full-Stack Developer (Freelance)  *(Jan 2025 – Mar 2025)*

- Shipped a React/Node.js e-commerce platform managing 120+ SKUs
- Achieved 60% improvement in page load performance via asset optimization

**DocOnline Health India** — Software Developer  *(May 2024 – Sep 2024)*

- Built medical data aggregation platform with REST APIs on AWS (EC2, S3, Lambda)
- Integrated unit tests into the CI/CD pipeline with GitHub Actions

---

### Tech Stack

```text
Backend          Go, Python, Node.js
Frontend         Next.js, React, TypeScript, Tailwind CSS, Framer Motion
Databases        PostgreSQL, Redis, SQLite, DuckDB, Supabase, MongoDB
Infrastructure   AWS (EC2, S3, Lambda), Docker, Vercel
ML / AI          PyTorch, HuggingFace Transformers, Claude API, multi-agent systems
Data             dbt, Streamlit, Plotly, NumPy, SciPy, librosa
Other            Git, WebSockets, JWT, OAuth, Stripe, gRPC
```

---

### About This Repository

- This repo is `sahnia3/sahnia3` — the special repo name matching my GitHub username, which GitHub renders as my profile README. It's not a product codebase.
- Runs two CI checks on every push/PR: markdownlint (`.github/workflows/markdownlint.yml`) enforces consistent Markdown, and link-check (`.github/workflows/link-check.yml`) catches dead links in README.md.
- Run the lint check locally: `npx markdownlint-cli2 '**/*.md'`

---

<div align="center">

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Link Check](https://github.com/sahnia3/sahnia3/actions/workflows/link-check.yml/badge.svg)](https://github.com/sahnia3/sahnia3/actions/workflows/link-check.yml)

**Open to opportunities** — Summer 2026 SWE / ML / Data Science / Quant co-ops and internships.

<sahni.aditya5096@gmail.com>

</div>
