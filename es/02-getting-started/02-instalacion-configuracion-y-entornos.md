# Instalación, Configuración y Gestión de Entornos

Este documento cubre los requisitos del sistema, las opciones de empaquetado modular y la configuración de variables de entorno para trabajar con **AI RAG Common Framework**.



## 1. Requisitos del Sistema

- **Python:** 3.11 o superior (Totalmente compatible y probado en Python 3.11, 3.12, 3.13 y 3.14).
- **Sistemas Operativos:** Linux (Ubuntu/Debian/RHEL), macOS (Apple Silicon y x86_64) y Windows 10/11 (PowerShell y WSL2).
- **Gestor de paquetes recomendado:** `pip`, `poetry`, `uv` o `conda`.



## 2. Paquetes Opcionales y Bundles de Instalación

El framework sigue un principio estricto de **cero bloatware**: la instalación base contiene únicamente las primitivas esenciales y la biblioteca estándar. Puedes instalar extensiones según las necesidades de tu proyecto:

```bash
# 1. Instalación Base (Núcleo LLM, ReActAgent básico, SQLite Vector Store, Guardrails)
pip install ai-rag-common-framework

# 2. Bundle API (FastAPI, Uvicorn, endpoints REST y streaming SSE)
pip install "ai-rag-common-framework[api]"

# 3. Bundle MCP (Servidores y Clientes Model Context Protocol 2.x sobre stdio y SSE)
pip install "ai-rag-common-framework[mcp]"

# 4. Bundle RAG Avanzado (NumPy BLAS vector acceleration y Cross-Encoders)
pip install "ai-rag-common-framework[rag]"

# 5. Instalación Completa (Incluye todos los extras)
pip install "ai-rag-common-framework[all]"

# 6. Modo Desarrollo (Pytest, Mypy, Ruff, Coverage)
pip install "ai-rag-common-framework[dev]"
```



## 3. Jerarquía y Precedencia de Configuración

La clase `Settings` (ubicada en `common_framework.core.config`) gestiona la configuración del sistema respetando el siguiente orden de precedencia:

```mermaid
flowchart TD
    EnvVar["1. Variables de Entorno del Sistema<br/><code>export OPENAI_API_KEY='...'</code><br/><i>(Mayor Prioridad - Sobrescribe todo)</i>"]
    DotEnv["2. Archivo .env en la raíz del proyecto<br/><code>OPENAI_API_KEY='...'</code><br/><i>(Prioridad Media)</i>"]
    Defaults["3. Valores por defecto en código (Fallback)<br/><code>DEFAULT_LLM_PROVIDER='gemini'</code><br/><i>(Menor Prioridad)</i>"]

    EnvVar -->|Si no está definida| DotEnv
    DotEnv -->|Si no está definida| Defaults
```



## 4. Archivo de Configuración Modelo (`.env`)

Crea un archivo llamado `.env` en la raíz de tu proyecto. A continuación se detallan todas las variables reconocidas:

```env
# ==============================================================================
# ENTORNO Y LOGGING
# ==============================================================================
FRAMEWORK_ENV=development             # development | staging | production
LOG_LEVEL=INFO                        # DEBUG | INFO | WARNING | ERROR

# ==============================================================================
# PROVEEDOR LLM POR DEFECTO
# ==============================================================================
DEFAULT_LLM_PROVIDER=gemini           # gemini | openai | anthropic | ollama | deepseek | groq
DEFAULT_LLM_MODEL=gemini-2.5-flash    # Modelo utilizado si no se especifica uno

# ==============================================================================
# CLAVES DE API (Configura solo las que vayas a utilizar)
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
# MODELOS LOCALES Y SELF-HOSTED (Ollama / vLLM / LocalAI)
# ==============================================================================
OLLAMA_BASE_URL=http://localhost:11434
VLLM_BASE_URL=http://localhost:8000/v1

# ==============================================================================
# TOLERANCIA Y RESILIENCIA DE RED
# ==============================================================================
LLM_TIMEOUT_SECONDS=30.0              # Timeout máximo para respuestas completas
LLM_MAX_RETRIES=3                     # Intentos antes de pasar al candidato fallback
EMBEDDING_TIMEOUT_SECONDS=10.0        # Timeout para llamadas de vectorización

# ==============================================================================
# PERSISTENCIA Y DIRECTORIOS
# ==============================================================================
DEFAULT_SQLITE_DB_PATH=data/vectorstore.db
CACHE_STORAGE_PATH=data/semantic_cache.db
```



## 5. Validación en Código de la Configuración

Puedes acceder programáticamente a la configuración tipada en cualquier punto de tu aplicación:

```python
from common_framework import get_settings

settings = get_settings()

print(f"Entorno activo: {settings.framework_env}")
print(f"Proveedor por defecto: {settings.default_llm_provider}")
print(f"Modelo configurado: {settings.default_llm_model}")

# Verificamos si Gemini está configurado
if settings.gemini_api_key:
    print("[OK] Gemini API Key lista para usar.")
```



## 6. Verificación Automatizada con la CLI

Tras configurar tu archivo `.env`, ejecuta la herramienta de diagnóstico para comprobar que todo esté en orden:

```bash
ai-rag doctor
```

Si alguna clave está ausente o hay problemas de permisos en disco, el comando te indicará exactamente qué variable corregir.
