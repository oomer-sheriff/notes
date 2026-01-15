# Model Context Protocol (MCP) Guide

MCP is an open standard developed by Anthropic to solving the "Many Integrations" problem in AI. It standardizes how AI assistants connect to the systems where data lives.

## The Problem
Every AI app (Claude, ChatGPT, IDEs) needs to connect to data sources (GitHub, Google Drive, PostgreSQL, Slack).
*   **Before MCP**: "I need to write a Slack integration for Claude. Now I need to write one for VS Code. Now one for..."
*   **With MCP**: "I write an MCP Server for Slack once. Claude, VS Code, and others can all use it."

## Core Components

### 1. MCP Server
A lightweight program that exposes data or tools.
*   **Resources**: Passive data (e.g., Reading a file, fetching a database row).
*   **Tools**: Executable functions (e.g., "Create GitHub Issue", "Send Slack Message").
*   **Prompts**: Reusable prompt templates.

### 2. MCP Client
The application that "talks" to the user (e.g., Claude Desktop App, Zed Editor, or your own Python script). It connects to MCP Servers to give the AI powers.

## How to use it (Python)

Library: `fastmcp` (Simplest way to build servers).

```python
from fastmcp import FastMCP

# 1. Create Server
mcp = FastMCP("My Utilities")

# 2. Expose a Tool
@mcp.tool()
def add_two_numbers(a: int, b: int) -> int:
    """Adds two numbers together."""
    return a + b

@mcp.tool()
def fetch_weather(city: str) -> str:
    """Get the weather for a city."""
    return f"The weather in {city} is Sunny."

# 3. Run
if __name__ == "__main__":
    mcp.run()
```

When an AI connects to this server, it will "see" `fetch_weather` as a tool it can call.

## Why use it?
*   **Eco-system**: You stop building custom connectors.
*   **Security**: The server runs locally or in your controlled environment. The AI only gets what you explicitly expose.
*   **Interoperability**: Switch LLMs or Clients without rewriting your integrations.
