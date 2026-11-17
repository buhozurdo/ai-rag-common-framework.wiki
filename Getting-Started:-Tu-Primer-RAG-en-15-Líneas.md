Bienvenido a la guía rápida de inicio de **AI RAG Common Framework**. En esta guía aprenderás los conceptos esenciales y construirás tu primer sistema de **RAG (Retrieval-Augmented Generation)** en minutos con código limpio y sin dependencias superfluas.

> Si necesitas una guía detallada sobre opciones de instalación y variables de entorno, consulta [Instalación y Configuración](02-instalacion-configuracion-y-entornos.md).
> Si deseas profundizar en la terminología y modelos mentales, consulta [Conceptos Clave y Glosario](04-conceptos-clave-glosario-y-modelos-mentales.md).

## 1. Conceptos Fundamentales Sin Misterio

Antes de escribir código, aclaremos los términos que escucharás a diario:

```
                  ┌─────────────────────────────────────────────────────────┐
                  │                ¿Cómo funciona un RAG?                   │
                  └────────────────────────────┬────────────────────────────┘
                                               │
      1. DOCUMENTOS               2. VECTORIZACIÓN (EMBEDDINGS)        3. CONSULTA & GENERACIÓN
  ┌───────────────────┐               ┌───────────────────┐             ┌─────────────────────┐
  │ PDF, Docs, Textos │ ──Dividir──>  │ Text Chunks       │             │ Pregunta del Usuario│
  │ de tu empresa     │   (Chunks)    │ [Vector: 0.1, ..] │             └──────────┬──────────┘
  └───────────────────┘               └─────────┬─────────┘                        │
                                                ▼                                  ▼
                                      ┌───────────────────┐             ┌─────────────────────┐
                                      │ Vector Store      │ <──Busca──> │ Chunks Relevantes   │
                                      │ (SQLite / Memory) │  Similares  └──────────┬──────────┘
                                      └───────────────────┘                        │
                                                                                   ▼
                                                                        ┌─────────────────────┐
                                                                        │ LLM (Responde con   │
                                                                        │ la verdad del doc)  │
                                                                        └─────────────────────┘
```

1. **Token:** La unidad mínima de texto que procesa un modelo (aproximadamente 4 caracteres o 0.75 palabras en inglés/español).
2. **Context Window (Ventana de Contexto):** La cantidad máxima de tokens que el LLM puede "leer" en una sola petición.
3. **Embedding:** Un vector numérico (lista de decimales, ej. `[0.12, -0.98, 0.45, ...]`) que representa el *significado semántico* de un texto en un espacio multidimensional. Textos con significados similares tienen vectores cercanos entre sí.
4. **Vector Store:** Base de datos optimizada para almacenar vectores y realizar búsquedas por proximidad geométrica (como similitud coseno).
5. **Chunk:** Un fragmento de texto extraído de un documento largo. Los LLMs no deben recibir un libro entero de golpe; se divide en pedazos manejables (ej. 500 caracteres con solapamiento).

## 2. Preparación del Entorno

Configura un entorno virtual con Python 3.11+ e instala el framework:

```bash
# Crear entorno virtual
python -m venv .venv

# Activar en Windows PowerShell:
.venv\Scripts\Activate.ps1
# O en Linux/macOS:
# source .venv/bin/activate

# Instalar el framework con soporte RAG
pip install "ai-rag-common-framework[rag]"
```

Crea un archivo `.env` en la raíz de tu proyecto:

```env
FRAMEWORK_ENV=development
LOG_LEVEL=INFO
DEFAULT_LLM_PROVIDER=gemini
GEMINI_API_KEY=tu_api_key_de_google_ai_studio
# Si prefieres OpenAI:
# DEFAULT_LLM_PROVIDER=openai
# OPENAI_API_KEY=tu_api_key_de_openai
```

## 3. Tu Primer Pipeline RAG en 15 Líneas

Crea un archivo `mi_primer_rag.py`:

