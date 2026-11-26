# Staff Engineer Guide: SLAs, Observability, FinOps, and Production Readiness

This document is aimed at **Staff Engineers, Principal Architects, and Engineering Leads** responsible for architecting, governing, and scaling mission-critical generative AI workloads in production under strict service level agreements (SLAs).

---

## 1. Latency Budget Engineering

In production LLM applications, end-to-end latency is the primary driver of user satisfaction. An unoptimized RAG pipeline easily spans 4 to 8 seconds.

Below is the **Target Latency Budget Breakdown (Target SLA p95 $\le$ 1,200ms)** in **AI RAG Common Framework**:

```mermaid
flowchart TD
    classDef startStyle fill:#f8fafc,stroke:#475569,stroke-width:1.5px,color:#0f172a,rx:8px,ry:8px;
    classDef stepStyle fill:#eff6ff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a,rx:8px,ry:8px;
    classDef cacheStyle fill:#ecfdf5,stroke:#059669,stroke-width:2px,color:#064e3b,rx:8px,ry:8px;
    classDef llmStyle fill:#fdf4ff,stroke:#a855f7,stroke-width:1.5px,color:#581c87,rx:8px,ry:8px;
    classDef totalStyle fill:#f0fdf4,stroke:#16a34a,stroke-width:2.5px,color:#14532d,rx:10px,ry:10px;

    Start["🚀 <b>Inbound Request Arrival</b><br/><small>T0 = 0 ms</small>"]:::startStyle
    
    Start --> S1["🛡️ <b>1. Guardrails & PII Sanitization</b><br/><small>Budget: <b>< 1 ms</b> (Fast-Path) / <b>15 ms</b> (Full scan) • In-Process</small>"]:::stepStyle
    
    S1 --> S2["⚡ <b>2. Semantic Cache Probe</b><br/><small>Budget: <b>< 0.005 ms</b> (Exact) / <b>1.5 ms</b> (Cosine) • In-Memory</small>"]:::cacheStyle
    
    S2 --> S3["📐 <b>3. Query Vector Embedding</b><br/><small>Budget: <b>65 ms</b> • Async Network API / Local ONNX</small>"]:::stepStyle
    
    S3 --> S4["💾 <b>4. SQLite Hybrid Search</b><br/><small>Budget: <b>25 ms</b> • BM25 FTS5 + BLAS GEMV Vector Search</small>"]:::stepStyle
    
    S4 --> S5["🎯 <b>5. Cross-Encoder Reranking</b><br/><small>Budget: <b>80 ms</b> • Deep Cross-Attention Transformer</small>"]:::stepStyle
    
    S5 --> S6["⏳ <b>6. LLM Time to First Token (TTFT)</b><br/><small>Budget: <b>350 ms</b> • Initial Streaming Chunk Packet</small>"]:::llmStyle
    
    S6 --> S7["🌊 <b>7. Token Generation Stream</b><br/><small>Budget: <b>600 ms</b> • Real-time SSE Concurrent Delivery</small>"]:::llmStyle
    
    S7 ==> Total["🏁 <b>Total Accumulated Latency (p95): ~1,137 ms</b><br/><small>✅ Safely within target Enterprise SLA of ≤ 1,200 ms</small>"]:::totalStyle
```

> [!TIP]
> When the **Semantic Cache** scores a *Hit*, total response time plummets from 1,137 ms to **< 18 ms**, relieving external API pressure and delivering instantaneous user experiences.

---

## 2. FinOps: Cost Governance via `TokenCostTracker`

Unmonitored token spend is an existential operational risk. `TokenCostTracker` audits every request, tracking prompt and completion tokens per provider, per model, and per tenant:

```python
from common_framework import (
    TokenCostTracker,
    get_global_cost_tracker,
    ModelPricing,
    LLMFactory,
    ChatMessage,
    Role
)

cost_tracker = get_global_cost_tracker()

# Register custom model pricing if negotiated enterprise tiers apply
cost_tracker.register_pricing(
    "gemini-2.5-flash",
    ModelPricing(input_cost_per_million=0.075, output_cost_per_million=0.30)
)

# Invocations automatically accumulate cost records; get_summary() returns cached totals in O(1)
summary = await cost_tracker.get_summary()
print("--- FINOPS REPORT ---")
print(f"Total Spend:         ${summary['total_cost_usd']:.6f} USD")
print(f"Prompt Tokens:       {summary['total_prompt_tokens']}")
print(f"Completion Tokens:   {summary['total_completion_tokens']}")
```

