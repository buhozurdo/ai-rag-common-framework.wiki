# Índice Maestro de la Wiki (Español)

Este documento es el **Catálogo Exhaustivo** de todos los artículos técnicos, guías de arquitectura, tutoriales de inicio y manuales de producción disponibles en la wiki en español.

---

## Navegación Rápida
- [1. Índice por Módulos y Carpetas](#1-índice-por-módulos-y-carpetas)
- [2. Mapeo por Componentes del Código (`common_framework.*`)](#2-mapeo-por-componentes-del-código)
- [3. Mapeo por Perfil de Ingeniería](#3-mapeo-por-perfil-de-ingeniería)
- [4. Tabla Completa de Documentos](#4-tabla-completa-de-documentos)

---

## 1. Índice por Módulos y Carpetas

### 01. Arquitectura y Conceptos
1. [01. Filosofía de Diseño, Arquitectura y Trade-offs](01-arquitectura-y-conceptos/01-filosofia-y-diseno-del-sistema.md): Principios Zero-Bloat, Puertos y Adaptadores, Ciclo de vida y Matriz de decisiones de ingeniería.
2. [02. Patrones de Diseño en Sistemas RAG y Agentes](01-arquitectura-y-conceptos/02-patrones-de-diseno-en-sistemas-rag-y-agentes.md): Factory, Strategy, Circuit Breaker, Proxy de Caching, Interceptores HITL y State Machine.
3. [03. Anatomía y Ciclo de Vida de los Datos](01-arquitectura-y-conceptos/03-anatomia-y-ciclo-de-vida-de-datos.md): Ingesta dual (FTS5 + Vectores), GEMV BLAS, WAL mode de SQLite y flujo de consulta.
4. [04. Sistemas Multi-Agente y Topologías de Orquestación](01-arquitectura-y-conceptos/04-sistemas-multi-agente-y-topologias-de-orquestacion.md): Comparativa ReAct vs Supervisor vs StateGraph y mitigación de fallos estocásticos.

### 02. Getting Started
1. [01. Quickstart: Tu Primer RAG en 15 Líneas](02-getting-started/01-quickstart-tu-primer-rag.md): Primer RAG funcional con `SQLiteVectorStore` embebido y `RAGEngine`.
2. [02. Instalación, Configuración y Entornos](02-getting-started/02-instalacion-configuracion-y-entornos.md): Bundles opcionales (`[api]`, `[mcp]`, `[rag]`, `[all]`), plantilla de `.env` y precedencia de configuración.
3. [03. Guía Interactiva de la CLI (`ai-rag`)](02-getting-started/03-guia-interactiva-cli-y-playground.md): Diagnósticos con `doctor`, REPL interactivo en terminal, `init` y `rag-mcp`.
4. [04. Conceptos Clave, Glosario y Modelos Mentales](02-getting-started/04-conceptos-clave-glosario-y-modelos-mentales.md): Tokens, Embeddings, BM25, Coseno, RRF, Bi-Encoder vs Cross-Encoder y Tríada RAG.

### 03. Implementación y Componentes
1. [01. Motor LLM: Resiliencia, Fallbacks y Cache Semántico](03-implementacion-y-componentes/01-motor-llm-resiliencia-y-cache.md): Multi-proveedor, `FallbackLLMClient`, Pydantic Structured Outputs y `SemanticCache`.
2. [02. RAG Avanzado: Búsqueda Híbrida, RRF y Reranking](03-implementacion-y-componentes/02-rag-avanzado-recuperacion-hibrida-y-reranking.md): Okapi BM25 + Dense Vectors fusionados con RRF, HyDE, MultiQuery y Cross-Encoders.
3. [03. Agentes Autónomos, Supervisores y StateGraph](03-implementacion-y-componentes/03-agentes-autonomos-y-stategraph.md): Loops ReAct, bus unificado `AgentBus`, grafos cíclicos y Human-in-the-Loop.
4. [04. Model Context Protocol (MCP 2.x)](03-implementacion-y-componentes/04-mcp-model-context-protocol.md): Servidores y clientes MCP sobre `stdio` y `SSE`, inyección dinámica y `as_tool()`.
5. [05. Seguridad, Guardrails y Sandboxing](03-implementacion-y-componentes/05-seguridad-guardrails-y-sandboxing.md): `CodeInterpreter` aislado, sanitización de PII, Prompt Injection Guard y mitigación SSRF.
6. [06. API Gateway con FastAPI y Rutas RAG](03-implementacion-y-componentes/06-api-gateway-fastapi-y-rutas.md): Microservicio HTTP con `create_app`, `/query`, `/retrieve`, `/ingest`, streaming SSE y auth MCP.
7. [07. Memoria Conversacional y Vectorial](03-implementacion-y-componentes/07-memoria-conversacional-y-vectorial.md): Buffer de corto plazo con preservación de System Prompt y memoria episódica `VectorMemory`.
8. [08. Colecciones y Estrategias Multi-Tenant](03-implementacion-y-componentes/08-colecciones-y-multitenancy.md): Particionado de vectores, namespaces y aislamiento lógico vs físico por base de datos.

### 04. Patrones Creativos y Recetas
1. [01. Patrones Creativos y Recetas Avanzadas](04-patrones-creativos-y-recetas/01-recetas-practicas-y-avanzadas.md): Pipelines auto-reparables, escudos de costo FinOps y contenedores Docker < 100MB.
2. [02. Testing, Mocking y CI/CD (\$0 en APIs)](04-patrones-creativos-y-recetas/02-testing-mocking-y-ci-cd.md): Tests unitarios deterministas con `MockEmbeddingProvider`, fixtures de pytest y GitHub Actions.
3. [03. Guía de Migración desde LangChain y LlamaIndex](04-patrones-creativos-y-recetas/03-migracion-desde-langchain-y-llamaindex.md): Mapeo de conceptos, eliminación de bloatware y comparativas de código.

### 05. Guía Staff Engineer y Producción
1. [01. Guía Staff Engineer: SLAs, Observabilidad, FinOps y Producción](05-guia-staff-engineer-y-produccion/01-arquitectura-empresarial-sla-observabilidad-y-costos.md): Presupuestos de latencia p95, W3C `traceparent`, `/metrics` Prometheus, Evals RAG Triad y Checklist.
2. [02. Troubleshooting y Runbook de Producción](05-guia-staff-engineer-y-produccion/02-troubleshooting-y-runbook-de-errores.md): Árbol de triaje para Rate Limits, 502 Bad Gateway, bloqueos de SQLite y fallos SSRF.

### Referencia Rápida
- [API Cheat Sheet: Hoja de Referencia Rápida](API-CHEATSHEET.md): Firmas, parámetros y snippets compactos de todo el framework.

---

## 2. Mapeo por Componentes del Código

| Módulo del Framework | Clases y Funciones Clave | Artículos de la Wiki |
| :--- | :--- | :--- |
| `common_framework.core` | `LLMFactory`, `FallbackLLMClient`, `SemanticCache`, `CachedLLMClient`, `Settings` | [Motor LLM y Cache](03-implementacion-y-componentes/01-motor-llm-resiliencia-y-cache.md), [Instalación](02-getting-started/02-instalacion-configuracion-y-entornos.md) |
| `common_framework.rag` | `RAGEngine`, `Document`, `SQLiteVectorStore`, `RecursiveTextSplitter`, `BM25Index` | [Quickstart](02-getting-started/01-quickstart-tu-primer-rag.md), [RAG Avanzado](03-implementacion-y-componentes/02-rag-avanzado-recuperacion-hibrida-y-reranking.md), [Colecciones](03-implementacion-y-componentes/08-colecciones-y-multitenancy.md) |
| `common_framework.agents` | `ReActAgent`, `AgentSupervisor`, `AgentBus`, `StateGraph`, `VectorMemory` | [Agentes y StateGraph](03-implementacion-y-componentes/03-agentes-autonomos-y-stategraph.md), [Memoria](03-implementacion-y-componentes/07-memoria-conversacional-y-vectorial.md) |
| `common_framework.mcp` | `FrameworkMCPServer`, `FrameworkMCPClient`, `create_mcp_server`, `as_tool` | [Model Context Protocol](03-implementacion-y-componentes/04-mcp-model-context-protocol.md) |
| `common_framework.guardrails`| `PromptGuardrail`, `PIISanitizer`, `RedactionStrategy`, `CodeInterpreter` | [Seguridad y Sandboxing](03-implementacion-y-componentes/05-seguridad-guardrails-y-sandboxing.md) |
| `common_framework.api` | `create_app`, `create_rag_router`, `mount_mcp_to_fastapi`, `MCPAuthMiddleware` | [API Gateway FastAPI](03-implementacion-y-componentes/06-api-gateway-fastapi-y-rutas.md) |
| `common_framework.observability`| `TokenCostTracker`, `global_prometheus_registry`, `trace_span` | [Guía Staff & FinOps](05-guia-staff-engineer-y-produccion/01-arquitectura-empresarial-sla-observabilidad-y-costos.md) |
| `common_framework.eval` | `RAGTriadEvaluator`, `HallucinationDetector`, `RAGTriadScore` | [Guía Staff & Evals](05-guia-staff-engineer-y-produccion/01-arquitectura-empresarial-sla-observabilidad-y-costos.md) |
| `common_framework.cli` | `ai-rag doctor`, `ai-rag repl`, `ai-rag init`, `rag-mcp` | [Guía de la CLI](02-getting-started/03-guia-interactiva-cli-y-playground.md) |

---

## 3. Mapeo por Perfil de Ingeniería

```mermaid
flowchart TD
    Ingeniero["Ingeniero / Arquitecto"] --> Nivel{"Selecciona tu Rol"}

    Nivel -- "Junior / Primeros Pasos" --> R1["Getting Started Path"]
    Nivel -- "Mid / Senior Engineer" --> R2["Architecture & Implementation"]
    Nivel -- "Staff / Principal / Lead" --> R3["Platform, FinOps & Production"]

    R1 --> D1["1. Quickstart en 15 líneas<br/>2. Setup y .env<br/>3. CLI Doctor y REPL<br/>4. Glosario de Conceptos"]
    R2 --> D2["1. Patrones de Diseño RAG<br/>2. Búsqueda Híbrida y RRF<br/>3. Agentes y StateGraph<br/>4. API Gateway con FastAPI<br/>5. Testing ($0 APIs)"]
    R3 --> D3["1. Latency Budgets (p95)<br/>2. OpenTelemetry W3C & Prometheus<br/>3. FinOps TokenCostTracker<br/>4. Multi-Tenant Physical Isolation<br/>5. Production Incident Runbook"]
```

---

## 4. Tabla Completa de Documentos

| # | Documento | Módulo | Nivel Sugerido | Descripción Resumida |
| :-: | :--- | :--- | :-: | :--- |
| **0** | [API Cheat Sheet](API-CHEATSHEET.md) | Raíz | Todos | Hoja de trucos y firmas de todas las clases y métodos exportados. |
| **1** | [Filosofía y Diseño](01-arquitectura-y-conceptos/01-filosofia-y-diseno-del-sistema.md) | 01. Arquitectura | Senior / Staff | Principios Zero-Bloat, Puertos y Adaptadores, matriz de trade-offs. |
| **2** | [Patrones de Diseño en RAG](01-arquitectura-y-conceptos/02-patrones-de-diseno-en-sistemas-rag-y-agentes.md) | 01. Arquitectura | Senior | Factory, Strategy, Circuit Breaker, Proxy y State Machine. |
| **3** | [Anatomía y Ciclo de Vida](01-arquitectura-y-conceptos/03-anatomia-y-ciclo-de-vida-de-datos.md) | 01. Arquitectura | Senior / Staff | Ingesta dual (FTS5 + Vectores), GEMV BLAS y WAL mode en SQLite. |
| **4** | [Topologías Multi-Agente](01-arquitectura-y-conceptos/04-sistemas-multi-agente-y-topologias-de-orquestacion.md) | 01. Arquitectura | Senior / Staff | Comparativa ReAct vs Supervisor vs StateGraph y mitigación de loops. |
| **5** | [Quickstart RAG](02-getting-started/01-quickstart-tu-primer-rag.md) | 02. Getting Started | Junior / Mid | Pipeline RAG en 15 líneas con persistencia SQLite embebida. |
| **6** | [Instalación y Entornos](02-getting-started/02-instalacion-configuracion-y-entornos.md) | 02. Getting Started | Junior / Mid | Bundles opcionales, plantilla `.env` y precedencia de configuración. |
| **7** | [Guía de la CLI](02-getting-started/03-guia-interactiva-cli-y-playground.md) | 02. Getting Started | Junior / Mid | Comandos `doctor`, `repl` interactivo, `init` y `rag-mcp`. |
| **8** | [Glosario y Modelos Mentales](02-getting-started/04-conceptos-clave-glosario-y-modelos-mentales.md) | 02. Getting Started | Junior / Mid | Tokens, Embeddings, BM25, Coseno, RRF, Cross-Encoders y Tríada RAG. |
| **9** | [Motor LLM y Cache](03-implementacion-y-componentes/01-motor-llm-resiliencia-y-cache.md) | 03. Componentes | Mid / Senior | `LLMFactory`, `FallbackLLMClient`, Structured Outputs y Cache. |
| **10** | [RAG Avanzado y Reranking](03-implementacion-y-componentes/02-rag-avanzado-recuperacion-hibrida-y-reranking.md) | 03. Componentes | Mid / Senior | Okapi BM25 + Dense Vectors con RRF, HyDE y Cross-Encoders. |
| **11** | [Agentes y StateGraph](03-implementacion-y-componentes/03-agentes-autonomos-y-stategraph.md) | 03. Componentes | Mid / Senior | ReAct, Supervisor-Worker, AgentBus, StateGraph y HITL hooks. |
| **12** | [Model Context Protocol](03-implementacion-y-componentes/04-mcp-model-context-protocol.md) | 03. Componentes | Mid / Senior | Servidores y clientes MCP 2.x (stdio / SSE), `as_tool()`. |
| **13** | [Seguridad y Sandboxing](03-implementacion-y-componentes/05-seguridad-guardrails-y-sandboxing.md) | 03. Componentes | Mid / Senior | Subprocess aislado, PII Sanitizer, Prompt Injection Guard y SSRF. |
| **14** | [API Gateway con FastAPI](03-implementacion-y-componentes/06-api-gateway-fastapi-y-rutas.md) | 03. Componentes | Mid / Senior | Microservicio HTTP con `create_app`, routers RAG y auth MCP. |
| **15** | [Memoria Conversacional](03-implementacion-y-componentes/07-memoria-conversacional-y-vectorial.md) | 03. Componentes | Mid / Senior | Buffer deslizante con preservación de System Prompt y `VectorMemory`. |
| **16** | [Colecciones y Multi-Tenancy](03-implementacion-y-componentes/08-colecciones-y-multitenancy.md) | 03. Componentes | Senior / Staff | Particionado lógico con namespaces vs aislamiento físico por DB. |
| **17** | [Recetas Avanzadas](04-patrones-creativos-y-recetas/01-recetas-practicas-y-avanzadas.md) | 04. Patrones | Senior / Staff | Self-healing pipelines, Cost-Shield FinOps y Docker < 100MB. |
| **18** | [Testing y CI/CD](04-patrones-creativos-y-recetas/02-testing-mocking-y-ci-cd.md) | 04. Patrones | Mid / Senior | Tests unitarios deterministas con `MockEmbeddingProvider` ($0 APIs). |
| **19** | [Migración desde LangChain](04-patrones-creativos-y-recetas/03-migracion-desde-langchain-y-llamaindex.md) | 04. Patrones | Senior | Equivalencias directas de clases, reducción de bloatware y código. |
| **20** | [Guía Staff y FinOps](05-guia-staff-engineer-y-produccion/01-arquitectura-empresarial-sla-observabilidad-y-costos.md) | 05. Producción | Staff / Principal | Latency budgets (p95), OpenTelemetry W3C, Prometheus, Evals RAG. |
| **21** | [Troubleshooting y Runbook](05-guia-staff-engineer-y-produccion/02-troubleshooting-y-runbook-de-errores.md) | 05. Producción | Staff / Ops | Árbol de triaje para RateLimits, 502, locks de SQLite y SSRF. |
