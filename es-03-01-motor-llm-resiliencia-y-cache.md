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
    classDef req fill:#f8fafc,stroke:#64748b,stroke-width:1.5px,color:#0f172a,rx:8px,ry:8px;
    classDef cand1 fill:#eff6ff,stroke:#3b82f6,stroke-width:2px,color:#1e40af,rx:8px,ry:8px;
    classDef cand2 fill:#ecfdf5,stroke:#10b981,stroke-width:2px,color:#065f46,rx:8px,ry:8px;
    classDef cand3 fill:#fffbeb,stroke:#f59e0b,stroke-width:2px,color:#92400e,rx:8px,ry:8px;
    classDef ok fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d,rx:8px,ry:8px;

    Solicitud["📥 <b>Petición del Usuario</b>"]:::req --> Primary["🥇 <b>Primario: OpenAI</b><br/><small>gpt-4o-mini</small>"]:::cand1
    Primary -->|"⚡ 200 OK"| Retorno["✅ <b>Respuesta Exitosa</b><br/><small>Retorno Inmediato</small>"]:::ok

    Primary -.->|"HTTP 429 / 5xx"| Fallback1["🥈 <b>Fallback 1: Gemini</b><br/><small>gemini-2.5-flash</small>"]:::cand2
    Fallback1 -->|"⚡ 200 OK"| Retorno

    Fallback1 -.->|"Timeout / Error"| Fallback2["🥉 <b>Fallback 2: Ollama</b><br/><small>llama3.2 (Local/Offline)</small>"]:::cand3
    Fallback2 -->|"⚡ 200 OK"| Retorno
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
    classDef startStyle fill:#f8fafc,stroke:#64748b,stroke-width:1.5px,color:#0f172a,rx:8px,ry:8px;
    classDef fastHit fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d,rx:8px,ry:8px;
    classDef semHit fill:#ecfdf5,stroke:#059669,stroke-width:2px,color:#064e3b,rx:8px,ry:8px;
    classDef checkStyle fill:#e0f2fe,stroke:#0284c7,stroke-width:1.5px,color:#0369a1,rx:8px,ry:8px;
    classDef missStyle fill:#fee2e2,stroke:#dc2626,stroke-width:1.5px,color:#7f1d1d,rx:8px,ry:8px;
    classDef saveStyle fill:#fefce8,stroke:#ca8a04,stroke-width:1.5px,color:#713f12,rx:8px,ry:8px;

    Prompt["📥 <b>Consulta / Prompt Entrante</b>"]:::startStyle --> ExactCheck{"¿Coincidencia Exacta en _exact_index?"}:::checkStyle

    ExactCheck -->|"⚡ SÍ (Exact Hit)"| ExactHit["🚀 <b>FAST-PATH HIT: Retorno Inmediato de RAM</b><br/><small>Latencia < 0.005 ms • $0.00 Coste (Sin cómputo de embedding)</small>"]:::fastHit

    ExactCheck -->|"NO"| Embed["📐 <b>Calcular Embedding de la Consulta</b><br/><small>Codificación vectorial vía Embedder</small>"]:::checkStyle

    Embed --> CosineCheck{"¿Similitud Coseno ≥ Umbral (ej. 0.92)?"}:::checkStyle

    CosineCheck -->|"⚡ SÍ (Semantic Hit)"| SemanticHit["🎯 <b>SEMANTIC HIT: Retorno desde Memoria RAM</b><br/><small>Latencia < 1.5 ms • $0.00 Coste de LLM</small>"]:::semHit

    CosineCheck -->|"NO (Cache Miss)"| LLMCall["☁️ <b>CACHE MISS: Llamada de Red al Proveedor LLM</b><br/><small>Latencia ~600-1200 ms • Coste estándar de tokens</small>"]:::missStyle

    LLMCall --> SaveCache["💾 <b>Almacenar en SemanticCache</b><br/><small>Actualiza exact_index y espacio vectorial con LRU / TTL</small>"]:::saveStyle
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
