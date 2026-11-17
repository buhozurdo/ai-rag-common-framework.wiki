# Installation, Configuration, and Environment Management

This document covers system requirements, modular installation bundles, and environment variable configuration for **AI RAG Common Framework**.

---

## 1. System Requirements

- **Python:** 3.11 or higher (Tested and supported across Python 3.11, 3.12, 3.13, and 3.14).
- **Operating Systems:** Linux (Ubuntu/Debian/RHEL), macOS (Apple Silicon and x86_64), and Windows 10/11 (PowerShell and WSL2).
- **Package Managers:** `pip`, `poetry`, `uv`, or `conda`.

---

## 2. Optional Feature Bundles

The framework adheres to a strict **zero-bloat philosophy**: the base package contains only core primitives and Python standard library utilities. Install optional extensions as needed:

```bash
# 1. Base Installation (Core LLM, basic ReActAgent, SQLiteVectorStore, Guardrails)
pip install ai-rag-common-framework

# 2. API Bundle (FastAPI, Uvicorn, REST endpoints, and SSE streaming)
pip install "ai-rag-common-framework[api]"

# 3. MCP Bundle (Model Context Protocol 2.x server and client SDKs over stdio and SSE)
pip install "ai-rag-common-framework[mcp]"

# 4. RAG Advanced Bundle (NumPy BLAS vector acceleration and Cross-Encoders)
pip install "ai-rag-common-framework[rag]"

# 5. Full Installation (Includes all optional feature bundles)
pip install "ai-rag-common-framework[all]"

# 6. Development Mode (Pytest, Mypy, Ruff, Coverage)
pip install "ai-rag-common-framework[dev]"
```

---

## 3. Configuration Precedence

The `Settings` class (in `common_framework.core.config`) resolves configuration in the following strict order of precedence:

```mermaid
flowchart TD
    EnvVar["1. System Environment Variables<br/><code>export OPENAI_API_KEY='...'</code><br/><i>(Highest Precedence - Overrides all)</i>"]
    DotEnv["2. .env File in Project Root<br/><code>OPENAI_API_KEY='...'</code><br/><i>(Medium Precedence)</i>"]
    Defaults["3. Default Values in Code (Fallback)<br/><code>DEFAULT_LLM_PROVIDER='gemini'</code><br/><i>(Lowest Precedence)</i>"]

    EnvVar -->|If not set| DotEnv
    DotEnv -->|If not set| Defaults
```

---

## 4. Environment Template (`.env`)

Create a `.env` file in the root of your project:

```env
# ==============================================================================
# ENVIRONMENT & LOGGING
# ==============================================================================
FRAMEWORK_ENV=development             # development | staging | production
LOG_LEVEL=INFO                        # DEBUG | INFO | WARNING | ERROR

# ==============================================================================
# DEFAULT LLM PROVIDER & MODEL
# ==============================================================================
DEFAULT_LLM_PROVIDER=gemini           # gemini | openai | anthropic | ollama | deepseek | groq
DEFAULT_LLM_MODEL=gemini-2.5-flash    # Default model if none is specified

# ==============================================================================
# API KEYS (Configure only what you plan to use)
# ==============================================================================
# Google Gemini (Google AI Studio)
GEMINI_API_KEY=AIzaSy...

# OpenAI
OPENAI_API_KEY=sk-proj-...

# Anthropic Claude
ANTHROPIC_API_KEY=sk-ant-...

# DeepSeek
DEEPSEEK_API_KEY=sk-...

# Groq Cloud
GROQ_API_KEY=gsk_...

# ==============================================================================
# LOCAL / SELF-HOSTED MODELS (Ollama / vLLM / LocalAI)
# ==============================================================================
OLLAMA_BASE_URL=http://localhost:11434
VLLM_BASE_URL=http://localhost:8000/v1

# ==============================================================================
# NETWORK TIMEOUTS & RESILIENCE
# ==============================================================================
LLM_TIMEOUT_SECONDS=30.0              # Maximum timeout for model completions
LLM_MAX_RETRIES=3                     # Retries before switching to fallback candidate
EMBEDDING_TIMEOUT_SECONDS=10.0        # Timeout for vector embedding calls

# ==============================================================================
# PERSISTENCE & STORAGE
# ==============================================================================
DEFAULT_SQLITE_DB_PATH=data/vectorstore.db
CACHE_STORAGE_PATH=data/semantic_cache.db
```

---

## 5. Validating Configuration in Code

Access typed configuration programmatically anywhere in your application:

```python
from common_framework import get_settings

settings = get_settings()

print(f"Active Environment: {settings.framework_env}")
print(f"Default Provider:   {settings.default_llm_provider}")
print(f"Configured Model:   {settings.default_llm_model}")

if settings.gemini_api_key:
    print("[OK] Gemini API Key is ready.")
```

---

## 6. Automated Diagnostic Check

Verify your configuration using the CLI diagnostic tool:

```bash
ai-rag doctor
```
