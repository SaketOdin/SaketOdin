<div align="center">

# Hi, I'm Saket 👋

<a href="https://github.com/SaketOdin">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=D97757&center=true&vCenter=true&width=680&lines=Technical+Architect+%C2%B7+Hands-on+AI;RAG+and+agents+that+cite+and+verify;Guardrails+and+evals+that+catch+real+failures;Classic+ML+%2B+MLOps%2C+end+to+end;From+notebook+to+production" alt="Typing intro" />
</a>

<p>
  <img src="https://img.shields.io/badge/LLM%20Systems-RAG%20%C2%B7%20Agents-D97757?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Evals-Safety-0E8A16?style=for-the-badge" />
  <img src="https://img.shields.io/badge/ML-MLOps-6E40C9?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Platform-Kubernetes-326CE5?style=for-the-badge" />
</p>

</div>

I'm a **Senior Manager – Technical Architect at Duck Creek Technologies** with **14+ years** building enterprise
insurance platforms on .NET and Azure. I'm now focused on **AI and LLM systems**. I hold an **Executive PG in Machine
Learning & AI from IIIT Bangalore** and Microsoft's **Azure Developer Associate** and **DevOps Engineer Expert**
certifications, and I won Duck Creek's **Hatch-A-Thon 2022**.

These projects are how I bring an architect's discipline to AI: retrieval that cites its sources, agents that ask
before they act, and evaluation, security and cost designed in from the start. I'm looking for **Technical Architect
roles with hands-on AI**: designing the system *and* building it.

```python
saket = {
    "llm_systems": ["RAG", "GraphRAG", "agents", "memory", "MCP", "guardrails", "evals"],
    "ml_systems":  ["fraud detection", "recommenders", "forecasting", "fine-tuning", "inference optimization"],
    "stack":       ["Python", "FastAPI", "Claude API", "Postgres + pgvector", "Redis", "Neo4j", "Kubernetes", "Next.js"],
    "principles":  ["measure before claiming", "deterministic where possible", "design for failure"],
    "experience":  "14+ years · enterprise insurance (InsurTech)",
    "open_to":     "Technical Architect roles with hands-on AI",
}
```

---

## 🗺️ Portfolio at a glance

**Every stage of a production AI system, built end to end.** 21 projects, one for each hard part.

