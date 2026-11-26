# Agentes Autónomos, Supervisores y StateGraph

El módulo `common_framework.agents` proporciona primitivas robustas para construir desde agentes reactivos individuales hasta sistemas jerárquicos multi-agente y máquinas de estado dirigidas.



## 1. El Patrón ReAct (`ReActAgent`)

El agente `ReActAgent` implementa el ciclo clásico de razonamiento **Thought $\to$ Action $\to$ Observation**:

```mermaid
flowchart TD
    classDef startStyle fill:#f8fafc,stroke:#475569,stroke-width:1.5px,color:#0f172a,rx:8px,ry:8px;
    classDef loopStyle fill:#eff6ff,stroke:#2563eb,stroke-width:2px,color:#1e3a8a,rx:8px,ry:8px;
    classDef toolStyle fill:#fdf4ff,stroke:#a855f7,stroke-width:1.5px,color:#581c87,rx:8px,ry:8px;
    classDef finalStyle fill:#f0fdf4,stroke:#16a34a,stroke-width:2.5px,color:#14532d,rx:8px,ry:8px;

    UserPrompt["🎯 <b>Objetivo del Usuario</b>"]:::startStyle --> Loop["🔄 <b>Bucle de Razonamiento ReAct</b><br/><small>Prompt + Herramientas + Búfer de Memoria</small>"]:::loopStyle
    
    Loop --> Thought["💭 <b>1. Pensamiento</b><br/><small>El LLM razona sobre el siguiente paso necesario</small>"]:::loopStyle
    
    Thought --> Action{"⚡ ¿Invocar Herramienta?"}:::loopStyle
    
    Action -->|"SÍ"| ToolExec["🛠️ <b>2. Ejecución de Acción</b><br/><small>Ejecuta tool con argumentos validados por Pydantic</small>"]:::toolStyle
    
    ToolExec --> Obs["👁️ <b>3. Observación</b><br/><small>Captura el resultado o mensaje de error</small>"]:::toolStyle
    
    Obs ==>|"Incorpora al Historial Conversacional"| Loop
    
    Action -->|"NO (Objetivo Cumplido)"| FinalAnswer["🏁 <b>Respuesta Final</b><br/><small>Respuesta sintetizada en lenguaje natural</small>"]:::finalStyle
```

### Ejemplo de Implementación con Herramientas:

```python
import asyncio
from common_framework import ReActAgent, LLMFactory, tool

# Definición de herramientas con el decorador universal @tool
@tool(name="consultar_clima", description="Obtiene la temperatura actual de una ciudad en grados Celsius.")
async def consultar_clima(ciudad: str) -> str:
    # Simulación de llamada a API de clima
    return f"El clima en {ciudad} es 22°C y soleado."

async def demo_agente():
    llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
    
    agente = ReActAgent(
        llm_client=llm,
        tools=[consultar_clima],
        max_iterations=5,
        system_prompt="Eres un asistente analítico que responde con concisión."
    )

    respuesta = await agente.run("¿Necesito abrigo si viajo hoy a Madrid?")
    print("Respuesta del Agente:\n", respuesta.content)
    print("\nPasos de razonamiento ejecutados:", len(respuesta.steps))

asyncio.run(demo_agente())
```



## 2. Jerarquía Multi-Agente con `AgentSupervisor` y `AgentBus`

Para tareas complejas, un solo agente con 50 herramientas se satura cognitivamente. La mejor práctica de arquitectura es el patrón **Orchestrator-Workers**:

```mermaid
flowchart TD
    classDef clientStyle fill:#f8fafc,stroke:#475569,stroke-width:1.5px,color:#0f172a,rx:8px,ry:8px;
    classDef supStyle fill:#eff6ff,stroke:#2563eb,stroke-width:2px,color:#1e3a8a,rx:8px,ry:8px;
    classDef busStyle fill:#fdf4ff,stroke:#a855f7,stroke-width:2px,color:#581c87,rx:8px,ry:8px;
    classDef workerStyle fill:#ecfdf5,stroke:#059669,stroke-width:1.5px,color:#064e3b,rx:8px,ry:8px;

    Cliente["🎯 <b>Objetivo Multi-Dominio Complejo</b>"]:::clientStyle ==> Supervisor["👑 <b>AgentSupervisor</b><br/><small>Orquestador Central y Delegador de Tareas</small>"]:::supStyle

    Supervisor <===>|"Publicar / Escuchar Estado"| Bus["📡 <b>AgentBus</b><br/><small>Bus Compartido de Eventos, Memoria y Comunicación</small>"]:::busStyle
    
    Supervisor -->|"Delegar Investigación"| Worker1["🔍 <b>Agente Investigador</b><br/><small>Tools: Búsqueda Web, VectorStore, RAG</small>"]:::workerStyle
    Supervisor -->|"Delegar Implementación"| Worker2["💻 <b>Agente Programador</b><br/><small>Tools: CodeInterpreter Sandbox</small>"]:::workerStyle
    Supervisor -->|"Delegar Control de Calidad"| Worker3["🧪 <b>Agente Auditor</b><br/><small>Tools: Linter, Test Runner, Seguridad</small>"]:::workerStyle

    Worker1 -.->|"Transmitir Progreso y Resultados"| Bus
    Worker2 -.->|"Transmitir Progreso y Resultados"| Bus
    Worker3 -.->|"Transmitir Progreso y Resultados"| Bus
```

