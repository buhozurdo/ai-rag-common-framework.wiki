# Guía de la CLI: Diagnósticos, REPL y Scaffolding

El framework incluye una suite completa de utilidades de línea de comandos agrupadas bajo el comando unificado `ai-rag` (y el ejecutable auxiliar `rag-mcp`).

Esta herramienta permite validar el entorno de desarrollo, experimentar interactivamente en la terminal y generar proyectos completos sin escribir boilerplate manual.



## 1. El Comando `ai-rag doctor`: Diagnóstico del Entorno

Antes de escribir código o depurar una excepción críptica de red, ejecuta:

```bash
ai-rag doctor
```

### ¿Qué verifica `doctor` internamente?
1. **Versión de Python:** Confirma que el runtime sea $\ge 3.11$.
2. **Extensión SQLite FTS5:** Valida que el motor `sqlite3` de tu sistema incluya soporte para Full-Text Search (necesario para el índice BM25 híbrido).
3. **Carga del archivo `.env`:** Confirma que las variables no contengan espacios invisibles ni caracteres corruptos.
4. **Verificación de API Keys:** Comprueba la presencia de credenciales para Gemini, OpenAI, Anthropic, etc.
5. **Permisos de Escritura:** Comprueba que el usuario actual tenga permisos para crear archivos de persistencia `.db` en el directorio de trabajo.
6. **Conectividad con Modelos Locales:** Si `OLLAMA_BASE_URL` está configurado, valida si el daemon de Ollama está escuchando en el puerto local.

```text
Checking AI RAG Common Framework Environment:
  [PASS] Python Version: 3.11.9 (64-bit)
  [PASS] SQLite FTS5 Full-Text Engine: Available
  [PASS] Settings File: .env loaded successfully
  [PASS] Provider 'gemini': API key configured (gemini-2.5-flash)
  [INFO] Provider 'openai': Not configured (optional)
  [PASS] Storage permissions: Write access OK (./data)
============================================================
Status: HEALTHY - Environment is ready for production.
```



## 2. El Comando `ai-rag repl`: Playground Interactivo en Terminal

El REPL (Read-Eval-Print Loop) es una consola interactiva en tiempo real donde puedes interactuar con tus modelos, probar prompts, ingestar documentos al vuelo y medir costos sin escribir un script de prueba.

Inicia el playground con:

```bash
ai-rag repl
```

### Comandos Disponibles dentro del REPL:

| Comando | Acción |
| : | : |
| `/help` | Muestra la lista de comandos disponibles. |
| `/provider <nombre>` | Cambia el proveedor activo en caliente (`gemini`, `openai`, `anthropic`, `ollama`). |
| `/model <nombre>` | Cambia el modelo activo (ej. `/model gpt-4o-mini`). |
| `/ingest <ruta>` | Ingesta un archivo de texto o markdown en el vector store temporal. |
| `/query <pregunta>` | Ejecuta una consulta RAG contra los documentos ingestados. |
| `/cost` | Muestra el reporte acumulado de tokens consumidos y gasto en USD durante la sesión. |
| `/clear` | Limpia la pantalla y el historial conversacional. |
| `/exit` o `/quit` | Cierra la sesión interactiva. |

### Ejemplo de Sesión en el REPL:

```text
ai-rag repl (v0.19.10) - Type /help for options or /exit to quit.
Active Provider: gemini (gemini-2.5-flash)

> /ingest ./docs/manual_arquitectura.md
Ingesting 'manual_arquitectura.md'... (12 chunks indexed in SQLiteVectorStore)

> /query ¿Cuál es la política de timeouts en el cliente HTTP?
Buscando en índice híbrido (BM25 + Dense)...
[Respuesta RAG]:
De acuerdo con el manual de arquitectura (sección 3.2), la política de timeouts
establece un límite estricto de 30.0 segundos para inferencia completa y 10.0 segundos
para embeddings, tras lo cual se conmuta al siguiente proveedor del pool.

> /cost
Sesión actual:
- Tokens de entrada: 452
- Tokens de salida: 78
- Costo estimado: $0.000057 USD
```



## 3. El Comando `ai-rag init`: Scaffolding de Microservicios

Para iniciar un nuevo proyecto corporativo sin tener que copiar y pegar archivos de configuración, el comando `init` genera una estructura estandarizada lista para producción:

```bash
ai-rag init mi-servicio-ai
```

### Estructura de Proyecto Generada:

```text
mi-servicio-ai/
├── app/
│   ├── __init__.py
│   ├── main.py              # Aplicación FastAPI preconfigurada con endpoints /query y /health
│   ├── config.py            # Esquema de Settings
│   └── services/
│       └── rag.py           # Servicio RAGEngine con SQLiteVectorStore
├── tests/
│   ├── conftest.py
│   └── test_rag.py          # Pruebas unitarias asíncronas con pytest
├── .env.example             # Plantilla de variables de entorno
├── .gitignore               # Configurado con exclusiones seguras
├── Dockerfile               # Contenedor ultra-liviano (< 100MB)
├── pyproject.toml           # Dependencias gestionadas limpiamente
└── README.md                # Documentación de arranque del microservicio
```

Para levantar el nuevo microservicio inmediatamente:

```bash
cd mi-servicio-ai
pip install -e .
uvicorn app.main:app --reload
```



## 4. El Comando `rag-mcp`: Servidor MCP por CLI

Si deseas exponer tu base de conocimiento local a herramientas como **Claude Desktop**, **Cursor** u otros agentes sin escribir código de servidor, utiliza `rag-mcp`:

```bash
# Iniciar servidor MCP sobre stdio exponiendo los manuales locales
rag-mcp --db-path ./knowledge.db --transport stdio
```
