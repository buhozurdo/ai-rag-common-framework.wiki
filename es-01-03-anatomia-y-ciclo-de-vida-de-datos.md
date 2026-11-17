# Anatomía y Ciclo de Vida de los Datos

En un sistema RAG corporativo, los datos atraviesan dos ciclos de vida bien diferenciados: **El Pipeline de Ingesta (Indexación Offline/Asíncrona)** y **El Pipeline de Consulta e Inferencia (Online/Tiempo Real)**.

Comprender la transformación física y matemática de los datos en cada etapa es esencial para optimizar la relevancia, la latencia y la memoria del sistema.

## 1. Ciclo de Vida de Ingesta e Indexación

El objetivo de la ingesta es convertir texto no estructurado en representaciones duales optimizadas para búsqueda: **índices léxicos invertidos (BM25)** e **índices geométricos vectoriales (Embeddings)**.

```mermaid
flowchart TD
    RawDoc["1. Documento Fuente (PDF, Markdown, HTML, Base de Datos)"] --> Clean["2. Normalización de Caracteres & Sanitización PII"]
    Clean --> Splitter["3. RecursiveTextSplitter (Ventanas contextuales con Overlap)"]
    Splitter --> Chunks["4. Colección de Chunks de Texto (Document Models)"]
    
    Chunks --> Fork{Bifurcación Dual}
    
    Fork --> TextIndex["5A. Indexador Léxico (SQLite FTS5 - Okapi BM25)"]
    Fork --> EmbedProvider["5B. Generador de Embeddings (Batch Async API / Local ONNX)"]
    
    EmbedProvider --> Vectors["6B. Matrices de Flotantes 32-bit (dim: 768 / 1536 / 3072)"]
    
    TextIndex & Vectors --> SQLite["7. SQLiteVectorStore (ACID Transaction Commit en disco)"]
```

### Detalle de las Estructuras de Datos:

1. **Documento Original (`Document`):**
   ```python
   Document(
       content="Las claves de API deben rotarse obligatoriamente cada 90 días.",
       metadata={"source": "politica_seguridad.md", "seccion": "4.1", "version": "2026.1"}
   )
   ```
2. **Chunking Recursivo (`RecursiveTextSplitter`):**
   - El divisor descompone el documento respetando límites semánticos naturales (`\n\n` $\to$ `\n` $\to$ `. ` $\to$ ` `).
   - El parámetro `chunk_overlap` garantiza que las oraciones que cruzan el límite del bloque no pierdan su contexto gramatical.
3. **Persistencia Dual en `SQLiteVectorStore`:**
   - **Tabla Relacional:** Almacena el `id`, el texto del chunk y los metadatos serializados en JSON.
   - **Tabla Virtual FTS5:** Almacena el texto tokenizado para búsqueda léxica BM25 de alta velocidad.
   - **Tabla de Vectores:** Almacena los embeddings como arrays binarios (`BLOB` de flotantes de precisión simple IEEE 754).

---

## 2. Ciclo de Vida de Consulta e Inferencia (Online)

Durante la consulta, el sistema prioriza la latencia y la precisión semántica, evitando procesar datos innecesarios:

```mermaid
sequenceDiagram
    autonumber
    actor User as Usuario / Cliente API
    participant Guard as PromptGuardrail & Sanitizer
    participant Cache as SemanticCache
    participant Retriever as HybridRetriever (FTS5 + Dense)
    participant Rerank as CrossEncoder Reranker
    participant PromptEng as Prompt Assembly
    participant LLM as Provider LLM
    
    User->>Guard: Envía Query de consulta
    Guard->>Guard: Valida inyecciones & enmascara PII
    Guard->>Cache: Consulta similitud de embedding del Query
    
    alt Cache Hit (Similitud >= umbral)
        Cache-->>User: Respuesta inmediata en memoria RAM (< 2ms)
    else Cache Miss
        Cache->>Retriever: Inicia búsqueda híbrida
        par Búsqueda Léxica
            Retriever->>Retriever: FTS5 BM25 Match (Términos exactos)
        and Búsqueda Densa
            Retriever->>Retriever: GEMV Dot Product / Coseno (Significado)
        end
        Retriever->>Retriever: Fusión Recíproca de Rangos (RRF)
        Retriever->>Rerank: Top-K candidatos (ej. 20 chunks)
        Rerank->>Rerank: Atención cruzada profunda Query-Doc
        Rerank->>PromptEng: Top-N seleccionados (ej. 3-4 chunks)
        PromptEng->>PromptEng: Ensambla System Prompt + Contexto + Query
        PromptEng->>LLM: Inferencia / Streaming SSE
        LLM-->>Cache: Almacena par (Query, Respuesta) con TTL
        LLM-->>User: Tokens en tiempo real
    end
```

---

## 3. Manejo de Concurrencia y Layout de Memoria

Un aspecto crítico de ingeniería es cómo `SQLiteVectorStore` e `InMemoryVectorStore` gestionan la memoria y la concurrencia:

### SQLite con WAL Mode (Write-Ahead Logging)
Por defecto, las bases de datos SQLite en modo rollback bloquean la base de datos durante escrituras. El framework configura automáticamente el modo **WAL**:
- **Lecturas Concurrentes Ilimitadas:** Múltiples hilos o corutinas pueden ejecutar búsquedas vectoriales y consultas FTS5 en paralelo sin bloquearse entre sí.
- **Escrituras No Bloqueantes de Lectores:** Los nuevos chunks se escriben en el log WAL sin interrumpir las consultas activas.

### Optimización Numérica GEMV con BLAS
En `InMemoryVectorStore` y durante búsquedas densas:
- Los vectores se alinean en matrices contiguas de memoria (usando NumPy BLAS si está disponible, o implementaciones puras en Python aceleradas por C).
- El cálculo de similitud coseno se ejecuta como una **multiplicación matriz-vector (GEMV)** vectorizada a nivel de registros SIMD de la CPU, procesando 100,000 vectores en menos de 12 milisegundos.
