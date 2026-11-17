# Patrones de Diseño en Sistemas RAG y Agentes

La construcción de software de Inteligencia Artificial mantenible y escalable no requiere inventar nuevos paradigmas oscuros, sino aplicar rigurosamente **patrones de diseño de software consolidados** adaptados a las particularidades de los Modelos de Lenguaje (LLMs) y la recuperación de información.

Este documento cataloga los principales patrones de diseño implementados en **AI RAG Common Framework**.

---

## 1. Patrón Factory y Registry (Fábrica y Registro)

### Problema
El ecosistema de LLMs y modelos de embeddings cambia a gran velocidad. Acoplar el código de negocio a clases concretas como `OpenAIClient` o `GeminiClient` genera deuda técnica masiva y dificulta el testing unitario.

### Solución en el Framework
Separación entre interfaces de abstracción (`BaseLLMClient`, `BaseEmbeddingProvider`) y fábricas unificadas con registro dinámico:

```mermaid
classDiagram
    class BaseLLMClient {
        <<interface>>
        +complete(messages) ChatResponse
        +complete_stream(messages) AsyncIterator
        +complete_structured(messages, model) T
    }
    class LLMFactory {
        +create(provider, model, **kwargs) BaseLLMClient
        +register_provider(name, client_cls)
    }
    class GeminiClient {
        +complete()
    }
    class OpenAIClient {
        +complete()
    }
    class AnthropicClient {
        +complete()
    }

    BaseLLMClient <|-- GeminiClient
    BaseLLMClient <|-- OpenAIClient
    BaseLLMClient <|-- AnthropicClient
    LLMFactory ..> BaseLLMClient : produce
```

### Aplicación Práctica:
```python
from common_framework import LLMFactory, EmbeddingFactory, ToolRegistry

# Creación limpia sin importar SDKs de proveedores
llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
embeddings = EmbeddingFactory.create("gemini")

# Registro dinámico de herramientas
registry = ToolRegistry()
registry.register(mi_funcion_herramienta)
```

---

## 2. Patrón Strategy (Estrategias de Recuperación)

### Problema
Una consulta de usuario no siempre debe procesarse de la misma manera:
- Consultas ambiguas requieren expansión semántica.
- Consultas ultra-cortas necesitan generación de hipótesis.
- Consultas analíticas requieren búsqueda directa en texto completo.

### Solución en el Framework
La familia de estrategias `BaseRetrievalStrategy` permite intercambiar algoritmos en tiempo de ejecución sin alterar el orquestador `RAGEngine`:

```mermaid
flowchart TD
    Engine[RAGEngine] --> Strategy{BaseRetrievalStrategy}
    Strategy --> Direct[DirectStrategy: Búsqueda 1 a 1]
    Strategy --> MultiQuery[MultiQueryStrategy: Expansión N-Variantes]
    Strategy --> HyDE[HyDEStrategy: Documento Hipotético]
```

### Código:
```python
from common_framework import RAGEngine, MultiQueryStrategy, HyDEStrategy, LLMFactory

llm = LLMFactory.create("gemini")

# Intercambiabilidad limpia de algoritmos
estrategia_compleja = MultiQueryStrategy(llm_client=llm, num_queries=4)
estrategia_hipotetica = HyDEStrategy(llm_client=llm)

# El motor RAG acepta cualquier estrategia compatible:
rag = RAGEngine(vector_store=store, llm_client=llm, retrieval_strategy=estrategia_compleja)
```

---

## 3. Patrón Circuit Breaker y Fallback Pool (Tolerancia a Fallos)

### Problema
Las APIs de LLMs sufren intermitencias de red, degradaciones de latencia y errores `HTTP 429 Too Many Requests`. Si una llamada falla, el usuario no debe recibir un error 500.

### Solución en el Framework
`FallbackLLMClient` implementa una lista priorizada de candidatos con degradación elegante (*graceful degradation*):

