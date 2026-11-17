# Migration Guide from LangChain, LlamaIndex, and Raw SDKs

If your team is struggling with the over-engineering of **LangChain**, the continuous breaking changes of **LlamaIndex**, or the boilerplate of raw **OpenAI/Anthropic SDKs**, this guide shows you how to migrate to **AI RAG Common Framework**.

---

## 1. Direct Conceptual Equivalencies

| Concept | In LangChain | In LlamaIndex | In AI RAG Common Framework |
| :--- | :--- | :--- | :--- |
| **LLM Client** | `ChatOpenAI`, `ChatAnthropic` | `OpenAI()`, `Gemini()` | `LLMFactory.create("openai" / "gemini")` |
| **Resilience / Failover** | `with_fallbacks()` | Not native | `FallbackLLMClient(candidates=[...])` |
| **Vector Database** | `Chroma`, `FAISS`, `PGVector` | `VectorStoreIndex` | `SQLiteVectorStore` (embedded) / `InMemoryVectorStore` |
| **RAG Engine** | `RetrievalQA`, `create_retrieval_chain` | `index.as_query_engine()` | `RAGEngine(vector_store, llm_client)` |
| **Hybrid Retrieval** | `EnsembleRetriever` manual | `VectorIndexAutoRetriever` | `RAGEngine(hybrid_search=True)` (BM25 + Dense + RRF) |
| **Tool Definition** | `@tool` from langchain_core | `FunctionTool.from_defaults` | `@tool` from `common_framework` (Pydantic V2) |
| **Autonomous Agent** | `AgentExecutor` | `ReActAgent` | `ReActAgent(tools=[...])` |
| **Graph Workflows** | `langgraph.graph.StateGraph` | `Workflow` | `common_framework.StateGraph` (zero-bloat) |
| **Export to Tool** | Custom wrapper | QueryEngineTool | `rag_engine.as_tool()` |
| **Tracing & Metrics** | Proprietary callbacks / LangSmith | LlamaTrace | Native OpenTelemetry (W3C) + Prometheus `/metrics` |

---

## 2. Side-by-Side Code Comparisons

### Case A: Basic RAG Pipeline

#### Before (LangChain with LCEL):
```python
# Requires dozens of heavy packages and opaque pipes
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_community.vectorstores import Chroma
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnablePassthrough
from langchain_core.output_parsers import StrOutputParser

embeddings = OpenAIEmbeddings()
vectorstore = Chroma.from_texts(["Policy text"], embeddings)
retriever = vectorstore.as_retriever()
llm = ChatOpenAI(model="gpt-4o-mini")

template = "Answer with context: {context}\nQuestion: {question}"
prompt = ChatPromptTemplate.from_template(template)

# Magic pipe (|) syntax difficult to type and debug
chain = (
    {"context": retriever, "question": RunnablePassthrough()}
    | prompt
    | llm
    | StrOutputParser()
)
res = chain.invoke("What is the policy?")
```

#### After (AI RAG Common Framework):
```python
# Strongly typed, asynchronous, explicit, and clean
from common_framework import RAGEngine, SQLiteVectorStore, EmbeddingFactory, LLMFactory, Document

embedder = EmbeddingFactory.create("openai")
store = SQLiteVectorStore("docs.db", embedding_provider=embedder)
await store.initialize()
await store.add_documents([Document(content="Policy text")])

llm = LLMFactory.create("openai", model="gpt-4o-mini")
rag = RAGEngine(vector_store=store, llm_client=llm)

# Clean coroutine returning a typed response with source chunks
res = await rag.query("What is the policy?")
print(res.answer)
print(res.sources)
```

---

### Case B: Tool and Agent Definition

#### Before (LangChain AgentExecutor):
```python
from langchain.agents import AgentExecutor, create_react_agent
from langchain.tools import tool

@tool
def add(a: int, b: int) -> int:
    """Adds two integers."""
    return a + b

# Requires pulling remote prompts from LangChain Hub
prompt = hub.pull("hwchase17/react")
agent = create_react_agent(llm, [add], prompt)
executor = AgentExecutor(agent=agent, tools=[add], verbose=True)
res = executor.invoke({"input": "What is 5 + 3?"})
```

#### After (AI RAG Common Framework):
```python
from common_framework import ReActAgent, LLMFactory, tool

@tool(name="add", description="Adds two integers.")
def add(a: int, b: int) -> int:
    return a + b

llm = LLMFactory.create("gemini", model="gemini-2.5-flash")

# Self-contained, typed, asynchronous agent
agent = ReActAgent(llm_client=llm, tools=[add])
res = await agent.run("What is 5 + 3?")
print(res.content)
print(res.steps) # Inspect full step-by-step reasoning
```

---

## 3. Key Benefits of Migrating

1. **Eliminate Dependency Collisions:** Say goodbye to `pydantic v1 vs v2` conflicts and 1.5GB of bloated transitive dependencies.
2. **Sub-Second Cold Starts:** Applications boot in under **0.5 seconds** (rather than 5-10 seconds loading heavy module trees).
3. **Transparent Debugging:** No hidden prompt templates or black-box callbacks. Stacktraces point directly to the failing function.
4. **Open Industry Standards:** Full compatibility with **Model Context Protocol (MCP 2.x)** for tools and **OpenTelemetry** for observability.