| 🔎 **Retrieve** | 🤖 **Act** | 🚀 **Serve & ship** | 🛡️ **Evaluate & secure** | 📈 **ML & models** |
|:---|:---|:---|:---|:---|
| [Enterprise RAG](https://github.com/SaketOdin/enterprise-rag-platform) | [Agent workflows](https://github.com/SaketOdin/agent-workflow-platform) | [LLM gateway](https://github.com/SaketOdin/llm-gateway) | [Eval platform](https://github.com/SaketOdin/llm-eval-platform) | [Fraud MLOps](https://github.com/SaketOdin/fraud-detection-mlops) |
| [Agentic RAG](https://github.com/SaketOdin/agentic-rag-assistant) | [Data analyst agent](https://github.com/SaketOdin/ai-data-analyst-agent) | [MCP server](https://github.com/SaketOdin/mcp-knowledge-server) | [Guardrails & red team](https://github.com/SaketOdin/llm-guardrails-redteam) | [Recommender](https://github.com/SaketOdin/llm-recsys-reranker) |
| [GraphRAG](https://github.com/SaketOdin/graphrag-knowledge-graph) | [AIOps copilot](https://github.com/SaketOdin/aiops-incident-copilot) | [Inference lab](https://github.com/SaketOdin/llm-inference-optimization-lab) | [Frameworks benchmark](https://github.com/SaketOdin/agent-frameworks-benchmark) | [Forecasting](https://github.com/SaketOdin/demand-forecasting-foundation-models) |
| [Agent memory](https://github.com/SaketOdin/agent-memory-layer) | [Stock research agent](https://github.com/SaketOdin/india-stock-research-agent) | [Code-review SaaS](https://github.com/SaketOdin/ai-code-review-saas) | [Guarded gateway](https://github.com/SaketOdin/guarded-llm-gateway) | [Fine-tune & serve](https://github.com/SaketOdin/finetune-serving-lab) |
|  |  | [Portfolio demo](https://github.com/SaketOdin/ai-portfolio-demo) |  |  |

<p align="center">
  <img src="https://img.shields.io/badge/projects-21-D97757?style=flat-square" />
  <img src="https://img.shields.io/badge/every%20repo-CI%20%2B%20eval%20gate-0E8A16?style=flat-square" />
  <img src="https://img.shields.io/badge/runs%20in-Docker%20%C2%B7%20dev%20container%20%C2%B7%20Codespaces-326CE5?style=flat-square" />
  <img src="https://img.shields.io/badge/docs-architecture%20%2B%20ADRs-6E40C9?style=flat-square" />
</p>

---

## ⭐ Featured projects

<table>
<tr>
<td width="50%" valign="top">

#### [🔎 agentic-rag-assistant](https://github.com/SaketOdin/agentic-rag-assistant)
Knowledge assistant that decides where to look, and checks itself.

- Claude picks tools: **vector search · web search · internal APIs**
- **Re-queries** when evidence is weak · step and cost budgets
- **Verifies every claim** against its cited source; says "not found" instead of guessing
- Document-level access control · citation & faithfulness evals

`Claude` `pgvector` `BM25` `FastAPI` `SSE`

</td>
<td width="50%" valign="top">

#### [💳 ai-code-review-saas](https://github.com/SaketOdin/ai-code-review-saas)
A complete GenAI SaaS product: paste a diff or a GitHub PR, get a **streaming AI code review**.

- **Auth:** argon2id · rotating refresh tokens · httpOnly cookies + CSRF · orgs and roles
- **Billing:** Free / Pro / Team · **atomic quota enforcement** · Stripe test-mode with **idempotent webhooks**
- Per-plan rate limits · tenant-isolation tests · audit log · Alembic migrations
- Runs end to end in **demo mode** with no API keys

`Next.js` `FastAPI` `Postgres` `Redis` `Stripe` `Claude`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [🛡️ llm-guardrails-redteam](https://github.com/SaketOdin/llm-guardrails-redteam)
*"Is your LLM app safe, and can you prove it?"*

- Detects **prompt injection** (incl. obfuscated and poisoned-document attacks), **PII** with checksum
  validation (cards, Aadhaar, PAN), secret leaks and system-prompt leaks via canary tokens
- YAML policy engine per tenant: block · redact · flag · allow
- **Red-team harness:** 736 attacks across 8 categories, guarded vs. unguarded, plus an over-blocking check
- CI gates on attack success rate and false-positive rate

`FastAPI` `Claude` `Red teaming` `Prometheus`

</td>
<td width="50%" valign="top">

#### [🚨 aiops-incident-copilot](https://github.com/SaketOdin/aiops-incident-copilot)
An AI on-call engineer that investigates, but never acts without approval.

- Read-only tools over logs, metrics, deploys and runbooks · **evidence-linked root-cause hypotheses**
- Remediation only after **human approval** by an approver identified by token, with policy + blast-radius checks re-run before execution
- Hash-chained audit log · auto-generated postmortems
- Scored on replayed incidents incl. an adversarial run: **0 unsafe actions executed**

`Claude` `FastAPI` `SSE` `Prometheus` `K8s`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [📊 ai-data-analyst-agent](https://github.com/SaketOdin/ai-data-analyst-agent)
Ask a CSV or a database questions in plain English.

- Claude writes **SQL, Python and charts** in a planned, bounded loop
- **Read-only SQL guard** (sqlglot) · sandboxed Python with timeouts
- **Every number re-checked in code** with an independent query
- DuckDB / SQLite / Postgres · Vega-Lite charts · full run traces

`Claude` `DuckDB` `pandas` `sqlglot` `FastAPI`

</td>
<td width="50%" valign="top">

#### [💳 fraud-detection-mlops](https://github.com/SaketOdin/fraud-detection-mlops)
Classic ML in production: card-fraud detection from features to monitored, retrained models.

- **Point-in-time features** with a test proving no future data leaks · offline/online parity
- **LightGBM** · Optuna · **alert thresholds chosen by expected dollar cost**
- **MLflow registry** with a coded champion/challenger gate · scoring API with **shadow mode**
- **Drift monitoring** → retrain → re-gate, in one reproducible demo

`LightGBM` `MLflow` `Optuna` `DuckDB` `FastAPI` `K8s`

</td>
</tr>
</table>

---

## 📚 All projects

### 🧩 LLM applications

| Project | What it shows | Stack |
|---|---|---|
| [📚 enterprise-rag-platform](https://github.com/SaketOdin/enterprise-rag-platform) | Multi-tenant RAG with citations: pgvector HNSW + full-text fused with RRF, Redis Streams ingestion with a dead-letter queue, every query scoped to its tenant | `pgvector` `Redis` `Claude` `K8s` |
| [🕸️ graphrag-knowledge-graph](https://github.com/SaketOdin/graphrag-knowledge-graph) | Knowledge graph from documents with path-cited multi-hop answers; honest vector vs. graph vs. hybrid evaluation, **including where vector wins** | `Neo4j` `networkx` `Claude` |
| [🤖 agent-workflow-platform](https://github.com/SaketOdin/agent-workflow-platform) | Hand-written Claude tool loop with **human approval gates**, checkpoint & resume, idempotency keys and token/cost budgets | `Claude` `Postgres` `Redis` `SSE` |
| [🧠 agent-memory-layer](https://github.com/SaketOdin/agent-memory-layer) | Long-term assistant memory: supersedes outdated facts but keeps history, hybrid retrieval in a token budget, per-user isolation and hard delete | `Claude` `pgvector` `FastAPI` |
| [📈 india-stock-research-agent](https://github.com/SaketOdin/india-stock-research-agent) | Cited research notes on NSE/BSE stocks; metrics computed in code and **every number verified** against its source | `Claude` `Redis` `MCP` |
| [🖥️ ai-portfolio-demo](https://github.com/SaketOdin/ai-portfolio-demo) | Clickable front end over the RAG, gateway and agent services: streaming chat, gateway playground, approve/reject tool calls | `Next.js` `TypeScript` `Playwright` |

### 🏗️ LLM infrastructure

| Project | What it shows | Stack |
|---|---|---|
| [🔀 llm-gateway](https://github.com/SaketOdin/llm-gateway) | One API over multiple LLM providers: automatic failover, caching, Redis Lua token-bucket rate limits, per-key cost accounting, load-tested | `FastAPI` `Redis` `Prometheus` |
| [🔐 guarded-llm-gateway](https://github.com/SaketOdin/guarded-llm-gateway) | Guardrails and gateway as one stack: scans prompts, documents, tool calls and streamed answers, and **blocked requests never reach the model**; caching, budgets and failover behind it, with published validation reports | `FastAPI` `Redis` `Postgres` `OpenTelemetry` |
| [🔌 mcp-knowledge-server](https://github.com/SaketOdin/mcp-knowledge-server) | MCP server for safe company-data access: read-only SQL behind three guard layers, OAuth/JWT, per-tenant isolation, audit log | `MCP` `sqlglot` `JWT` |
| [⚡ llm-inference-optimization-lab](https://github.com/SaketOdin/llm-inference-optimization-lab) | Reproducible benchmarks of quantization, prefix caching, speculative decoding and batching, with quality measured alongside speed | `PyTorch` `transformers` `vLLM` |

### 🛡️ Quality & safety

| Project | What it shows | Stack |
|---|---|---|
| [🧪 llm-eval-platform](https://github.com/SaketOdin/llm-eval-platform) | LLM-as-judge with calibration (Cohen's kappa), bootstrap CIs + McNemar tests so CI fails only on *real* regressions | `Python` `Statistics` `Claude` |
| [⚖️ agent-frameworks-benchmark](https://github.com/SaketOdin/agent-frameworks-benchmark) | One agent built six ways (raw SDK, LangGraph, LangChain, CrewAI, Google ADK, Microsoft Agent Framework) and scored on the same cases | `LangGraph` `CrewAI` `ADK` |

### 📈 ML systems

| Project | What it shows | Stack |
|---|---|---|
| [🎬 llm-recsys-reranker](https://github.com/SaketOdin/llm-recsys-reranker) | Multi-stage recommender on MovieLens: ALS + two-tower candidates, LightGBM LambdaRank, Claude reranking constrained to real items | `PyTorch` `FAISS` `LightGBM` |
| [📦 demand-forecasting-foundation-models](https://github.com/SaketOdin/demand-forecasting-foundation-models) | Zero-shot Chronos vs. LightGBM and statistical baselines; rolling backtests, probabilistic forecasts, inventory-cost evaluation | `Chronos` `LightGBM` `statsforecast` |
| [🎯 finetune-serving-lab](https://github.com/SaketOdin/finetune-serving-lab) | LoRA / QLoRA fine-tune for ticket-to-JSON extraction, leakage-safe splits, vLLM or CPU serving, cost break-even vs. an API | `PEFT` `transformers` `vLLM` |

---

## 🧭 How I build AI systems

| | Principle | In practice |
|---|---|---|
| 📏 | **Measure before claiming** | Every project has an eval set and a CI gate; results are labelled with data, seed and hardware |
| 🧮 | **Deterministic where possible** | Math, permissions and data access live in code; the LLM does language |
| 🛡️ | **Design for failure** | Retries, dead-letter queues, failover, rate limits, budgets and human approval gates from day one |
| 🔐 | **Secure by default** | Tenant isolation, least-privilege tools, audit logs, and untrusted content never treated as instructions |
| 🧱 | **Hexagonal architecture** | Business logic behind ports, so every system runs in-memory for tests and swaps in real infrastructure in production |

---

## 🛠️ Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,fastapi,nextjs,react,tailwind,postgres,redis,docker,kubernetes,githubactions,prometheus,pytorch&perline=13" alt="Tech stack icons" />
</p>

| Area | Tools |
|---|---|
| **LLMs** | Claude API (tool use, streaming, prompt caching, structured outputs, batches) · RAG · GraphRAG · agents · MCP · LLM-as-judge evals |
| **Agent frameworks** | LangGraph · LangChain · CrewAI · Google ADK · Microsoft Agent Framework |
| **Backend** | Python · asyncio · FastAPI · Pydantic · TypeScript · Next.js · PostgreSQL / pgvector · Redis (Streams, Lua) · Neo4j |
| **ML** | PyTorch · transformers + PEFT (LoRA / QLoRA) · vLLM · scikit-learn · LightGBM · Optuna · FAISS · Chronos · pandas |
| **MLOps** | MLflow (tracking + registry) · champion/challenger gates · shadow deployment · drift monitoring (PSI) |
| **AI safety** | Prompt-injection & PII guardrails · red-team harnesses · canary tokens · approval gates · audit logging |
| **Platform** | Docker · dev containers / Codespaces · Kubernetes (HPA, PDB) · GitHub Actions · Prometheus · OpenTelemetry |

---

## 🧠 ML foundations

<details>
<summary>Earlier coursework and experiments in classical ML, deep learning and agents</summary>
<br>

| Project | Topic |
|---|---|
| [MelanomaDetectionAssignment](https://github.com/SaketOdin/MelanomaDetectionAssignment) | CNN for melanoma (skin-lesion) detection |
| [AdvancedRegression](https://github.com/SaketOdin/AdvancedRegression) | Advanced regression modelling |
| [BikeSharingCaseStudy_Saket](https://github.com/SaketOdin/BikeSharingCaseStudy_Saket) | Bike-sharing demand modelling |
| [LendingCaseStudy_C55_SaketGupta](https://github.com/SaketOdin/LendingCaseStudy_C55_SaketGupta) | Lending Club loan-default analysis (EDA) |
| [FinanceAgent](https://github.com/SaketOdin/FinanceAgent) · [ResearchAgent](https://github.com/SaketOdin/ResearchAgent) · [StockAgent](https://github.com/SaketOdin/StockAgent) | Early LLM agent experiments |

</details>

---

## 📫 Let's connect

<p>
  <a href="https://www.linkedin.com/in/saket-gupta-11739523/"><img src="https://img.shields.io/badge/LinkedIn-Saket%20Gupta-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
</p>

Open to **Technical Architect roles with hands-on AI**: RAG, agents, evaluation, safety and ML in production.

<sub>Design choices, trade-offs and the parts I'd change are written up in each repo's docs.</sub>
