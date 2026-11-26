# API Cheat Sheet: Quick Reference Guide

This quick reference guide gathers the most frequently used classes, methods, parameters, and signatures in **AI RAG Common Framework** for maximum development speed.

---

## 1. Core LLM, Clients & Resilience (`common_framework.core`)

```python
from common_framework import (
    LLMFactory,
    FallbackLLMClient,
    FallbackCandidate,
    ChatMessage,
    Role,
    SemanticCache,
    CachedLLMClient,
)
```

| Class / Function | Key Methods / Parameters | Usage Example |
| :--- | :--- | :--- |
| **`LLMFactory.create()`** | `provider: str`, `model: str`, `api_key: Optional[str]`, `temperature: float = 0.7` | `llm = LLMFactory.create("gemini", model="gemini-2.5-flash")` |
| **`FallbackLLMClient`** | `candidates: list[BaseLLMClient]`, `max_retries: int = 2` | `client = FallbackLLMClient([c1, c2, c3])` |
| **`ChatMessage`** | `role: Role` (`USER`, `ASSISTANT`, `SYSTEM`), `content: str` | `msg = ChatMessage(role=Role.USER, content="Hello")` |
| **`client.complete()`** | `messages: list[ChatMessage]`, `temperature: float`, `stream: bool = False` $\to$ `ChatResponse` | `res = await client.complete(messages)` |
| **`client.complete_stream()`** | `messages: list[ChatMessage]` $\to$ `AsyncIterator[ChatStreamChunk]` | `async for chunk in client.complete_stream(msg): ...` |
| **`client.structured_complete()`** | `messages: list[ChatMessage]`, `response_model: Type[BaseModel]` $\to$ `T` (alias: `complete_structured`) | `data = await client.structured_complete(msg, response_model=User)` |
| **`SemanticCache`** | `embedding_provider`, `similarity_threshold: float = 0.92`, `ttl_seconds: int = 3600` | `cache = SemanticCache(embedder, similarity_threshold=0.92)` |
| **`CachedLLMClient`** | `client: BaseLLMClient`, `cache: SemanticCache` | `cached_client = CachedLLMClient(client=llm, cache=cache)` |

---

## 2. RAG, Storage & Retrieval (`common_framework.rag`)

```python
from common_framework import (
    RAGEngine,
    Document,
    SQLiteVectorStore,
    InMemoryVectorStore,
    RecursiveTextSplitter,
    EmbeddingFactory,
    MultiQueryStrategy,
    HyDEStrategy,
    LocalCrossEncoderReranker,
)
```

| Class / Function | Key Methods / Parameters | Usage Example |
| :--- | :--- | :--- |
| **`Document`** | `id: Optional[str]`, `content: str`, `metadata: dict = {}`, `embedding: list[float] = None` | `doc = Document(content="Text", metadata={"tag": "v1"})` |
| **`EmbeddingFactory.create()`**| `provider: str` (`"gemini"`, `"openai"`, `"mock"`) | `embedder = EmbeddingFactory.create("gemini")` |
| **`SQLiteVectorStore`** | `db_path: str`, `embedding_provider: BaseEmbeddingProvider` | `store = SQLiteVectorStore("data.db", embedding_provider=emb)` |
| **`store.add_documents()`** | `documents: list[Document]`, `collection: str = "default"` | `await store.add_documents(docs, collection="legal")` |
| **`store.similarity_search()`**| `query_embedding: list[float]`, `top_k: int = 4`, `collection: str` | `results = await store.similarity_search(vec, top_k=5)` |
| **`store.hybrid_search()`** | `query_text: str`, `query_embedding: list[float]`, `top_k: int = 4` | `results = await store.hybrid_search("text", vec, top_k=4)` |
| **`RecursiveTextSplitter`** | `chunk_size: int = 500`, `chunk_overlap: int = 80`, `separators: list[str]` | `chunks = splitter.split_text(long_text)` |
| **`RAGEngine`** | `vector_store`, `llm_client`, `retrieval_strategy`, `reranker`, `hybrid_search=True` | `rag = RAGEngine(vector_store=store, llm_client=llm)` |
| **`rag.query()`** | `query: str`, `top_k: int = 4`, `collection: str = "default"` $\to$ `RAGResponse` | `res = await rag.query("How do I configure SSL?")` |
| **`rag.as_tool()`** | `name: str`, `description: str` $\to$ `Tool` (Ready for MCP or ReAct) | `tool_rag = rag.as_tool("search_docs", "Search engineering manuals")` |

---

## 3. Agents, Memory & Workflows (`common_framework.agents`)

```python
from common_framework import (
    ReActAgent,
    AgentSupervisor,
    AgentBus,
    StateGraph,
    START,
    END,
    ConversationBufferMemory,
    VectorMemory,
    CallableApprovalHook,
    ApprovalDecision,
)
```