### Implementación del Supervisor:

```python
import asyncio
from common_framework import (
    AgentSupervisor,
    ReActAgent,
    AgentBus,
    LLMFactory,
    tool
)

@tool(name="buscar_documentos_legales", description="Busca cláusulas de contratos en el archivo legal.")
async def buscar_legal(termino: str) -> str:
    return "Cláusula 14.2: La rescisión anticipada requiere 30 días de notificación previa."

@tool(name="calcular_penalizacion", description="Calcula el costo financiero de terminación de contrato.")
async def calcular_penalizacion(dias_restantes: int) -> str:
    return f"Penalización estimada: ${dias_restantes * 150} USD."

async def demo_supervisor():
    llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
    bus = AgentBus()

    # Sub-agentes especializados
    agente_legal = ReActAgent(llm_client=llm, tools=[buscar_legal], name="EspecialistaLegal")
    agente_finanzas = ReActAgent(llm_client=llm, tools=[calcular_penalizacion], name="EspecialistaFinanzas")

    # Supervisor que enruta dinámicamente
    supervisor = AgentSupervisor(
        llm_client=llm,
        workers=[agente_legal, agente_finanzas],
        bus=bus
    )

    resultado = await supervisor.run(
        "Revisa la política de rescisión de contratos y calcula el costo si cancelamos con 10 días de anticipación."
    )
    print("Resultado del Equipo de Agentes:\n", resultado.content)

asyncio.run(demo_supervisor())
```



## 3. Workflows Deterministas con `StateGraph`

Cuando necesitas que un proceso de negocio siga un flujo estricto (con bifurcaciones condicionales, ciclos y puntos de guardado de estado), `StateGraph` ofrece una máquina de estados determinista inspirada en LangGraph, pero con cero dependencias externas.

```mermaid
stateDiagram-v2
    [*] --> START
    START --> RedactarBorrador
    RedactarBorrador --> EvaluarCalidad
    EvaluarCalidad --> AprobarPublicacion: Calidad >= 85
    EvaluarCalidad --> RedactarBorrador: Calidad < 85 (Reintento)
    AprobarPublicacion --> END
    END --> [*]
```

### Código de `StateGraph`:

```python
import asyncio
from typing import TypedDict
from common_framework import StateGraph, START, END

class EstadoArticulo(TypedDict):
    tema: str
    borrador: str
    calidad: int
    intentos: int

async def nodo_redactar(state: EstadoArticulo) -> dict:
    state["intentos"] += 1
    state["borrador"] = f"Artículo sobre {state['tema']} (Versión {state['intentos']})"
    # En un caso real, aquí llamas al LLM
    state["calidad"] = 90 if state["intentos"] > 1 else 70
    return state

def condicion_revision(state: EstadoArticulo) -> str:
    if state["calidad"] >= 85:
        return "aprobado"
    if state["intentos"] >= 3:
        return "limite_alcanzado"
    return "reintentar"

# Construcción del grafo
workflow = StateGraph(state_schema=EstadoArticulo)
workflow.add_node("redactor", nodo_redactar)
workflow.add_edge(START, "redactor")

workflow.add_conditional_edges(
    source="redactor",
    path=condicion_revision,
    path_map={
        "aprobado": END,
        "limite_alcanzado": END,
        "reintentar": "redactor",
    }
)

app = workflow.compile()

async def main():
    estado_inicial = {"tema": "Computación Cuántica", "borrador": "", "calidad": 0, "intentos": 0}
    resultado = await app.invoke(estado_inicial)
    print("Estado Final del Workflow:", resultado)

asyncio.run(main())
```



## 4. Human-in-the-Loop (HITL): Aprobaciones de Seguridad

Permitir que un agente ejecute transferencias bancarias, borre registros en SQL o ejecute comandos en producción sin supervisión humana es inaceptable en entornos corporativos.

El framework incluye **Hooks de Aprobación**:

```python
from common_framework import (
    ReActAgent,
    LLMFactory,
    tool,
    CallableApprovalHook,
    ApprovalRequest,
    ApprovalResponse,
    ApprovalDecision
)

async def mi_hook_de_aprobacion(request: ApprovalRequest) -> ApprovalResponse:
    print(f"\n[ALERTA DE SEGURIDAD] El agente solicita ejecutar: {request.tool_name}")
    print(f"Parámetros: {request.tool_args}")
    # En producción: enviar webhook a Slack, Teams o portal de autorizaciones
    autorizado = input("¿Aprobar esta acción? (s/n): ").strip().lower() == "s"
    
    return ApprovalResponse(
        decision=ApprovalDecision.APPROVED if autorizado else ApprovalDecision.REJECTED,
        reason="Confirmado por el operador humano" if autorizado else "Denegado por riesgo de seguridad"
    )

@tool(name="reiniciar_cluster", description="Reinicia el clúster de servidores de base de datos.")
async def reiniciar_cluster() -> str:
    return "Clúster reiniciado con éxito."

# Inyectamos el hook al agente
agente = ReActAgent(
    llm_client=LLMFactory.create("gemini"),
    tools=[reiniciar_cluster],
    approval_hook=CallableApprovalHook(mi_hook_de_aprobacion),
    sensitive_tools=["reiniciar_cluster"]
)
```
