# Motor LLM: Resiliencia, Fallbacks y Cache Semántico

El módulo `common_framework.core` provee una capa de abstracción unificada, asíncrona y de ultra-baja latencia para interactuar con cualquier proveedor de Modelos de Lenguaje (LLM).



## 1. Instanciación Agnóstica con `LLMFactory`

El framework soporta los principales proveedores de LLM sin que tu código quede acoplado a un SDK propietario:

```python
from common_framework import LLMFactory

# Google Gemini (Ultrarrápido y económico)
gemini_client = LLMFactory.create("gemini", model="gemini-2.5-flash")

# OpenAI
openai_client = LLMFactory.create("openai", model="gpt-4o-mini")

# Anthropic Claude
claude_client = LLMFactory.create("anthropic", model="claude-3-5-sonnet-20241022")

# Modelos locales o auto-hospedados (Ollama / vLLM / DeepSeek)
local_client = LLMFactory.create(
    "ollama",
    model="llama3.2:latest",
    base_url="http://localhost:11434"
)
```



## 2. Salidas Estructuradas Nativas con Pydantic

El LLM puede retornar directamente instancias tipadas de Pydantic validadas en runtime:

```python
import asyncio
from pydantic import BaseModel, Field
from common_framework import LLMFactory, ChatMessage, Role

class AnalisisSentimiento(BaseModel):
    sentimiento: str = Field(description="positivo, neutral o negativo")
    confianza: float = Field(ge=0.0, le=1.0, description="Puntaje de 0 a 1")
    aspectos_clave: list[str] = Field(description="Aspectos mencionados")

async def extraer():
    client = LLMFactory.create("gemini", model="gemini-2.5-flash")
    
    mensaje = ChatMessage(
        role=Role.USER,
        content="El soporte al cliente fue veloz, pero el precio del producto es muy elevado."
    )
    
    # Inferencia con structured output garantizado (client.structured_complete o client.complete_structured)
    resultado: AnalisisSentimiento = await client.structured_complete(
        messages=[mensaje],
        response_model=AnalisisSentimiento
    )
    
    print(f"Sentimiento: {resultado.sentimiento}")
    print(f"Confianza: {resultado.confianza}")
    print(f"Aspectos: {resultado.aspectos_clave}")

asyncio.run(extraer())
```



## 3. Tolerancia a Fallos con `FallbackLLMClient`

En producción, depender de un solo proveedor de IA es una receta para el desastre (errores 429 Rate Limits, caídas globales, cuotas agotadas). `FallbackLLMClient` implementa una cadena de conmutación automática (*failover*):

```mermaid
flowchart LR
    Solicitud[Petición] --> Primary["Candidato 1: OpenAI (gpt-4o)"]
    Primary -- "429 RateLimit o 500 Error" --> Fallback1["Candidato 2: Gemini (2.5-flash)"]
    Fallback1 -- "Timeout / Error" --> Fallback2["Candidato 3: Ollama Local (Offline)"]
    Primary -- Éxito --> Retorno[Respuesta OK]
    Fallback1 -- Éxito --> Retorno
    Fallback2 -- Éxito --> Retorno
```

### Implementación en Código:

```python
import asyncio
from common_framework import (
    LLMFactory,
    FallbackLLMClient,
    ChatMessage,
    Role,
)

async def llamada_resiliente():
    # 1. Definimos los candidatos en orden de prioridad
    c1 = LLMFactory.create("openai", model="gpt-4o-mini")
    c2 = LLMFactory.create("gemini", model="gemini-2.5-flash")
    c3 = LLMFactory.create("ollama", model="llama3.2:latest")

    # 2. El cliente Fallback intentará secuencialmente
    cliente_resiliente = FallbackLLMClient(candidates=[c1, c2, c3])

    respuesta = await cliente_resiliente.complete([
        ChatMessage(role=Role.USER, content="Explica en una frase qué es un Deadlock.")
    ])

    print("Respuesta:", respuesta.content)
    print("Tokens usados:", respuesta.usage.total_tokens)

asyncio.run(llamada_resiliente())
```



## 4. Streaming en Tiempo Real (Server-Sent Events)

Para experiencias de usuario conversacionales y dashboards interactivos, el framework soporta streaming de tokens asíncrono:

```python
import asyncio
from common_framework import LLMFactory, ChatMessage, Role

async def stream_respuesta():
    client = LLMFactory.create("gemini", model="gemini-2.5-flash")
    
    mensajes = [ChatMessage(role=Role.USER, content="Escribe un haiku sobre Kubernetes.")]
    
    print("Tokens en vivo: ", end="", flush=True)
    async for chunk in client.complete_stream(mensajes):
        print(chunk.delta, end="", flush=True)
    print()

asyncio.run(stream_respuesta())
```



## 5. `SemanticCache`: Reducción Masiva de Costes y Latencia

El `SemanticCache` no busca coincidencias de texto exactas (*exact string match*), sino **proximidad de significado semántico**.

Si un usuario pregunta:
1. *"¿Cómo solicito vacaciones?"* (Cuesta \$0.002 y tarda 850ms).
2. Otro usuario pregunta: *"¿Cuáles son los pasos para pedir mis días libres?"*

El `SemanticCache` detecta que la similitud de los embeddings supera el umbral configurado (ej. `threshold=0.92`) y retorna la respuesta previa en **1.5 milisegundos a coste cero**.

```mermaid
flowchart TD
    Prompt[Nuevo Prompt] --> Embed[Calcula Embedding del Prompt]
    Embed --> Cosine{Similitud Coseno >= 0.92 con entradas previas?}
    Cosine -- Sí --> CacheHit["CACHE HIT: Retorna respuesta de RAM (< 2ms, $0)"]
    Cosine -- No --> LLMCall["CACHE MISS: Llamada al LLM Provider"]
    LLMCall --> SaveCache["Guarda entrada en Cache con TTL y LRU Eviction"]
```

### Configuración del Cache Semántico:

```python
import asyncio
from common_framework import (
    LLMFactory,
    EmbeddingFactory,
    SemanticCache,
    CachedLLMClient,
    ChatMessage,
    Role,
)

async def demo_cache():
    llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
    embedder = EmbeddingFactory.create("gemini")

    # Inicializamos el cache con TTL de 1 hora y umbral de similitud de 0.92
    cache = SemanticCache(
        embedding_provider=embedder,
        similarity_threshold=0.92,
        ttl_seconds=3600,
        max_entries=1000
    )

    cliente_con_cache = CachedLLMClient(client=llm, cache=cache)

    p1 = [ChatMessage(role=Role.USER, content="¿Cuál es la capital de Francia?")]
    p2 = [ChatMessage(role=Role.USER, content="Dime cuál es la capital de la nación francesa")]

    # Primera llamada: va a la red (Cache Miss)
    r1 = await cliente_con_cache.complete(p1)
    print(f"Llamada 1 (Miss): {r1.content} | Latencia normal")

    # Segunda llamada: servida desde memoria (Cache Hit)
    r2 = await cliente_con_cache.complete(p2)
    print(f"Llamada 2 (Hit semántico): {r2.content} | Latencia sub-milisegundo")

asyncio.run(demo_cache())
```
