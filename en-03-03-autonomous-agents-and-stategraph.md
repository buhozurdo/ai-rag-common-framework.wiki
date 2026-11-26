# Autonomous Agents, Supervisors, and StateGraph

The `common_framework.agents` package delivers robust primitives for building everything from single reactive tool-using agents to hierarchical multi-agent teams and deterministic directed state machines.

---

## 1. The ReAct Pattern (`ReActAgent`)

`ReActAgent` executes the foundational **Thought $\to$ Action $\to$ Observation** reasoning cycle:

```mermaid
flowchart TD
    classDef startStyle fill:#f8fafc,stroke:#475569,stroke-width:1.5px,color:#0f172a,rx:8px,ry:8px;
    classDef loopStyle fill:#eff6ff,stroke:#2563eb,stroke-width:2px,color:#1e3a8a,rx:8px,ry:8px;
    classDef toolStyle fill:#fdf4ff,stroke:#a855f7,stroke-width:1.5px,color:#581c87,rx:8px,ry:8px;
    classDef finalStyle fill:#f0fdf4,stroke:#16a34a,stroke-width:2.5px,color:#14532d,rx:8px,ry:8px;

    UserPrompt["🎯 <b>User Goal / Task</b>"]:::startStyle --> Loop["🔄 <b>ReAct Reasoning Loop</b><br/><small>Prompt + Tools + Memory Buffer</small>"]:::loopStyle
    
    Loop --> Thought["💭 <b>1. Thought Step</b><br/><small>LLM reasons about next required step</small>"]:::loopStyle
    
    Thought --> Action{"⚡ Invoke Tool?"}:::loopStyle
    
    Action -->|"YES"| ToolExec["🛠️ <b>2. Action Execution</b><br/><small>Run tool with schema-validated JSON args</small>"]:::toolStyle
    
    ToolExec --> Obs["👁️ <b>3. Observation</b><br/><small>Capture execution output / error</small>"]:::toolStyle
    
    Obs ==>|"Append to Conversation History"| Loop
    
    Action -->|"NO (Goal Achieved)"| FinalAnswer["🏁 <b>Final Answer</b><br/><small>Synthesized natural language response</small>"]:::finalStyle
```

### Tool Definition and Execution:

```python
import asyncio
from common_framework import ReActAgent, LLMFactory, tool

# Universal @tool decorator creates standard JSON schemas via Pydantic
@tool(name="get_weather", description="Retrieves current weather for a city in Celsius.")
async def get_weather(city: str) -> str:
    return f"The weather in {city} is 22°C and sunny."

async def agent_demo():
    llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
    
    agent = ReActAgent(
        llm_client=llm,
        tools=[get_weather],
        max_iterations=5,
        system_prompt="You are a concise analytical assistant."
    )

    response = await agent.run("Do I need a heavy coat if I travel to Madrid today?")
    print("Agent Response:\n", response.content)
    print("\nReasoning Steps Taken:", len(response.steps))

asyncio.run(agent_demo())
```

---

## 2. Multi-Agent Hierarchy: `AgentSupervisor` and `AgentBus`

For multi-domain workloads, a single agent with 50 tools experiences cognitive overload. The recommended pattern is **Orchestrator-Workers**:

```mermaid
flowchart TD
    classDef clientStyle fill:#f8fafc,stroke:#475569,stroke-width:1.5px,color:#0f172a,rx:8px,ry:8px;
    classDef supStyle fill:#eff6ff,stroke:#2563eb,stroke-width:2px,color:#1e3a8a,rx:8px,ry:8px;
    classDef busStyle fill:#fdf4ff,stroke:#a855f7,stroke-width:2px,color:#581c87,rx:8px,ry:8px;
    classDef workerStyle fill:#ecfdf5,stroke:#059669,stroke-width:1.5px,color:#064e3b,rx:8px,ry:8px;

    Client["🎯 <b>Complex Multi-Domain Task</b>"]:::clientStyle ==> Supervisor["👑 <b>AgentSupervisor</b><br/><small>Central Orchestrator & Task Delegator</small>"]:::supStyle

    Supervisor <===>|"Publish / Subscribe State"| Bus["📡 <b>AgentBus</b><br/><small>Shared Event, Memory & Communication Bus</small>"]:::busStyle
    
    Supervisor -->|"Delegate Research"| Worker1["🔍 <b>Researcher Agent</b><br/><small>Tools: WebSearch, VectorStore, RAG</small>"]:::workerStyle
    Supervisor -->|"Delegate Implementation"| Worker2["💻 <b>Coder Agent</b><br/><small>Tools: CodeInterpreter Sandbox</small>"]:::workerStyle
    Supervisor -->|"Delegate Quality Gate"| Worker3["🧪 <b>Reviewer Agent</b><br/><small>Tools: Linter, Test Runner, Security Audit</small>"]:::workerStyle

    Worker1 -.->|"Stream Progress & Results"| Bus
    Worker2 -.->|"Stream Progress & Results"| Bus
    Worker3 -.->|"Stream Progress & Results"| Bus
```

