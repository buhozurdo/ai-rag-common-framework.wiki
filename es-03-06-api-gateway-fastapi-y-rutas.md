# API Gateway con FastAPI, Routers RAG y Auth MCP

El módulo `common_framework.api` proporciona una infraestructura completa lista para producción para exponer pipelines RAG, servidores MCP y agentes autónomos como microservicios HTTP asíncronos y Server-Sent Events (SSE).



## 1. La Fábrica de Aplicaciones: `create_app`

La función `create_app` preconfigura una instancia de `FastAPI` con:
- **CORS Middleware:** Configurado por defecto o con orígenes, métodos y cabeceras personalizadas.
- **Healthchecks Nativos:** `/healthz` (liveness probe) y `/readyz` (readiness probe para Kubernetes).
- **Métricas Prometheus:** Router `/metrics` integrado con el registro global del framework.
- **Mapeo Automático de Excepciones:** Todas las excepciones de `common_framework.core.exceptions` se traducen automáticamente a códigos de estado HTTP estandarizados (401, 404, 429, 502, etc.).

```mermaid
flowchart TD
    Client["Cliente HTTP / Web Frontend"] --> App["FastAPI App (create_app)"]
    
    subgraph Middlewares ["Middlewares & Handlers"]
        CORS["CORS Middleware"]
        Handlers["Exception Handlers (RateLimit 429, Auth 401, Structured 502)"]
    end
    
    App --> Middlewares
    
    Middlewares --> HZ["/healthz & /readyz (Probes)"]
    Middlewares --> Metrics["/metrics (Prometheus)"]
    Middlewares --> RAGRoutes["/rag/query, /rag/retrieve, /rag/ingest (create_rag_router)"]
    Middlewares --> MCPRoutes["/mcp (mount_mcp_to_fastapi + MCPAuthMiddleware)"]
```



## 2. Poniendo en Marcha el Microservicio en 20 Líneas

```python
# main.py
import uvicorn
from common_framework import (
    create_app,
    create_rag_router,
    RAGEngine,
    SQLiteVectorStore,
    EmbeddingFactory,
    LLMFactory,
)

# 1. Inicializamos los componentes del motor RAG
embedder = EmbeddingFactory.create("gemini")
store = SQLiteVectorStore("docs_empresariales.db", embedding_provider=embedder)
llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
rag = RAGEngine(vector_store=store, llm_client=llm)

# 2. Creamos la app FastAPI preconfigurada
app = create_app(
    title="Enterprise AI Gateway",
    version="1.0.0",
    description="Microservicio corporativo de RAG y Agentes",
    rag_engine=rag,
    enable_rag_routes=True,     # Monta automáticamente /rag/*
    cors_origins=["http://localhost:3000", "https://mi-empresa.com"],
)

if __name__ == "__main__":
    uvicorn.run("main:app", host="0.0.0.0", port=8000, reload=True)
```

Al levantar la aplicación, tienes disponible de inmediato:
- Documentación Swagger interactiva en `http://localhost:8000/docs`
- Documentación Redoc en `http://localhost:8000/redoc`
- Métricas Prometheus en `http://localhost:8000/metrics`
- Healthcheck en `http://localhost:8000/healthz`



## 3. Endpoints Estándar del Router RAG (`create_rag_router`)

El router generado por `create_rag_router(engine=...)` expone las siguientes operaciones REST:

### A. Consulta con Síntesis Generativa: `POST /rag/query`
Recupera contexto y sintetiza una respuesta con el LLM:

```bash
curl -X POST "http://localhost:8000/rag/query" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "¿Cuál es la política de viajes de la empresa?",
    "collection": "politicas_2026",
    "top_k": 4,
    "mode": "hybrid"
  }'
```

**Respuesta JSON:**
```json
{
  "answer": "La política de viajes cubre hasta $150 USD por noche en hospedaje.",
  "sources": [
    {
      "id": "doc-uuid-1",
      "content": "Alojamiento: Tarifa máxima de $150 USD diarios.",
      "metadata": {"archivo": "viajes.pdf"},
      "score": 0.89
    }
  ],
  "model": "gemini-2.5-flash",
  "tokens_used": 342
}
```

