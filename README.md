<h1 align="center">Hi, I'm Saket 👋</h1>
<p align="center"><b>AI Engineer · LLM systems · RAG · Agents · Platform engineering</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Claude%20API-D97757?logo=anthropic&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL%20%2B%20pgvector-4169E1?logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white" />
</p>

<!-- TODO(Saket): replace this paragraph with 2-3 lines in your own words:
     current role, years of experience, domain (e.g. finance), and what kind of AI role you're looking for. -->
I build production-minded LLM applications: retrieval systems that cite their sources, agents with
human-in-the-loop safety, and the infrastructure that keeps them reliable and affordable. I care about the
parts that make AI work outside a notebook: evaluation, observability, failure handling, and cost.

---

## 🚀 Featured projects

| Project | What it is | Highlights |
|---|---|---|
| [**enterprise-rag-platform**](https://github.com/SaketOdin/enterprise-rag-platform) | Multi-tenant retrieval-augmented generation service | Hybrid search (pgvector HNSW + Postgres full-text, fused with RRF) · Redis Streams ingestion with retries & DLQ · Row-Level Security per tenant · SSE streaming answers with citations · eval harness (Hit@k, MRR, answer accuracy) gating CI |
| [**agent-workflow-platform**](https://github.com/SaketOdin/agent-workflow-platform) | Tool-using AI agents you can trust in production | Hand-written Claude tool-use loop · human approval gates for risky tools · checkpointing & resume · idempotency keys · per-run token/cost budgets · live trace streaming · task-success evals |
| [**llm-gateway**](https://github.com/SaketOdin/llm-gateway) | A single API in front of multiple LLM providers | Routing & automatic failover · response caching · Redis token-bucket rate limits · per-key cost accounting · Prometheus metrics · load-tested (numbers and method in the repo's `docs/BENCHMARKS.md`) |

Each repo includes architecture docs with diagrams, ADRs (design decisions and trade-offs), Docker + Kubernetes
manifests, and CI that runs lint, type checks, unit tests, integration tests against real Postgres/Redis, and an
evaluation gate.

## 🧭 How I approach AI systems

- **Measure before claiming.** Every project ships with an eval set and a CI gate, so quality regressions fail the build.
- **Deterministic where possible.** Math, permissions and data access live in code; the LLM does language.
- **Design for failure.** Retries, dead-letter queues, provider failover, rate limits and budgets are first-class.
- **Hexagonal architecture.** Business logic behind ports, so every system runs fully in-memory for tests and swaps in real infrastructure for production.

## 🧠 ML foundations

Earlier coursework and projects in classical ML and deep learning:
[CNN melanoma detection](https://github.com/SaketOdin/MelanomaDetectionAssignment) ·
[advanced regression](https://github.com/SaketOdin/AdvancedRegression) ·
[bike-sharing demand](https://github.com/SaketOdin/BikeSharingCaseStudy_Saket) ·
[lending-risk EDA](https://github.com/SaketOdin/LendingCaseStudy_C55_SaketGupta) ·
plus agent experiments in [FinanceAgent](https://github.com/SaketOdin/FinanceAgent),
[ResearchAgent](https://github.com/SaketOdin/ResearchAgent) and [StockAgent](https://github.com/SaketOdin/StockAgent).

## 🛠️ Toolbox

**LLMs:** Claude API (tool use, streaming, prompt caching, structured outputs), RAG, agents, LLM evaluation<br>
**Backend:** Python, FastAPI, asyncio, Pydantic, PostgreSQL / pgvector, Redis (Streams, Lua)<br>
**Platform:** Docker, Kubernetes (HPA, PDB), GitHub Actions, Prometheus, OpenTelemetry, structlog<br>
**ML:** scikit-learn, pandas, CNNs / deep learning, Jupyter

## 📫 Contact

<!-- TODO(Saket): add the links you want public, e.g.
[LinkedIn](https://www.linkedin.com/in/your-handle) · your email -->

---

<sub>Projects in this profile were built with AI assistance (Claude). Design choices, trade-offs and the parts I'd change are written up in each repo's docs.</sub>
