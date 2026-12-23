# AI Engineering — Quick Revision Cheat Sheet

> **Navigation**: [Section Index](README.md) | [Master Index](../README.md) | [Master Quick Revision](../QUICK_REVISION.md)

Fast pre-interview revision card distilled from all **4 guides** in ai-engineering/ — one-line analogies, real-world use cases, and senior gotchas.

## 📑 Files in This Section
- [01. Spring AI 2.0, Model Context Protocol (MCP), RAG, Agents & Java 25+ Extensions](01_Spring_AI_Generative_AI_Guide.md)
- [02. Agentic AI, Gen AI Engineering & Production LLM Architecture](02_Agentic_AI_and_GenAI_Engineering.md)
- [03. Vector Databases, HNSW Indexes & RAG Chunking Internals](03_Vector_Databases_HNSW_and_Chunking.md)
- [04. MCP Wire Flow, A2A Multi-Agent Protocol & Context Engineering](04_MCP_A2A_and_Context_Engineering.md)

---

## 01. Spring AI 2.0, Model Context Protocol (MCP), RAG, Agents & Java 25+ Extensions

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. What changed in Spring AI 1.1 and Spring AI 2.0 GA?** | Think of upgrading an old car engine to a modern sports car engine, where Spring AI went from a basic plugin wrapper to a fully loaded, high-performance vehicle. | Migrating a banking chatbot backend to Spring Boot 4 to safely handle millions of enterprise customer queries. |
| **Q2. How do you configure `ChatClient` with Memory, Guardrails, and RAG in Spring AI 2.0?** | Just like a smart personal assistant who remembers your previous chat, looks up company documents, and keeps the conversation safe from bad inputs. | An e-commerce customer support chatbot on Swiggy that remembers your order history and answers delivery queries using store manuals. |
| **Q3. What are the 3 MCP primitives and transport modes?** | Think of it like a restaurant menu where tools are the kitchen appliances, resources are the recipe books, and transport modes are the delivery boys bringing food to your table. | An AI coding assistant in Slack fetching live database logs and opening GitHub pull requests automatically. |
| **Q4. How do you declare an MCP Server Tool with `@McpTool` and consume it in `ChatClient`?** | It is like registering a new plug-in socket on your smart TV so the remote control can officially switch channels. | A payment processing app exposing a tool to check UPI transaction settlement status directly inside an AI chat window. |
| **Q5. Detail the RAG Ingestion Pipeline with PgVector & Java 24+ Batching.** | Like a library clerk who takes a massive book, rips it into small chapter cards, translates them into secret numbers, and files them neatly in archive boxes. | Processing thousands of PDF policy documents overnight to power an instant search engine for an insurance portal. |
| **Q6. What are Advanced RAG Techniques (Hybrid Search, Re-Ranking, Metadata Filtering)?** | Imagine a librarian who first searches by exact book title keywords, reads through the summaries to pick the absolute best ones, and only checks books belonging to your specific library branch. | An enterprise search tool on Amazon retrieving exact error codes and refund policies strictly filtered by the user's region and tenant. |
| **Q7. How do you build a safe ReAct Agent with `@Tool` methods and `ChatClient`?** | Just like a smart hotel concierge who can access the booking system to check room keys for guests, an AI agent uses @Tool methods as secure hands to fetch real-world data. | On an airline app like MakeMyTrip or Goibibo, the chatbot uses tools behind the scenes to securely look up your flight status or change your seat when you ask. |
| **Q8. How do you extract Java Records safely from LLM responses?** | Imagine filling out a neatly formatted registration form where an automated clerk neatly organizes a messy heap of handwritten notes into clean boxes. | When you scan an invoice on a payment app like Google Pay, the system automatically extracts item names, prices, and tax numbers into structured data fields. |
| **Q9. How do you test RAG quality and prevent hallucinations in CI/CD?** | It is like having a strict school teacher grade a student's essay against the official textbook to make sure the student didn't just make up facts. | In automated GitHub CI/CD pipelines for banking chatbots, tests run automatically to ensure the AI never invents fake loan policies that violate regulations. |
| **Q10. How do you run parallel specialized AI agents using Java 25 `StructuredTaskScope`?** | Think of a restaurant kitchen where three different chefs simultaneously prepare the appetizer, main course, and dessert so the entire meal gets ready together much faster. | When you create a pull request on GitHub, multiple specialized AI reviewers check your code for security bugs, speed issues, and style formatting all at the same time. |

