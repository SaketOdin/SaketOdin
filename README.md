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
| [**llm-eval-platform**](https://github.com/SaketOdin/llm-eval-platform) | "How do you know your AI app works and didn't get worse?" | Content-hashed datasets · deterministic, retrieval and LLM-as-judge graders (position-swapped pairwise, Cohen's kappa calibration) · bootstrap CIs and McNemar tests so a CI gate fails only on *real* regressions · result caching · Message Batches path |
| [**mcp-knowledge-server**](https://github.com/SaketOdin/mcp-knowledge-server) | Model Context Protocol server giving AI clients safe access to company data | Hybrid doc search with citations · read-only SQL behind three layers of guards · OAuth/JWT bearer auth with per-tenant isolation · per-client rate limits · JSON audit log of every tool call · prompt-injection hygiene |
| [**finetune-serving-lab**](https://github.com/SaketOdin/finetune-serving-lab) | Fine-tune a small open model vs. calling a frontier API | LoRA/QLoRA fine-tune for ticket-to-JSON extraction · leakage-safe template-held-out splits · vLLM (GPU) and micro-batching FastAPI (CPU) serving · field-level evals vs. Claude and a regex baseline · cost break-even calculator |
| [**india-stock-research-agent**](https://github.com/SaketOdin/india-stock-research-agent) | Agent that writes cited research notes on NSE/BSE stocks (research only, not advice) | Financial metrics computed in code, not by the LLM · every number in a note verified against the tool result it cites · advice-seeking requests redirected to facts · background batch jobs with resumable SSE progress |
| [**ai-portfolio-demo**](https://github.com/SaketOdin/ai-portfolio-demo) | Clickable Next.js front end over the RAG, gateway and agent services | Streaming RAG chat with citations · gateway playground · human-in-the-loop agent approvals · server-side BFF keeps keys off the browser · zero-cost demo mode |

Each repo includes architecture docs with diagrams, ADRs (design decisions and trade-offs), Dockerfiles and
Kubernetes manifests, and CI that runs lint, type checks, tests and an evaluation gate (plus integration tests
against real Postgres/Redis where the project uses them).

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

**LLMs:** Claude API (tool use, streaming, prompt caching, structured outputs, batches), RAG, agents, MCP, LLM evaluation & LLM-as-judge<br>
**Backend:** Python, TypeScript, Next.js, FastAPI, asyncio, Pydantic, PostgreSQL / pgvector, Redis (Streams, Lua)<br>
**Platform:** Docker, Kubernetes (HPA, PDB), GitHub Actions, Prometheus, OpenTelemetry, structlog<br>
**ML:** PyTorch, Hugging Face transformers + PEFT (LoRA/QLoRA), vLLM, scikit-learn, pandas, CNNs

## 📫 Contact

<!-- TODO(Saket): add the links you want public, e.g.
[LinkedIn](https://www.linkedin.com/in/your-handle) · your email -->

---

<sub>Projects in this profile were built with AI assistance (Claude). Design choices, trade-offs and the parts I'd change are written up in each repo's docs.</sub>
