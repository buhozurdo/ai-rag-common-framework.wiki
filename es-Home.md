# AI RAG Common Framework - Wiki de Ingeniería

Bienvenido a la **Wiki Oficial de Arquitectura, Implementación y Buenas Prácticas** de `ai-rag-common-framework`. 

Esta wiki está diseñada como una fuente viva de verdad técnica para implementar al **100%** sistemas generativos en producción: desde ingenieros que dan sus primeros pasos hasta Staff/Principal Engineers responsables de plataformas distribuidas de IA de misión crítica.



## Rutas de Aprendizaje por Nivel Técnico

```mermaid
flowchart TD
    Goal["¿Cuál es tu objetivo principal?"]
    
    Goal --> Junior["Getting Started<br/><b>De Cero a Producción</b>"]
    Goal --> Senior["Ruta Senior<br/><b>Arquitectura, Agentes y APIs</b>"]
    Goal --> Staff["Ruta Staff<br/><b>Sistemas Distribuidos y FinOps</b>"]

    Junior --> J1["• Quickstart (15 líneas)<br/>• Setup y Entornos (.env)<br/>• CLI (Doctor y REPL)<br/>• Glosario y Modelos Mentales"]
    Senior --> S1["• FastAPI Gateway y Rutas<br/>• Memoria Dual en Agentes<br/>• Namespaces y Multi-Tenant<br/>• Testing y CI/CD ($0 APIs)"]
    Staff --> St1["• Presupuestos de Latencia p95<br/>• Trazabilidad W3C OpenTelemetry<br/>• FinOps y Token Cost Tracking<br/>• Runbook y Troubleshooting"]
```

### 1. Getting Started (Para Comenzar con Bases Sólidas)
1. [Quickstart: Tu Primer RAG en 15 Líneas](es-02-01-quickstart-tu-primer-rag): Construye un pipeline funcional de RAG con almacenamiento embebido en minutos.
2. [Instalación, Configuración y Entornos](es-02-02-instalacion-configuracion-y-entornos): Opciones modulares (`[api]`, `[mcp]`, `[rag]`, `[all]`), variables de entorno y precedencia de configuración.
3. [Guía Interactiva de la CLI (`ai-rag`)](es-02-03-guia-interactiva-cli-y-playground): Domina el diagnóstico con `doctor`, experimenta en el terminal con `repl` y genera proyectos con `init`.
4. [Conceptos Clave, Glosario y Modelos Mentales](es-02-04-conceptos-clave-glosario-y-modelos-mentales): Tokens, Embeddings, BM25, Similitud Coseno, RRF, Cross-Encoders y la Tríada RAG explicados formalmente.

