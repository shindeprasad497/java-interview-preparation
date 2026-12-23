# 02. MCP Wire Flow, A2A Multi-Agent Protocol & Context Engineering

> **Navigation**: [AI Engineering Index](README.md) | [Previous: Vector DBs & HNSW](01_Vector_Databases_HNSW_and_Chunking.md)

---

### Q1. How does MCP (Model Context Protocol) actually communicate under the hood?
**Answer:**
MCP uses **JSON-RPC 2.0** messages over **STDIO** (local process) or **Streamable HTTP / SSE** (remote server):
1. `initialize` handshake exchanges protocol version & capabilities (`tools`, `resources`, `prompts`).
2. `tools/list` returns every tool's name, description, and **JSON Schema**.
3. When the LLM chooses a tool, the host sends `tools/call` with validated arguments.
4. Server executes business logic and returns structured `content` back to the LLM loop.

> [!TIP]
> **Security Rule for Remote MCP Servers:** Always protect Streamable HTTP endpoints with **OAuth2 / Bearer tokens** and scope every tool execution to the authenticated user's tenant/RBAC role — never run shared admin tokens!

> **💡 Simple Explanation:** Think of it like a universal wall outlet that lets your kitchen appliances connect to the power grid regardless of the brand. It provides a standard way for an AI to plug into your data or software tools to get the job done.
>
> **🌍 Real-World Use Case:** A developer uses MCP to let an AI assistant directly query a company database or interact with GitHub issues without writing custom code for every integration.

---

### Q2. MCP vs. A2A (Agent-to-Agent Protocol) — how do they complement each other?
**Answer:**
- **MCP (Vertical):** Connects **one agent → tools, APIs, databases, and resources** (standardized USB-C port for tools).
- **A2A (Horizontal):** Connects **agent ↔ autonomous peer agent** across teams/vendors (capability discovery via Agent Cards, async task delegation, status streaming, artifact exchange).

> [!TIP]
> One crisp interview sentence: **"MCP gives agents hands (tools & data); A2A lets specialized agents collaborate as a team."**

> **💡 Simple Explanation:** MCP is like a worker having their own toolbox to fix things, while A2A is like that same worker calling a specialist colleague in another department to help finish a project. MCP gives the agent skills, and A2A allows them to work as a team.
>
> **🌍 Real-World Use Case:** In a travel app, one agent uses MCP to check flight prices, then uses A2A to pass that data to a hotel-booking agent to complete the entire vacation package for the user.

---

### Q3. What are the 3 Memory Tiers in Context Engineering and why does Prompt Caching matter?
**Answer:**
1. **Working / Short-Term Memory:** Current prompt + sliding window (`MessageWindowChatMemory`).
2. **Episodic Memory:** Summarized past sessions/decisions retrieved by recency & relevance.
3. **Semantic / Long-Term Memory:** Stable facts, user preferences, and company docs inside VectorStore/SQL.

#### Prompt Caching (Prefix Caching):
Keep **static instructions, tool schemas, and shared system context at the very TOP** of the prompt (put dynamic timestamps/user IDs at the bottom!) so providers reuse KV-cache hits — cutting **input token cost by 50–90%** and slashing Time-To-First-Token (TTFT)!

> [!TIP]
> Putting `LocalDateTime.now()` on line 1 of your system prompt **destroys prefix cache hit rate on every single request!** Always append volatile values at the end.

> **💡 Simple Explanation:** Memory tiers are like having a desk for current work, a filing cabinet for past projects, and a library for company manuals. Prompt caching is like keeping your most-used reference book open on your desk so you do not have to walk to the library every five minutes.
>
> **🌍 Real-World Use Case:** By keeping static system instructions at the top of a prompt, a customer support chatbot saves significantly on processing costs and responds much faster during peak traffic periods.
