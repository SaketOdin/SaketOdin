<div align="center">

# Hi, I'm Saket 👋

<a href="https://github.com/SaketOdin">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=D97757&center=true&vCenter=true&width=640&lines=AI+Engineer+%C2%B7+LLM+Systems;RAG+that+cites+its+sources;Agents+with+human-in-the-loop+safety;Evals+that+catch+real+regressions;From+notebook+to+production" alt="Typing intro" />
</a>

<p>
  <img src="https://img.shields.io/badge/Focus-LLM%20Systems-D97757?style=for-the-badge" />
  <img src="https://img.shields.io/badge/RAG-Agents-6E40C9?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Evals-Observability-0E8A16?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Platform-Kubernetes-326CE5?style=for-the-badge" />
</p>

</div>

<!-- TODO(Saket): replace this paragraph with 2-3 lines in your own words:
     current role, years of experience, domain (e.g. finance), and the AI role you're looking for. -->
I build **production-minded LLM systems**: retrieval that cites its sources, agents that ask before they act,
and the infrastructure that keeps AI reliable, observable and affordable. I care about the parts that make AI
work *outside* a notebook: **evaluation, failure handling, security and cost.**

```python
saket = {
    "focus":      ["RAG", "AI agents", "LLM infrastructure", "evaluation", "fine-tuning"],
    "stack":      ["Python", "FastAPI", "Claude API", "Postgres + pgvector", "Redis", "Kubernetes", "Next.js"],
    "principles": ["measure before claiming", "deterministic where possible", "design for failure"],
    "open_to":    "AI / LLM engineering roles",
}
```

---

## 🗺️ The platform at a glance

Fourteen projects that fit together like one AI platform: applications, the infrastructure under them, and the
tooling that proves they work.

```mermaid
flowchart LR
    U([👤 User / recruiter]) --> DEMO[🖥️ ai-portfolio-demo<br/>Next.js + BFF]
    DEMO --> RAG[📚 enterprise-rag-platform]
    DEMO --> AGENT[🤖 agent-workflow-platform]
    DEMO --> GW[🔀 llm-gateway]
    GW --> P[(☁️ LLM providers)]
    RAG --> C[(🧠 Claude)]
    AGENT --> C
    STOCK[📈 india-stock-research-agent] --> C
    ARAG[🔎 agentic-rag-assistant] --> C
    DAA[📊 ai-data-analyst-agent] --> C
    SAAS[💳 ai-code-review-saas<br/>Next.js + FastAPI] --> C
    MCPC([💬 Claude Desktop / Code]) --> MCP[🔌 mcp-knowledge-server]
    EVAL[🧪 llm-eval-platform] -. nightly eval suite .-> RAG
    FT[🎯 finetune-serving-lab] -. quality / cost benchmark .-> C
    BENCH[⚖️ agent-frameworks-benchmark] --> C
    BENCH -. scored with .-> EVAL
    GUARD[🛡️ llm-guardrails-redteam] -. red-team attacks .-> RAG
    GUARD -. red-team attacks .-> ARAG
    GUARD -. red-team attacks .-> AGENT
    FRAUD[💳 fraud-detection-mlops<br/>LightGBM + MLflow] --> MLF[(📦 Model registry)]

    classDef app fill:#FDF1EC,stroke:#D97757,color:#222;
    classDef infra fill:#EEF3FD,stroke:#326CE5,color:#222;
    classDef qa fill:#EEF8EF,stroke:#0E8A16,color:#222;
    class DEMO,RAG,AGENT,STOCK,ARAG,DAA,SAAS app;
    class GW,MCP,GUARD infra;
    class EVAL,FT,BENCH,FRAUD qa;
```

---

## 🚀 Featured projects

### 🧩 LLM applications

<table>
<tr>
<td width="50%" valign="top">

#### [📚 enterprise-rag-platform](https://github.com/SaketOdin/enterprise-rag-platform)
Multi-tenant RAG service that answers with citations.

- Hybrid search: **pgvector HNSW + full-text, fused with RRF**
- Async ingestion on **Redis Streams** with retries and a dead-letter queue
- Tenant isolation with Postgres **Row-Level Security**
- Streaming answers over SSE · **eval gate** (Hit@k, MRR) in CI

`FastAPI` `pgvector` `Redis` `Claude` `K8s`

</td>
<td width="50%" valign="top">

#### [🤖 agent-workflow-platform](https://github.com/SaketOdin/agent-workflow-platform)
Tool-using agents you can trust in production.

- Hand-written **Claude tool-use loop**, no framework magic
- **Human approval gates** before risky tools run
- Checkpoint & resume · idempotency keys · **token/cost budgets**
- Live trace streaming · task-success evals

