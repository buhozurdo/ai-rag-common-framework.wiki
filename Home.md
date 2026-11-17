# AI RAG Common Framework - Wiki Home

Welcome to the **Official Engineering & Architecture Wiki** for `ai-rag-common-framework`.

Bienvenido a la **Wiki Oficial de Arquitectura e Ingeniería** de `ai-rag-common-framework`.

---

## Language Hub / Selector de Idioma

Select your preferred language to explore the complete documentation suite:

| Language / Idioma | Home & Learning Paths | Master Index (Índice Completo) | API Cheat Sheet |
| :--- | :--- | :--- | :--- |
| **English** | [**English Wiki (en/README.md)**](en/README.md) | [**English Index (en/INDEX.md)**](en/INDEX.md) | [**API Cheat Sheet**](en/API-CHEATSHEET.md) |
| **Español** | [**Wiki en Español (es/README.md)**](es/README.md) | [**Índice en Español (es/INDEX.md)**](es/INDEX.md) | [**Hoja de Referencia**](es/API-CHEATSHEET.md) |

---

## High-Level System Architecture

`ai-rag-common-framework` is a zero-bloat, strongly typed foundation library for building production-grade RAG systems, autonomous multi-agent teams, and Model Context Protocol (MCP 2.x) microservices:

```mermaid
flowchart TD
    subgraph Clients ["1. Driving Clients (Inbound)"]
        CLI["CLI Tooling (ai-rag repl, doctor, init)"]
        FastAPI["FastAPI HTTP / SSE Gateway"]
        MCPClient["Model Context Protocol (stdio / SSE)"]
    end

    subgraph Security ["2. Edge Security & Guardrails"]
        Guard["PromptGuardrail (Jailbreaks & Injections)"]
        PII["PIISanitizer (In-Flight PII Redaction)"]
        SSRF["SSRF Mitigation (Cloud Metadata Defense)"]
    end

    subgraph CoreEngine ["3. Domain Core Engine"]
        RAG["RAGEngine (Hybrid BM25 + Dense + RRF)"]
        Agents["Autonomous Agents (ReAct & Supervisor)"]
        StateGraph["StateGraph (Deterministic Workflows)"]
        Memory["Dual Memory (Buffer + Semantic VectorMemory)"]
        Cache["SemanticCache (< 2ms Sub-Millisecond Cosine)"]
    end

    subgraph Infrastructure ["4. Driven Infrastructure & Adapters"]
        Storage[("SQLiteVectorStore (FTS5 + BLAS GEMV)")]
        LLMs["Unified LLM Engine (Gemini / OpenAI / Anthropic / Ollama)"]
        Sandbox["CodeInterpreter (Isolated Subprocess Sandbox)"]
        Telemetry["Observability (OpenTelemetry W3C + Prometheus)"]
    end

    Clients --> Security
    Security --> CoreEngine
    CoreEngine --> Infrastructure
```

---

## Direct Navigation by Subject

```mermaid
flowchart LR
    Home["Wiki Home"] --> GS["Getting Started"]
    Home --> Arch["Architecture"]
    Home --> Impl["Deep Dives"]
    Home --> Recipes["Advanced Recipes"]
    Home --> Staff["Staff & Production"]

    GS --> G1["Quickstart (15 lines)<br/>Setup & .env<br/>CLI Guide<br/>Glossary & Mental Models"]
    Arch --> A1["Philosophy & Trade-offs<br/>Design Patterns<br/>Data Lifecycle & WAL<br/>Multi-Agent Topologies"]
    Impl --> I1["LLM Engine & Failover<br/>Hybrid Search & RRF<br/>Agents & StateGraph<br/>MCP 2.x Protocols<br/>FastAPI Gateway<br/>Multi-Tenancy & Namespaces"]
    Recipes --> R1["Self-Healing Pipelines<br/>FinOps Cost Shields<br/>Deterministic Testing ($0)<br/>LangChain Migration"]
    Staff --> S1["Latency Budgets (p95)<br/>TokenCostTracker<br/>Prometheus & OpenTelemetry<br/>RAG Triad Evals<br/>Incident Runbook"]
```

---

## Key Highlights & Capabilities

- **Zero-Bloat Philosophy:** No 12-layer inheritance trees, no magic prompt templates, no dependency hell. Native Python standard library + Pydantic V2.
- **Embedded Storage:** ACID-compliant `SQLiteVectorStore` with full-text search (FTS5) and BLAS GEMV vector acceleration—zero external database daemons required.
- **Model Context Protocol (MCP 2.x):** Full native implementation of MCP servers and clients over `stdio` and `SSE`.
- **Bulletproof Resilience:** Multi-provider fallback chain (`FallbackLLMClient`) automatically circuit-breaks across OpenAI, Gemini, Anthropic, and local Ollama models.
- **Enterprise FinOps & Observability:** Real-time token and dollar tracking (`TokenCostTracker`), native Prometheus `/metrics`, and W3C `traceparent` OpenTelemetry distributed tracing.

---

## Quick Links to Most Popular Articles

- **English:**
  - [Quickstart: Your First RAG in 15 Lines](en/02-getting-started/01-quickstart-your-first-rag.md)
  - [FastAPI API Gateway and Routes](en/03-implementation-and-components/06-fastapi-api-gateway-and-routes.md)
  - [Autonomous Agents and StateGraph](en/03-implementation-and-components/03-autonomous-agents-and-stategraph.md)
  - [Production Incident Runbook](en/05-staff-engineer-guide-and-production/02-troubleshooting-and-production-runbook.md)
  - [API Cheat Sheet](en/API-CHEATSHEET.md)

- **Español:**
  - [Quickstart: Tu Primer RAG en 15 Líneas](es/02-getting-started/01-quickstart-tu-primer-rag.md)
  - [API Gateway con FastAPI y Rutas RAG](es/03-implementacion-y-componentes/06-api-gateway-fastapi-y-rutas.md)
  - [Agentes Autónomos y StateGraph](es/03-implementacion-y-componentes/03-agentes-autonomos-y-stategraph.md)
  - [Runbook de Producción y Troubleshooting](es/05-guia-staff-engineer-y-produccion/02-troubleshooting-y-runbook-de-errores.md)
  - [Hoja de Referencia (API Cheat Sheet)](es/API-CHEATSHEET.md)
