# Data Anatomy and Lifecycle

In an enterprise RAG system, data undergoes two distinct lifecycles: the **Offline Ingestion & Indexing Pipeline** and the **Online Query & Inference Lifecycle**.

Understanding the physical, mathematical, and in-memory transformations of data at each stage is essential for optimizing recall, latency, and memory consumption.

---

## 1. Ingestion and Indexing Lifecycle

The goal of ingestion is to convert raw unstructured text into dual representations optimized for search: **inverted lexical indices (BM25)** and **geometric metric indices (Dense Vectors)**.

```mermaid
flowchart TD
    RawDoc["1. Source Documents (PDF, Markdown, HTML, Database)"] --> Clean["2. Normalization & PII Sanitization"]
    Clean --> Splitter["3. RecursiveTextSplitter (Context Windows with Overlap)"]
    Splitter --> Chunks["4. Collection of Text Chunks (Document Models)"]
    
    Chunks --> Fork{Dual Indexing Branch}
    
    Fork --> TextIndex["5A. Lexical Indexer (SQLite FTS5 - Okapi BM25)"]
    Fork --> EmbedProvider["5B. Embedding Provider (Async Batch API / Local ONNX)"]
    
    EmbedProvider --> Vectors["6B. 32-bit Float Arrays (dim: 768 / 1536 / 3072)"]
    
    TextIndex & Vectors --> SQLite["7. SQLiteVectorStore (ACID Transaction Commit on Disk)"]
```

### Data Structure Details:

1. **Original Document (`Document`):**
   ```python
   Document(
       content="API secret keys must be rotated every 90 days without exception.",
       metadata={"source": "security_policy.md", "section": "4.1", "version": "2026.1"}
   )
   ```
2. **Recursive Chunking (`RecursiveTextSplitter`):**
   - Breaks text following natural semantic boundaries (`\n\n` $\to$ `\n` $\to$ `. ` $\to$ ` `).
   - The `chunk_overlap` parameter ensures boundary sentences retain complete grammatical context.
3. **Dual Persistence in `SQLiteVectorStore`:**
   - **Relational Table:** Stores `id`, chunk text, and JSON-serialized metadata.
   - **Virtual Table FTS5:** Stores tokenized text for high-speed lexical BM25 matching.
   - **Vector Table:** Stores embeddings as binary BLOBs of IEEE 754 single-precision floats.

---

## 2. Query and Inference Lifecycle (Online)

During online queries, the pipeline prioritizes latency and semantic precision, pruning irrelevant candidates early:

```mermaid
sequenceDiagram
    autonumber
    actor User as User / API Client
    participant Guard as PromptGuardrail & Sanitizer
    participant Cache as SemanticCache
    participant Retriever as HybridRetriever (FTS5 + Dense)
    participant Rerank as CrossEncoder Reranker
    participant PromptEng as Prompt Assembly
    participant LLM as Provider LLM
    
    User->>Guard: Sends search query
    Guard->>Guard: Validates injections & masks PII
    Guard->>Cache: Checks query embedding similarity
    
    alt Cache Hit (Cosine Similarity >= threshold)
        Cache-->>User: Instant response from RAM (< 2ms)
    else Cache Miss
        Cache->>Retriever: Triggers hybrid search
        par Lexical Search
            Retriever->>Retriever: FTS5 BM25 Match (Exact terms)
        and Dense Vector Search
            Retriever->>Retriever: GEMV Dot Product / Cosine (Semantics)
        end
        Retriever->>Retriever: Reciprocal Rank Fusion (RRF)
        Retriever->>Rerank: Top-K candidates (e.g., 20 chunks)
        Rerank->>Rerank: Deep cross-attention Query-Doc
        Rerank->>PromptEng: Top-N selected chunks (e.g., 3-4 chunks)
        PromptEng->>PromptEng: Assembles System Prompt + Context + Query
        PromptEng->>LLM: Inference / SSE Stream
        LLM-->>Cache: Saves (Query, Answer) with TTL
        LLM-->>User: Token stream in real time
    end
```

---

## 3. Concurrency Management and Memory Layout

A critical engineering detail is how `SQLiteVectorStore` and `InMemoryVectorStore` manage CPU memory and disk I/O:

### SQLite WAL Mode (Write-Ahead Logging)
By default, standard SQLite in rollback mode locks the database during write transactions. The framework automatically configures **WAL mode**:
- **Unlimited Concurrent Reads:** Multiple threads and coroutines can execute vector searches and FTS5 queries in parallel without blocking each other.
- **Non-blocking Appends:** New chunks write to the WAL log without interrupting active search queries.

### BLAS GEMV Numerical Acceleration
In `InMemoryVectorStore` and during dense vector similarity:
- Vectors are stored in contiguous memory buffers (leveraging NumPy BLAS when installed, or pure Python accelerated routines).
- Cosine similarity is computed as a **General Matrix-Vector multiplication (GEMV)** utilizing CPU SIMD registers, searching across 100,000 vectors in under 12 milliseconds.
