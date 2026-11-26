# Guía Staff Engineer: SLAs, Observabilidad, FinOps y Producción

Este documento está dirigido a **Staff Engineers, Principal Architects y Tech Leads** responsables de desplegar, gobernar y escalar cargas de trabajo de IA generativa en producción empresarial bajo estrictos acuerdos de nivel de servicio (SLAs).



## 1. Ingeniería de Presupuestos de Latencia (Latency Budgets)

En aplicaciones con LLMs, la latencia es la métrica de experiencia de usuario más crítica. Un pipeline RAG mal optimizado puede tardar fácilmente de 4 a 8 segundos.

A continuación se detalla la descomposición del **Presupuesto de Latencia Objetivo (SLA p95 $\le$ 1,200ms)** en `ai-rag-common-framework`:

```mermaid
flowchart TD
    classDef startStyle fill:#f8fafc,stroke:#475569,stroke-width:1.5px,color:#0f172a,rx:8px,ry:8px;
    classDef stepStyle fill:#eff6ff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a,rx:8px,ry:8px;
    classDef cacheStyle fill:#ecfdf5,stroke:#059669,stroke-width:2px,color:#064e3b,rx:8px,ry:8px;
    classDef llmStyle fill:#fdf4ff,stroke:#a855f7,stroke-width:1.5px,color:#581c87,rx:8px,ry:8px;
    classDef totalStyle fill:#f0fdf4,stroke:#16a34a,stroke-width:2.5px,color:#14532d,rx:10px,ry:10px;

    Start["🚀 <b>Llegada de la Petición</b><br/><small>T0 = 0 ms</small>"]:::startStyle
    
    Start --> S1["🛡️ <b>1. Guardrails y Sanitización PII</b><br/><small>Presupuesto: <b>< 1 ms</b> (Fast-Path) / <b>15 ms</b> (Escaneo completo)</small>"]:::stepStyle
    
    S1 --> S2["⚡ <b>2. Sondeo en SemanticCache</b><br/><small>Presupuesto: <b>< 0.005 ms</b> (Exacto) / <b>1.5 ms</b> (Coseno)</small>"]:::cacheStyle
    
    S2 --> S3["📐 <b>3. Generación de Vector Embedding</b><br/><small>Presupuesto: <b>65 ms</b> • API Asíncrona / Modelo ONNX local</small>"]:::stepStyle
    
    S3 --> S4["💾 <b>4. Búsqueda Híbrida en SQLite</b><br/><small>Presupuesto: <b>25 ms</b> • BM25 FTS5 + Vectores BLAS GEMV</small>"]:::stepStyle
    
    S4 --> S5["🎯 <b>5. Cross-Encoder Reranking</b><br/><small>Presupuesto: <b>80 ms</b> • Atención cruzada Transformer profunda</small>"]:::stepStyle
    
    S5 --> S6["⏳ <b>6. Tiempo al Primer Token (TTFT)</b><br/><small>Presupuesto: <b>350 ms</b> • Paquete inicial de streaming del LLM</small>"]:::llmStyle
    
    S6 --> S7["🌊 <b>7. Transmisión del Flujo de Tokens</b><br/><small>Presupuesto: <b>600 ms</b> • Streaming concurrente en tiempo real (SSE)</small>"]:::llmStyle
    
    S7 ==> Total["🏁 <b>Latencia Acumulada Total (p95): ~1,137 ms</b><br/><small>✅ Cumple holgadamente el SLA empresarial objetivo de ≤ 1,200 ms</small>"]:::totalStyle
```

> [!TIP]
> Si el **Semantic Cache** tiene un *Hit*, la latencia total cae de 1,137 ms a **< 18 ms**, reduciendo la carga en los proveedores externos y garantizando una experiencia instantánea.



## 2. FinOps: Gobernanza de Costos con `TokenCostTracker`

El descontrol en el consumo de tokens es uno de los principales riesgos operativos en arquitecturas generativas. `TokenCostTracker` audita cada llamada y permite calcular costes exactos en dólares en tiempo real:

```python
from common_framework import (
    TokenCostTracker,
    get_global_cost_tracker,
    ModelPricing,
    LLMFactory,
    ChatMessage,
    Role
)

# Obtenemos el rastreador global
cost_tracker = get_global_cost_tracker()

# Configuramos precios de modelos personalizados si es necesario
cost_tracker.register_pricing(
    "gemini-2.5-flash",
    ModelPricing(input_cost_per_million=0.075, output_cost_per_million=0.30)
)

# Al realizar llamadas mediante clientes del framework, los costos se acumulan automáticamente; get_summary() retorna totales en O(1):
resumen = await cost_tracker.get_summary()
print(" REPORTE FINOPS ")
print(f"Total gastado: ${resumen['total_cost_usd']:.6f} USD")
print(f"Total tokens de entrada: {resumen['total_prompt_tokens']}")
print(f"Total tokens de salida: {resumen['total_completion_tokens']}")
```



## 3. Telemetría Distribuida y Observabilidad

