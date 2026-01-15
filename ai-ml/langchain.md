# LangChain Guide

LangChain is a framework for developing applications powered by Language Models. It provides the "Glue" to connect LLMs to other data sources and logic.

## Core Concepts

### 1. Chains
The simplest unit. Link a Prompt Template + an LLM.
*   "Take user input" -> "Format into prompt" -> "Send to LLM".

### 2. Agents
The AI decides what to do.
*   In a **Chain**, the sequence is hardcoded.
*   In an **Agent**, the LLM uses a "Reasoning Engine" to decide which Tools to call.

### 3. Memory
LLMs are stateless. LangChain adds memory (ConversationBufferMemory) so the bot remembers "My name is Oomer" from 5 messages ago.

### 4. Retrievers (RAG)
Tools to fetch data from Vector Stores to augment the prompt.

## How to use it (Python)

Library: `langchain`, `langchain-openai`

### Simple Chain Example
```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

# 1. Model
model = ChatOpenAI(model="gpt-4o")

# 2. Prompt
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful assistant."),
    ("user", "{input}")
])

# 3. Parser (Clean output)
parser = StrOutputParser()

# 4. Chain (Using LCEL - LangChain Expression Language)
chain = prompt | model | parser

# 5. Run
print(chain.invoke({"input": "What is LangChain?"}))
```

## Why use it?
*   **Abstraction**: Switching from OpenAI to Anthropic is often just changing one line of code.
*   **Pre-built Tools**: Has built-in integrations for SQL, Google Search, Wikipedia, etc.
*   **Structure**: It enforces good patterns for building complex AI apps.

## Arguments Against (The "Bloat" problem)
*   Some developers find LangChain too complex/abstract for simple tasks.
*   **Alternative**: Writing raw API calls + simple Python functions (like `FastMCP` or standard Pydantic logic) is becoming popular for more control.