**Senior Gotchas & Tips:**
- **Advisor Ordering Matters**: Place `SafeGuardAdvisor` and semantic caching *before* RAG and memory injection so blocked or cached requests never pay vector search or LLM token costs.

## 02. Agentic AI, Gen AI Engineering & Production LLM Architecture

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. What is the difference between a standard LLM wrapper, a Workflow, and an Autonomous Agent?** | Think of an LLM wrapper like a simple coffee vending machine that gives one drink per button, a workflow like an assembly line with strict steps, and an agent like a smart barista who decides what to do next based on your mood. | An autonomous AI agent dynamically plans flight bookings and hotel reservations on MakeMyTrip by calling different APIs until your complete vacation itinerary is successfully booked. |
| **Q2. How do you defend Java AI agents against Prompt Injection and unauthorized tool execution?** | It is like checking IDs at a secure bank door where you never trust a note handed to you by a stranger, making sure every visitor has the right permissions before entering. | A banking chatbot integrated with Slack blocks a malicious user from transferring funds via hidden instructions inside a customer support ticket by enforcing strict role checks in Java code. |
| **Q3. Why does pure vector search fail in production RAG, and how does Hybrid Search fix it?** | Pure vector search is like looking for a book by its general vibe, while keyword search is like looking up an exact serial number; combining them ensures you find the exact document every time. | An enterprise search engine in an e-commerce app like Amazon combines semantic intent for general product queries with exact keyword matching for specific model numbers. |
| **Q4. How do you detect and prevent hallucinations in an enterprise RAG pipeline?** | It is like an open-book exam where students must point to the exact page number in the textbook for every answer they write, or else admit they do not know. | A customer support AI for an insurance company cites exact policy document IDs and safely says I don't know when the database lacks the answer instead of making up refund rules. |
| **Q5. How do you architect LLM fallback routing so a 503 outage never breaks production?** | Just like having a backup generator kick on instantly if the main power grid fails, fallback routing switches to a backup AI model if the primary one goes down. | An Ola or Uber ride-matching backend seamlessly switches to a secondary AI model provider within milliseconds if the primary cloud AI provider encounters a server outage. |
| **Q6. How does Semantic Caching differ from exact Redis caching for Gen AI APIs?** | Instead of checking if a question matches word-for-word like a barcode scanner, semantic caching recognizes when two differently phrased questions mean the exact same thing. | A Netflix customer support chatbot instantly returns a cached answer for how to reset a password even if the user asks it using completely different slang or phrasing. |
| **Q7. When should an enterprise choose Local LLMs (Ollama / vLLM) over Cloud APIs?** | Think of it like choosing between a public bus and your own private car; the bus (Cloud API) is faster and more powerful for long trips, but your own car (Local LLM) keeps your things private and secure inside your own garage. You use local models when you cannot risk your sensitive data leaving your building. | A bank uses a local LLM to redact customer account numbers and names from documents before sending the non-sensitive summary to a cloud model for deep analysis. |
| **Q8. Why should long-running AI agents persist checkpoints instead of holding HTTP requests open?** | Think of this like a bookmark in a book; if your power goes out, you want to know exactly which page you were on so you don't have to start the whole story from the beginning. By saving the agent's progress in a database, the system can pick up right where it left off instead of forcing a user to wait on a single, long-running connection. | In a complex insurance claim processing agent, the system saves the status in PostgreSQL after every step so that if the server restarts, the agent can resume the claim instead of losing all the progress. |

**Senior Gotchas & Tips:**
- **Senior Interview Answer**: Use deterministic workflows wherever the path is known — reserve autonomous loops only for open-ended reasoning tasks, and *always* enforce max steps, timeouts, and token budgets.
- **Never rely on the system prompt alone for security!** Enforce authorization, tenant filtering, and high-risk approval gates deterministically inside Java code *before* executing any `@Tool` or `@McpTool`.
- Always normalize with RRF instead of adding raw cosine similarity (`0..1`) to raw BM25 scores (unbounded!).
- When `sufficientContext == false`, short-circuit to a safe fallback message instead of letting the model invent policy details.
- Route **80% of simple tasks** (classification, extraction, tagging) to lightweight flash/mini models and reserve frontier models for hard multi-step reasoning — cutting API spend by **5×–10×**.