---

## 3. Distributed Telemetry and Observability

### A. OpenTelemetry Distributed Tracing (W3C `traceparent`)
Trace transactions end-to-end across distributed microservices following the W3C standard:

```python
import asyncio
from common_framework import trace_span, get_current_trace_context

async def process_distributed_request(incoming_headers: dict):
    traceparent = incoming_headers.get("traceparent")

    async with trace_span("rag.pipeline_execution", traceparent=traceparent) as span:
        span.set_attribute("tenant.id", "corp-102")
        span.set_attribute("user.tier", "enterprise")

        # Step 1: Retrieval
        async with trace_span("rag.retrieval"):
            await asyncio.sleep(0.05)

        # Step 2: LLM Inference
        async with trace_span("llm.inference") as llm_span:
            llm_span.set_attribute("llm.model", "gemini-2.5-flash")
            await asyncio.sleep(0.1)

    print("Trace completed with TraceID:", span.context.trace_id)

asyncio.run(process_distributed_request({"traceparent": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"}))
```

### B. Native Prometheus Metrics (`/metrics`)
Zero external dependencies. The native Prometheus registry exposes counters, histograms, and gauges:

```python
from common_framework import global_prometheus_registry

# Inside your FastAPI app:
# GET /metrics -> Standard Prometheus text format:
#
# # HELP rag_queries_total Total number of executed RAG queries
# # TYPE rag_queries_total counter
# rag_queries_total{status="success"} 1420
# # HELP rag_latency_seconds Latency of RAG execution pipeline
# # TYPE rag_latency_seconds histogram
# rag_latency_seconds_bucket{le="0.5"} 890
```

---

## 4. Continuous Quality Evaluation (CI/CD Evals)

You cannot optimize what you do not evaluate. The framework provides lightweight in-process evaluation primitives:

### A. RAG Triad Evaluator (`RAGTriadEvaluator`)
Evaluates the three essential dimensions of RAG quality:
1. **Context Relevance:** Do retrieved chunks match query intent?
2. **Groundedness (Faithfulness):** Is the answer fully derived from context without hallucination?
3. **Answer Relevance:** Does the answer directly address the user query?

```python
import asyncio
from common_framework import RAGTriadEvaluator, LLMFactory

async def evaluate_quality():
    llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
    evaluator = RAGTriadEvaluator(llm_client=llm)

    query = "What is the corporate remote work policy?"
    context = "Employees may work remotely up to 2 days per week."
    answer = "The policy permits 2 days of remote work each week."

    score = await evaluator.evaluate(
        query=query,
        context=context,
        answer=answer
    )

    print(f"Context Relevance: {score.context_relevance:.2f}")
    print(f"Groundedness:      {score.groundedness:.2f}")
    print(f"Answer Relevance:  {score.answer_relevance:.2f}")
    print(f"Total Triad Score: {score.total_score:.2f}")

    assert score.groundedness >= 0.85, "Alert: Potential hallucination detected."

asyncio.run(evaluate_quality())
```

### B. Sentence-Level Hallucination Detector (`HallucinationDetector`)
Breaks synthesized answers into atomic claims and verifies grounding against source chunks without third-party LLM evaluation dependencies.

---

## 5. Production Readiness Checklist

Before approving any microservice powered by this framework for production deployment, verify:

- [ ] **Secret Hygiene:** No API keys in source files. Injected exclusively via environment variables or secret vaults.
- [ ] **Failover Candidates:** Secondary candidate registered in `FallbackLLMClient` (e.g., Gemini $\to$ OpenAI or local Ollama).
- [ ] **Circuit Breakers & Timeouts:** Explicit timeouts on all remote network calls ($\le$ 15s completions, $\le$ 3s embeddings).
- [ ] **PII & Injection Defenses:** `PromptGuardrail` and `PIISanitizer` active at the API gateway layer.
- [ ] **Storage Hardening:** SQLite directory mounted on persistent storage with restricted permissions (`chmod 600`).
- [ ] **Observability:** `/metrics` endpoint scraped by Prometheus and `traceparent` headers forwarded by reverse proxy (Nginx / Ingress).
- [ ] **FinOps Budget Limits:** Soft and hard alert thresholds configured on `TokenCostTracker`.
- [ ] **Continuous Regression Evals:** CI/CD test suite enforcing Groundedness $\ge 0.85$.
