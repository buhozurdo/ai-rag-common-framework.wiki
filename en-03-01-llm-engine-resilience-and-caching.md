# LLM Engine: Resilience, Failover, and Semantic Caching

The `common_framework.core` package provides a unified, asynchronous, ultra-low-latency abstraction layer for communicating with any Large Language Model (LLM) provider.

---

## 1. Provider-Agnostic Instantiation via `LLMFactory`

The framework natively supports all major LLM providers without coupling your codebase to vendor SDKs:

```python
from common_framework import LLMFactory

# Google Gemini (High-throughput & cost-efficient)
gemini_client = LLMFactory.create("gemini", model="gemini-2.5-flash")

# OpenAI
openai_client = LLMFactory.create("openai", model="gpt-4o-mini")

# Anthropic Claude
claude_client = LLMFactory.create("anthropic", model="claude-3-5-sonnet-20241022")

# Local / Self-hosted models (Ollama / vLLM / DeepSeek)
local_client = LLMFactory.create(
    "ollama",
    model="llama3.2:latest",
    base_url="http://localhost:11434"
)
```

---

## 2. Native Pydantic Structured Outputs

Enforce strict output schemas with runtime validation:

```python
import asyncio
from pydantic import BaseModel, Field
from common_framework import LLMFactory, ChatMessage, Role

class SentimentAnalysis(BaseModel):
    sentiment: str = Field(description="positive, neutral, or negative")
    confidence: float = Field(ge=0.0, le=1.0, description="Confidence score from 0 to 1")
    key_aspects: list[str] = Field(description="List of key aspects mentioned")

async def extract():
    client = LLMFactory.create("gemini", model="gemini-2.5-flash")
    
    msg = ChatMessage(
        role=Role.USER,
        content="Customer support was lightning fast, but product pricing is too steep."
    )
    
    # Inference with guaranteed structured output (client.structured_complete or client.complete_structured)
    result: SentimentAnalysis = await client.structured_complete(
        messages=[msg],
        response_model=SentimentAnalysis
    )
    
    print(f"Sentiment:  {result.sentiment}")
    print(f"Confidence: {result.confidence}")
    print(f"Aspects:    {result.key_aspects}")

asyncio.run(extract())
```

---

## 3. Fault Tolerance with `FallbackLLMClient`

In production, relying on a single provider causes outages during rate limits (HTTP 429), network hiccups, or cloud incidents. `FallbackLLMClient` provides automatic circuit-breaking failover:

```mermaid
flowchart LR
    classDef req fill:#f8fafc,stroke:#64748b,stroke-width:1.5px,color:#0f172a,rx:8px,ry:8px;
    classDef cand1 fill:#eff6ff,stroke:#3b82f6,stroke-width:2px,color:#1e40af,rx:8px,ry:8px;
    classDef cand2 fill:#ecfdf5,stroke:#10b981,stroke-width:2px,color:#065f46,rx:8px,ry:8px;
    classDef cand3 fill:#fffbeb,stroke:#f59e0b,stroke-width:2px,color:#92400e,rx:8px,ry:8px;
    classDef ok fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d,rx:8px,ry:8px;

    Request["📥 <b>User Request</b>"]:::req --> Primary["🥇 <b>Primary: OpenAI</b><br/><small>gpt-4o-mini</small>"]:::cand1
    Primary -->|"⚡ 200 OK"| Return["✅ <b>Successful Response</b><br/><small>Immediate Return</small>"]:::ok

    Primary -.->|"HTTP 429 / 5xx"| Fallback1["🥈 <b>Fallback 1: Gemini</b><br/><small>gemini-2.5-flash</small>"]:::cand2
    Fallback1 -->|"⚡ 200 OK"| Return

    Fallback1 -.->|"Timeout / Error"| Fallback2["🥉 <b>Fallback 2: Ollama</b><br/><small>llama3.2 (Local/Offline)</small>"]:::cand3
    Fallback2 -->|"⚡ 200 OK"| Return
```

### Implementation:

```python
import asyncio
from common_framework import (
    LLMFactory,
    FallbackLLMClient,
    ChatMessage,
    Role,
)

async def resilient_call():
    # 1. Define prioritized candidates
    c1 = LLMFactory.create("openai", model="gpt-4o-mini")
    c2 = LLMFactory.create("gemini", model="gemini-2.5-flash")
    c3 = LLMFactory.create("ollama", model="llama3.2:latest")

    # 2. Resilient client attempts candidates sequentially
    resilient_client = FallbackLLMClient(candidates=[c1, c2, c3])

    response = await resilient_client.complete([
        ChatMessage(role=Role.USER, content="Explain what a deadlock is in one sentence.")
    ])

    print("Response:", response.content)
    print("Tokens Used:", response.usage.total_tokens)

asyncio.run(resilient_call())
```