### 2. Arquitectura, Componentes y APIs (Senior Engineer)
1. [Filosofía de Diseño y Arquitectura Hexagonal](es-01-01-filosofia-y-diseno-del-sistema): Clean Architecture, Zero-Bloat y Matriz de Trade-offs.
2. [Patrones de Diseño en RAG y Agentes](es-01-02-patrones-de-diseno-en-sistemas-rag-y-agentes): Factory, Strategy, Circuit Breaker, Proxy, Interceptor y State Machine.
3. [Anatomía y Ciclo de Vida de los Datos](es-01-03-anatomia-y-ciclo-de-vida-de-datos): Ingesta dual (FTS5 + Vectores), GEMV BLAS, WAL mode y flujo de consulta.
4. [Sistemas Multi-Agente y Topologías de Orquestación](es-01-04-sistemas-multi-agente-y-topologias-de-orquestacion): ReAct, Supervisor-Workers, StateGraph determinista y mitigación de fallos.
5. [Motor LLM, Resiliencia y Cache Semántico](es-03-01-motor-llm-resiliencia-y-cache): Fallbacks automáticos, Structured Outputs y Semantic Cache en RAM.
6. [RAG Avanzado, Búsqueda Híbrida y Reranking](es-03-02-rag-avanzado-recuperacion-hibrida-y-reranking): Okapi BM25 + Vectores densos fusionados con RRF, HyDE y Cross-Encoders.
7. [Agentes Autónomos y StateGraph](es-03-03-agentes-autonomos-y-stategraph): Loops ReAct, bus de estado `AgentBus`, grafos cíclicos y Human-in-the-Loop.
8. [Model Context Protocol (MCP 2.x)](es-03-04-mcp-model-context-protocol): Servidores y Clientes sobre `stdio` y `SSE`, inyección dinámica de herramientas.
9. [Seguridad, Guardrails y Sandboxing](es-03-05-seguridad-guardrails-y-sandboxing): `CodeInterpreter` aislado, sanitización de PII y bloqueo de inyecciones de prompt.
10. [API Gateway con FastAPI y Routers RAG](es-03-06-api-gateway-fastapi-y-rutas): Microservicio HTTP, endpoints `/query`, `/retrieve`, `/ingest`, streaming SSE y auth MCP.
11. [Memoria Conversacional y Vectorial](es-03-07-memoria-conversacional-y-vectorial): Buffer de corto plazo con preservación de System Prompt y memoria episódica `VectorMemory`.
12. [Colecciones y Estrategias Multi-Tenant](es-03-08-colecciones-y-multitenancy): Particionado de vectores, namespaces y aislamiento lógico vs físico.
13. [Testing, Mocking y CI/CD (\$0 en APIs)](es-04-02-testing-mocking-y-ci-cd): Tests unitarios deterministas con `MockEmbeddingProvider`, fixtures de pytest y GitHub Actions.
14. [Guía de Migración desde LangChain y LlamaIndex](es-04-03-migracion-desde-langchain-y-llamaindex): Mapeo de conceptos, eliminación de bloatware y comparativas de código.

### 3. Producción, Resiliencia y Escala (Staff & Principal Engineer)
1. [Guía Staff Engineer: SLAs, Observabilidad, FinOps y Producción](es-05-01-arquitectura-empresarial-sla-observabilidad-y-costos):
   - Descomposición de **Presupuestos de Latencia (Latency Budgets)** p50, p95, p99.
   - Gobernanza de costos con `TokenCostTracker` y límites por tenant.
   - Trazabilidad distribuida con propagación de contexto **W3C `traceparent`** y métricas nativas para Prometheus (`/metrics`).
   - Evaluación continua de calidad en CI/CD con **RAG Triad** y detección de alucinaciones.
   - **Production Readiness Checklist** empresarial.
2. [Troubleshooting y Runbook de Producción](es-05-02-troubleshooting-y-runbook-de-errores): Árbol de triaje para Rate Limits, StructuredOutputError, bloqueos de SQLite, fallos SSRF y transporte MCP.
3. [Recetas Creativas y Avanzadas](es-04-01-recetas-practicas-y-avanzadas): Pipelines auto-reparables, escudos de costo FinOps y contenedores Docker < 100MB.



## Referencia Rápida
* Consulta la **[Hoja de Referencia Rápida (API Cheat Sheet)](en-API-CHEATSHEET)** para copiar firmas, parámetros y snippets listos para usar de todas las clases y funciones del framework.



## Índice General de Documentos

