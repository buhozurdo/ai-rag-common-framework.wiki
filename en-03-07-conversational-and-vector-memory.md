# Conversational and Vector Memory in Agents

An agent without memory immediately forgets previous turns. An agent with naive memory (accumulating all raw messages) exhausts the model's context window and incurs soaring token costs.

The `common_framework.agents.memory` package solves this via a two-tier memory architecture: **Short-Term Conversational Buffers (Preserving System Prompts)** and **Long-Term Episodic Memory (`VectorMemory` with Associative Semantic Recall)**.

---

## 1. Dual Memory Architecture

```mermaid
flowchart TD
    User["User Interaction"] --> Agent["ReActAgent / AgentSupervisor"]
    
    subgraph ShortTerm ["1. Short-Term Memory (ConversationBufferMemory)"]
        Buffer["In-Memory Sliding Window in RAM (e.g., last 10 messages)"]
        SysPreserve["Guard: The System Prompt is NEVER evicted during trimming"]
    end
    
    subgraph LongTerm ["2. Long-Term Semantic Memory (VectorMemory)"]
        Embedder["Embedding Provider"]
        VStore["Vector Store (SQLite / InMemory)"]
        AssociativeRecall["Semantic Proximity Search (Top-K)"]
    end
    
    Agent <--> ShortTerm
    Agent -- "save_interaction()" --> LongTerm
    LongTerm -- "recall() / get_relevant_context()" --> Agent
```

---

## 2. Short-Term Memory: `ConversationBufferMemory`

`ConversationBufferMemory` maintains recent conversational turns in memory protected by `asyncio.Lock`:

### Key Features:
- **Configurable `max_messages`:** Sets the maximum number of recent messages to retain.
- **System Prompt Preservation:** When trimming older messages, if the first message has `Role.SYSTEM`, **it is never discarded**, preserving core agent instructions while pruning expired dialog history.

```python
import asyncio
from common_framework import ConversationBufferMemory, ChatMessage, Role

async def buffer_demo():
    memory = ConversationBufferMemory(max_messages=4)

    # Add system prompt and dialog turns
    memory.add_system_message("You are an enterprise financial assistant.")
    memory.add_user_message("Hello, what is 10 + 10?")
    memory.add_assistant_message("It is 20.")
    memory.add_user_message("What if I add 5?")
    memory.add_assistant_message("That would be 25.")
    memory.add_user_message("What if I subtract 2?")
    memory.add_assistant_message("That would be 23.")

    # Inspect retained messages:
    messages = await memory.get_messages()
    print(f"Total Retained Messages: {len(messages)}")
    for m in messages:
        print(f"[{m.role.value}]: {m.content}")

asyncio.run(buffer_demo())
```

Output:
```text
Total Retained Messages: 4
[system]: You are an enterprise financial assistant.
[assistant]: That would be 25.
[user]: What if I subtract 2?
[assistant]: That would be 23.
```

---

## 3. Long-Term Episodic Memory: `VectorMemory`

`VectorMemory` extends `ConversationBufferMemory`, enabling an agent to **recall facts from interactions that happened days, weeks, or months ago** by retrieving only the past turns relevant to the current topic.

### Key Methods:
- `save_interaction(user_input, assistant_output, metadata=None)`: Appends the turn to the short-term buffer and indexes its embedding into the vector store.
- `recall(query, top_k=3)`: Retrieves the past turns with highest semantic proximity as a list of `Document` objects.
- `get_relevant_context(query, top_k=3)`: Formats recalled memories into a clean markdown block ready to inject into the agent prompt.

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

async def long_term_memory_demo():
    embedder = EmbeddingFactory.create("gemini")
    store = SQLiteVectorStore("agent_memories.db", embedding_provider=embedder)
    await store.initialize()

    # 1. Instantiate vector memory under a user-specific collection
    memory = VectorMemory(
        vector_store=store,
        embedding_provider=embedder,
        collection="user_alex_memories",
        max_messages=6
    )

    # 2. Simulate past sessions where user stated preferences:
    await memory.save_interaction(
        user_input="My favorite programming language is Rust and I dislike JavaScript.",
        assistant_output="Understood Alex, I will remember that you prefer Rust and avoid JS.",
        metadata={"date": "2026-10-01"}
    )
    await memory.save_interaction(
        user_input="I have a golden retriever named Max.",
        assistant_output="Max sounds wonderful!",
        metadata={"date": "2026-10-05"}
    )

    # 3. Days later, user asks a question with zero explicit context:
    new_query = "What language would you recommend for building an ultra-fast microservice?"
    
    # 4. Associative recall retrieves relevant past facts:
    memory_context = await memory.get_relevant_context(new_query, top_k=1)
    print("Retrieved Associative Memory:")
    print(memory_context)

    # 5. Inject into LLM prompt:
    llm = LLMFactory.create("gemini", model="gemini-2.5-flash")
    prompt_with_memory = f"""
System Instructions:
Take into account the user's past preferences:
{memory_context}

User Query: {new_query}
"""
    response = await llm.complete(prompt_with_memory)
    print("\nAgent Response:")
    print(response.content)

asyncio.run(long_term_memory_demo())
```

---

## 4. Memory Strategy Comparison

| Dimension | `ConversationBufferMemory` | `VectorMemory` |
| :--- | :--- | :--- |
| **Persistence** | Volatile (Process RAM) | Persistent (SQLite / Database) |
| **Time Horizon** | Current active session | Cross-session (weeks/months) |
| **Compute Overhead** | \$0 (In-memory list slicing) | Incurs embedding inference on each saved turn |
| **Context Window Impact** | Zero (Strictly bounded by `max_messages`) | Zero (Only Top-K relevant memories are injected) |
| **Primary Use Case** | Simple transactional chatbots | Executive assistants, customer support agents |
