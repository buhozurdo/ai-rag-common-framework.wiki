# RAG Avanzado: Búsqueda Híbrida, RRF y Reranking Bi-Etapa

Una búsqueda vectorial pura por similitud coseno falla con frecuencia en producción ante:
- Nombres de modelos específicos (`RTX-4090`, `CVE-2024-38077`).
- Términos alfanuméricos, SKUs o identificadores de base de datos.
- Palabras clave exactas que no tienen fuerte representación semántica en el espacio vectorial.

**AI RAG Common Framework** resuelve este problema mediante una arquitectura de recuperación en dos etapas: **Búsqueda Híbrida con Fusión RRF + Re-ordenamiento por Cross-Encoder**.



## 1. El Pipeline de Recuperación Avanzada

```mermaid
flowchart TD
    classDef inputStyle fill:#f8fafc,stroke:#475569,stroke-width:1.5px,color:#0f172a,rx:8px,ry:8px;
    classDef stratStyle fill:#eff6ff,stroke:#2563eb,stroke-width:1.5px,color:#1e3a8a,rx:8px,ry:8px;
    classDef searchStyle fill:#ecfdf5,stroke:#059669,stroke-width:1.5px,color:#064e3b,rx:8px,ry:8px;
    classDef fusionStyle fill:#fdf4ff,stroke:#a855f7,stroke-width:2px,color:#581c87,rx:8px,ry:8px;
    classDef rerankStyle fill:#fff1f2,stroke:#e11d48,stroke-width:2px,color:#881337,rx:8px,ry:8px;
    classDef synthStyle fill:#f0fdf4,stroke:#16a34a,stroke-width:2.5px,color:#14532d,rx:8px,ry:8px;

    UserQuery["🔍 <b>Consulta del Usuario</b>"]:::inputStyle --> Strategies{"🧭 ¿Estrategia de Retrieval?"}:::stratStyle
    
    Strategies -->|"Expansión Multi-Query"| MQ["🔀 <b>Multi-Query</b><br/><small>Variantes paralelas generadas por LLM</small>"]:::stratStyle
    Strategies -->|"Documento Hipotético"| HyDE["📄 <b>HyDE</b><br/><small>Embedding de respuesta hipotética</small>"]:::stratStyle
    Strategies -->|"Búsqueda Directa"| QueryDirect["🎯 <b>Consulta Estándar</b><br/><small>Paso directo de la consulta original</small>"]:::stratStyle

    MQ & HyDE & QueryDirect ==> RetrievalBus["⚡ <b>Bus de Recuperación Híbrida</b>"]:::stratStyle

    subgraph HybridSearch ["  Primera Etapa: Búsqueda Híbrida Paralela  "]
        RetrievalBus --> SparseBM25["📚 <b>Okapi BM25 / FTS5</b><br/><small>Términos exactos, acrónimos e identificadores</small>"]:::searchStyle
        RetrievalBus --> DenseVector["📐 <b>Búsqueda Vectorial Densa</b><br/><small>Similitud coseno con aceleración BLAS GEMV</small>"]:::searchStyle
    end

    SparseBM25 --> RRF["⚖️ <b>Fusión Recíproca de Rangos (RRF)</b><br/><small>Normalización y combinación de scores</small>"]:::fusionStyle
    DenseVector --> RRF

    RRF ==>|"Pool de Candidatos Preservado (≥ 20 Docs)"| Reranker["🎯 <b>Segunda Etapa: Cross-Encoder Reranker</b><br/><small>Scoring con atención cruzada completa (query ↔ pasaje)</small>"]:::rerankStyle
    
    Reranker ==>|"Top-K Pasajes Finales (ej. 4 Docs)"| FinalContext["📋 <b>Ensamblador de Contexto</b><br/><small>Deduplicado y formateado en XML</small>"]:::synthStyle
    FinalContext ==> LLM["🧠 <b>Síntesis LLM</b><br/><small>Generación final fundamentada</small>"]:::synthStyle

    style HybridSearch fill:#f0fdf4,stroke:#86efac,stroke-width:1.5px,stroke-dasharray: 4 4;
```



## 2. Ingesta y Chunking Inteligente con `RecursiveTextSplitter`

El divisor recursivo analiza el texto respetando los límites naturales del lenguaje: párrafos (`\n\n`), saltos de línea (`\n`), oraciones (`. `) y palabras (` `):

```python
from common_framework import RecursiveTextSplitter

splitter = RecursiveTextSplitter(
    chunk_size=500,     # Caracteres por chunk
    chunk_overlap=80,   # Solapamiento para mantener el contexto entre límites
    separators=["\n\n", "\n", ". ", " ", ""]
)

texto = """
La arquitectura hexagonal organiza el código en torno al dominio de la aplicación.
Los puertos definen las interfaces requeridas por la lógica de negocio.
Los adaptadores implementan la infraestructura técnica para hablar con bases de datos o APIs.
"""

chunks = splitter.split_text(texto)
print(f"Total de chunks creados: {len(chunks)}")
```



