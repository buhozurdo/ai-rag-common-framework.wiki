# Getting Started: Your First RAG in 15 Lines

Welcome to the quickstart guide for **AI RAG Common Framework**. In this guide, you will learn the essential mental models and build your first production-ready **RAG (Retrieval-Augmented Generation)** pipeline in minutes using clean, dependency-light code.

> If you need detailed installation instructions and environment variables, see [Installation and Environments](en-02-02-installation-configuration-and-environments).
> To dive deeper into core terminology and formulas, see [Key Concepts and Glossary](en-02-04-key-concepts-glossary-and-mental-models).

---

## 1. Core Concepts Demystified

Before writing code, let's clarify the key concepts:

```mermaid
flowchart TD
    subgraph Ingestion ["1. Ingestion & Embedding"]
        Docs["Source Documents (PDF, Docs, Markdown)"] --> Split["Text Splitting (RecursiveTextSplitter)"]
        Split --> Chunks["Text Chunks + Metadata"]
        Chunks --> Embed["Vectorization (Embeddings)"]
        Embed --> Store[("SQLiteVectorStore / InMemoryStore")]
    end

    subgraph QueryFlow ["2. Retrieval & Generation"]
        Query["User Search Query"] --> Search["Cosine Similarity / BM25 Search"]
        Store <--> Search
        Search --> Context["Retrieved Relevant Chunks"]
        Context --> LLM["LLM (Context-Aware Synthesis)"]
        Query --> LLM
        LLM --> Answer["Grounded & Factual Answer"]
    end
```

1. **Token:** The fundamental unit processed by language models (roughly 4 characters or 0.75 words).
2. **Context Window:** The maximum number of tokens an LLM can attend to in a single API call.
3. **Embedding:** A continuous numerical vector (e.g., `[0.12, -0.98, 0.45, ...]`) representing semantic meaning in high-dimensional space.
4. **Vector Store:** A database optimized for storing vectors and querying nearest neighbors via geometric metrics (like cosine similarity).
5. **Chunk:** A manageable segment of a longer document (e.g., 500 characters with overlap).

---

## 2. Environment Setup

Configure a virtual environment with Python 3.11+ and install the framework:

```bash
# Create virtual environment
python -m venv .venv

# Activate on Windows PowerShell:
.venv\Scripts\Activate.ps1
# Or on Linux/macOS:
# source .venv/bin/activate

# Install the framework with RAG support
pip install "ai-rag-common-framework[rag]"
```

Create a `.env` file in your project root:

```env
FRAMEWORK_ENV=development
LOG_LEVEL=INFO
DEFAULT_LLM_PROVIDER=gemini
GEMINI_API_KEY=your_google_ai_studio_key
# Or if you prefer OpenAI:
# DEFAULT_LLM_PROVIDER=openai
# OPENAI_API_KEY=your_openai_api_key
```

---

## 3. Your First RAG Pipeline in 15 Lines

Create `my_first_rag.py`:

```python
import asyncio
from common_framework import (
    RAGEngine,
    Document,
    SQLiteVectorStore,
    LLMFactory,
    EmbeddingFactory,
)

async def main():
    # 1. Instantiate the LLM client and embedding provider
    llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
    embeddings = EmbeddingFactory.create("gemini")

    # 2. Initialize embedded SQLite vector storage (zero external databases)
    store = SQLiteVectorStore(db_path="knowledge.db", embedding_provider=embeddings)
    await store.initialize()

    # 3. Create the RAG engine
    rag = RAGEngine(vector_store=store, llm_client=llm)

    # 4. Ingest knowledge documents
    documents = [
        Document(
            content="The corporate vacation policy grants 20 paid business days per calendar year.",
            metadata={"department": "HR", "file": "vacations_2026.pdf"}
        ),
        Document(
            content="Hardware purchases up to $1,500 USD do not require Staff Engineer pre-approval.",
            metadata={"department": "Finance", "file": "procurement.pdf"}
        ),
    ]
    await rag.ingest_documents(documents)

    # 5. Query the RAG engine
    query = "How many vacation days do I get and what is the limit for buying a laptop?"
    response = await rag.query(query)

    print("--- SYNTHESIZED ANSWER ---")
    print(response.answer)
    print("\n--- SOURCES USED ---")
    for doc in response.sources:
        print(f"- {doc.metadata['file']}: {doc.content}")

if __name__ == "__main__":
    asyncio.run(main())
```

> [!TIP]
> Notice that `SQLiteVectorStore` creates a single `knowledge.db` file with ACID safety and FTS5 search. You do not need to spin up Docker containers for Pinecone, Milvus, or Chroma to start building.

---

## 4. Framework CLI (`ai-rag`)

### A. System Diagnostics: `ai-rag doctor`
Validates that your runtime, `.env` file, SQLite FTS5 extension, and API keys are healthy:

```bash
ai-rag doctor
```

Output:
```text
Checking environment:
  [PASS] Python version: 3.11.9
  [PASS] Configuration loaded (.env)
  [PASS] Provider 'gemini': API key configured
  [INFO] Vector store engine: SQLite FTS5 extension ready
Everything looks healthy! Ready to build.
```

### B. Interactive Terminal REPL: `ai-rag repl`
Prototype queries, test embeddings, and inspect live token spend directly from the command line:

```bash
ai-rag repl
```

Useful REPL commands:
- `/provider gemini`
- `/ingest ./my_docs/`
- `/query What is the vacation policy?`
- `/cost` (Displays exact dollars spent in the current session)

### C. Enterprise Scaffolding: `ai-rag init`
Generates a complete, production-ready microservice:

```bash
ai-rag init my-rag-service
```

---

## 5. Common Anti-Patterns to Avoid

| Anti-Pattern | Why It Breaks | The Best Practice |
| :--- | :--- | :--- |
| **Oversized Chunks (> 4000 characters)** | Dilutes semantic accuracy and inflates token cost. | Use `RecursiveTextSplitter(chunk_size=600, chunk_overlap=100)`. |
| **Omitting Metadata** | Prevents tracing sources and breaks multi-tenant filtering. | Always attach `metadata={"source": "...", "tenant_id": "..."}`. |
| **Hardcoding API Keys in Source Code** | Critical security vulnerability if pushed to Git. | Manage credentials via `.env` and `Settings`. |
| **Blocking the Asyncio Event Loop** | Using `time.sleep()` freezes all concurrent users on the server. | Always use `asyncio.sleep()` and async coroutines (`await ...`). |
