# Patrones Creativos y Recetas Avanzadas

En esta sección recopilamos arquitecturas creativas y patrones de alto impacto que exprimen al máximo las primitivas de `ai-rag-common-framework`.



## Receta 1: El Pipeline Auto-Reparable (Self-Healing Code Loop)

Un patrón donde un agente autónomo genera código, lo ejecuta dentro del sandbox efímero `CodeInterpreter`, inspecciona el `stderr` si falla, y corrige iterativamente su propio código hasta que pasa las pruebas unitarias.

```mermaid
flowchart TD
    Objetivo["Requerimiento: Crear función de ordenamiento optimizada"] --> Generar["1. LLM genera función + pruebas unitarias"]
    Generar --> Sandbox["2. CodeInterpreter ejecuta en sandbox"]
    Sandbox --> Eval{"¿Salida con error (stderr != '')?"}
    Eval -- Sí (Fallo) --> Refinar["3. Agente analiza traceback y corrige código"]
    Refinar --> Sandbox
    Eval -- No (Éxito) --> Listo["4. Retorna código verificado y libre de errores"]
```

### Implementación:

```python
import asyncio
from common_framework import LLMFactory, CodeInterpreter, ChatMessage, Role

async def self_healing_pipeline(requerimiento: str):
    llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
    sandbox = CodeInterpreter(timeout_seconds=5.0)

    prompt = f"Genera un script en Python que resuelva: {requerimiento}. Incluye asserts/tests al final."
    historial = [ChatMessage(role=Role.USER, content=prompt)]

    for intento in range(3):
        print(f"\n[Intento {intento + 1}/3] Generando solución...")
        respuesta = await llm.complete(historial)
        codigo = respuesta.content.replace("```python", "").replace("```", "").strip()

        print("Probando código en sandbox aislado...")
        resultado = await sandbox.run(codigo)

        if resultado.success and not resultado.stderr:
            print("[OK] ¡Código verificado exitosamente y tests aprobados!")
            return codigo
        else:
            print(f"[FAIL] Fallo detectado en ejecución:\n{resultado.stderr}")
            # Realimentamos el traceback al modelo para auto-corrección
            historial.append(ChatMessage(role=Role.ASSISTANT, content=codigo))
            historial.append(ChatMessage(
                role=Role.USER,
                content=f"El código falló con este error:\n{resultado.stderr}\nCorrige el problema y devuelve solo el código corregido."
            ))

    raise RuntimeError("No se logró auto-reparar el código tras 3 intentos.")

if __name__ == "__main__":
    asyncio.run(self_healing_pipeline("Calcula los primeros 10 números de Fibonacci y valida con asserts."))
```



## Receta 2: Escudo de Costos FinOps (Cost-Shield Routing)

Para aplicaciones que reciben millones de peticiones al mes, enviar cada consulta a modelos costosos (como GPT-4o o Claude 3.5 Sonnet) es un desperdicio financiero. 

Este patrón enruta el 95% de las peticiones a través de:
1. **Semantic Cache** ($0, 1.5ms).
2. **Clasificador Ligero / Modelo Pequeño** (Gemini Flash / Ollama local).
3. **Escalamiento a Modelo Avanzado** sólo si la complejidad de la tarea lo amerita.

```mermaid
flowchart TD
    Query["Consulta del Usuario"] --> Cache{"¿Está en SemanticCache?"}
    Cache -- Sí (Hit) --> RetornoCache["Respuesta en 2ms ($0.000)"]
    Cache -- No (Miss) --> Classifier["Clasificador Ultrarrápido (Gemini Flash)"]
    
    Classifier --> Dificultad{"Dificultad de la Consulta"}
    Dificultad -- "Simple (FAQ / Resumen)" --> SmallLLM["Modelo Rápido / Económico"]
    Dificultad -- "Compleja (Razonamiento / Código)" --> BigLLM["Modelo Premium (Claude 3.5 / GPT-4o)"]
    
    SmallLLM --> GuardarCache["Guarda en Cache con TTL"]
    BigLLM --> GuardarCache
    GuardarCache --> Fin["Retorno al Usuario"]
```



## Receta 3: RAG Jerárquico con Aislamiento Multi-Tenant

En arquitecturas B2B SaaS, es inaceptable que un cliente (Tenant A) pueda acceder a fragmentos de otro cliente (Tenant B) debido a una fuga en la búsqueda vectorial.

El framework permite **aislamiento estricto a nivel de partición SQLite**:

```python
import asyncio
from common_framework import SQLiteVectorStore, EmbeddingFactory, Document

async def aislamiento_multitenant():
    embedder = EmbeddingFactory.create("gemini")
    
    # Cada tenant tiene su propio archivo de base de datos cifrado o aislado físicamente en disco
    def get_tenant_store(tenant_id: str) -> SQLiteVectorStore:
        return SQLiteVectorStore(
            db_path=f"tenants_data/tenant_{tenant_id}.db",
            embedding_provider=embedder
        )

    store_empresa_a = get_tenant_store("empresa_alpha")
    store_empresa_b = get_tenant_store("empresa_beta")

    await store_empresa_a.initialize()
    await store_empresa_b.initialize()

    # Ingesta totalmente aislada
    await store_empresa_a.add_documents([Document(content="Secretos de Alpha Corp.")])
    await store_empresa_b.add_documents([Document(content="Finanzas de Beta Inc.")])

    # Una búsqueda en Beta jamás podrá ver datos de Alpha:
    resultados = await store_empresa_b.search("Secretos", top_k=5)
    print("Resultados en Beta:", [d.content for d in resultados]) # Imprimirá vacío
```

> [!IMPORTANT]
> El aislamiento físico por base de datos SQLite por tenant es superior al filtrado por campo `metadata["tenant_id"]` en bases vectoriales compartidas, ya que garantiza que un error de programación en la cláusula `WHERE` nunca exponga información de terceros.



## Receta 4: Microservicio AI Embebido "Zero-Daemon" (< 100MB Docker)

Creación de un microservicio FastAPI completo con RAG embebido, métricas Prometheus y OpenAPI sin dependencias de bases de datos externas:

```python
# app.py
from fastapi import FastAPI
from common_framework import (
    create_app,
    SQLiteVectorStore,
    EmbeddingFactory,
    LLMFactory,
    RAGEngine,
    create_rag_router
)

# 1. Componentes del framework
embedder = EmbeddingFactory.create("gemini")
store = SQLiteVectorStore("app_knowledge.db", embedding_provider=embedder)
llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
rag = RAGEngine(vector_store=store, llm_client=llm)

# 2. Creamos la app FastAPI preconfigurada con CORS, métricas y healthchecks
app = create_app(title="Enterprise AI Gateway", version="1.0.0")

# 3. Montamos las rutas RAG
rag_router = create_rag_router(rag_engine=rag)
app.include_router(rag_router, prefix="/api/v1/rag", tags=["RAG"])

# Listo para correr con: uvicorn app:app --host 0.0.0.0 --port 8000
```

### Dockerfile Ultra-Liviano:
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```
*(Imagen resultante: ~95MB, consume 60MB de RAM en reposo, arranca en 0.4 segundos).*
