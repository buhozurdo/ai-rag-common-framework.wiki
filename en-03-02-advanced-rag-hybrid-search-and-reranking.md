# Advanced RAG: Hybrid Search, RRF, and Two-Stage Reranking

Pure dense vector search frequently fails in enterprise production when users query:
- Specific hardware models or identifiers (`RTX-4090`, `CVE-2024-38077`).
- Alphanumeric codes, SKUs, or database UUIDs.
- Exact technical keywords with weak general-domain embedding semantics.

**AI RAG Common Framework** overcomes this via a two-stage retrieval architecture: **Hybrid Search with RRF Fusion + Cross-Encoder Reranking**.

---

## 1. Advanced Retrieval Pipeline

```mermaid
flowchart TD
    UserQuery["User Search Query"] --> Strategies{"Retrieval Strategy?"}
    
    Strategies -- "Multi-Query" --> MQ["Generates N query variations in parallel"]
    Strategies -- "HyDE" --> HyDE["Generates hypothetical document via LLM"]
    Strategies -- "Direct" --> QueryDirect["Original Query String"]

    MQ & HyDE & QueryDirect --> RetrievalBus["Hybrid Retrieval Engine"]

    subgraph HybridSearch ["Parallel Hybrid Search"]
        RetrievalBus --> SparseBM25["1. Lexical Search: Okapi BM25 / FTS5 (Exact keywords)"]
        RetrievalBus --> DenseVector["2. Dense Search: Cosine Similarity (Semantic meaning)"]
    end

    SparseBM25 --> RRF["Reciprocal Rank Fusion (RRF)"]
    DenseVector --> RRF

    RRF --> TopK["Top-K Fused Candidates (e.g., 25 docs)"]
    TopK --> Reranker["Stage 2: Cross-Encoder Reranker (Deep cross-attention)"]
    Reranker --> FinalContext["Top-N Final Context Documents (e.g., 4 docs)"]
    FinalContext --> LLM["LLM Synthesis (RAG Answer Generation)"]
```

---

## 2. Ingestion and Splitting with `RecursiveTextSplitter`

The splitter recursively segments text adhering to natural grammatical boundaries: paragraphs (`\n\n`), newlines (`\n`), sentences (`. `), and words (` `):

```python
from common_framework import RecursiveTextSplitter

splitter = RecursiveTextSplitter(
    chunk_size=500,     # Max characters per chunk
    chunk_overlap=80,   # Overlap to preserve context across boundaries
    separators=["\n\n", "\n", ". ", " ", ""]
)

text = """
Hexagonal architecture organizes code around the core application domain.
Ports define abstract interfaces required by business logic.
Adapters implement technical infrastructure to interact with external databases or APIs.
"""

chunks = splitter.split_text(text)
print(f"Total chunks created: {len(chunks)}")
```

---

## 3. `SQLiteVectorStore`: The Zero-Daemon Embedded Vector Store

Why deploy a cluster of Pinecone or Milvus if 90% of enterprise datasets contain fewer than 500,000 documents?

`SQLiteVectorStore` offers:
- **Zero External Daemons:** Runs on Python's built-in `sqlite3` library.
- **ACID Transactions:** Guaranteed data integrity across concurrent threads.
- **Built-in FTS5:** Full-text search engine with native BM25 ranking.
- **BLAS Vector Acceleration:** Contiguous in-memory matrices for SIMD dot products.

```python
from common_framework import SQLiteVectorStore, EmbeddingFactory

embeddings = EmbeddingFactory.create("gemini")
store = SQLiteVectorStore(
    db_path="vector_database.db",
    embedding_provider=embeddings
)
```

---

## 4. Reciprocal Rank Fusion (RRF)

Rather than attempting to normalize disparate score scales (BM25 scores are unbounded $[0, \infty)$ while cosine similarity is bounded $[-1, 1]$), the framework applies **Reciprocal Rank Fusion (RRF)**:

$$RRF\_Score(d \in D) = \sum_{m \in M} \frac{1}{k + r_m(d)}$$

Where:
- $M$ represents retrieval methods (BM25 and Dense).
- $r_m(d)$ is document $d$'s rank position within method $m$.
- $k$ is a smoothing constant (default $k=60$) preventing top ranks from disproportionately overpowering others.

---

## 5. Algorithmic Retrieval Strategies

### A. `MultiQueryStrategy` (Query Expansion)
Generates 3 to 5 multi-perspective reformulations of the user query and runs them concurrently:

```python
from common_framework import MultiQueryStrategy, LLMFactory

llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
mq_strategy = MultiQueryStrategy(llm_client=llm, num_queries=3)
```

### B. `HyDEStrategy` (Hypothetical Document Embeddings)
For short or vague queries (*"Nginx error 504"*):
1. An LLM hallucinates a detailed hypothetical answer.
2. The hypothetical document's embedding is calculated.
3. Nearest-neighbor search is performed using the document vector rather than the short query vector.

```python
from common_framework import HyDEStrategy, LLMFactory

hyde_strategy = HyDEStrategy(llm_client=llm)
```

---

## 6. Two-Stage Reranking with `LocalCrossEncoderReranker`

While bi-encoders calculate independent vectors, a **Cross-Encoder** evaluates query and document chunks jointly across all attention layers, scoring contextual relevance with surgical precision:

```python
import asyncio
from common_framework import (
    RAGEngine,
    SQLiteVectorStore,
    EmbeddingFactory,
    LLMFactory,
    LocalCrossEncoderReranker,
    MultiQueryStrategy,
    Document,
)

async def high_precision_rag():
    llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
    embedder = EmbeddingFactory.create("gemini")
    
    # 1. Embedded SQLite vector store
    store = SQLiteVectorStore(db_path="enterprise_docs.db", embedding_provider=embedder)
    await store.initialize()

    # 2. Local Cross-Encoder Reranker
    reranker = LocalCrossEncoderReranker(model_name="cross-encoder/ms-marco-MiniLM-L-6-v2")

    # 3. RAG engine configured with Hybrid Search + MultiQuery + Reranker
    rag = RAGEngine(
        vector_store=store,
        llm_client=llm,
        retrieval_strategy=MultiQueryStrategy(llm_client=llm, num_queries=3),
        reranker=reranker,
        hybrid_search=True,  # Enables BM25 + Dense + RRF
        top_k=20,            # Stage 1: Coarse candidate retrieval
        rerank_top_k=4       # Stage 2: Fine-grained selection for LLM
    )

    response = await rag.query("How do I configure automatic failover in the payment gateway?")
    print(response.answer)

if __name__ == "__main__":
    asyncio.run(high_precision_rag())
```