### A. Trazabilidad OpenTelemetry con Propagación W3C (`traceparent`)
El framework permite rastrear una petición a lo largo de múltiples microservicios respetando el estándar del W3C:

```python
import asyncio
from common_framework import trace_span, get_current_trace_context

async def procesar_peticion_distribuida(headers_http: dict):
    # Extrae el traceparent W3C del header entrante:
    traceparent = headers_http.get("traceparent")

    async with trace_span("rag.pipeline_execution", traceparent=traceparent) as span:
        span.set_attribute("tenant.id", "corp-102")
        span.set_attribute("user.tier", "enterprise")

        # Paso 1: Recuperación
        async with trace_span("rag.retrieval"):
            await asyncio.sleep(0.05) # Simulación de búsqueda

        # Paso 2: Generación LLM
        async with trace_span("llm.inference") as llm_span:
            llm_span.set_attribute("llm.model", "gemini-2.5-flash")
            await asyncio.sleep(0.1)

    print("Traza completada con TraceID:", span.context.trace_id)

asyncio.run(procesar_peticion_distribuida({"traceparent": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"}))
```

### B. Métricas Nativas en Formato Prometheus (`/metrics`)
Cero dependencias pesadas. El registro Prometheus expone contadores, histogramas y gauges para scraping directo:

```python
from common_framework import global_prometheus_registry

# En tu aplicación FastAPI:
# GET /metrics -> Devuelve métricas en formato texto estándar:
#
# # HELP rag_queries_total Total de consultas RAG ejecutadas
# # TYPE rag_queries_total counter
# rag_queries_total{status="success"} 1420
# # HELP rag_latency_seconds Latencia de ejecución del motor RAG
# # TYPE rag_latency_seconds histogram
# rag_latency_seconds_bucket{le="0.5"} 890
```



## 4. Evaluación Continua de Calidad (RAG Evals en CI/CD)

No puedes mejorar lo que no puedes medir. El framework provee evaluación in-process para tus pipelines de integración continua:

### A. RAG Triad Score (`RAGTriadEvaluator`)
Mide las 3 dimensiones esenciales de un sistema RAG:
1. **Context Relevance:** ¿Los documentos recuperados responden a la pregunta del usuario o traen ruido?
2. **Groundedness (Faithfulness):** ¿La respuesta generada se basa estrictamente en el contexto o el LLM inventó datos?
3. **Answer Relevance:** ¿La respuesta responde de forma directa a la duda del usuario?

```python
import asyncio
from common_framework import RAGTriadEvaluator, LLMFactory

async def evaluar_calidad():
    llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
    evaluador = RAGTriadEvaluator(llm_client=llm)

    pregunta = "¿Cuál es la política de trabajo remoto?"
    contexto = "La empresa permite hasta 2 días de home office a la semana para ingenieros."
    respuesta_llm = "Puedes trabajar desde casa 2 días semanales si perteneces al equipo de ingeniería."

    score = await evaluador.evaluate(
        query=pregunta,
        context=contexto,
        answer=respuesta_llm
    )

    print(f"Context Relevance: {score.context_relevance:.2f}")
    print(f"Groundedness:      {score.groundedness:.2f}")
    print(f"Answer Relevance:  {score.answer_relevance:.2f}")
    print(f"Triad Score Total: {score.total_score:.2f}")

    assert score.groundedness >= 0.85, "Alerta: El modelo está alucinando información."

asyncio.run(evaluar_calidad())
```

### B. Detector de Alucinaciones a Nivel de Oración (`HallucinationDetector`)
Descompone la respuesta generada en afirmaciones (*claims*) y verifica una a una si están fundamentadas en los fragmentos de contexto recuperados.



## 5. Production Readiness Checklist

Antes de desplegar cualquier microservicio basado en este framework a producción, valida los siguientes puntos:

- [ ] **Secretos y API Keys:** Sin claves en archivos fuente o repositorios Git. Inyectadas exclusivamente vía variables de entorno.
- [ ] **Estrategia Fallback:** Configurado al menos un modelo secundario en `FallbackLLMClient` (ej. Gemini $\to$ OpenAI o viceversa).
- [ ] **Circuit Breaker y Timeouts:** Timeout explícito en todas las llamadas remotas (máximo 15s para completado, 3s para embeddings).
- [ ] **PII & Injections:** `PromptGuardrail` y `PIISanitizer` activos en la capa de entrada del gateway.
- [ ] **Almacenamiento Vectorial:** Directorio de SQLite montado en almacenamiento persistente con permisos restringidos (`chmod 600`).
- [ ] **Observabilidad:** Endpoint `/metrics` expuesto para Prometheus y propagación de headers `traceparent` configurada en el reverse proxy (Nginx / Ingress).
- [ ] **Presupuesto FinOps:** Umbrales de alerta configurados en `TokenCostTracker` para evitar cobros sorpresa.
- [ ] **Tests de Calidad RAG:** Suites de evaluación en CI/CD que garanticen un Groundedness $\ge 0.85$.
