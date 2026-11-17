# System Philosophy, Architecture, and Trade-offs

This document outlines the core concepts, architectural design decisions, and engineering trade-offs governing **AI RAG Common Framework**.



## 1. Motivation and Ecosystem Problem ("The Bloat Crisis")

In recent years, the AI development ecosystem has suffered from massive bloatware and sprawling monolithic libraries. Popular frameworks frequently introduce:
- Inheritance trees exceeding 12 levels of depth.
- Trivial wrappers around single-line vendor API calls.
- Leaky abstractions where debugging a single network failure requires stepping through dozens of internal source files.
- Hundreds of heavy transitive dependencies (leading to version collision nightmares such as `pydantic v1 vs v2` or incompatible C extensions).

### The "Zero-Bloat" Engineering Philosophy
**AI RAG Common Framework** was built from first principles to serve as a **dependable standard library for modern AI engineering**:
1. **Strict Typing with Pydantic V2:** All inputs, outputs, messages, and tool schemas are immutable, strongly-typed models.
2. **Native Asynchronous Coroutines (`async/await`):** Built for high concurrency across modern ASGI web servers (such as FastAPI and Uvicorn).
3. **Standard Library Preference:** We lean on `sqlite3`, `dataclasses`, `typing`, `math`, and `re` before reaching for external dependencies.
4. **Composition over Inheritance:** Clear protocols and interfaces instead of deep class hierarchies.



## 2. Architectural Style: Hexagonal Architecture (Ports & Adapters)

The framework strictly isolates domain business logic from external infrastructure via Ports and Adapters:

```mermaid
flowchart TD
    subgraph Core ["Domain Core"]
        RAGEngine["RAGEngine (RAG Orchestrator)"]
        ReActAgent["ReActAgent / AgentSupervisor"]
        StateGraph["StateGraph (Workflows)"]
        EvalEngine["RAGTriadEvaluator / Guardrails"]
    end

    subgraph Ports ["Ports (Abstract Interfaces)"]
        BaseLLM["BaseLLMClient"]
        BaseStore["BaseVectorStore"]
        BaseEmbed["BaseEmbeddingProvider"]
        BaseTool["Tool / ToolRegistry"]
    end

    subgraph AdaptersIn ["Driving Adapters (Inbound)"]
        CLI["CLI (ai-rag repl, doctor)"]
        FastAPI["FastAPI HTTP / SSE Gateway"]
        MCPAdapterIn["FrameworkMCPServer (stdio / sse)"]
    end

    subgraph AdaptersOut ["Driven Adapters (Outbound)"]
        LLMAdapters["OpenAI / Gemini / Anthropic / Ollama"]
        StoreAdapters["SQLiteVectorStore / InMemoryStore"]
        MCPAdapterOut["FrameworkMCPClient (Remote Tools)"]
        TelemetryAdapters["OpenTelemetry / Prometheus"]
    end

    AdaptersIn --> Core
    Core --> Ports
    Ports --> AdaptersOut
```

### Architectural Benefits:
- **100% Testability:** Every component (LLM, vector store, tool) can be mocked with zero network dependencies in local unit tests.
- **Provider Portability:** Switching from OpenAI to Gemini, Anthropic, or a local model in Ollama requires changing a single configuration string without altering business code.
- **Storage Interchangeability:** The code querying `RAGEngine` is entirely agnostic to whether vectors reside in RAM, an embedded SQLite file, or a distributed cluster.



## 3. Architectural Decision and Trade-off Matrix

At the Staff Engineer level, every architectural decision involves a conscious trade-off:

