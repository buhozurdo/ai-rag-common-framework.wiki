# Master Wiki Index (English)

This document is the **Comprehensive Catalog** of all technical articles, architecture deep dives, getting started guides, and production runbooks available in the English wiki.

---

## Quick Navigation
- [1. Index by Modules and Folders](#1-index-by-modules-and-folders)
- [2. Code Component Mapping (`common_framework.*`)](#2-code-component-mapping)
- [3. Engineering Persona Mapping](#3-engineering-persona-mapping)
- [4. Complete Document Catalog](#4-complete-document-catalog)

---

## 1. Index by Modules and Folders

### 01. Architecture and Concepts
1. [01. System Philosophy, Architecture, and Trade-offs](en-01-01-system-philosophy-and-design): Zero-Bloat design principles, Ports & Adapters, request lifecycle, and architectural decision matrix.
2. [02. Design Patterns in RAG and Agent Systems](en-01-02-design-patterns-in-rag-and-agents): Factory, Strategy, Circuit Breaker, Proxy Caching, Interceptor (HITL), and State Machine patterns.
3. [03. Data Anatomy and Lifecycle](en-01-03-data-anatomy-and-lifecycle): Dual indexing (FTS5 + Dense Vectors), GEMV BLAS acceleration, SQLite WAL concurrency, and online query lifecycle.
4. [04. Multi-Agent Systems and Orchestration Topologies](en-01-04-multi-agent-systems-and-orchestration-topologies): Comparing ReAct vs Supervisor vs StateGraph and mitigating agent failure modes.

### 02. Getting Started
1. [01. Quickstart: Your First RAG in 15 Lines](en-02-01-quickstart-your-first-rag): Functional end-to-end RAG pipeline using embedded `SQLiteVectorStore` and `RAGEngine`.
2. [02. Installation, Configuration, and Environments](en-02-02-installation-configuration-and-environments): Optional feature bundles (`[api]`, `[mcp]`, `[rag]`, `[all]`), `.env` template, and settings precedence.
3. [03. CLI Guide and Playground (`ai-rag`)](en-02-03-cli-interactive-guide-and-playground): Diagnostics via `doctor`, live prototyping with `repl`, microservice scaffolding with `init`, and `rag-mcp`.
4. [04. Key Concepts, Glossary, and Mental Models](en-02-04-key-concepts-glossary-and-mental-models): Tokens, Embeddings, BM25, Cosine Similarity, RRF, Cross-Encoders, and the RAG Triad.

### 03. Implementation and Components
1. [01. LLM Engine: Resilience, Failover, and Semantic Caching](en-03-01-llm-engine-resilience-and-caching): Multi-provider support, `FallbackLLMClient`, Pydantic Structured Outputs, and `SemanticCache`.
2. [02. Advanced RAG: Hybrid Search, RRF, and Two-Stage Reranking](en-03-02-advanced-rag-hybrid-search-and-reranking): Okapi BM25 + Dense Vectors fused via RRF, HyDE, MultiQuery, and Cross-Encoders.
3. [03. Autonomous Agents, Supervisors, and StateGraph](en-03-03-autonomous-agents-and-stategraph): ReAct reasoning loops, `AgentBus`, cyclic state machines, and Human-in-the-Loop hooks.
4. [04. Model Context Protocol (MCP 2.x)](en-03-04-model-context-protocol-mcp): MCP servers and clients over `stdio` and `SSE`, dynamic tool mounting, and `as_tool()`.
5. [05. Security, Guardrails, and Sandboxing](en-03-05-security-guardrails-and-sandboxing): Ephemeral `CodeInterpreter` sandbox, PII sanitization, Prompt Injection Guard, and SSRF mitigation.
6. [06. API Gateway with FastAPI and RAG Routes](en-03-06-fastapi-api-gateway-and-routes): Production HTTP microservice with `create_app`, `/query`, `/retrieve`, `/ingest`, SSE streaming, and MCP auth.
7. [07. Conversational and Vector Memory](en-03-07-conversational-and-vector-memory): Short-term buffer preserving system prompts and long-term episodic `VectorMemory`.
8. [08. Collections, Namespaces, and Multi-Tenancy](en-03-08-collections-and-multitenancy): Logical vector partitioning with namespaces vs physical multi-database isolation.

### 04. Creative Patterns and Recipes
1. [01. Practical and Advanced Recipes](en-04-01-practical-and-advanced-recipes): Self-healing code loops, FinOps cost-shield routing, and < 100MB Docker containers.
2. [02. Testing, Mocking, and CI/CD (\$0 APIs)](en-04-02-testing-mocking-and-cicd): Offline unit tests with `MockEmbeddingProvider`, pytest fixtures, and GitHub Actions.
3. [03. Migration Guide from LangChain and LlamaIndex](en-04-03-migration-from-langchain-and-llamaindex): Direct class mapping, removing bloatware, and side-by-side code comparisons.

### 05. Staff Engineer Guide and Production
1. [01. Staff Engineer Guide: SLAs, Observability, FinOps, and Production](en-05-01-enterprise-architecture-slas-observability-and-finops): Latency budgets (p95), W3C `traceparent`, Prometheus `/metrics`, RAG Triad Evals, and Checklist.
2. [02. Production Troubleshooting and Incident Runbook](en-05-02-troubleshooting-and-production-runbook): Fast triage trees for RateLimits, 502 Bad Gateway, SQLite database locks, and SSRF rejections.

### Quick Reference
- [API Cheat Sheet: Quick Reference Guide](en-API-CHEATSHEET): Compact signatures, parameters, and snippets for the entire framework.

---

## 2. Code Component Mapping

| Framework Module | Core Classes and Functions | Relevant Wiki Documents |
| :--- | :--- | :--- |
| `common_framework.core` | `LLMFactory`, `FallbackLLMClient`, `SemanticCache`, `CachedLLMClient`, `Settings` | [LLM Engine & Cache](en-03-01-llm-engine-resilience-and-caching), [Installation](en-02-02-installation-configuration-and-environments) |
| `common_framework.rag` | `RAGEngine`, `Document`, `SQLiteVectorStore`, `RecursiveTextSplitter`, `BM25Index` | [Quickstart](en-02-01-quickstart-your-first-rag), [Advanced RAG](en-03-02-advanced-rag-hybrid-search-and-reranking), [Collections](en-03-08-collections-and-multitenancy) |
| `common_framework.agents` | `ReActAgent`, `AgentSupervisor`, `AgentBus`, `StateGraph`, `VectorMemory` | [Agents & StateGraph](en-03-03-autonomous-agents-and-stategraph), [Memory](en-03-07-conversational-and-vector-memory) |
| `common_framework.mcp` | `FrameworkMCPServer`, `FrameworkMCPClient`, `create_mcp_server`, `as_tool` | [Model Context Protocol](en-03-04-model-context-protocol-mcp) |
| `common_framework.guardrails`| `PromptGuardrail`, `PIISanitizer`, `RedactionStrategy`, `CodeInterpreter` | [Security & Sandboxing](en-03-05-security-guardrails-and-sandboxing) |
| `common_framework.api` | `create_app`, `create_rag_router`, `mount_mcp_to_fastapi`, `MCPAuthMiddleware` | [FastAPI Gateway](en-03-06-fastapi-api-gateway-and-routes) |
| `common_framework.observability`| `TokenCostTracker`, `global_prometheus_registry`, `trace_span` | [Staff Guide & FinOps](en-05-01-enterprise-architecture-slas-observability-and-finops) |
| `common_framework.eval` | `RAGTriadEvaluator`, `HallucinationDetector`, `RAGTriadScore` | [Staff Guide & Evals](en-05-01-enterprise-architecture-slas-observability-and-finops) |
| `common_framework.cli` | `ai-rag doctor`, `ai-rag repl`, `ai-rag init`, `rag-mcp` | [CLI Guide](en-02-03-cli-interactive-guide-and-playground) |

---

## 3. Engineering Persona Mapping

```mermaid
flowchart TD
    Engineer["Engineer / Architect"] --> Level{"Select Your Role"}

    Level -- "Junior / Getting Started" --> R1["Getting Started Path"]
    Level -- "Mid / Senior Engineer" --> R2["Architecture & Implementation"]
    Level -- "Staff / Principal / Lead" --> R3["Platform, FinOps & Production"]

    R1 --> D1["1. Quickstart in 15 lines<br/>2. Setup and .env<br/>3. CLI Doctor and REPL<br/>4. Glossary of Concepts"]
    R2 --> D2["1. RAG Design Patterns<br/>2. Hybrid Search & RRF<br/>3. Agents & StateGraph<br/>4. FastAPI Gateway<br/>5. Offline Testing ($0 APIs)"]
    R3 --> D3["1. Latency Budgets (p95)<br/>2. OpenTelemetry W3C & Prometheus<br/>3. FinOps TokenCostTracker<br/>4. Multi-Tenant Physical Isolation<br/>5. Production Incident Runbook"]
```

---

## 4. Complete Document Catalog

| # | Document | Module | Recommended Level | Brief Summary |
| :-: | :--- | :--- | :-: | :--- |
| **0** | [API Cheat Sheet](en-API-CHEATSHEET) | Root | All Levels | Compact signatures, parameters, and snippets for all exported symbols. |
| **1** | [Philosophy & Design](en-01-01-system-philosophy-and-design) | 01. Architecture | Senior / Staff | Zero-Bloat principles, Ports & Adapters, and architectural trade-offs. |
| **2** | [Design Patterns in RAG](en-01-02-design-patterns-in-rag-and-agents) | 01. Architecture | Senior | Factory, Strategy, Circuit Breaker, Proxy, and State Machine patterns. |
| **3** | [Data Anatomy & Lifecycle](en-01-03-data-anatomy-and-lifecycle) | 01. Architecture | Senior / Staff | Dual indexing (FTS5 + Dense Vectors), GEMV BLAS, and SQLite WAL mode. |
| **4** | [Multi-Agent Topologies](en-01-04-multi-agent-systems-and-orchestration-topologies) | 01. Architecture | Senior / Staff | ReAct vs Supervisor vs StateGraph and loop mitigation strategies. |
| **5** | [Quickstart RAG](en-02-01-quickstart-your-first-rag) | 02. Getting Started | Junior / Mid | 15-line RAG pipeline using embedded SQLite storage. |
| **6** | [Installation & Environments](en-02-02-installation-configuration-and-environments) | 02. Getting Started | Junior / Mid | Optional feature bundles, `.env` template, and configuration precedence. |
| **7** | [CLI Guide & Playground](en-02-03-cli-interactive-guide-and-playground) | 02. Getting Started | Junior / Mid | Commands `doctor`, interactive `repl`, `init`, and `rag-mcp`. |
| **8** | [Glossary & Mental Models](en-02-04-key-concepts-glossary-and-mental-models) | 02. Getting Started | Junior / Mid | Tokens, Embeddings, BM25, Cosine, RRF, Cross-Encoders, and RAG Triad. |
| **9** | [LLM Engine & Cache](en-03-01-llm-engine-resilience-and-caching) | 03. Components | Mid / Senior | `LLMFactory`, `FallbackLLMClient`, Structured Outputs, and Semantic Cache. |
| **10** | [Advanced RAG & Reranking](en-03-02-advanced-rag-hybrid-search-and-reranking) | 03. Components | Mid / Senior | Okapi BM25 + Dense Vectors via RRF, HyDE, and Cross-Encoders. |
| **11** | [Agents & StateGraph](en-03-03-autonomous-agents-and-stategraph) | 03. Components | Mid / Senior | ReAct loops, Supervisor-Worker, AgentBus, StateGraph, and HITL hooks. |
| **12** | [Model Context Protocol](en-03-04-model-context-protocol-mcp) | 03. Components | Mid / Senior | MCP 2.x servers and clients (stdio / SSE), `as_tool()`. |
| **13** | [Security & Sandboxing](en-03-05-security-guardrails-and-sandboxing) | 03. Components | Mid / Senior | Isolated subprocess, PII Sanitizer, Prompt Injection Guard, and SSRF. |
| **14** | [FastAPI Gateway & Routes](en-03-06-fastapi-api-gateway-and-routes) | 03. Components | Mid / Senior | Production HTTP microservice with `create_app`, RAG routes, and MCP auth. |
| **15** | [Conversational Memory](en-03-07-conversational-and-vector-memory) | 03. Components | Mid / Senior | Sliding buffer preserving system prompts and long-term `VectorMemory`. |
| **16** | [Collections & Multi-Tenancy](en-03-08-collections-and-multitenancy) | 03. Components | Senior / Staff | Logical namespace partitioning vs physical multi-database isolation. |
| **17** | [Advanced Recipes](en-04-01-practical-and-advanced-recipes) | 04. Patterns | Senior / Staff | Self-healing pipelines, Cost-Shield FinOps, and Docker < 100MB. |
| **18** | [Testing & CI/CD](en-04-02-testing-mocking-and-cicd) | 04. Patterns | Mid / Senior | Deterministic offline unit testing with `MockEmbeddingProvider` ($0 APIs). |
| **19** | [Migration from LangChain](en-04-03-migration-from-langchain-and-llamaindex) | 04. Patterns | Senior | Direct class mapping, eliminating bloatware, and code comparisons. |
| **20** | [Staff Guide & FinOps](en-05-01-enterprise-architecture-slas-observability-and-finops) | 05. Production | Staff / Principal | Latency budgets (p95), OpenTelemetry W3C, Prometheus, RAG Evals. |
| **21** | [Troubleshooting & Runbook](en-05-02-troubleshooting-and-production-runbook) | 05. Production | Staff / Ops | Fast triage tree for RateLimits, 502, SQLite locks, and SSRF. |
