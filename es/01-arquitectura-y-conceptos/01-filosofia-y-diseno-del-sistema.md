# Filosofía de Diseño, Arquitectura y Trade-offs

Este documento describe las bases conceptuales, las decisiones de diseño arquitectónico y las compensaciones de ingeniería (*trade-offs*) que rigen a **AI RAG Common Framework**.



## 1. Motivación y Problema del Ecosistema ("The Bloat Crisis")

En los últimos años, el ecosistema de desarrollo de Inteligencia Artificial ha sufrido una proliferación masiva de bibliotecas monolíticas con capas de abstracción excesivas. Frameworks populares a menudo introducen:
- Árboles de herencia con más de 12 niveles de profundidad.
- Clases envolventes (*wrappers*) triviales alrededor de llamadas API de una sola línea.
- Fugas de abstracción donde depurar una llamada fallida requiere inspeccionar docenas de archivos internos.
- Decenas de dependencias transitivas pesadas (provocando conflictos de versiones como `pydantic v1 vs v2` o librerías C incompatibles).

### La Filosofía "Zero-Bloat"
**AI RAG Common Framework** fue diseñado desde cero para actuar como la **biblioteca estándar de ingeniería en IA**:
1. **Tipado Estricto con Pydantic V2:** Todas las entradas, salidas, mensajes y esquemas de herramientas son modelos inmutables y fuertemente tipados.
2. **Corutinas Asíncronas Nativas (`async/await`):** Diseñado para alta concurrencia en servidores ASGI modernos (como FastAPI y Uvicorn).
3. **Preferencia por la Biblioteca Estándar:** Usamos `sqlite3`, `dataclasses`, `typing`, `math` y `re` siempre que sea posible antes de agregar dependencias externas.
4. **Composición sobre Herencia:** Protocolos e interfaces claras en lugar de jerarquías de herencia profundas.



## 2. Estilo Arquitectónico: Arquitectura Hexagonal (Ports & Adapters)

El framework aísla el núcleo de negocio de la infraestructura externa mediante Puertos y Adaptadores:

```mermaid
flowchart TD
    subgraph Core ["Núcleo de Dominio (Domain Core)"]
        RAGEngine["RAGEngine (Orquestación RAG)"]
        ReActAgent["ReActAgent / AgentSupervisor"]
        StateGraph["StateGraph (Workflows)"]
        EvalEngine["RAGTriadEvaluator / Guardrails"]
    end

    subgraph Ports ["Puertos (Interfaces Abstractas)"]
        BaseLLM["BaseLLMClient"]
        BaseStore["BaseVectorStore"]
        BaseEmbed["BaseEmbeddingProvider"]
        BaseTool["Tool / ToolRegistry"]
    end

    subgraph AdaptersIn ["Adaptadores de Entrada (Driving Adapters)"]
        CLI["CLI (ai-rag repl, doctor)"]
        FastAPI["FastAPI HTTP / SSE Gateway"]
        MCPAdapterIn["FrameworkMCPServer (stdio / sse)"]
    end

    subgraph AdaptersOut ["Adaptadores de Salida (Driven Adapters)"]
        LLMAdapters["OpenAI / Gemini / Anthropic / Ollama"]
        StoreAdapters["SQLiteVectorStore / InMemoryStore"]
        MCPAdapterOut["FrameworkMCPClient (Remote Tools)"]
        TelemetryAdapters["OpenTelemetry / Prometheus"]
    end

    AdaptersIn --> Core
    Core --> Ports
    Ports --> AdaptersOut
```

### Ventajas de este desacoplamiento:
- **Testabilidad al 100%:** Cualquier componente (LLM, base de datos de vectores, herramienta) puede simularse (*mock*) con cero dependencias de red en tests unitarios.
- **Portabilidad de Proveedores:** Cambiar de OpenAI a Gemini, Anthropic o un modelo local en Ollama requiere modificar una sola línea de configuración sin alterar la lógica de negocio.
- **Intercambiabilidad de Almacenamiento:** El código que consulta el motor RAG desconoce si los vectores están en memoria RAM, en un archivo SQLite embebido o en un clúster distribuido.



## 3. Matriz de Decisiones Arquitectónicas y Trade-offs

A nivel de Staff Engineer, cada decisión arquitectónica implica una renuncia (*trade-off*). A continuación se documentan las principales decisiones del framework:

