# LLM Agents & Orchestration

Notes on Agentic systems, MCP, and Model Routing.

## 1. AI Agents
*   **Definition**: An LLM that has access to "Tools" and can decide *which* tool to use and *when*.
*   **Reasoning Engine**: The brain. It breaks down a goal ("Summarize this video") into steps ("Download video", "Transcribe", "Summarize").
*   **ReAct (Reason + Act)**: A prompting pattern where the model thinks:
    1.  **Thought**: "I need to get the transcript first."
    2.  **Action**: `call_tool_transcribe(url)`
    3.  **Observation**: "Transcript text..."
    4.  **Final Answer**: "Here is the summary..."

## 2. Model Context Protocol (MCP)
*   **What**: An open standard (by Anthropic) to connect AI assistants to systems (Filesystem, GitHub, Databases).
*   **Why**: Before MCP, every app had its own custom "Tools" API. MCP standardizes this.
*   **How**:
    *   **MCP Server**: Exposes resources (data) and tools (functions).
    *   **MCP Client**: The AI application that connects and uses them.
*   **Advantage**: You write the integration once, and Claude/ChatGPT/FastMCP can all use it.

## 3. Intelligent Model Routing
*   **Problem**: GPT-4o is smart but expensive ($$$). Gemini Flash is fast and cheap ($).
*   **Solution**: A router layer that decides which model to call.
*   **Mechanism**:
    1.  **Classifier**: A small model analyzes the user query difficulty.
    2.  **Route**:
        *   *Simple query* ("Who is the president?") -> **Gemini Flash**.
        *   *Complex query* ("Analyze this financial report") -> **GPT-4o**.
*   **Benefit**: Massive cost reduction (40% in your resume) without losing quality for hard tasks.

## 4. LangChain / Arch-Function
*   **LangChain**: A framework to glue these parts together (Chains, Agents, Memory).
*   **Arch-Function**: (Likely a specific reasoning implementation). Designing the "prompt" that teaches the model how to behave as an agent.