| Component | Framework Decision | Conventional Alternative | Benefits Gained | Concessions / When to Migrate |
| : | : | : | : | : |
| **Vector Storage** | `SQLiteVectorStore` (stdlib `sqlite3` + FTS5 + BLAS GEMV) | Pinecone, Weaviate, Milvus, Qdrant | Zero external daemons, strict ACID transactions, single-file backups, \$0 base infrastructure cost. | If you exceed 1M vectors with extreme concurrent write QPS, evaluate a dedicated vector cluster. |
| **RAG Retrieval** | Hybrid: BM25 (lexical) + Dense (semantic) via RRF | Pure cosine vector search | Retrieves exact technical terms (error codes, SKUs, IDs, CVEs) where embeddings fail. | Requires maintaining both the FTS5 inverted index and vector tables (handled automatically). |
| **Agent Orchestration** | `StateGraph` + modular `ReActAgent` | LangChain AgentExecutor / CrewAI | Total transparency in state transitions, serializable checkpoints, zero uncontrolled recursions. | Requires developers to explicitly define state schemas for complex graphs. |
| **Tool Protocol** | Model Context Protocol (MCP 2.x) | Proprietary ChatGPT plugins / vendor function calling | Open industry standard interoperable across Claude Desktop, IDEs, remote clients, and microservices. | Requires initializing transports (`stdio` or `sse`). |
| **Quality Evaluation** | Lightweight in-process evaluators (`RAGTriad`, `HallucinationDetector`) | Heavy dependencies like Ragas / TruLens with recursive GPT-4 calls | Fast execution in CI/CD pipelines, no API cost explosions, sub-second evaluations. | Less qualitative nuance for complex, subjective, human-level reasoning tasks. |



## 4. End-to-End Request Lifecycle

```mermaid
sequenceDiagram
    autonumber
    actor Client as Client (HTTP / CLI / MCP)
    participant Guardrail as PromptGuardrail & PII
    participant Engine as RAGEngine
    participant Cache as SemanticCache
    participant Store as SQLiteVectorStore (BM25 + Dense)
    participant Rerank as LocalCrossEncoderReranker
    participant Fallback as FallbackLLMClient
    participant LLM as Provider LLM (Gemini / OpenAI / Ollama)
    participant OTel as OpenTelemetry & CostTracker

    Client->>Guardrail: Inbound user query / prompt
    Guardrail->>Guardrail: Validates injections & masks PII
    Guardrail->>Engine: Clean & sanitized prompt
    
    Engine->>Cache: Checks query embedding in cache
    alt Cache Hit (Cosine Similarity >= threshold)
        Cache-->>Engine: Cached answer (< 2ms)
        Engine-->>Client: Returns cached answer with metadata cache_hit=True
    else Cache Miss
        Engine->>Store: Hybrid search (Okapi BM25 + Dense Vectors)
        Store-->>Engine: Sparse and dense candidates
        Engine->>Engine: Fuses rankings via RRF (Reciprocal Rank Fusion)
        Engine->>Rerank: Top-K candidates
        Rerank-->>Engine: Reordered chunks by semantic relevance
        
        Engine->>Fallback: Sends prompt with enriched context
        Fallback->>LLM: Primary inference (e.g., OpenAI)
        alt Fails via Rate-Limit / Timeout
            Fallback->>LLM: Automatically fails over to secondary (e.g., Gemini)
        end
        LLM-->>Fallback: Stream or structured ChatResponse
        Fallback-->>Engine: Validated Pydantic output
        
        Engine->>Cache: Stores in semantic cache with TTL
        Engine->>OTel: Records consumed tokens and W3C trace span
        Engine-->>Client: Final response + Sources + Metadata
    end
```



## 5. Engineering Principles for Developers

When extending or building on this framework, adhere to these golden rules:
1. **Never depend on uninitialized global state:** Always use dependency injection or factory methods (`LLMFactory`, `EmbeddingFactory`).
2. **Every error must be typed:** Subclass `FrameworkError` to guarantee predictable exception handling.
3. **Never block the asyncio event loop:** Avoid synchronous blocking calls (`time.sleep()`, `requests.get()`) inside coroutines; always use `asyncio.sleep()` and async HTTP clients (`httpx`).