### B. Streaming de Tokens en Tiempo Real (SSE): `POST /rag/query/stream`
Envía eventos Server-Sent Events token a token para interfaces conversacionales:

```bash
curl -N -X POST "http://localhost:8000/rag/query/stream" \
  -H "Content-Type: application/json" \
  -d '{"query": "Resume los objetivos del Q4", "collection": "estrategia"}'
```

Cada evento SSE transporta el delta de texto:
```text
data: {"delta": "Los", "done": false}
data: {"delta": " objetivos", "done": false}
data: {"delta": " del", "done": false}
...
data: {"delta": "", "done": true, "sources": [...]}
```

### C. Ingesta Directa vía HTTP: `POST /rag/ingest`
Permite indexar documentos directamente desde otros microservicios o pipelines de datos:

```bash
curl -X POST "http://localhost:8000/rag/ingest" \
  -H "Content-Type: application/json" \
  -d '{
    "texts": [
      "Regla 1: Todo commit debe pasar los tests unitarios.",
      "Regla 2: Cobertura mínima requerida del 85%."
    ],
    "collection": "ingenieria",
    "metadatas": [
      {"source": "directrices_git.md"},
      {"source": "directrices_git.md"}
    ]
  }'
```

### D. Solo Recuperación (Search-only): `POST /rag/retrieve`
Recupera los fragmentos semánticos más relevantes sin invocar al LLM (ahorrando tiempo y costos de generación cuando solo necesitas búsqueda).

### E. Gestión de Colecciones: `GET /rag/collections` y `DELETE /rag/collections/{name}`
Lista todas las colecciones activas en la base vectorial o elimina un namespace completo de documentos.



## 4. Traducción Automática de Excepciones HTTP

El framework elimina la necesidad de envolver tus endpoints en bloques `try/except` repetitivos gracias a `setup_exception_handlers()`:

| Excepción Interna del Framework | Código HTTP Resultante | Detalle de la Respuesta |
| : | :: | : |
| `RateLimitError` | **429 Too Many Requests** | Incluye cabecera estándar `Retry-After: <segundos>` y el proveedor afectado. |
| `AuthenticationError` | **401 Unauthorized** | Retorna cabecera `WWW-Authenticate: Bearer`. |
| `ModelNotFoundError` | **404 Not Found** | Identifica el modelo o proveedor solicitado. |
| `ToolNotFoundError` | **404 Not Found** | Detalla el nombre de la herramienta inexistente. |
| `ToolExecutionError` | **400 Bad Request** | Retorna el mensaje de error de validación de argumentos. |
| `StructuredOutputError` | **502 Bad Gateway** | Protege el prompt en producción (no filtra raw LLM output confidencial). |
| `LLMProviderError` | **502 Bad Gateway** | Indica fallo aguas arriba del proveedor LLM externo. |
| `ConfigurationError` | **500 Internal Error** | Detalla variables faltantes o mal configuradas. |



## 5. Montaje Seguro de Servidores MCP con `MCPAuthMiddleware`

Si tu microservicio hospeda un servidor MCP sobre HTTP/SSE para que agentes externos o clientes de Claude lo consuman, puedes protegerlo con una API Key en una sola línea:

```python
from common_framework import create_app, create_mcp_server, tool

# 1. Definimos el servidor MCP con herramientas
mcp = create_mcp_server(name="Enterprise-Ops-MCP", transport="sse")

@tool(name="consultar_logs", description="Consulta logs de error del cluster.")
def consultar_logs(servicio: str) -> list[str]:
    return [f"Log info de {servicio}: All systems nominal."]

mcp.register_tool(consultar_logs)

# 2. Lo montamos en la app FastAPI con autenticación obligatoria
app = create_app(
    title="MCP Microservice",
    mcp_server=mcp,
    mcp_prefix="/mcp",
    mcp_api_key="mi-super-secreto-token-mcp", # Protege endpoints con Bearer / X-API-Key
)
```

Cualquier petición sin la cabecera `Authorization: Bearer mi-super-secreto-token-mcp` o `X-API-Key` será rechazada de inmediato con `HTTP 401 Unauthorized`.