## 3. `SQLiteVectorStore`: La Base de Datos Vectorial Embebida Definitiva

¿Por qué desplegar un clúster de Pinecone o Milvus si el 90% de los proyectos corporativos tienen menos de 500,000 documentos?

`SQLiteVectorStore` ofrece:
- **Cero dependencias externas:** Utiliza la librería estándar `sqlite3` de Python.
- **Transacciones ACID:** Garantía total de integridad de datos.
- **FTS5 Integrado:** Motor de búsqueda de texto completo con ranking Okapi BM25.
- **Aceleración Vectorial BLAS:** Multiplicación de matrices altamente optimizada en memoria.

```python
from common_framework import SQLiteVectorStore, EmbeddingFactory

embeddings = EmbeddingFactory.create("gemini")
store = SQLiteVectorStore(
    db_path="vector_database.db",
    embedding_provider=embeddings
)
```



## 4. Fusión Recíproca de Rangos (Reciprocal Rank Fusion - RRF)

En lugar de intentar normalizar y sumar puntuaciones incomparables (la puntuación BM25 es abierta $\in [0, \infty)$, mientras que la similitud coseno está acotada $\in [-1, 1]$), el framework utiliza la **fórmula matemática RRF**:

$$RRF\_Score(d \in D) = \sum_{m \in M} \frac{1}{k + r_m(d)}$$

Donde:
- $M$ son los métodos de búsqueda (BM25 y Dense).
- $r_m(d)$ es la posición en el ranking que obtuvo el documento $d$ en el método $m$.
- $k$ es una constante de suavizado (por defecto $k=60$) para evitar que los primeros puestos dominen desproporcionadamente.



## 5. Estrategias de Recuperación Algorítmica

### A. `MultiQueryStrategy` (Expansión de Consultas)
Los usuarios suelen formular preguntas ambiguas o cortas. `MultiQueryStrategy` utiliza un LLM para generar 3 a 5 reformulaciones con diferentes perspectivas y ejecuta todas en paralelo:

```python
from common_framework import MultiQueryStrategy, LLMFactory

llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
estrategia_mq = MultiQueryStrategy(llm_client=llm, num_queries=3)
```

### B. `HyDEStrategy` (Hypothetical Document Embeddings)
Para preguntas donde la consulta tiene muy pocas palabras para generar un vector semántico rico (ej. *"¿Error 504 en Nginx?"*):
1. El LLM genera una respuesta hipotética detallada (*aunque contenga pequeñas alucinaciones*).
2. Se genera el embedding de esa respuesta hipotética.
3. Se busca en la base vectorial con el embedding del documento ideal.

```python
from common_framework import HyDEStrategy, LLMFactory

estrategia_hyde = HyDEStrategy(llm_client=llm)
```



## 6. Reranking Bi-Etapa con `LocalCrossEncoderReranker`

Los embeddings bi-encoder calculan vectores independientes para la consulta y el documento. El **Cross-Encoder**, en cambio, pasa la consulta y el documento juntos a través de todas las capas de atención del modelo, calculando la relevancia contextual exacta.

```python
import asyncio
from common_framework import (
    RAGEngine,
    SQLiteVectorStore,
    EmbeddingFactory,
    LLMFactory,
    LocalCrossEncoderReranker,
    MultiQueryStrategy,
    Document,
)

async def pipeline_rag_alta_precision():
    llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
    embedder = EmbeddingFactory.create("gemini")
    
    # 1. Base vectorial SQLite
    store = SQLiteVectorStore(db_path="enterprise_docs.db", embedding_provider=embedder)
    await store.initialize()

    # 2. Reranker local
    reranker = LocalCrossEncoderReranker(model_name="cross-encoder/ms-marco-MiniLM-L-6-v2")

    # 3. Motor RAG configurado con Hybrid Search + MultiQuery + Reranker
    rag = RAGEngine(
        vector_store=store,
        llm_client=llm,
        retrieval_strategy=MultiQueryStrategy(llm_client=llm, num_queries=3),
        reranker=reranker,
        hybrid_search=True,  # Activa BM25 + Dense + RRF
        top_k=20,            # Recupera 20 candidatos en Stage 1
        rerank_top_k=4       # Pasa solo los 4 mejores al LLM en Stage 2
    )

    respuesta = await rag.query("¿Cómo configuro el failover automático en la pasarela de pagos?")
    print(respuesta.answer)

if __name__ == "__main__":
    asyncio.run(pipeline_rag_alta_precision())
```
