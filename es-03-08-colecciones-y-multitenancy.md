# Colecciones, Namespaces y Estrategias Multi-Tenant

En aplicaciones empresariales es fundamental aislar los datos de diferentes clientes (*tenants*), departamentos (Finanzas, Legal, RRHH) o entornos (Dev, Prod) para prevenir contaminación cruzada y garantizar el cumplimiento normativo.

**AI RAG Common Framework** ofrece soporte de primer nivel para **Colecciones y Namespaces** tanto a nivel de almacenamiento vectorial como en el motor RAG y la API REST.



## 1. El Concepto de Colección en el Framework

Una **Colección** es una partición lógica aislada dentro del vector store:
- Los documentos de una colección **nunca** son devueltos en búsquedas dirigidas a otra colección, ni en búsqueda densa ni en búsqueda híbrida BM25.
- La eliminación de una colección borra atómicamente todos sus chunks, embeddings e índices FTS5 sin afectar al resto de colecciones.
- Si no se especifica una colección, el framework utiliza la colección `"default"`.

```mermaid
flowchart TD
    subgraph VectorDB ["SQLiteVectorStore (enterprise.db)"]
        subgraph ColHR ["Colección: 'rrhh'"]
            D1["Contratos laborales"]
            D2["Tabuladores salariales"]
        end
        subgraph ColLegal ["Colección: 'legal'"]
            D3["Demandas y litigios"]
            D4["NDAs corporativos"]
        end
        subgraph ColTech ["Colección: 'ingenieria'"]
            D5["Manuales de arquitectura"]
            D6["Directrices de código"]
        end
    end

    UserQuery["Query: '¿Cuál es el tabulador?' (collection='rrhh')"] --> ColHR
    ColHR -- "Resultados Aislados" --> UserQuery
    ColLegal -. "Totalmente Inaccesible" .-> UserQuery
```



## 2. Operaciones con Colecciones en Código

Tanto `SQLiteVectorStore` como `InMemoryVectorStore` implementan la misma interfaz unificada:

```python
import asyncio
from common_framework import (
    SQLiteVectorStore,
    EmbeddingFactory,
    Document,
)

async def demo_colecciones():
    embedder = EmbeddingFactory.create("gemini")
    store = SQLiteVectorStore("multitenant.db", embedding_provider=embedder)
    await store.initialize()

    # 1. Ingestamos documentos en colecciones independientes
    docs_legal = [
        Document(id="leg-1", content="Cláusula de confidencialidad estricta para proveedores.")
    ]
    docs_rrhh = [
        Document(id="hr-1", content="El tabulador de salario para Senior Dev es $80k-$100k USD.")
    ]

    await store.add_documents(docs_legal, collection="legal")
    await store.add_documents(docs_rrhh, collection="rrhh")

    # 2. Conteo por colección y conteo total
    print("Documentos en Legal:", await store.count(collection="legal")) # 1
    print("Documentos en RRHH:", await store.count(collection="rrhh"))   # 1
    print("Total en toda la base:", await store.count())                 # 2

    # 3. Listar todas las colecciones activas
    colecciones = await store.list_collections()
    print("Colecciones existentes:", colecciones) # ['default', 'legal', 'rrhh']

    # 4. Búsqueda con garantía de aislamiento:
    # Una búsqueda en 'rrhh' JAMÁS verá documentos de 'legal'
    query_emb = await embedder.embed_query("confidencialidad de proveedores")
    resultados = await store.similarity_search(
        query_embedding=query_emb,
        top_k=5,
        collection="rrhh"
    )

    print("Resultados encontrados en RRHH:", len(resultados)) # 0 (No hay filtración)

    # 5. Eliminar una colección completa
    await store.delete_collection("legal")
    print("Colecciones tras borrado:", await store.list_collections())

asyncio.run(demo_colecciones())
```



## 3. Uso de Colecciones con `RAGEngine` y API Gateway

El motor RAG propaga el parámetro `collection` a lo largo de todo el pipeline de recuperación y síntesis:

```python
from common_framework import RAGEngine

rag = RAGEngine(vector_store=store, llm_client=llm)

# Consulta dirigida exclusivamente a la colección del cliente
respuesta = await rag.query(
    query="¿Cuáles son las cláusulas de rescisión?",
    collection="cliente_alpha",
    top_k=3
)
```

En la API REST (`POST /rag/query`):
```json
{
  "query": "¿Cuáles son las cláusulas de rescisión?",
  "collection": "cliente_alpha",
  "top_k": 3
}
```



## 4. Estrategias Multi-Tenant: ¿Aislamiento Lógico o Físico?

A nivel de arquitectura de sistemas (Staff Engineer level), existen dos estrategias principales para multi-inquilino en este framework:

| Dimensión | Estrategia A: Aislamiento Lógico (Una DB, Colecciones) | Estrategia B: Aislamiento Físico (Un archivo `.db` por Tenant) |
| : | : | : |
| **Mecanismo** | `collection="tenant_123"` en la misma base SQLite. | Archivos independientes: `data/tenants/{tenant_id}.db`. |
| **Sobrecarga de Archivos** | Mínima (Un solo archivo `.db` para miles de tenants). | Un archivo por tenant en el sistema de ficheros. |
| **Garantía de Seguridad** | Seguridad por software (filtrado estricto en queries). | Máxima seguridad física (imposible fuga por error de query). |
| **Borrado de Datos (GDPR)** | Ejecución de `delete_collection("tenant_123")`. | Eliminación directa del archivo en disco (`os.remove`). |
| **Backups & Portabilidad** | Backup global de la base de datos. | Posibilidad de exportar o restaurar la base de un solo tenant. |
| **Recomendado para** | SaaS con miles de usuarios pequeños/medianos. | Clientes bancarios, de salud o B2B con SLAs dedicados. |
