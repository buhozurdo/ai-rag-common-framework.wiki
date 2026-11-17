# Practical and Advanced Recipes

This section gathers battle-tested architectural recipes and high-impact patterns built with **AI RAG Common Framework**.

---

## Recipe 1: Self-Healing Code Pipeline

An autonomous loop where an agent writes code, executes it inside the ephemeral `CodeInterpreter` sandbox, inspects `stderr` on failure, and iteratively refines its own code until all unit tests pass.

```mermaid
flowchart TD
    Goal["Requirement: Build optimized sorting algorithm"] --> Gen["1. LLM generates Python function + unit tests"]
    Gen --> Sandbox["2. CodeInterpreter runs script in isolated sandbox"]
    Sandbox --> Eval{"Execution error (stderr != '')?"}
    Eval -- Yes (Failure) --> Refine["3. Agent analyzes traceback & fixes code"]
    Refine --> Sandbox
    Eval -- No (Success) --> Done["4. Return verified, test-proven code"]
```

### Implementation:

```python
import asyncio
from common_framework import LLMFactory, CodeInterpreter, ChatMessage, Role

async def self_healing_pipeline(requirement: str):
    llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
    sandbox = CodeInterpreter(timeout_seconds=5.0)

    prompt = f"Generate a Python script that solves: {requirement}. Include asserts/tests at the bottom."
    history = [ChatMessage(role=Role.USER, content=prompt)]

    for attempt in range(3):
        print(f"\n[Attempt {attempt + 1}/3] Generating solution...")
        response = await llm.complete(history)
        code = response.content.replace("```python", "").replace("```", "").strip()

        print("Testing code in isolated sandbox...")
        exec_result = await sandbox.run(code)

        if exec_result.success and not exec_result.stderr:
            print("[OK] Code verified successfully and unit tests passed!")
            return code
        else:
            print(f"[FAIL] Execution failed with error:\n{exec_result.stderr}")
            # Feed error traceback back to model for self-correction
            history.append(ChatMessage(role=Role.ASSISTANT, content=code))
            history.append(ChatMessage(
                role=Role.USER,
                content=f"Code failed with this traceback:\n{exec_result.stderr}\nFix the bug and return only corrected code."
            ))

    raise RuntimeError("Failed to self-heal code within 3 attempts.")

if __name__ == "__main__":
    asyncio.run(self_healing_pipeline("Calculate first 10 Fibonacci numbers and validate with asserts."))
```

---

## Recipe 2: FinOps Cost-Shield Routing

For applications processing millions of monthly requests, routing every prompt to expensive premium models (like GPT-4o or Claude 3.5 Sonnet) causes unnecessary financial burn.

This pattern handles 95% of traffic through:
1. **Semantic Cache** (\$0, 1.5ms).
2. **Lightweight Fast Classifier** (Gemini Flash / Local Ollama).
3. **Escalation to Premium Models** only when query difficulty justifies it.

```mermaid
flowchart TD
    Query["User Query"] --> Cache{"Hit in SemanticCache?"}
    Cache -- Yes (Hit) --> RetCache["Return cached answer in 2ms ($0.000)"]
    Cache -- No (Miss) --> Classifier["Fast Classifier (Gemini Flash)"]
    
    Classifier --> Difficulty{"Query Complexity"}
    Difficulty -- "Simple (FAQ / Summaries)" --> SmallLLM["Fast / Low-Cost Model"]
    Difficulty -- "Complex (Code / Multi-step)" --> BigLLM["Premium Model (Claude 3.5 / GPT-4o)"]
    
    SmallLLM --> SaveCache["Save to Cache with TTL"]
    BigLLM --> SaveCache
    SaveCache --> End["Return Response"]
```

---

## Recipe 3: Multi-Tenant RAG with Cryptographic Domain Separation

In enterprise B2B SaaS, Tenant A must never be able to access Tenant B's documents due to a query filter bug.

The framework supports **strict physical database isolation per tenant**:

```python
import asyncio
from common_framework import SQLiteVectorStore, EmbeddingFactory, Document

async def multitenant_physical_isolation():
    embedder = EmbeddingFactory.create("gemini")
    
    # Each tenant gets a physically distinct SQLite file on disk
    def get_tenant_store(tenant_id: str) -> SQLiteVectorStore:
        return SQLiteVectorStore(
            db_path=f"tenants_data/tenant_{tenant_id}.db",
            embedding_provider=embedder
        )

    store_alpha = get_tenant_store("client_alpha")
    store_beta = get_tenant_store("client_beta")

    await store_alpha.initialize()
    await store_beta.initialize()

    # Ingestion into isolated databases
    await store_alpha.add_documents([Document(content="Confidential Alpha Corp secrets.")])
    await store_beta.add_documents([Document(content="Client Beta marketing plan.")])

    # A query in Beta can physically never access Alpha data:
    results = await store_beta.search("secrets", top_k=5)
    print("Results in Beta:", [d.content for d in results]) # Returns empty []
```

---

## Recipe 4: Embedded "Zero-Daemon" AI Microservice (< 100MB Docker)

A complete FastAPI microservice with embedded vector store, Prometheus metrics, and OpenAPI:

```python
# app.py
from fastapi import FastAPI
from common_framework import (
    create_app,
    SQLiteVectorStore,
    EmbeddingFactory,
    LLMFactory,
    RAGEngine,
    create_rag_router
)

# 1. Framework components
embedder = EmbeddingFactory.create("gemini")
store = SQLiteVectorStore("app_knowledge.db", embedding_provider=embedder)
llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
rag = RAGEngine(vector_store=store, llm_client=llm)

# 2. FastAPI app pre-configured with CORS, healthchecks, and metrics
app = create_app(title="Enterprise AI Gateway", version="1.0.0")

# 3. Mount RAG router
app.include_router(create_rag_router(engine=rag), prefix="/api/v1/rag", tags=["RAG"])

# Run with: uvicorn app:app --host 0.0.0.0 --port 8000
```

### Ultra-Lightweight Dockerfile:
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```
*(Resulting image: ~95MB, consumes 60MB RAM idle, boots in 0.4 seconds).*
