# Production Troubleshooting and Incident Runbook

This operational runbook provides step-by-step triage guidance for diagnosing and resolving production incidents when running **AI RAG Common Framework**.

---

## 1. Incident Triage Decision Tree

```mermaid
flowchart TD
    Alert["Production Incident Alert"] --> Category{"What is the primary symptom?"}
    
    Category -- "HTTP 429 / Timeouts" --> T1["1. Rate Limits & Concurrency"]
    Category -- "HTTP 502 / Validation Failed" --> T2["2. StructuredOutputError"]
    Category -- "Database is locked" --> T3["3. SQLite Concurrency & WAL"]
    Category -- "SSRF Protection Error" --> T4["4. SSRF Security Policy Block"]
    Category -- "MCP Client connection hangs" --> T5["5. MCP Transport Failures"]
```

---

## 2. Detailed Incident Scenarios & Remediation

### Incident 1: `AllProvidersFailedError` or `RateLimitError` (HTTP 429 / 502)

#### Symptoms:
Requests fail with `AllProvidersFailedError` or return `HTTP 429 Too Many Requests`.

#### Root Causes:
1. Primary vendor API key exhausted monthly tier budget.
2. Sudden traffic spikes exceeded vendor Requests Per Minute (RPM) or Tokens Per Minute (TPM).

#### Diagnostic:
Run the diagnostic tool to check vendor reachability:
```bash
ai-rag doctor
```

#### Production Fixes:
1. **Configure a Failover Pool with `FallbackLLMClient`:** Register at least one backup candidate (e.g., Gemini $\to$ OpenAI $\to$ Local Ollama):
   ```python
   client = FallbackLLMClient(candidates=[
       LLMFactory.create("openai", model="gpt-4o-mini"),
       LLMFactory.create("gemini", model="gemini-2.5-flash"),
       LLMFactory.create("ollama", model="llama3.2:latest") # Local offline guarantee
   ])
   ```
2. **Enable Semantic Caching:** Shield upstream providers from repeat queries using `SemanticCache`.
3. **Inspect the `Retry-After` Header:** The framework automatically surfaces the vendor's backoff duration in `RateLimitError.retry_after`.

---

### Incident 2: `StructuredOutputError` (HTTP 502)

#### Symptoms:
Client receives `HTTP 502 Bad Gateway` with error payload `structured_output_validation_failed`.

#### Root Causes:
The LLM produced output that failed validation against the expected Pydantic schema (e.g., omitted required fields or wrapped JSON in unexpected conversational prose).

#### Production Fixes:
1. **Set Temperature to 0.0:** Deterministic sampling minimizes schema drift:
   ```python
   client.complete_structured(messages, response_model=MyModel, temperature=0.0)
   ```
2. **Simplify Nested Types:** Avoid deeply nested `Union` types. Prefer explicit fields with clear `Field(description="...")` annotations.
3. **Protect Sensitive System Prompts:** `create_app` automatically strips `raw_output` when `FRAMEWORK_ENV=production` to prevent prompt leakage.

---

### Incident 3: `sqlite3.OperationalError: database is locked`

#### Symptoms:
Under high write throughput, database writes raise lock contention exceptions.

#### Root Causes:
SQLite allows concurrent reads, but writes are serialized. Heavy concurrent write transactions can exhaust the busy timeout.

#### Production Fixes:
1. **Verify WAL Mode (Write-Ahead Logging):** `SQLiteVectorStore` configures this automatically, but confirm:
   ```sql
   PRAGMA journal_mode=WAL;
   PRAGMA busy_timeout=5000;
   ```
2. **Increase `busy_timeout`:** Increase wait tolerance to 5,000 milliseconds to queue writes rather than aborting.
3. **Partition by Tenant:** For thousands of concurrent writes per second, split datasets into dedicated tenant databases (`data/tenants/{id}.db`).

---

### Incident 4: SSRF Security Rejection (`validate_provider_base_url`)

#### Symptoms:
Configuring a local proxy or custom self-hosted endpoint raises:
`ValueError: SSRF protection: base_url targets restricted cloud metadata endpoint`

#### Root Causes:
The framework implements strict Server-Side Request Forgery defenses blocking:
- `169.254.169.254` (AWS IMDS, Azure, GCP, OpenStack metadata).
- `metadata.google.internal`.
- Link-local IP ranges (`169.254.0.0/16`, `fe80::/10`).

#### Production Fixes:
When pointing to local containers in Docker or Kubernetes, use standard hostnames or localhost:
- [OK] Allowed: `http://localhost:11434`, `http://ollama-service.default.svc.cluster.local:11434`
- [FAIL] Blocked: `http://169.254.169.254/latest/meta-data/`

---

### Incident 5: MCP Server Connection Hangs over `stdio`

#### Symptoms:
Claude Desktop or Cursor IDE remains stuck on *"Connecting..."* or fails to discover registered tools.

#### Diagnostic & Fixes:
1. **Windows Path Separators:** In `claude_desktop_config.json`, always use forward slashes (`/`) or escaped backslashes (`\\\\`):
   ```json
   {
     "mcpServers": {
       "my_tool": {
         "command": "C:/Python311/python.exe",
         "args": ["C:/projects/my_mcp_server.py"]
       }
     }
   }
   ```
2. **Do Not Call `print()` in `stdio` Scripts:** Any raw `print()` output corrupts the JSON-RPC binary stream over standard I/O. **Always use standard Python `logging` instead:**
   ```python
   import logging
   logger = logging.getLogger(__name__)
   logger.info("This writes to stderr without corrupting stdout JSON-RPC.")
   ```
