# Guía de Migración desde LangChain, LlamaIndex y SDKs Crudos

Si tu equipo sufre por la sobre-ingeniería de **LangChain**, los cambios continuos de API de **LlamaIndex** o el código repetitivo de los SDKs crudos de **OpenAI/Anthropic**, esta guía te muestra cómo migrar tu base de código a **AI RAG Common Framework**.



## 1. Tabla de Equivalencias Directas

| Concepto | En LangChain | En LlamaIndex | En AI RAG Common Framework |
| : | : | : | : |
| **Cliente LLM** | `ChatOpenAI`, `ChatAnthropic` | `OpenAI()`, `Gemini()` | `LLMFactory.create("openai" / "gemini")` |
| **Failover / Resiliencia** | `with_fallbacks()` | No nativo | `FallbackLLMClient(candidates=[...])` |
| **Base de Datos Vectorial** | `Chroma`, `FAISS`, `PGVector` | `VectorStoreIndex` | `SQLiteVectorStore` (embebido) / `InMemoryVectorStore` |
| **Motor RAG** | `RetrievalQA`, `create_retrieval_chain` | `index.as_query_engine()` | `RAGEngine(vector_store, llm_client)` |
| **Búsqueda Híbrida** | `EnsembleRetriever` manual | `VectorIndexAutoRetriever` | `RAGEngine(hybrid_search=True)` (BM25 + Dense + RRF) |
| **Definición de Tools** | `@tool` de langchain_core | `FunctionTool.from_defaults` | `@tool` de `common_framework` (Pydantic V2) |
| **Agente Autónomo** | `AgentExecutor` | `ReActAgent` | `ReActAgent(tools=[...])` |
| **Flujos con Grafos** | `langgraph.graph.StateGraph` | `Workflow` | `common_framework.StateGraph` (zero-bloat) |
| **Exportación a Herramientas** | Tool envoltorio manual | QueryEngineTool | `rag_engine.as_tool()` |
| **Trazabilidad & Métricas** | Callbacks propietarios / LangSmith | LlamaTrace | OpenTelemetry nativo (W3C) + `/metrics` Prometheus |



## 2. Comparativa de Código Frente a Frente

### Caso A: Pipeline RAG Básico

#### Antes (LangChain con LCEL):
```python
# Requiere docenas de paquetes pesados y tuberías opacas
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_community.vectorstores import Chroma
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnablePassthrough
from langchain_core.output_parsers import StrOutputParser

embeddings = OpenAIEmbeddings()
vectorstore = Chroma.from_texts(["La política es X"], embeddings)
retriever = vectorstore.as_retriever()
llm = ChatOpenAI(model="gpt-4o-mini")

template = "Responde con este contexto: {context}\nPregunta: {question}"
prompt = ChatPromptTemplate.from_template(template)

# Tubería mágica (|) difícil de depurar y tipar
chain = (
    {"context": retriever, "question": RunnablePassthrough()}
    | prompt
    | llm
    | StrOutputParser()
)
res = chain.invoke("¿Cuál es la política?")
```

#### Después (AI RAG Common Framework):
```python
# Tipado estricto, asíncrono, directo y sin sintaxis críptica
from common_framework import RAGEngine, SQLiteVectorStore, EmbeddingFactory, LLMFactory, Document

embedder = EmbeddingFactory.create("openai")
store = SQLiteVectorStore("docs.db", embedding_provider=embedder)
await store.initialize()
await store.add_documents([Document(content="La política es X")])

llm = LLMFactory.create("openai", model="gpt-4o-mini")
rag = RAGEngine(vector_store=store, llm_client=llm)

# Llamada limpia con respuesta tipada que incluye fuentes y metadatos
res = await rag.query("¿Cuál es la política?")
print(res.answer)
print(res.sources)
```



### Caso B: Definición de Herramientas y Agentes

#### Antes (LangChain AgentExecutor):
```python
from langchain.agents import AgentExecutor, create_react_agent
from langchain.tools import tool

@tool
def sumar(a: int, b: int) -> int:
    """Suma dos enteros."""
    return a + b

# Requiere cargar un prompt de LangChain Hub o crear un prompt de texto crudo:
prompt = hub.pull("hwchase17/react")
agent = create_react_agent(llm, [sumar], prompt)
executor = AgentExecutor(agent=agent, tools=[sumar], verbose=True)
res = executor.invoke({"input": "¿Cuánto es 5 + 3?"})
```

#### Después (AI RAG Common Framework):
```python
from common_framework import ReActAgent, LLMFactory, tool

@tool(name="sumar", description="Suma dos números enteros.")
def sumar(a: int, b: int) -> int:
    return a + b

llm = LLMFactory.create("gemini", model="gemini-2.5-flash")

# Agente autónomo autocontenido, asíncrono y fuertemente tipado
agente = ReActAgent(llm_client=llm, tools=[sumar])
res = await agente.run("¿Cuánto es 5 + 3?")
print(res.content)
print(res.steps) # Inspección transparente paso a paso
```



## 3. Principales Beneficios de la Migración

1. **Eliminación de Conflictos de Dependencias:** Decir adiós a incompatibilidades de `pydantic v1 vs v2` y descargas de 1.5 GB de dependencias transitivas.
2. **Menor Latencia de Arranque:** Las aplicaciones inician en menos de **0.5 segundos** (en lugar de tardar de 5 a 10 segundos importando módulos gigantes).
3. **Control Total y Debugging Trivial:** No hay generadores mágicos de prompts ni callbacks ocultos. Si algo falla, el stacktrace te lleva directamente a la función que falló.
4. **Interoperabilidad Abierta:** Uso de estándares industriales abiertos: **Model Context Protocol (MCP 2.x)** para herramientas y **OpenTelemetry** para observabilidad.
