# API Gateway with FastAPI, RAG Routers, and MCP Auth

The `common_framework.api` module delivers production-ready infrastructure to expose RAG engines, MCP servers, and autonomous agents as asynchronous HTTP microservices and real-time Server-Sent Events (SSE) streams.

---

## 1. Application Factory: `create_app`

The `create_app` factory pre-configures a production-grade `FastAPI` instance with:
- **CORS Middleware:** Configured with sensible defaults or custom allowed origins, methods, and headers.
- **Native Health Probes:** `/healthz` (liveness) and `/readyz` (readiness probe for Kubernetes).
- **Prometheus Metrics:** Integrated `/metrics` endpoint tied to the framework's global registry.
- **Automatic Exception Mapping:** Direct translation of framework exceptions (`RateLimitError`, `AuthenticationError`, `StructuredOutputError`) to standard HTTP status codes (401, 404, 429, 502, etc.).

```mermaid
flowchart TD
    Client["HTTP / Web Client"] --> App["FastAPI App (create_app)"]
    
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

---

## 2. Bootstrapping the Microservice in 20 Lines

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

# 1. Initialize RAG components
embedder = EmbeddingFactory.create("gemini")
store = SQLiteVectorStore("enterprise_docs.db", embedding_provider=embedder)
llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
rag = RAGEngine(vector_store=store, llm_client=llm)

# 2. Create the pre-configured FastAPI application
app = create_app(
    title="Enterprise AI Gateway",
    version="1.0.0",
    description="Corporate RAG and Agent microservice",
    rag_engine=rag,
    enable_rag_routes=True,     # Mounts /rag/* endpoints automatically
    cors_origins=["http://localhost:3000", "https://my-company.com"],
)

if __name__ == "__main__":
    uvicorn.run("main:app", host="0.0.0.0", port=8000, reload=True)
```

Available immediately out of the box:
- Interactive Swagger docs at `http://localhost:8000/docs`
- Redoc documentation at `http://localhost:8000/redoc`
- Prometheus metrics at `http://localhost:8000/metrics`
- Healthcheck at `http://localhost:8000/healthz`

---

## 3. Standard Endpoints in `create_rag_router`

### A. Query with Generative Synthesis: `POST /rag/query`
Retrieves relevant context chunks and synthesizes an answer using the LLM:

```bash
curl -X POST "http://localhost:8000/rag/query" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What is the corporate travel reimbursement limit?",
    "collection": "policies_2026",
    "top_k": 4,
    "mode": "hybrid"
  }'
```

**JSON Response:**
```json
{
  "answer": "The corporate travel policy covers lodging up to $150 USD per night.",
  "sources": [
    {
      "id": "doc-uuid-1",
      "content": "Lodging: Maximum standard rate of $150 USD daily.",
      "metadata": {"file": "travel.pdf"},
      "score": 0.89
    }
  ],
  "model": "gemini-2.5-flash",
  "tokens_used": 342
}
```

### B. Real-Time Token Streaming (SSE): `POST /rag/query/stream`
Streams answer tokens as Server-Sent Events for conversational interfaces:

```bash
curl -N -X POST "http://localhost:8000/rag/query/stream" \
  -H "Content-Type: application/json" \
  -d '{"query": "Summarize Q4 OKRs", "collection": "strategy"}'
```

### C. Direct Document Ingestion: `POST /rag/ingest`
Indexes raw text segments directly from other microservices:

```bash
curl -X POST "http://localhost:8000/rag/ingest" \
  -H "Content-Type: application/json" \
  -d '{
    "texts": [
      "Rule 1: All pull requests must pass automated unit tests.",
      "Rule 2: Minimum code coverage required is 85%."
    ],
    "collection": "engineering",
    "metadatas": [
      {"source": "git_guidelines.md"},
      {"source": "git_guidelines.md"}
    ]
  }'
```

### D. Search-Only Retrieval: `POST /rag/retrieve`
Returns matching semantic chunks without LLM synthesis (saving time and API tokens).

### E. Collection Management: `GET /rag/collections` & `DELETE /rag/collections/{name}`
Lists all active collections or drops an entire namespace atomically.

---

## 4. Automatic Exception Mapping

No need to write repetitive `try/except` blocks across endpoints:

| Framework Exception | Resulting HTTP Status | Response Details |
| :--- | :---: | :--- |
| `RateLimitError` | **429 Too Many Requests** | Includes `Retry-After: <seconds>` header and provider identifier. |
| `AuthenticationError` | **401 Unauthorized** | Returns `WWW-Authenticate: Bearer` header. |
| `ModelNotFoundError` | **404 Not Found** | Details missing provider or model string. |
| `ToolNotFoundError` | **404 Not Found** | Details unrecognized tool identifier. |
| `ToolExecutionError` | **400 Bad Request** | Returns parameter validation failure details. |
| `StructuredOutputError` | **502 Bad Gateway** | Protects system prompt (hides `raw_output` in production). |
| `LLMProviderError` | **502 Bad Gateway** | Indicates upstream provider API failure. |
| `ConfigurationError` | **500 Internal Error** | Details missing configuration parameters. |

---

## 5. Securing MCP Endpoints with `MCPAuthMiddleware`

When hosting an MCP server over HTTP/SSE, enforce API key or Bearer token security in one parameter:

```python
from common_framework import create_app, create_mcp_server, tool

# 1. Define MCP server
mcp = create_mcp_server(name="Enterprise-Ops-MCP", transport="sse")

@tool(name="get_cluster_logs", description="Queries cluster error logs.")
def get_logs(service: str) -> list[str]:
    return [f"Log stream for {service}: All systems nominal."]

mcp.register_tool(get_logs)

# 2. Mount with enforced API key authentication
app = create_app(
    title="MCP Microservice",
    mcp_server=mcp,
    mcp_prefix="/mcp",
    mcp_api_key="my-super-secret-mcp-key", # Enforces Bearer / X-API-Key
)
```

Requests lacking `Authorization: Bearer my-super-secret-mcp-key` or `X-API-Key` are rejected immediately with `HTTP 401 Unauthorized`.