```python
import asyncio
from common_framework import (
    RAGEngine,
    Document,
    SQLiteVectorStore,
    LLMFactory,
    EmbeddingFactory,
)

async def main():
    # 1. Instanciamos el cliente LLM y el proveedor de embeddings
    llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
    embeddings = EmbeddingFactory.create("gemini")

    # 2. Inicializamos la base de datos vectorial local (sin instalar bases de datos externas)
    store = SQLiteVectorStore(db_path="knowledge.db", embedding_provider=embeddings)
    await store.initialize()

    # 3. Creamos el motor RAG
    rag = RAGEngine(vector_store=store, llm_client=llm)

    # 4. Ingestamos documentos de conocimiento
    documentos = [
        Document(
            content="La política de vacaciones permite 20 días hábiles remunerados por año.",
            metadata={"departamento": "RRHH", "documento": "politicas_2026.pdf"}
        ),
        Document(
            content="El presupuesto máximo de compra de hardware sin aprobación de Staff es $1,500 USD.",
            metadata={"departamento": "Finanzas", "documento": "compras.pdf"}
        ),
    ]
    await rag.ingest_documents(documentos)

    # 5. Consultamos al motor RAG
    pregunta = "¿Cuántos días de vacaciones tengo y cuál es el límite para comprar una laptop?"
    respuesta = await rag.query(pregunta)

    print("--- RESPUESTA GENERADA ---")
    print(respuesta.answer)
    print("\n--- FUENTES UTILIZADAS ---")
    for doc in respuesta.sources:
        print(f"- {doc.metadata['documento']}: {doc.content}")

if __name__ == "__main__":
    asyncio.run(main())
```

> [!TIP]
> Observa que `SQLiteVectorStore` crea un único archivo `knowledge.db` en tu disco local con soporte ACID y búsqueda FTS5. No necesitas levantar contenedores Docker con Pinecone, Milvus ni Chroma para empezar a programar.


## 4. Uso de la CLI del Framework (`ai-rag`)

El framework incluye una herramienta de línea de comandos lista para usar:

### A. Diagnóstico de Salud del Sistema: `ai-rag doctor`
Comprueba que tu entorno esté correctamente configurado, que las API keys existan y que tus dependencias estén al día:

```bash
ai-rag doctor
```

Salida típica:
```text
🔍 Checking environment:
  [PASS] Python version: 3.11.9
  [PASS] Configuration loaded (.env)
  [PASS] Provider 'gemini': API key configured
  [INFO] Vector store engine: SQLite FTS5 extension ready
Everything looks healthy! Ready to build.
```

### B. Playground Interactivo en Terminal: `ai-rag repl`
Experimenta de forma interactiva con modelos, embeddings y RAG en tu terminal:

```bash
ai-rag repl
```

Dentro del REPL interactivo puedes ejecutar comandos como:
- `/provider gemini`
- `/ingest ./mis_documentos/`
- `/query ¿Cuál es la política de seguridad?`
- `/cost` (Muestra cuántos dólares llevas consumidos en la sesión)

### C. Generación de Proyectos Nuevos: `ai-rag init`
Genera una estructura de microservicio lista para producción:

```bash
ai-rag init mi-microservicio-rag
```


## 5. Anti-Patrones Comunes de Desarrolladores Junior

Evita estos errores habituales para escribir código sólido desde el día 1:

| Anti-Patrón | Por qué es dañino | La Buena Práctica en este Framework |
| :--- | :--- | :--- |
| **Chunks de tamaño excesivo (> 4000 caracteres)** | Diluye la precisión semántica del embedding y gasta tokens innecesarios. | Usa `RecursiveTextSplitter(chunk_size=600, chunk_overlap=100)`. |
| **Ignorar los Metadatos** | Dificulta saber de dónde vino la información e impide filtrar por usuario o tenant. | Adjunta siempre un diccionario `metadata={"autor": "...", "tenant_id": "..."}` a cada `Document`. |
| **Hardcodear API Keys en el código** | Riesgo de seguridad crítico si se sube a GitHub. | Usa variables de entorno gestionadas vía `Settings` o `.env`. |
| **Bloquear el Event Loop de Asyncio** | Usar `time.sleep()` o librerías síncronas bloquea a todos los demás usuarios del servidor. | Usa `asyncio.sleep()` y llamadas asíncronas nativas `await ...`. |
