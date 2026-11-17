# RAG Avanzado: Búsqueda Híbrida, RRF y Reranking Bi-Etapa

Una búsqueda vectorial pura por similitud coseno falla con frecuencia en producción ante:
- Nombres de modelos específicos (`RTX-4090`, `CVE-2024-38077`).
- Términos alfanuméricos, SKUs o identificadores de base de datos.
- Palabras clave exactas que no tienen fuerte representación semántica en el espacio vectorial.

**AI RAG Common Framework** resuelve este problema mediante una arquitectura de recuperación en dos etapas: **Búsqueda Híbrida con Fusión RRF + Re-ordenamiento por Cross-Encoder**.



## 1. El Pipeline de Recuperación Avanzada

```mermaid
flowchart TD
    UserQuery["Consulta del Usuario"] --> Strategies{"¿Estrategia Avanzada?"}
    
    Strategies -- "Multi-Query" --> MQ["Genera N variantes de la consulta en paralelo"]
    Strategies -- "HyDE" --> HyDE["Genera documento hipotético con LLM"]
    Strategies -- "Directa" --> QueryDirect["Consulta Original"]

    MQ & HyDE & QueryDirect --> RetrievalBus["Motor de Recuperación Híbrida"]

    subgraph HybridSearch ["Búsqueda Híbrida Paralela"]
        RetrievalBus --> SparseBM25["1. Búsqueda Léxica: Okapi BM25 / FTS5 (Términos exactos)"]
        RetrievalBus --> DenseVector["2. Búsqueda Densa: Similitud Coseno (Significado semántico)"]
    end

    SparseBM25 --> RRF["Fusión Recíproca de Rangos (RRF)"]
    DenseVector --> RRF

    RRF --> TopK["Top-K Candidatos Fusionados (ej. 25 docs)"]
    TopK --> Reranker["Stage 2: Cross-Encoder Reranker (Atención cruzada profunda)"]
    Reranker --> FinalContext["Top-N Documentos Finales Relevantes (ej. 4 docs)"]
    FinalContext --> LLM["LLM Synthesis (Generación RAG)"]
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
