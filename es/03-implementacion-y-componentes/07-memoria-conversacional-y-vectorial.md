# Memoria Conversacional y Vectorial en Agentes

Un agente sin memoria olvida inmediatamente el turno anterior. Un agente con una memoria ingenua (que acumula todo el historial sin podar) agota la ventana de contexto en pocos turnos y dispara los costes de API.

El módulo `common_framework.agents.memory` resuelve este problema mediante una arquitectura de memoria en dos niveles: **Memoria de Corto Plazo (Ventana Deslizante con Preservación de System Prompt)** y **Memoria Episódica a Largo Plazo (VectorMemory con Recall Semántico)**.



## 1. Arquitectura de Memoria Dual

```mermaid
flowchart TD
    User["Interacción del Usuario"] --> Agent["ReActAgent / AgentSupervisor"]
    
    subgraph ShortTerm ["1. Memoria de Corto Plazo (ConversationBufferMemory)"]
        Buffer["Ventana Deslizante en RAM (ej. últimos 10 mensajes)"]
        SysPreserve["Protección: El System Prompt NUNCA se descarta"]
    end
    
    subgraph LongTerm ["2. Memoria Semántica a Largo Plazo (VectorMemory)"]
        Embedder["Embedding Provider"]
        VStore["Vector Store (SQLite / InMemory)"]
        AssociativeRecall["Búsqueda por afinidad semántica (Top-K)"]
    end
    
    Agent <--> ShortTerm
    Agent -- "save_interaction()" --> LongTerm
    LongTerm -- "recall() / get_relevant_context()" --> Agent
```



## 2. Memoria de Corto Plazo: `ConversationBufferMemory`

`ConversationBufferMemory` mantiene los mensajes recientes en memoria RAM protegidos contra concurrencia con `asyncio.Lock`:

### Características Clave:
- **`max_messages` configurable:** Establece el número máximo de mensajes a conservar.
- **Preservación del System Prompt:** Al recortar (*trim*), si el primer mensaje tiene el rol `Role.SYSTEM`, **nunca es eliminado**, preservando las instrucciones del agente mientras se descartan los turnos más antiguos.

```python
import asyncio
from common_framework import ConversationBufferMemory, ChatMessage, Role

async def demo_buffer():
    memory = ConversationBufferMemory(max_messages=4)

    # Agregamos system prompt y mensajes
    memory.add_system_message("Eres un asistente financiero.")
    memory.add_user_message("Hola, ¿cuánto es 10 + 10?")
    memory.add_assistant_message("Es 20.")
    memory.add_user_message("¿Y si le sumo 5?")
    memory.add_assistant_message("Sería 25.")
    memory.add_user_message("¿Y si le resto 2?")
    memory.add_assistant_message("Sería 23.")

    # Al consultar, observamos que el System Prompt se preservó intacto:
    mensajes = await memory.get_messages()
    print(f"Total mensajes retenidos: {len(mensajes)}")
    for m in mensajes:
        print(f"[{m.role.value}]: {m.content}")

asyncio.run(demo_buffer())
```

Salida:
```text
Total mensajes retenidos: 4
[system]: Eres un asistente financiero.
[assistant]: Sería 25.
[user]: ¿Y si le resto 2?
[assistant]: Sería 23.
```



## 3. Memoria Episódica a Largo Plazo: `VectorMemory`

`VectorMemory` extiende `ConversationBufferMemory` dotando al agente de la capacidad de **recordar conversaciones ocurridas días, semanas o meses atrás**, recuperando solo los recuerdos relevantes para la consulta actual.

### Métodos Principales:
- `save_interaction(user_input, assistant_output, metadata=None)`: Guarda el par pregunta/respuesta en el buffer de corto plazo y calcula su vector para indexarlo en la base vectorial.
- `recall(query, top_k=3)`: Recupera los turnos históricos con mayor afinidad semántica a la consulta actual como una lista de `Document`.
- `get_relevant_context(query, top_k=3)`: Formatea los recuerdos encontrados como un bloque de texto listo para inyectar en el prompt.

```python
import asyncio
from common_framework import (
    VectorMemory,
    SQLiteVectorStore,
    EmbeddingFactory,
    LLMFactory,
    ReActAgent,
    tool,
)

async def demo_memoria_largo_plazo():
    embedder = EmbeddingFactory.create("gemini")
    store = SQLiteVectorStore("agente_recuerdos.db", embedding_provider=embedder)
    await store.initialize()

    # 1. Instanciamos la memoria vectorial en una colección específica
    memoria = VectorMemory(
        vector_store=store,
        embedding_provider=embedder,
        collection="memorias_usuario_carlos",
        max_messages=6
    )

    # 2. Supongamos que en una sesión pasada el usuario mencionó sus preferencias:
    await memoria.save_interaction(
        user_input="Mi lenguaje favorito de programación es Rust y odio JavaScript.",
        assistant_output="Entendido Carlos, recordaré que prefieres Rust y evitas JavaScript.",
        metadata={"fecha": "2026-10-01"}
    )
    await memoria.save_interaction(
        user_input="Tengo un perro labrador llamado Simón.",
        assistant_output="¡Qué lindo Simón! Un gran compañero.",
        metadata={"fecha": "2026-10-05"}
    )

    # 3. Días después, el usuario formula una pregunta sin dar contexto:
    nueva_consulta = "¿Qué lenguaje me recomiendas para un microservicio de alto rendimiento?"
    
    # 4. Recuperamos el recuerdo semántico relevante:
    contexto_recuerdos = await memoria.get_relevant_context(nueva_consulta, top_k=1)
    print("Recuerdos Semánticos Relevantes:")
    print(contexto_recuerdos)

    # 5. Se inyecta en el agente:
    llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
    prompt_con_memoria = f"""
Instrucciones del Asistente:
Toma en cuenta las preferencias del usuario:
{contexto_recuerdos}

Pregunta del Usuario: {nueva_consulta}
"""
    respuesta = await llm.complete(prompt_con_memoria)
    print("\nRespuesta del Agente:")
    print(respuesta.content)

asyncio.run(demo_memoria_largo_plazo())
```



## 4. Cuándo Usar Cada Tipo de Memoria

| Dimensión | `ConversationBufferMemory` | `VectorMemory` |
| : | : | : |
| **Persistencia** | Volátil (RAM del proceso) | Persistente (en SQLite / DB) |
| **Horizonte Temporal** | La sesión de chat actual | Sesiones cruzadas (semanas/meses) |
| **Costo Computacional** | \$0 (Manipulación de listas en memoria) | Inferencia de embeddings por cada turno guardado |
| **Riesgo de Context Window** | Nulo (Limitado por `max_messages`) | Nulo (Se inyectan sólo los Top-K recuerdos relevantes) |
| **Caso de Uso Típico** | Chatbots transaccionales simples | Asistentes personales, agentes ejecutivos, soporte multi-sesión |
