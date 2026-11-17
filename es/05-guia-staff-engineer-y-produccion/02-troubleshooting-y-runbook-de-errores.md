# Troubleshooting y Runbook de Producción

Este runbook operativo proporciona directrices paso a paso para diagnosticar y resolver los incidentes más comunes en despliegues productivos de **AI RAG Common Framework**.



## 1. Árbol Rápido de Decisión y Triaje

```mermaid
flowchart TD
    Alerta["Incidente en Producción"] --> Categoria{"¿Qué síntoma presenta?"}
    
    Categoria -- "HTTP 429 / Timeouts" --> T1["1. Rate Limits & Concurrencia"]
    Categoria -- "HTTP 502 / Validation Failed" --> T2["2. StructuredOutputError"]
    Categoria -- "Database is locked" --> T3["3. Bloqueos SQLite WAL"]
    Categoria -- "SSRF Protection Error" --> T4["4. Validación de Seguridad SSRF"]
    Categoria -- "MCP Client no conecta" --> T5["5. Fallos de Transporte MCP"]
```



## 2. Guía Detallada de Incidentes y Soluciones

### Incidente 1: `AllProvidersFailedError` o `RateLimitError` (HTTP 429 / 502)

#### Síntoma:
Las peticiones fallan con `AllProvidersFailedError` o devuelven `HTTP 429 Too Many Requests`.

#### Causas Raíz:
1. Se agotó la cuota mensual de la API key del proveedor principal.
2. Picos de tráfico superaron las solicitudes por minuto (RPM) o tokens por minuto (TPM) permitidos.

#### Diagnóstico:
Ejecuta la herramienta de salud para verificar la respuesta del proveedor:
```bash
ai-rag doctor
```

#### Solución en Producción:
1. **Configura una cadena con `FallbackLLMClient`:** Asegúrate de tener al menos un proveedor de respaldo (ej. Gemini $\to$ OpenAI $\to$ Ollama local):
   ```python
   cliente = FallbackLLMClient(candidates=[
       LLMFactory.create("openai", model="gpt-4o-mini"),
       LLMFactory.create("gemini", model="gemini-2.5-flash"),
       LLMFactory.create("ollama", model="llama3.2:latest") # Seguro offline
   ])
   ```
2. **Habilita el Cache Semántico:** Reduce hasta un 60% las llamadas repetidas con `SemanticCache`.
3. **Inspecciona la cabecera `Retry-After`:** El framework incluye el tiempo sugerido de espera en la excepción `RateLimitError.retry_after`.



### Incidente 2: `StructuredOutputError` (HTTP 502)

#### Síntoma:
El cliente recibe `HTTP 502 Bad Gateway` con el mensaje `structured_output_validation_failed`.

#### Causas Raíz:
El modelo de lenguaje generó un texto que no pudo deserializarse en el esquema Pydantic esperado (ej. omitió campos obligatorios o envolvió el JSON en texto explicativo).

#### Solución en Producción:
1. **Ajusta la Temperatura a 0.0:** Modelos deterministas tienen menor propensión a romper esquemas JSON:
   ```python
   cliente.complete_structured(messages, response_model=MiModelo, temperature=0.0)
   ```
2. **Simplifica los tipos de Pydantic:** Evita tipos altamente anidados con `Union` ambiguos. Prefiere campos con descripciones explícitas (`Field(description="...")`).
3. **No expongas prompts en producción:** `create_app` omite automáticamente `raw_output` cuando `FRAMEWORK_ENV=production` para evitar la fuga de directivas internas.



### Incidente 3: `sqlite3.OperationalError: database is locked`

#### Síntoma:
Bajo alta concurrencia de escrituras, la base de datos lanza error de bloqueo en disco.

#### Causas Raíz:
SQLite por defecto permite lecturas concurrentes, pero las escrituras serializadas pueden agotar el tiempo de espera si una transacción tarda demasiado.

#### Solución en Producción:
1. **Verifica que el modo WAL (Write-Ahead Logging) esté activo:** `SQLiteVectorStore` lo activa automáticamente, pero puedes forzarlo:
   ```sql
   PRAGMA journal_mode=WAL;
   PRAGMA busy_timeout=5000;
   ```
2. **Aumenta el `busy_timeout`:** Configura el timeout a 5,000 milisegundos para que las escrituras esperen a que termine el escritor anterior en vez de abortar.
3. **Particiona por Tenant:** Si tienes cientos de escrituras concurrentes por segundo, usa bases de datos separadas por cliente (`data/tenants/{id}.db`).



### Incidente 4: Error de Protección SSRF (`validate_provider_base_url`)

#### Síntoma:
Al configurar un modelo self-hosted o un proxy, el sistema arroja:
`ValueError: SSRF protection: base_url targets restricted cloud metadata endpoint`

#### Causas Raíz:
El framework incluye una suite de protección estricta contra ataques **Server-Side Request Forgery (SSRF)** que bloquea automáticamente intentos de conexión hacia:
- `169.254.169.254` (Metadatos de AWS IMDS, Azure, GCP y OpenStack).
- `metadata.google.internal`.
- Direcciones IP link-local (`169.254.0.0/16`, `fe80::/10`).

#### Solución:
Si estás consumiendo un modelo local en Docker o Kubernetes, utiliza el nombre de host del servicio o localhost:
- [OK] Permitido: `http://localhost:11434`, `http://ollama-service.default.svc.cluster.local:11434`
- [FAIL] Prohibido: `http://169.254.169.254/latest/meta-data/`



### Incidente 5: Fallos de Conexión en Servidores MCP sobre `stdio`

#### Síntoma:
Claude Desktop o Cursor se quedan en estado *"Connecting..."* o no listan las herramientas del archivo Python.

#### Diagnóstico y Solución:
1. **Rutas Absolutas en Windows:** En `claude_desktop_config.json`, usa siempre barras inclinadas hacia adelante (`/`) o dobles barras invertidas (`\\`):
   ```json
   {
     "mcpServers": {
       "mi_herramienta": {
         "command": "C:/Python311/python.exe",
         "args": ["C:/proyectos/mi_servidor_mcp.py"]
       }
     }
   }
   ```
2. **Evita llamadas a `print()` en servidores `stdio`:** Cualquier instrucción `print()` en tu script ensucia el flujo binario de `stdout` rompiendo la serialización JSON-RPC de MCP. **Usa siempre `logging` en su lugar:**
   ```python
   import logging
   logger = logging.getLogger(__name__)
   logger.info("Esto se escribe en stderr sin corromper stdio.")
   ```