| Class / Function | Key Methods / Parameters | Usage Example |
| :--- | :--- | :--- |
| **`@tool`** | `@tool(name="...", description="...")` (Function decorator) | `@tool def add(a: int, b: int) -> int: return a + b` |
| **`ReActAgent`** | `llm_client`, `tools: list[Tool]`, `max_iterations: int = 5`, `memory: BaseMemory` | `agent = ReActAgent(llm_client=llm, tools=[add])` |
| **`AgentSupervisor`** | `llm_client`, `workers: list[ReActAgent]`, `bus: AgentBus` | `sup = AgentSupervisor(llm, workers=[w1, w2], bus=bus)` |
| **`StateGraph`** | `state_schema: Type[TypedDict / BaseModel]` | `g = StateGraph(state_schema=MyState)` |
| **`g.add_node()`** | `node_name: str`, `action: Callable[[State], Awaitable[delta]]` | `g.add_node("writer", async_node_func)` |
| **`g.add_edge()`** | `source: str`, `target: str` | `g.add_edge(START, "writer")` |
| **`g.add_conditional_edges()`**| `source: str`, `path: Callable[[State], str]`, `path_map: dict[str, str]` | `g.add_conditional_edges("eval", decider, {"ok": END})` |
| **`ConversationBufferMemory`** | `max_messages: Optional[int] = 10` (Preserves system prompt) | `mem = ConversationBufferMemory(max_messages=10)` |
| **`VectorMemory`** | `vector_store`, `embedding_provider`, `collection: str = "agent_memory"` | `mem = VectorMemory(store, embedder, max_messages=10)` |

---

## 4. Model Context Protocol (MCP 2.x) (`common_framework.mcp`)

```python
from common_framework import (
    create_mcp_server,
    create_mcp_client,
    FrameworkMCPServer,
    FrameworkMCPClient,
)
```

| Class / Function | Key Methods / Parameters | Usage Example |
| :--- | :--- | :--- |
| **`create_mcp_server()`** | `name: str`, `transport: Literal["stdio", "sse"] = "stdio"`, `port: int = 8080` | `srv = create_mcp_server("MyServer", transport="stdio")` |
| **`srv.register_tool()`** | `tool: Tool` (or `@tool`-decorated function) | `srv.register_tool(my_tool)` |
| **`create_mcp_client()`** | `endpoint_url: str` (via SSE) $\to$ `FrameworkMCPClient` | `client = await create_mcp_client("http://localhost:8080/sse")` |
| **`client.discover_tools()`** | Discovers remote tools dynamically $\to$ `list[MCPRemoteTool]` | `tools = await client.discover_tools()` |

---

## 5. Security & Guardrails (`common_framework.guardrails`)

```python
from common_framework import (
    PromptGuardrail,
    PIISanitizer,
    RedactionStrategy,
    CodeInterpreter,
)
```

| Class / Function | Key Methods / Parameters | Usage Example |
| :--- | :--- | :--- |
| **`PromptGuardrail`** | `.check_prompt(text: str)` $\to$ `GuardrailResult(is_safe, threat_level)` | `res = guardrail.check_prompt(user_prompt)` |
| **`PIISanitizer`** | `default_strategy: RedactionStrategy` (`REPLACE`, `MASK`) | `san = PIISanitizer(default_strategy=RedactionStrategy.REPLACE)` |
| **`san.sanitize()`** | `text: str` $\to$ `SanitizationResult(sanitized_text, entities)` | `clean_text = san.sanitize(sensitive_text).sanitized_text` |
| **`CodeInterpreter`** | `timeout_seconds: float = 5.0`, `scrub_environment: bool = True` | `sandbox = CodeInterpreter(timeout_seconds=5.0)` |
| **`sandbox.run()`** | `code: str` $\to$ `ExecutionResult(success, stdout, stderr)` | `res = await sandbox.run("print(1 + 1)")` |

---

## 6. Observability & FinOps (`common_framework.observability`)

```python
from common_framework import (
    get_global_cost_tracker,
    global_prometheus_registry,
    trace_span,
)
```

| Class / Function | Key Methods / Parameters | Usage Example |
| :--- | :--- | :--- |
| **`get_global_cost_tracker()`**| `.get_summary()` $\to$ `total_cost_usd`, `total_prompt_tokens` | `summary = get_global_cost_tracker().get_summary()` |
| **`trace_span()`** | `name: str`, `traceparent: Optional[str] = None` (W3C context manager) | `async with trace_span("rag.retrieval") as span: ...` |
| **`create_metrics_router()`** | Builds a FastAPI `APIRouter` exposing `/metrics` in Prometheus format | `app.include_router(create_metrics_router())` |

---

## 7. API Gateway & CLI (`common_framework.api` & `cli`)

```python
from common_framework import create_app, create_rag_router, mount_mcp_to_fastapi
```

| Class / Function | Key Methods / Parameters | Usage Example |
| :--- | :--- | :--- |
| **`create_app()`** | `title: str`, `rag_engine: Optional[RAGEngine]`, `enable_rag_routes: bool = True` | `app = create_app(title="AI API", enable_rag_routes=True)` |
| **`create_rag_router()`** | `engine: Optional[RAGEngine]`, `prefix: str = "/rag"` | `app.include_router(create_rag_router(rag))` |
| **`mount_mcp_to_fastapi()`** | `app: FastAPI`, `mcp_server: FrameworkMCPServer`, `api_key: Optional[str]` | `mount_mcp_to_fastapi(app, srv, api_key="secret")` |
| **CLI: `ai-rag doctor`** | Diagnostics check for runtime, dependencies, keys, and permissions | `ai-rag doctor` |
| **CLI: `ai-rag repl`** | Interactive REPL playground to test models, RAG, and costs live | `ai-rag repl` |
| **CLI: `ai-rag init`** | Enterprise scaffolding generator for production microservices | `ai-rag init my-service` |
