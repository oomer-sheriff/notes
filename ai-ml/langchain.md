# LangChain, LangGraph & Llama (Deep Dive)

A comprehensive guide to building modern AI Agents.

## 1. LangChain Core (LCEL)

The "Glue" code. Modern LangChain uses **LCEL (LangChain Expression Language)**, a declarative way to pipe components.

### Syntax
`chain = Prompt | Model | OutputParser`

*   **Runnable**: Every object (Prompt, Model, Retriever) is a `Runnable`.
*   **Protocol**: All Runnables implement `.invoke()`, `.batch()`, and `.stream()`.

### Example: RAG Chain
```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough
from langchain_community.llms import Ollama

# 1. Models
model = Ollama(model="llama3")

# 2. Components
prompt = ChatPromptTemplate.from_template("Answer this: {question}")
parser = StrOutputParser()

# 3. Chain (Pipe Operator)
chain = (
    {"question": RunnablePassthrough()} 
    | prompt 
    | model 
    | parser
)

# 4. Run
print(chain.invoke("What is the capital of France?"))
```

## 2. LangGraph (The Agent Orchestrator)

LangChain `Agents` were confusing (random loops). **LangGraph** fixes this by treating Agents as **State Machines** (Graphs).

### Core Concepts
1.  **State**: A typed dictionary (e.g., `TypedDict`) that holds the conversation memory.
2.  **Nodes**: Python functions that perform work (`call_llm`, `run_tool`). They receive State and return *updates* to State.
3.  **Edges**: logic to move between nodes.
    *   **Conditional Edge**: "If output contains 'search', go to ToolNode. Else go to End."

### Code Example: Simple ReAct Agent

```python
from typing import TypedDict, Annotated, List
from langgraph.graph import StateGraph, END
import operator

# 1. Define State
class AgentState(TypedDict):
    messages: Annotated[List[str], operator.add] # Append logic

# 2. Define Nodes
def call_model(state):
    # Call Llama 3
    response = model.invoke(state['messages'])
    return {"messages": [response]}

def call_tool(state):
    # Execute Python function
    result = "Search Result: 42"
    return {"messages": [result]}

def should_continue(state):
    last_message = state['messages'][-1]
    if "tool_call" in last_message:
        return "tools"
    return "end"

# 3. Build Graph
workflow = StateGraph(AgentState)

workflow.add_node("agent", call_model)
workflow.add_node("tools", call_tool)

workflow.set_entry_point("agent")

workflow.add_conditional_edges(
    "agent",
    should_continue,
    {
        "tools": "tools",
        "end": END
    }
)
workflow.add_edge("tools", "agent") # Loop back after tool usage

app = workflow.compile()

# 4. Run
app.invoke({"messages": ["What is the weather?"]})
```

## 3. Llama 3 (The Brain)

Meta's Llama 3 is the state-of-the-art Open Source LLM.

### Running it Locally (Ollama)
The easiest way to run Llama 3 on Linux/Mac.

1.  **Install**: `curl -fsSL https://ollama.com/install.sh | sh`
2.  **Run**: `ollama run llama3`
3.  **LangChain Integration**:
    ```python
    from langchain_community.chat_models import ChatOllama

    chat = ChatOllama(model="llama3", temperature=0)
    response = chat.invoke("Tell me a joke")
    ```

### LlamaIndex (The Data Framework)
*While LangChain focuses on "Compute/Action" (Agents), LlamaIndex focuses on "Data/Retrieval" (RAG).*

*   **Index**: Transforms your PDFs/SQL into optimized structures (VectorStoreIndex, SummaryIndex).
*   **Query Engine**: `index.as_query_engine()`.

**When to use which?**
*   **Complex RAG**: Use **LlamaIndex**. (Better parsers, query strategies).
*   **Complex Agents**: Use **LangGraph**. (Better state management).
*   **Both**: You can use LlamaIndex as a *Tool* inside a LangGraph agent.