## 03. Vector Databases, HNSW Indexes & RAG Chunking Internals

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. How do HNSW vs. IVF vs. Flat indexes search millions of embeddings in milliseconds?** | Imagine looking for a specific book in a massive library; a Flat index is like checking every single shelf one by one, while HNSW is like having a multi-floor elevator system that jumps straight to the right neighborhood. | In an e-commerce catalog like Amazon with 50 million products, HNSW lets the search bar instantly find matching shoes in milliseconds without freezing the website. |
| **Q2. Cosine Similarity vs. Dot Product vs. Euclidean (L2) Distance — which metric should you pick?** | Think of comparing two recipes by looking at the ratio of their ingredients (Cosine angle) rather than the absolute bowl size (Euclidean straight-line distance). | When Spotify recommends a song that matches your mood regardless of how long or short the track is, it relies on Cosine similarity. |
| **Q3. Why is Chunking Strategy often more impactful than upgrading the LLM?** | Imagine tearing a recipe book right through the middle of the baking instructions; even a master chef cannot bake the cake properly if half the sentence is missing. | When querying a complex company policy PDF in a Slack HR chatbot, structure-aware chunking ensures the bot does not cut off important vacation rules mid-sentence. |

**Senior Gotchas & Tips:**
- Think of **HNSW** as a **3D Skip List for vectors**: top layers take huge semantic leaps across the graph, lower layers zoom into exact neighbors!
- Use **Scalar Quantization (`int8`) or Binary Quantization (`1-bit`)** to shrink HNSW RAM cost by **4×–32×**, then re-score the top 100 candidates with full `float32` vectors!
- Before blaming the LLM for bad RAG answers, **always inspect the top-5 retrieved chunks first** — 70%+ of RAG failures are retrieval/chunking bugs, not generation bugs!

## 04. MCP Wire Flow, A2A Multi-Agent Protocol & Context Engineering

| Topic | 💡 In Simple Words | 🌍 Real-World Use Case |
| :--- | :--- | :--- |
| **Q1. How does MCP (Model Context Protocol) actually communicate under the hood?** | Think of it like a universal wall outlet that lets your kitchen appliances connect to the power grid regardless of the brand. It provides a standard way for an AI to plug into your data or software tools to get the job done. | A developer uses MCP to let an AI assistant directly query a company database or interact with GitHub issues without writing custom code for every integration. |
| **Q2. MCP vs. A2A (Agent-to-Agent Protocol) — how do they complement each other?** | MCP is like a worker having their own toolbox to fix things, while A2A is like that same worker calling a specialist colleague in another department to help finish a project. MCP gives the agent skills, and A2A allows them to work as a team. | In a travel app, one agent uses MCP to check flight prices, then uses A2A to pass that data to a hotel-booking agent to complete the entire vacation package for the user. |
| **Q3. What are the 3 Memory Tiers in Context Engineering and why does Prompt Caching matter?** | Memory tiers are like having a desk for current work, a filing cabinet for past projects, and a library for company manuals. Prompt caching is like keeping your most-used reference book open on your desk so you do not have to walk to the library every five minutes. | By keeping static system instructions at the top of a prompt, a customer support chatbot saves significantly on processing costs and responds much faster during peak traffic periods. |

**Senior Gotchas & Tips:**
- **Security Rule for Remote MCP Servers:** Always protect Streamable HTTP endpoints with **OAuth2 / Bearer tokens** and scope every tool execution to the authenticated user's tenant/RBAC role — never run shared admin tokens!
- One crisp interview sentence: **"MCP gives agents hands (tools & data); A2A lets specialized agents collaborate as a team."**
- Putting `LocalDateTime.now()` on line 1 of your system prompt **destroys prefix cache hit rate on every single request!** Always append volatile values at the end.
