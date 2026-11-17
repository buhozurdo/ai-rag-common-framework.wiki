# Design Patterns in RAG and Agent Systems

Building maintainable, robust, and scalable AI software does not require inventing obscure paradigms, but rather applying established **software design patterns** tailored to the unique behaviors of Large Language Models (LLMs) and vector retrieval.

This document catalogs the primary design patterns implemented throughout **AI RAG Common Framework**.

---

## 1. Factory & Registry Pattern

### Problem
The LLM ecosystem evolves rapidly. Hardcoding domain logic to concrete SDK classes like `OpenAIClient` or `GeminiClient` creates massive technical debt and impairs unit testing.

### Framework Solution
Clean separation between abstract interfaces (`BaseLLMClient`, `BaseEmbeddingProvider`) and unified factories with dynamic registries:

```mermaid
classDiagram
    class BaseLLMClient {
        <<interface>>
        +complete(messages) ChatResponse
        +complete_stream(messages) AsyncIterator
        +complete_structured(messages, model) T
    }
    class LLMFactory {
        +create(provider, model, **kwargs) BaseLLMClient
        +register_provider(name, client_cls)
    }
    class GeminiClient {
        +complete()
    }
    class OpenAIClient {
        +complete()
    }
    class AnthropicClient {
        +complete()
    }

    BaseLLMClient <|-- GeminiClient
    BaseLLMClient <|-- OpenAIClient
    BaseLLMClient <|-- AnthropicClient
    LLMFactory ..> BaseLLMClient : produces
```

### Practical Usage:
```python
from common_framework import LLMFactory, EmbeddingFactory, ToolRegistry

# Clean instantiation without importing vendor SDKs
llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
embeddings = EmbeddingFactory.create("gemini")

# Dynamic tool registration
registry = ToolRegistry()
registry.register(my_tool_function)
```

---

## 2. Strategy Pattern (Retrieval Strategies)

### Problem
User queries should not always be processed identically:
- Ambiguous queries require multi-perspective query expansion.
- Terse queries benefit from hypothetical document generation.
- Analytical queries require direct full-text keyword retrieval.

### Framework Solution
The `BaseRetrievalStrategy` family allows algorithms to be swapped at runtime without modifying `RAGEngine`:

```mermaid
flowchart TD
    Engine[RAGEngine] --> Strategy{BaseRetrievalStrategy}
    Strategy --> Direct[DirectStrategy: 1-to-1 Retrieval]
    Strategy --> MultiQuery[MultiQueryStrategy: N-Query Expansion]
    Strategy --> HyDE[HyDEStrategy: Hypothetical Document]
```

### Code Example:
```python
from common_framework import RAGEngine, MultiQueryStrategy, HyDEStrategy, LLMFactory

llm = LLMFactory.create("gemini")

# Runtime algorithm interchangeability
complex_strategy = MultiQueryStrategy(llm_client=llm, num_queries=4)
hypothetical_strategy = HyDEStrategy(llm_client=llm)

# The RAG engine accepts any compatible strategy:
rag = RAGEngine(vector_store=store, llm_client=llm, retrieval_strategy=complex_strategy)
```

---

## 3. Circuit Breaker & Fallback Pool Pattern

### Problem
LLM APIs encounter network transient failures, latency degradations, and `HTTP 429 Too Many Requests` rate limits. A production system must never surface an unhandled 500 error to users when a vendor fails.

### Framework Solution
`FallbackLLMClient` implements a prioritized pool of candidates with graceful degradation:

```mermaid
stateDiagram-v2
    [*] --> PrimaryCandidate: Attempt 1 (GPT-4o)
    PrimaryCandidate --> Success: 200 OK
    PrimaryCandidate --> SecondaryCandidate: 429 RateLimit / Timeout
    SecondaryCandidate --> Success: 200 OK (Gemini 2.5 Flash)
    SecondaryCandidate --> TertiaryCandidate: Timeout / Network Error
    TertiaryCandidate --> Success: 200 OK (Ollama Local)
    TertiaryCandidate --> AllFailed: Total Outage
    Success --> [*]
    AllFailed --> [*]: Raises AllProvidersFailedError
```

---

## 4. Proxy & Semantic Caching Pattern (`CachedLLMClient`)

### Problem
LLM calls are expensive and slow. Two queries with different wording but identical semantic meaning (*"How do I reset my password?"* vs *"Forgot my pass, how to change it?"*) should not pay for inference twice or incur high latency.

### Framework Solution
`CachedLLMClient` acts as a **Transparent Proxy** wrapping any `BaseLLMClient`:

```python
from common_framework import CachedLLMClient, SemanticCache, LLMFactory, EmbeddingFactory

base_llm = LLMFactory.create("gemini")
cache = SemanticCache(
    embedding_provider=EmbeddingFactory.create("gemini"),
    similarity_threshold=0.92,
    ttl_seconds=3600
)

# The decorated client preserves the exact same interface (complete, complete_stream)
client = CachedLLMClient(client=base_llm, cache=cache)
```

---

## 5. Interceptor & Decorator Pattern (`@tool` & Human-in-the-Loop)

### Problem
Exposing Python functions as LLM tools requires generating valid JSON schemas matching OpenAI/Anthropic/MCP standards, validating runtime types, and enforcing security permissions without boilerplate.

### Framework Solution
The `@tool` decorator introspects Python type hints and docstrings to generate schemas automatically:

```python
from pydantic import Field
from common_framework import tool

@tool(name="transfer_funds", description="Transfers balance between bank accounts.")
async def transfer_funds(
    from_account: str = Field(description="Sender account ID"),
    to_account: str = Field(description="Recipient account ID"),
    amount: float = Field(gt=0, description="Amount in USD")
) -> str:
    return f"Transferred ${amount} to {to_account} successfully."
```

**Approval Hooks (HITL)** intercept execution before calling the function if the tool is designated as sensitive:

```mermaid
sequenceDiagram
    participant Agent as ReActAgent
    participant Hook as ApprovalHook (HITL)
    participant Operator as Human Operator / Webhook
    participant Tool as Tool (@tool)

    Agent->>Hook: Requests execution of "transfer_funds"
    Hook->>Operator: Authorization request dispatched
    Operator-->>Hook: Decision: APPROVED
    Hook->>Tool: Executes underlying function
    Tool-->>Agent: Returns execution result
```

---

## 6. State Machine & Workflow Pattern (`StateGraph`)

### Problem
For regulated, mission-critical business processes (e.g., customer onboarding, insurance claims, code generation with test validation), a purely stochastic agent is too unpredictable. A deterministic state machine is required.

### Framework Solution
`StateGraph` models processes as directed graphs where state transitions through typed nodes and conditional edges:

- **State Schema:** Formally defined via `TypedDict` or Pydantic.
- **Nodes:** Pure asynchronous functions that receive current state and return state deltas.
- **Conditional Edges:** Evaluation functions determining the next target node.
- **Immutability & Checkpointing:** Step history is preserved for auditing and time-travel debugging.