| Módulo | Documento | Enfoque Principal |
| : | : | : |
| **Referencia** | [API Cheat Sheet](en-API-CHEATSHEET) | Firmas, parámetros y snippets compactos de todo el framework |
| **01. Arquitectura** | [01. Filosofía y Diseño del Sistema](es-01-01-filosofia-y-diseno-del-sistema) | Principios Zero-Bloat, Puertos y Adaptadores, Trade-offs |
| **01. Arquitectura** | [02. Patrones de Diseño en RAG y Agentes](es-01-02-patrones-de-diseno-en-sistemas-rag-y-agentes) | Factory, Strategy, Circuit Breaker, Proxy, HITL |
| **01. Arquitectura** | [03. Anatomía y Ciclo de Vida de los Datos](es-01-03-anatomia-y-ciclo-de-vida-de-datos) | Ingesta dual (FTS5 + Vectores), GEMV BLAS, WAL mode |
| **01. Arquitectura** | [04. Sistemas Multi-Agente y Topologías](es-01-04-sistemas-multi-agente-y-topologias-de-orquestacion) | ReAct vs Supervisor vs StateGraph, prevención de bucles |
| **02. Getting Started** | [01. Quickstart: Tu Primer RAG](es-02-01-quickstart-tu-primer-rag) | Primer RAG en 15 líneas con SQLiteVectorStore |
| **02. Getting Started** | [02. Instalación y Configuración](es-02-02-instalacion-configuracion-y-entornos) | Bundles opcionales, archivo `.env` y precedencia de Settings |
| **02. Getting Started** | [03. Guía Interactiva de la CLI](es-02-03-guia-interactiva-cli-y-playground) | Comandos `doctor`, `repl` interactivo, `init` y `rag-mcp` |
| **02. Getting Started** | [04. Conceptos Clave y Glosario](es-02-04-conceptos-clave-glosario-y-modelos-mentales) | Tokens, Embeddings, BM25, RRF, Cross-Encoders, RAG Triad |
| **03. Deep Dive** | [01. Motor LLM, Resiliencia y Cache](es-03-01-motor-llm-resiliencia-y-cache) | Multi-proveedor, Fallbacks, Structured Outputs, Cache |
| **03. Deep Dive** | [02. RAG Avanzado y Reranking](es-03-02-rag-avanzado-recuperacion-hibrida-y-reranking) | FTS5 + Dense con RRF, HyDE, MultiQuery, Cross-Encoders |
| **03. Deep Dive** | [03. Agentes Autónomos y StateGraph](es-03-03-agentes-autonomos-y-stategraph) | ReAct, Supervisor-Worker, AgentBus, StateGraph, HITL |
| **03. Deep Dive** | [04. Model Context Protocol (MCP)](es-03-04-mcp-model-context-protocol) | Servidores y Clientes MCP 2.x (stdio / SSE), `as_tool()` |
| **03. Deep Dive** | [05. Seguridad, Guardrails y Sandboxing](es-03-05-seguridad-guardrails-y-sandboxing) | Subprocess aislado, PII Sanitizer, Prompt Injection |
| **03. Deep Dive** | [06. API Gateway con FastAPI y Rutas](es-03-06-api-gateway-fastapi-y-rutas) | `create_app`, routers RAG, streaming SSE, mapeo de errores |
| **03. Deep Dive** | [07. Memoria Conversacional y Vectorial](es-03-07-memoria-conversacional-y-vectorial) | `ConversationBufferMemory`, `VectorMemory`, recall semántico |
| **03. Deep Dive** | [08. Colecciones y Multi-Tenancy](es-03-08-colecciones-y-multitenancy) | Namespaces lógicos en SQLite vs aislamiento físico por DB |
| **04. Patrones** | [01. Recetas Creativas y Avanzadas](es-04-01-recetas-practicas-y-avanzadas) | Self-healing pipelines, Cost-Shield FinOps, Multi-Tenant |
| **04. Patrones** | [02. Testing, Mocking y CI/CD](es-04-02-testing-mocking-y-ci-cd) | Tests unitarios deterministas con `MockEmbeddingProvider` |
| **04. Patrones** | [03. Migración desde LangChain y LlamaIndex](es-04-03-migracion-desde-langchain-y-llamaindex) | Mapeo directo de clases, reducción de dependencias y código |
| **05. Producción** | [01. Guía Staff Engineer y Producción](es-05-01-arquitectura-empresarial-sla-observabilidad-y-costos) | Latency budgets, OpenTelemetry W3C, Prometheus, Evals |
| **05. Producción** | [02. Troubleshooting y Runbook](es-05-02-troubleshooting-y-runbook-de-errores) | Árbol de triaje para RateLimits, 502, locks de SQLite y SSRF |



## Filosofía Clave en Una Frase

> *"Construir con primitivas limpias, tipadas y asíncronas sobre la biblioteca estándar de Python y Pydantic, eliminando abstracciones innecesarias para obtener sistemas auditables, deterministas y de ultra-baja latencia."*