`FastAPI` `Claude` `Postgres` `Redis` `SSE`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [📈 india-stock-research-agent](https://github.com/SaketOdin/india-stock-research-agent)
Agent that writes cited research notes on NSE/BSE stocks.

- Financial metrics computed **in code, not by the LLM**
- **Every number in a note is verified** against the tool result it cites
- Advice-seeking prompts redirected to facts (research only, not advice)
- Batch jobs with resumable SSE progress · optional MCP server

`Claude` `FastAPI` `Redis` `MCP`

</td>
<td width="50%" valign="top">

#### [🖥️ ai-portfolio-demo](https://github.com/SaketOdin/ai-portfolio-demo)
A clickable front end over the RAG, gateway and agent services.

- Streaming RAG chat with clickable citations
- Gateway playground: route, cache hit, latency, cost
- Approve / reject agent tool calls in the browser
- **BFF** keeps API keys server-side · zero-cost **demo mode**

`Next.js` `TypeScript` `Tailwind` `Playwright`

</td>
</tr>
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

#### [📊 ai-data-analyst-agent](https://github.com/SaketOdin/ai-data-analyst-agent)
Ask a CSV or a database questions in plain English.

- Claude writes **SQL, Python and charts** in a planned, bounded loop
- **Read-only SQL guard** (sqlglot) · sandboxed Python with timeouts
- **Every number re-checked in code** with an independent query
- DuckDB / SQLite / Postgres · Vega-Lite charts · full run traces

`Claude` `DuckDB` `pandas` `sqlglot` `FastAPI`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### [💳 ai-code-review-saas](https://github.com/SaketOdin/ai-code-review-saas)
A complete GenAI SaaS product: paste a diff or a GitHub PR, get a **streaming AI code review** with
severity-ranked findings tied to file and line.

- **Auth:** argon2id passwords · JWT with rotating refresh tokens · httpOnly cookies + CSRF · orgs and roles
- **Billing:** Free / Pro / Team plans · **atomic quota enforcement** · Stripe test-mode checkout with **idempotent webhooks**
- **Platform:** per-plan rate limits · SSE streaming · tenant-isolation tests · audit log · Alembic migrations
- Runs end to end in **demo mode** with no API keys

`Next.js` `FastAPI` `Postgres` `pgvector` `Redis` `Stripe` `Claude`

</td>
</tr>
</table>

### 🏗️ LLM infrastructure

<table>
<tr>
<td width="50%" valign="top">

#### [🔀 llm-gateway](https://github.com/SaketOdin/llm-gateway)
One API in front of multiple LLM providers.

- Routing with **automatic failover** between providers
- Response caching · Redis Lua **token-bucket rate limits**
- Per-key cost accounting · Prometheus metrics
- **Load-tested**, with method and numbers in `docs/BENCHMARKS.md`

`FastAPI` `Redis` `Prometheus` `K8s`

</td>
<td width="50%" valign="top">

#### [🔌 mcp-knowledge-server](https://github.com/SaketOdin/mcp-knowledge-server)
Model Context Protocol server giving AI clients safe access to company data.

- Hybrid doc search with citations · schema-aware SQL tools
- Read-only SQL behind **three independent guard layers**
- **OAuth/JWT** auth · per-tenant isolation · per-client rate limits
- JSON **audit log** of every tool call · prompt-injection hygiene

`MCP` `Python` `sqlglot` `JWT`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### [🛡️ llm-guardrails-redteam](https://github.com/SaketOdin/llm-guardrails-redteam)
*"Is your LLM app safe, and can you prove it?"* A guard service in front of any LLM app, plus an automated
red-team harness that measures how many attacks get through.

- **Detectors:** prompt injection (incl. homoglyph / zero-width / base64 tricks and poisoned documents) · PII with
  checksum validation (cards, IBAN, Aadhaar, PAN) · secret leakage · system-prompt leaks via canary tokens
- **Policy engine** (YAML, per tenant): block · redact · flag · allow · audit log · Claude-as-judge only for ambiguous cases
- **Red-team harness:** 736 attacks across 8 categories, guarded vs. unguarded, plus a benign set to catch over-blocking
- **CI gates** on attack success rate and false-positive rate · HTML reports

`FastAPI` `Claude` `Red teaming` `Prometheus` `K8s`

</td>
</tr>
</table>

### 🧪 Evaluation & models

<table>
<tr>
<td width="50%" valign="top">

#### [🧪 llm-eval-platform](https://github.com/SaketOdin/llm-eval-platform)
*"How do you know your AI app works, and didn't get worse?"*

- Deterministic, retrieval and **LLM-as-judge** graders
- Judge reliability: position-swapped pairwise · **Cohen's kappa** calibration
- **Bootstrap CIs + McNemar tests**: the CI gate fails only on *real* regressions
- Result caching · Message Batches path · HTML trend reports

`Python` `Statistics` `Claude` `SQLite/Postgres`

</td>
<td width="50%" valign="top">

#### [🎯 finetune-serving-lab](https://github.com/SaketOdin/finetune-serving-lab)
Fine-tune a small open model, or call a frontier API?

- **LoRA / QLoRA** fine-tune for ticket-to-JSON extraction
- Leakage-safe splits (whole templates held out)
- Served by **vLLM** (GPU) or a micro-batching FastAPI server (CPU)
- Field-level evals vs. Claude and a regex baseline · **cost break-even calculator**

`PyTorch` `transformers` `PEFT` `vLLM`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### [⚖️ agent-frameworks-benchmark](https://github.com/SaketOdin/agent-frameworks-benchmark)
*"Should you use an agent framework, and which one?"* One customer-support agent, with refunds that need human
approval, built **six ways** and scored on the same cases.

- **Raw Claude SDK** vs. **LangGraph** · **LangChain** · **CrewAI** · **Google ADK** · **Microsoft Agent Framework**
- One shared interface, toolset, test-case set and scorer, so the comparison is fair
- Tricky cases: refunds over the policy limit, rejected approvals, prompt injection in tickets and help docs
- Each framework in its own environment and CI job · documented findings on where each framework fought back

`LangGraph` `LangChain` `CrewAI` `Google ADK` `Microsoft Agent Framework` `Claude`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### [💳 fraud-detection-mlops](https://github.com/SaketOdin/fraud-detection-mlops)
Classic ML in production, end to end: card-fraud detection from features to monitored, retrained models.

- **Point-in-time features** (velocity, geo jumps, merchant risk) with a test proving no future data leaks · offline/online parity
- **LightGBM** vs. logistic baseline · Optuna · calibration error tracked · **alert thresholds chosen by expected dollar cost**
- **MLflow registry** with a coded champion/challenger promotion gate · FastAPI scoring with **shadow mode**
- **Drift monitoring** (PSI, recall decay with label delay) → retrain → re-gate, all in one reproducible demo

`scikit-learn` `LightGBM` `Optuna` `MLflow` `DuckDB` `FastAPI` `K8s`

</td>
</tr>
</table>

> Every repo ships with **architecture docs + diagrams, ADRs** (decisions and trade-offs), a **Dockerfile**, and
> **CI** running lint, strict type checks, tests and an evaluation gate. The backend services add **Kubernetes**
> manifests and integration tests against real Postgres/Redis where they use them.

---

## 🧭 How I build AI systems

| | Principle | In practice |
|---|---|---|
| 📏 | **Measure before claiming** | Every project has an eval set and a CI gate, so quality regressions fail the build |
| 🧮 | **Deterministic where possible** | Math, permissions and data access live in code; the LLM does language |
| 🛡️ | **Design for failure** | Retries, dead-letter queues, provider failover, rate limits and budgets are built in from day one |
| 🔐 | **Secure by default** | Tenant isolation, least-privilege tools, audit logs, and untrusted content never treated as instructions |
| 🧱 | **Hexagonal architecture** | Business logic behind ports, so every system runs fully in-memory for tests and swaps in real infrastructure in production |

---

## 🛠️ Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,fastapi,nextjs,react,tailwind,postgres,redis,docker,kubernetes,githubactions,prometheus,pytorch&perline=13" alt="Tech stack icons" />
</p>

| Area | Tools |
|---|---|
| **LLMs** | Claude API (tool use, streaming, prompt caching, structured outputs, batches) · RAG · agents · MCP · LLM-as-judge evals |
| **Agent frameworks** | LangGraph · LangChain · CrewAI · Google ADK · Microsoft Agent Framework |
| **Backend** | Python · asyncio · FastAPI · Pydantic · TypeScript · Next.js · PostgreSQL / pgvector · Redis (Streams, Lua) |
| **Platform** | Docker · Kubernetes (HPA, PDB) · GitHub Actions · Prometheus · OpenTelemetry · structlog |
| **ML** | PyTorch · Hugging Face transformers + PEFT (LoRA / QLoRA) · vLLM · scikit-learn · LightGBM · Optuna · pandas · CNNs |
| **MLOps** | MLflow (tracking + registry) · champion/challenger gates · shadow deployment · drift monitoring (PSI) |
| **AI safety** | Prompt-injection & PII guardrails · red-team harnesses · canary tokens · audit logging |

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

<!-- TODO(Saket): uncomment and fill in the links you want public
<p>
  <a href="https://www.linkedin.com/in/YOUR-HANDLE"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:YOUR-EMAIL"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>
-->

Open to conversations about **AI / LLM engineering roles**, RAG, agents and evaluation.

<sub>Projects in this profile were built with AI assistance (Claude). Design choices, trade-offs and the parts I'd
change are written up in each repo's docs.</sub>