| Componente | Decisión del Framework | Alternativa Convencional | Ventajas Ganadas | Concesiones / Cuándo Migrar |
| : | : | : | : | : |
| **Persistencia Vectorial** | `SQLiteVectorStore` (stdlib `sqlite3` + FTS5 + GEMV) | Pinecone, Weaviate, Milvus, Qdrant | Cero daemons externos, ACID estricto, backups simples (copiar un archivo `.db`), coste \$0 de infraestructura base. | Si superas 1M de vectores con QPS concurrentes de escritura extremadamente altos, evalúa un cluster dedicado. |
| **Búsqueda RAG** | Híbrida: BM25 (léxico) + Denso (semántico) vía RRF | Búsqueda puramente vectorial por coseno | Encuentra términos exactos (códigos de error, IDs, acrónimos técnicos) donde los embeddings fallan miserablemente. | Requiere mantener el índice FTS5/BM25 junto al índice vectorial (manejado internamente de forma automática). |
| **Orquestación de Agentes** | `StateGraph` + `ReActAgent` modular | LangChain AgentExecutor / CrewAI | Total transparencia en la transición de estados, checkpoints serializables, cero recursiones descontroladas. | El desarrollador debe definir explícitamente sus esquemas de estado si usa grafos complejos. |
| **Protocolo de Herramientas** | Model Context Protocol (MCP 2.x) | Plugins propietarios de ChatGPT / Function calling acoplado | Estándar abierto de la industria interoperable entre Claude Desktop, editores IDE, clientes remotos y microservicios. | Requiere inicialización de transportes (`stdio` o `sse`). |
| **Evaluación de Calidad** | Evaluadores ligeros in-process (`RAGTriad`, `HallucinationDetector`) | Dependencias pesadas como Ragas / TruLens con llamadas recursivas a GPT-4 | Ejecución rápida en pipelines CI/CD, sin explosión de costes de API ni latencias de minutos por evaluación. | Menos granular para casos donde se requiere un razonamiento cualitativo complejo de nivel humano. |



## 4. Ciclo de Vida de una Petición (Request Lifecycle)

El siguiente diagrama ilustra el flujo integral desde que un cliente emite una consulta hasta que recibe la respuesta final enriquecida:

```mermaid
sequenceDiagram
    autonumber
    actor Cliente as Cliente (HTTP / CLI / MCP)
    participant Guardrail as PromptGuardrail & PII
    participant Engine as RAGEngine
    participant Cache as SemanticCache
    participant Store as SQLiteVectorStore (BM25 + Dense)
    participant Rerank as LocalCrossEncoderReranker
    participant Fallback as FallbackLLMClient
    participant LLM as Provider LLM (Gemini / OpenAI / Ollama)
    participant OTel as OpenTelemetry & CostTracker

    Cliente->>Guardrail: Solicita inferencia / prompt
    Guardrail->>Guardrail: Valida inyecciones & enmascara PII
    Guardrail->>Engine: Prompt limpio y seguro
    
    Engine->>Cache: Consulta hash/vector de consulta
    alt Cache Hit (Similitud >= umbral)
        Cache-->>Engine: Respuesta cacheada (< 2ms)
        Engine-->>Cliente: Retorna respuesta con metadato cache_hit=True
    else Cache Miss
        Engine->>Store: Búsqueda híbrida (Okapi BM25 + Embeddings)
        Store-->>Engine: Candidatos densos y dispersos
        Engine->>Engine: Fusiona rankings con RRF (Reciprocal Rank Fusion)
        Engine->>Rerank: Top-K candidatos
        Rerank-->>Engine: Documentos reordenados por relevancia semántica
        
        Engine->>Fallback: Envía prompt con contexto enriquecido
        Fallback->>LLM: Inferencia primaria (ej. OpenAI)
        alt Falla por Rate-Limit / Timeout
            Fallback->>LLM: Conmuta automáticamente al secundario (ej. Gemini)
        end
        LLM-->>Fallback: Stream o ChatResponse estructurada
        Fallback-->>Engine: Respuesta validada por Pydantic
        
        Engine->>Cache: Almacena en cache semántico (TTL configurado)
        Engine->>OTel: Registra tokens consumidos y span de traza W3C
        Engine-->>Cliente: Respuesta final + Fuentes + Metadatos
    end
```



## 5. Principios de Código para Desarrolladores

Al extender o utilizar este framework, mantén estas reglas de oro:
1. **Nunca dependas de librerías globales sin inicializar:** Usa siempre inyección de dependencias o métodos factoría (`LLMFactory`, `EmbeddingFactory`).
2. **Todo error debe ser tipado:** Hereda de `FrameworkError` para asegurar que las excepciones puedan ser atrapadas y gestionadas predeciblemente.
3. **No rompas la interfaz de corutina:** No uses llamadas síncronas bloqueantes (`time.sleep()`, `requests.get()`) dentro de pipelines asíncronos; utiliza siempre `asyncio.sleep()` y clientes HTTP asíncronos (`httpx`).
