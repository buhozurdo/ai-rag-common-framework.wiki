# Testing, Mocking, and CI/CD for AI Systems

Running automated test suites that call live LLM vendor APIs (OpenAI, Gemini, Anthropic) in CI/CD pipelines is a **serious anti-pattern**:
1. **Unnecessary Financial Burn:** Every pull request burns dollars in API token costs.
2. **Fragility and Flakiness:** Transient rate limits (HTTP 429), latency spikes, or cloud vendor outages cause false negative build failures.
3. **Non-Determinism:** Generative outputs vary across runs, breaking strict string assertions.

**AI RAG Common Framework** is engineered to enable **100% test coverage locally, deterministically, and at \$0 API cost**.

---

## 1. Built-in Mocking Primitives

### A. `MockEmbeddingProvider`: Deterministic Offline Vectors
`MockEmbeddingProvider` produces deterministic pseudo-random vectors via SHA-256 word hashing. Identical input strings always yield identical vectors without network I/O:

```python
import pytest
from common_framework import MockEmbeddingProvider, Document, InMemoryVectorStore

@pytest.mark.asyncio
async def test_vector_search_with_mock():
    # Fast, deterministic, offline mock provider
    mock_embedder = MockEmbeddingProvider()

    store = InMemoryVectorStore(embedding_provider=mock_embedder)
    
    doc = Document(content="Hexagonal architecture guide", id="doc-1")
    await store.add_documents([doc])

    # Search using the same mock provider
    emb_query = await mock_embedder.embed_query("architecture")
    results = await store.similarity_search(emb_query, top_k=1)

    assert len(results) == 1
    assert results[0].document.id == "doc-1"
```

### B. Mock LLM Clients (`BaseLLMClient`)
Create canned mock clients in 10 lines for deterministic assertions:

```python
from common_framework import BaseLLMClient, ChatResponse, ChatMessage, Role, TokenUsage

class FakeLLMClient(BaseLLMClient):
    """Deterministic simulated client for unit tests."""
    
    def __init__(self, canned_response: str = "Standard test response"):
        super().__init__()
        self.canned_response = canned_response
        self.received_histories: list[list[ChatMessage]] = []

    async def complete(self, messages, **kwargs) -> ChatResponse:
        self.received_histories.append(messages)
        return ChatResponse(
            content=self.canned_response,
            role=Role.ASSISTANT,
            model="fake-test-model",
            usage=TokenUsage(prompt_tokens=10, completion_tokens=5, total_tokens=15)
        )
```

---

## 2. Setting Up Pytest Fixtures (`conftest.py`)

Inject pre-configured mock components into your test suite:

```python
# tests/conftest.py
import pytest
from common_framework import (
    MockEmbeddingProvider,
    InMemoryVectorStore,
    RAGEngine,
    Document,
)

@pytest.fixture
def mock_embeddings():
    return MockEmbeddingProvider()

@pytest.fixture
async def memory_store(mock_embeddings):
    return InMemoryVectorStore(embedding_provider=mock_embeddings)

@pytest.fixture
def fake_llm():
    return FakeLLMClient(canned_response="Business hours are 9:00 to 18:00.")

@pytest.fixture
async def ready_rag_engine(memory_store, fake_llm):
    docs = [
        Document(id="doc-hours", content="Standard operating hours are 9:00 to 18:00.")
    ]
    await memory_store.add_documents(docs)
    return RAGEngine(vector_store=memory_store, llm_client=fake_llm)
```

---

## 3. Unit Test Examples

### A. Testing an End-to-End RAG Pipeline:
```python
# tests/test_rag_pipeline.py
import pytest

@pytest.mark.asyncio
async def test_full_rag_pipeline(ready_rag_engine, fake_llm):
    response = await ready_rag_engine.query("What are the business hours?")

    # Verify synthesized answer matches expected mock output
    assert "9:00 to 18:00" in response.answer
    # Verify source documents were retrieved
    assert len(response.sources) >= 1
    assert response.sources[0].document.id == "doc-hours"
    # Verify LLM received context
    dispatched_messages = fake_llm.received_histories[-1]
    assert any("9:00 to 18:00" in m.content for m in dispatched_messages)
```

### B. Testing Tool Parameter Validation (`@tool`):
```python
# tests/test_tools.py
import pytest
from common_framework import tool

@tool(name="calculate_vat", description="Calculates 16% VAT on positive amounts.")
def calculate_vat(amount: float) -> float:
    if amount < 0:
        raise ValueError("Amount cannot be negative")
    return round(amount * 0.16, 2)

@pytest.mark.asyncio
async def test_tool_valid_execution():
    result = await calculate_vat.arun(amount=100.0)
    assert result == 16.0

@pytest.mark.asyncio
async def test_tool_invalid_argument_types():
    with pytest.raises(Exception):
        # Passing an unparseable string must fail Pydantic validation
        await calculate_vat.arun(amount="not_a_number")
```

---

## 4. GitHub Actions CI Pipeline (`.github/workflows/test.yml`)

Run automated tests offline in CI without storing vendor API keys:

```yaml
name: Test Suite

on:
  push:
    branches: [main, dev]
  pull_request:
    branches: [main, dev]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.11", "3.12", "3.13"]

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -e ".[all,dev]"

      - name: Run unit & integration tests
        run: |
          pytest --cov=common_framework --cov-report=term-missing tests/
```
*(Runs 100% offline in under 15 seconds with zero vendor dependencies).*