### Supervisor Implementation:

```python
import asyncio
from common_framework import (
    AgentSupervisor,
    ReActAgent,
    AgentBus,
    LLMFactory,
    tool
)

@tool(name="search_legal_clauses", description="Searches enterprise contracts for legal terms.")
async def search_legal(term: str) -> str:
    return "Clause 14.2: Early contract termination requires 30 days prior written notice."

@tool(name="calculate_penalty", description="Calculates financial penalties for contract cancellation.")
async def calculate_penalty(days_remaining: int) -> str:
    return f"Estimated penalty: ${days_remaining * 150} USD."

async def supervisor_demo():
    llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
    bus = AgentBus()

    # Specialized workers
    legal_worker = ReActAgent(llm_client=llm, tools=[search_legal], name="LegalSpecialist")
    finance_worker = ReActAgent(llm_client=llm, tools=[calculate_penalty], name="FinanceSpecialist")

    # Central orchestrator
    supervisor = AgentSupervisor(
        llm_client=llm,
        workers=[legal_worker, finance_worker],
        bus=bus
    )

    result = await supervisor.run(
        "Check contract termination terms and compute penalty cost if we cancel with 10 days notice."
    )
    print("Multi-Agent Team Result:\n", result.content)

asyncio.run(supervisor_demo())
```

---

## 3. Deterministic Workflows with `StateGraph`

When business logic requires strict branching, cyclic retry loops, and step checkpoints, `StateGraph` provides a zero-dependency deterministic state machine:

```mermaid
stateDiagram-v2
    [*] --> START
    START --> DraftArticle
    DraftArticle --> EvaluateQuality
    EvaluateQuality --> ApprovePublication: Quality >= 85
    EvaluateQuality --> DraftArticle: Quality < 85 (Retry Loop)
    ApprovePublication --> END
    END --> [*]
```

### `StateGraph` Implementation:

```python
import asyncio
from typing import TypedDict
from common_framework import StateGraph, START, END

class ArticleState(TypedDict):
    topic: str
    draft: str
    quality_score: int
    attempts: int

async def write_node(state: ArticleState) -> dict:
    state["attempts"] += 1
    state["draft"] = f"Article regarding {state['topic']} (v{state['attempts']})"
    state["quality_score"] = 90 if state["attempts"] > 1 else 70
    return state

def review_condition(state: ArticleState) -> str:
    if state["quality_score"] >= 85:
        return "approved"
    if state["attempts"] >= 3:
        return "limit_reached"
    return "retry"

workflow = StateGraph(state_schema=ArticleState)
workflow.add_node("writer", write_node)
workflow.add_edge(START, "writer")

workflow.add_conditional_edges(
    source="writer",
    path=review_condition,
    path_map={
        "approved": END,
        "limit_reached": END,
        "retry": "writer",
    }
)

app = workflow.compile()

async def main():
    initial_state = {"topic": "Quantum Computing", "draft": "", "quality_score": 0, "attempts": 0}
    final_state = await app.invoke(initial_state)
    print("Final Workflow State:", final_state)

asyncio.run(main())
```

---

## 4. Human-in-the-Loop (HITL) Security Hooks

Allowing autonomous agents to initiate irreversible actions (financial wires, deleting database records, executing shell scripts) without human authorization is unsafe.

Inject **Approval Hooks**:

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

async def operator_approval_hook(request: ApprovalRequest) -> ApprovalResponse:
    print(f"\n[SECURITY INTERCEPT] Agent requested execution: {request.tool_name}")
    print(f"Arguments: {request.tool_args}")
    # In production: dispatch webhook to Slack, Teams, or an authorization dashboard
    approved = input("Approve tool execution? (y/n): ").strip().lower() == "y"
    
    return ApprovalResponse(
        decision=ApprovalDecision.APPROVED if approved else ApprovalDecision.REJECTED,
        reason="Approved by human operator" if approved else "Rejected by operator"
    )

@tool(name="restart_database_cluster", description="Restarts primary database instances.")
async def restart_cluster() -> str:
    return "Database cluster restarted successfully."

agent = ReActAgent(
    llm_client=LLMFactory.create("gemini"),
    tools=[restart_cluster],
    approval_hook=CallableApprovalHook(operator_approval_hook),
    sensitive_tools=["restart_database_cluster"]
)
```