---

## 4. Real-Time Token Streaming (Server-Sent Events)

For conversational UIs and dashboards, stream tokens asynchronously as they arrive:

```python
import asyncio
from common_framework import LLMFactory, ChatMessage, Role

async def stream_tokens():
    client = LLMFactory.create("gemini", model="gemini-2.5-flash")
    
    messages = [ChatMessage(role=Role.USER, content="Write a haiku about Kubernetes.")]
    
    print("Live Tokens: ", end="", flush=True)
    async for chunk in client.complete_stream(messages):
        print(chunk.delta, end="", flush=True)
    print()

asyncio.run(stream_tokens())
```

---

## 5. `SemanticCache`: Slashing Latency and API Costs

`SemanticCache` does not rely on exact string matches, but on **geometric embedding proximity**.

If one user asks:
1. *"How do I request PTO?"* (Incurs \$0.002 and 850ms).
2. Another user asks: *"What are the steps to take my vacation days?"*

`SemanticCache` detects that the query vector similarity exceeds the threshold (e.g., `threshold=0.92`) and returns the cached answer in **1.5ms at \$0 cost**.

```mermaid
flowchart TD
    classDef startStyle fill:#f8fafc,stroke:#64748b,stroke-width:1.5px,color:#0f172a,rx:8px,ry:8px;
    classDef fastHit fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d,rx:8px,ry:8px;
    classDef semHit fill:#ecfdf5,stroke:#059669,stroke-width:2px,color:#064e3b,rx:8px,ry:8px;
    classDef checkStyle fill:#e0f2fe,stroke:#0284c7,stroke-width:1.5px,color:#0369a1,rx:8px,ry:8px;
    classDef missStyle fill:#fee2e2,stroke:#dc2626,stroke-width:1.5px,color:#7f1d1d,rx:8px,ry:8px;
    classDef saveStyle fill:#fefce8,stroke:#ca8a04,stroke-width:1.5px,color:#713f12,rx:8px,ry:8px;

    Prompt["📥 <b>Inbound Query / Prompt</b>"]:::startStyle --> ExactCheck{"Exact String Match in _exact_index?"}:::checkStyle

    ExactCheck -->|"⚡ YES (Exact Hit)"| ExactHit["🚀 <b>FAST-PATH HIT: Return from RAM</b><br/><small>Latency < 0.005 ms • $0.00 Cost (Zero Embedding Overhead)</small>"]:::fastHit

    ExactCheck -->|"NO"| Embed["📐 <b>Compute Query Embedding</b><br/><small>Vector Encoding via Embedder</small>"]:::checkStyle

    Embed --> CosineCheck{"Cosine Similarity ≥ Threshold (e.g. 0.92)?"}:::checkStyle

    CosineCheck -->|"⚡ YES (Semantic Hit)"| SemanticHit["🎯 <b>SEMANTIC HIT: Return from RAM</b><br/><small>Latency < 1.5 ms • $0.00 LLM Cost</small>"]:::semHit

    CosineCheck -->|"NO (Cache Miss)"| LLMCall["☁️ <b>CACHE MISS: Upstream LLM Call</b><br/><small>Latency ~600-1200 ms • Standard Token Cost</small>"]:::missStyle

    LLMCall --> SaveCache["💾 <b>Store in SemanticCache</b><br/><small>Exact Index + Vector Store with LRU / TTL</small>"]:::saveStyle
```

### Configuration:

```python
import asyncio
from common_framework import (
    LLMFactory,
    EmbeddingFactory,
    SemanticCache,
    CachedLLMClient,
    ChatMessage,
    Role,
)

async def cache_demo():
    llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
    embedder = EmbeddingFactory.create("gemini")

    # Initialize cache with 1-hour TTL and 0.92 threshold
    cache = SemanticCache(
        embedding_provider=embedder,
        similarity_threshold=0.92,
        ttl_seconds=3600,
        max_entries=1000
    )

    cached_client = CachedLLMClient(client=llm, cache=cache)

    q1 = [ChatMessage(role=Role.USER, content="What is the capital of France?")]
    q2 = [ChatMessage(role=Role.USER, content="Tell me what France's capital city is")]

    # First call: hits upstream network (Cache Miss)
    r1 = await cached_client.complete(q1)
    print(f"Call 1 (Miss): {r1.content} | Normal latency")

    # Second call: served from RAM (Cache Hit)
    r2 = await cached_client.complete(q2)
    print(f"Call 2 (Hit):  {r2.content} | Sub-millisecond latency")

asyncio.run(cache_demo())
```