```mermaid
stateDiagram-v2
    [*] --> PrimaryCandidate: Intento 1 (GPT-4o)
    PrimaryCandidate --> Success: 200 OK
    PrimaryCandidate --> SecondaryCandidate: 429 RateLimit / Timeout
    SecondaryCandidate --> Success: 200 OK (Gemini 2.5 Flash)
    SecondaryCandidate --> TertiaryCandidate: Timeout / Network Error
    TertiaryCandidate --> Success: 200 OK (Ollama Local)
    TertiaryCandidate --> AllFailed: Fallo Total
    Success --> [*]
    AllFailed --> [*]: Lanza AllProvidersFailedError
```

---

## 4. Patrón Proxy y Caching Semántico (`CachedLLMClient`)

### Problema
Los LLMs son costosos y lentos. Dos consultas con palabras distintas pero idéntico significado semántico (*"¿Cómo reseteo mi password?"* vs *"Olvidé mi contraseña, ¿cómo la cambio?"*) no deberían pagar dos veces el costo de inferencia ni esperar 1 segundo cada una.

### Solución en el Framework
El `CachedLLMClient` actúa como un **Proxy Transparente** que envuelve a cualquier `BaseLLMClient`:

```python
from common_framework import CachedLLMClient, SemanticCache, LLMFactory, EmbeddingFactory

base_llm = LLMFactory.create("gemini")
cache = SemanticCache(
    embedding_provider=EmbeddingFactory.create("gemini"),
    similarity_threshold=0.92,
    ttl_seconds=3600
)

# El cliente decorado mantiene la misma interfaz exacta (complete, complete_stream)
cliente = CachedLLMClient(client=base_llm, cache=cache)
```

---

## 5. Patrón Interceptor y Decorator (`@tool` & Human-in-the-Loop)

### Problema
Convertir funciones nativas de Python en herramientas consumibles por LLMs requiere generar esquemas JSON conformes al estándar de OpenAI/Anthropic/MCP, validar tipos en runtime y controlar permisos de ejecución sin llenar el código de boilerplate.

### Solución en el Framework
El decorador `@tool` introspecciona los type hints y docstrings de Python para generar esquemas de forma automática:

```python
from pydantic import Field
from common_framework import tool

@tool(name="transferir_fondos", description="Transfiere saldo entre cuentas bancarias.")
async def transferir_fondos(
    cuenta_origen: str = Field(description="ID de la cuenta emisora"),
    cuenta_destino: str = Field(description="ID de la cuenta receptora"),
    monto: float = Field(gt=0, description="Monto en USD")
) -> str:
    return f"Transferencia de ${monto} a {cuenta_destino} exitosa."
```

Los **Hooks de Aprobación (HITL)** interceptan la ejecución antes de que toque la función real si la herramienta fue catalogada como sensible:

```mermaid
sequenceDiagram
    participant Agent as ReActAgent
    participant Hook as ApprovalHook (HITL)
    participant Operator as Operador Humano / Webhook
    participant Tool as Tool (@tool)

    Agent->>Hook: Solicita ejecución de "transferir_fondos"
    Hook->>Operator: Notificación de autorización requerida
    Operator-->>Hook: Decisión: APROBADO
    Hook->>Tool: Ejecuta la función real
    Tool-->>Agent: Retorna resultado
```

---

## 6. Patrón State Machine y Workflow (`StateGraph`)

### Problema
Para flujos críticos de negocio (onboarding, liquidación de siniestros, auditoría de código), un agente reactivo puramente estocástico es impredecible. Se necesita una máquina de estados determinista.

### Solución en el Framework
`StateGraph` modela procesos como grafos dirigidos donde el estado fluye a través de nodos de transformación y aristas condicionales tipadas:

- **State Schema:** Definido formalmente con `TypedDict` o Pydantic.
- **Nodos:** Funciones asíncronas puras que reciben el estado y retornan un delta.
- **Aristas Condicionales:** Funciones que evalúan el estado y devuelven el siguiente nodo de destino.
- **Inmutabilidad & Checkpointing:** El historial de cada paso se preserva para auditoría y reanudación (*time-travel debugging*).
