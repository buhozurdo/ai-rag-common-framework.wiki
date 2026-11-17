Cuando los casos de uso trascienden las preguntas y respuestas simples, los sistemas de IA requieren agentes capaces de planificar, descomponer metas complejas, interactuar con herramientas y colaborar entre sí.

Este documento analiza las diferentes **topologías de orquestación de agentes** disponibles en el framework, sus modelos de comunicación y las estrategias arquitectónicas para mitigar fallos estocásticos.

## 1. Topologías de Orquestación Soportadas

El framework provee cuatro topologías de orquestación claramente diferenciadas:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                        TOPOLOGÍAS DE ORQUESTACIÓN DE AGENTES                           │
└────────────────────────────────────────────────────────────────────────────────────────┘

 [1. ReAct Simple]         [2. Supervisor-Workers]       [3. Directed StateGraph]
     ┌───────────┐                 ┌────────────┐                ┌───────┐
     │  Thought  │                 │ Supervisor │                │ NodeA │
     └─────┬─────┘                 └─────┬──────┘                └───┬───┘
           ▼                             ▼                           ▼
     ┌───────────┐            ┌──────────┴──────────┐            ┌───────┐
     │  Action   │            ▼                     ▼            │ NodeB │◄──(Condición)
     └─────┬─────┘       ┌───────────┐        ┌───────────┐      └───┬───┘
           ▼             │ Worker 1  │        │ Worker 2  │          ▼
     ┌───────────┐       │ (Search)  │        │  (Coder)  │      ┌───────┐
     │Observation│       └───────────┘        └───────────┘      │  END  │
     └───────────┘                                               └───────┘
```

### Topología 1: Agente Reactivo Individual (`ReActAgent`)
- **Cuándo usarlo:** Tareas lineales donde un único agente necesita interactuar con entre 1 y 5 herramientas bien delimitadas (ej. buscar en Wikipedia, calcular un descuento, consultar un clima).
- **Mecanismo:** Bucle de iteración simple `max_iterations=N` gobernado por prompting estructurado.

### Topología 2: Supervisor Jerárquico (`AgentSupervisor`)
- **Cuándo usarlo:** Procesos donde se requiere especialización de dominio. Un agente generalista (*Supervisor*) analiza la meta del usuario, descompone el problema en sub-tareas y delega la ejecución a trabajadores especializados (*Workers*).
- **Mecanismo:** El supervisor planifica y selecciona el siguiente trabajador en runtime. Los trabajadores ejecutan sus herramientas y devuelven su conclusión al supervisor.

### Topología 3: Grafo de Estados Determinista (`StateGraph`)
- **Cuándo usarlo:** Procesos de negocio empresariales regulados con flujos estrictos (auditorías, flujos de aprobación, generación y validación de código con pruebas).
- **Mecanismo:** Máquina de estados finitos dirigida. Soporta topologías cíclicas (bucles de reintento con parada por condición) y acíclicas (DAGs).


## 2. Modelos de Comunicación entre Agentes

El framework implementa dos modelos de intercambio de datos:

### A. Bus de Estado Compartido (`AgentBus`)
En la arquitectura `AgentSupervisor`, los agentes no se envían mensajes punto a punto de forma desordenada. En su lugar, publican eventos y leen del bus unificado `AgentBus`:
- **Transparencia Total:** Toda acción, pensamiento y observación queda registrada en el log central.
- **Auditoría:** Se puede inspeccionar el estado exacto del sistema en el instante en que un trabajador ejecutó una acción.

### B. State Delta Passing (`StateGraph`)
En `StateGraph`, la comunicación se produce a través de un esquema de estado tipado inmutable. Cada nodo recibe el estado actual, ejecuta su lógica y retorna únicamente un diccionario con las modificaciones (*delta*):
```python
# El nodo sólo actualiza los campos que le corresponden
async def nodo_validador(state: EstadoRevision) -> dict:
    es_valido = len(state["codigo"]) > 0 and "def " in state["codigo"]
    return {"aprobado": es_valido, "intentos": state["intentos"] + 1}
```


## 3. Modos de Fallo Típicos y Mitigaciones del Framework

Los agentes autónomos pueden fallar de maneras impredecibles si no están rodeados de guardrails arquitectónicos. A continuación se detallan las defensas implementadas:

| Modo de Fallo | Manifestación | Mitigación Arquitectónica en el Framework |
| :--- | :--- | :--- |
| **Bucle Infinito (Runaway Loop)** | El modelo sigue pensando o llamando a la misma herramienta indefinidamente. | Parada estricta por `max_iterations` configurado por defecto (lanza advertencia o retorna estado parcial estructurado). |
| **Alucinación de Argumentos de Herramientas** | El LLM inventa tipos de datos o campos inexistentes al llamar a una API. | Validación en tiempo de ejecución con esquemas Pydantic V2 generados por `@tool`. Si el argumento no cumple el tipo, se retorna el error de validación al agente para que lo corrija. |
| **Explosión de Ventana de Contexto** | Tras muchas iteraciones, el historial excede el límite del modelo provocando error de tokens. | Memorias compactables (`ConversationBufferMemory(max_token_limit=...)`) y almacenamiento a largo plazo con `VectorMemory`. |
| **Caída de Proveedor de LLM en Mitad del Workflow** | El proveedor principal responde 503 o 429 tras 4 pasos completados. | Inyección de `FallbackLLMClient` en los agentes: conmuta de proveedor sin perder el historial acumulado en el bucle. |
| **Acciones Irreversibles No Autorizadas** | El agente decide borrar una base de datos o emitir un pago no planificado. | Hooks de autorización humana (**Human-in-the-Loop**) que pausan el proceso hasta confirmación explícita. |


## 4. Cuadro Comparativo de Topologías

| Característica | ReActAgent | AgentSupervisor | StateGraph |
| :--- | :---: | :---: | :---: |
| **Naturaleza del Flujo** | Estocástico / Autónomo | Jerárquico / Distribuido | Determinista / Semi-estocástico |
| **Complejidad de Configuración** | Muy Baja | Media | Media-Alta |
| **Tolerancia a Ambigüedad** | Alta | Muy Alta | Media |
| **Reproducibilidad y Auditoría** | Media | Alta | Máxima (Checkpoints) |
| **Idóneo para** | Búsquedas, tareas puntuales | Investigación multi-dominio | Procesos de negocio regulados |
