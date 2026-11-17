# Collections, Namespaces, and Multi-Tenancy

In enterprise software, isolating data across multiple clients (*tenants*), departments (Finance, Legal, HR), or environments (Dev, Staging, Prod) is essential to prevent data leakage and ensure compliance.

**AI RAG Common Framework** provides first-class support for **Collections and Namespaces** across vector storage, the RAG engine, and REST endpoints.

---

## 1. The Collection Concept

A **Collection** is an isolated logical partition within a vector store:
- Documents in one collection are **never** returned in queries targeted at another collection, across both dense vector search and hybrid BM25 retrieval.
- Deleting a collection drops all associated chunks, vectors, and FTS5 inverted index records atomically without impacting neighboring data.
- If unspecified, the framework defaults to collection `"default"`.

```mermaid
flowchart TD
    subgraph VectorDB ["SQLiteVectorStore (enterprise.db)"]
        subgraph ColHR ["Collection: 'hr'"]
            D1["Employment contracts"]
            D2["Compensation salary bands"]
        end
        subgraph ColLegal ["Collection: 'legal'"]
            D3["Litigation filings"]
            D4["Corporate NDAs"]
        end
        subgraph ColTech ["Collection: 'engineering'"]
            D5["System architecture docs"]
            D6["Code review guidelines"]
        end
    end

    UserQuery["Query: 'What are salary bands?' (collection='hr')"] --> ColHR
    ColHR -- "Isolated Match" --> UserQuery
    ColLegal -. "Completely Inaccessible" .-> UserQuery
```

---

## 2. Working with Collections in Code

Both `SQLiteVectorStore` and `InMemoryVectorStore` share the same API:

```python
import asyncio
from common_framework import (
    SQLiteVectorStore,
    EmbeddingFactory,
    Document,
)

async def collections_demo():
    embedder = EmbeddingFactory.create("gemini")
    store = SQLiteVectorStore("multitenant.db", embedding_provider=embedder)
    await store.initialize()

    # 1. Ingest documents into separate namespaces
    docs_legal = [
        Document(id="leg-1", content="Strict non-disclosure terms for enterprise vendors.")
    ]
    docs_hr = [
        Document(id="hr-1", content="Senior Software Engineer compensation band is $140k-$180k USD.")
    ]

    await store.add_documents(docs_legal, collection="legal")
    await store.add_documents(docs_hr, collection="hr")

    # 2. Query document counts by collection or globally
    print("Documents in Legal:", await store.count(collection="legal")) # 1
    print("Documents in HR:",    await store.count(collection="hr"))    # 1
    print("Total in Store:",     await store.count())                   # 2

    # 3. List active collections
    collections = await store.list_collections()
    print("Active Collections:", collections) # ['default', 'legal', 'hr']

    # 4. Search with isolation guarantee:
    # A search in 'hr' will NEVER leak documents from 'legal'
    query_emb = await embedder.embed_query("vendor non-disclosure terms")
    results = await store.similarity_search(
        query_embedding=query_emb,
        top_k=5,
        collection="hr"
    )

    print("Results found in HR:", len(results)) # 0 (No cross-tenant leakage)

    # 5. Drop a collection atomically
    await store.delete_collection("legal")
    print("Collections after drop:", await store.list_collections())

asyncio.run(collections_demo())
```

---

## 3. Propagation across `RAGEngine` and REST Gateway

The `collection` parameter propagates through the entire retrieval and synthesis pipeline:

```python
from common_framework import RAGEngine

rag = RAGEngine(vector_store=store, llm_client=llm)

# Query isolated tenant collection
response = await rag.query(
    query="What are the severance rules?",
    collection="tenant_alpha",
    top_k=3
)
```

In the REST API (`POST /rag/query`):
```json
{
  "query": "What are the severance rules?",
  "collection": "tenant_alpha",
  "top_k": 3
}
```

---

## 4. Multi-Tenant Architectural Strategies

For Staff Engineers deciding on system topology, the framework supports two distinct models:

| Dimension | Strategy A: Logical Multi-Tenancy (One DB, Namespaces) | Strategy B: Physical Multi-Tenancy (One `.db` File per Tenant) |
| :--- | :--- | :--- |
| **Mechanism** | `collection="tenant_123"` inside a single SQLite store. | Dedicated file per tenant: `data/tenants/{tenant_id}.db`. |
| **Filesystem Overhead** | Minimal (One SQLite `.db` handles thousands of tenants). | Hundreds of separate `.db` files on disk. |
| **Security Guarantee** | Software isolation (strict query-level filtering). | Cryptographic/physical filesystem boundary. |
| **Right to be Forgotten (GDPR)** | Execute `store.delete_collection("tenant_123")`. | Direct file deletion (`os.remove`). |
| **Backups & Portability** | Global database backup. | Independent backup/restore per tenant. |
| **Recommended For** | Standard B2B SaaS with small/medium tenant workloads. | Regulated healthcare, banking, or enterprise clients with strict SLAs. |
