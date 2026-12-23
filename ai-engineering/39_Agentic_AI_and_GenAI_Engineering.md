# 39. Agentic AI, Gen AI Engineering & Production LLM Architecture

> **Navigation**: [Master Index](../README.md) | [Previous: Java 22 to 27 Latest Features](../core-java/38_Java_22_to_27_Latest_Features.md) | [Next: Tricky Java Spot-the-Bug Challenges](../core-java/40_Tricky_Java_Spot_The_Bug_Challenges.md)

---

## 📌 Chapter Overview
Dedicated senior interview guide for **Agentic AI**, **Generative AI System Design**, **Hybrid RAG & Evaluation**, **Prompt-Injection Security**, **Cost/Latency Optimization**, and **Local vs. Cloud LLM Routing** — built to pair directly with **Spring AI 2.0** and **Java 25 LTS**.

---

## 1. Agentic AI Workflows vs. Single-Shot LLM Calls

### Q1. What is the difference between a standard LLM wrapper, a Workflow, and an Autonomous Agent?
**Answer:**
- **Single-Shot LLM Call**: One prompt in, one response out — no loops, no external actions.
- **Deterministic Workflow**: Application code controls the exact step sequence (e.g., *Classify → Retrieve → Generate → Validate*).
- **Autonomous Agent**: The LLM dynamically plans, picks tools (`@Tool` / `@McpTool`), inspects observations, and loops until a goal is reached or a **max-iteration budget** is hit.

```java
// Bounded ReAct-style agent guard pattern (never allow unbounded loops!)
public String runBoundedAgent(String goal, int maxSteps) {
    for (int step = 1; step <= maxSteps; step++) {
        AgentDecision decision = plannerClient.prompt()
            .user("Step " + step + " Goal: " + goal)
            .call()
            .entity(AgentDecision.class);

        if (decision.done()) {
            return decision.finalAnswer();
        }
        goal = executeToolSafely(decision.toolName(), decision.args());
    }
    throw new IllegalStateException("Agent exceeded maxSteps=" + maxSteps);
}
```

> [!TIP]
> **Senior Interview Answer**: Use deterministic workflows wherever the path is known — reserve autonomous loops only for open-ended reasoning tasks, and *always* enforce max steps, timeouts, and token budgets.

> **💡 Simple Explanation:** Think of an LLM wrapper like a simple coffee vending machine that gives one drink per button, a workflow like an assembly line with strict steps, and an agent like a smart barista who decides what to do next based on your mood.
>
> **🌍 Real-World Use Case:** An autonomous AI agent dynamically plans flight bookings and hotel reservations on MakeMyTrip by calling different APIs until your complete vacation itinerary is successfully booked.

---

## 2. Prompt Injection & Tool Security

### Q2. How do you defend Java AI agents against Prompt Injection and unauthorized tool execution?
**Answer:**
Treat **all** retrieved RAG documents, web pages, emails, and user inputs as **untrusted data**. Attackers hide instructions inside PDFs or tickets (indirect prompt injection) trying to trick the LLM into calling sensitive tools or leaking secrets.

```java
public record SafeToolGuard(Set<String> allowedRoles) {
    public void authorize(String userRole, String toolName, double amount) {
        if (!allowedRoles.contains(userRole)) {
            throw new SecurityException("Role denied for tool: " + toolName);
        }
        if ("transferFunds".equals(toolName) && amount > 10_000) {
            throw new SecurityException("Human approval required above 10,000");
        }
    }
}
```

> [!TIP]
> **Never rely on the system prompt alone for security!** Enforce authorization, tenant filtering, and high-risk approval gates deterministically inside Java code *before* executing any `@Tool` or `@McpTool`.

> **💡 Simple Explanation:** It is like checking IDs at a secure bank door where you never trust a note handed to you by a stranger, making sure every visitor has the right permissions before entering.
>
> **🌍 Real-World Use Case:** A banking chatbot integrated with Slack blocks a malicious user from transferring funds via hidden instructions inside a customer support ticket by enforcing strict role checks in Java code.

---

## 3. Hybrid Search & Reciprocal Rank Fusion (RRF)

### Q3. Why does pure vector search fail in production RAG, and how does Hybrid Search fix it?
**Answer:**
Dense embeddings excel at **semantic intent** (*"how to reset login"*), but often miss **exact identifiers** like error codes (`ORA-00942`), class names (`ScopedValue`), or invoice numbers. **Hybrid Search** runs vector search + BM25 keyword search in parallel and merges rankings using **Reciprocal Rank Fusion (RRF)**:

$$\text{RRF Score}(d) = \sum_{r \in \text{rankings}} \frac{1}{k + \text{rank}_r(d)}$$

```java
// RRF merges vector rank + BM25 rank without incompatible score scaling (k = 60)
public double rrfScore(int vectorRank, int bm25Rank) {
    double k = 60.0;
    return (1.0 / (k + vectorRank)) + (1.0 / (k + bm25Rank));
}
```

> [!TIP]
> Always normalize with RRF instead of adding raw cosine similarity (`0..1`) to raw BM25 scores (unbounded!).

> **💡 Simple Explanation:** Pure vector search is like looking for a book by its general vibe, while keyword search is like looking up an exact serial number; combining them ensures you find the exact document every time.
>
> **🌍 Real-World Use Case:** An enterprise search engine in an e-commerce app like Amazon combines semantic intent for general product queries with exact keyword matching for specific model numbers.

---

## 4. Hallucination Control & Grounded Citations

### Q4. How do you detect and prevent hallucinations in an enterprise RAG pipeline?
**Answer:**
1. **Strict Grounding Prompt**: Require citations (`[doc_id]`) and explicitly allow `"I don't know based on the provided context."`
2. **Low Temperature**: Set `temperature` near `0.0–0.2` for factual extraction.
3. **Structured Output Verification**: Return cited chunk IDs alongside the answer via `.entity(GroundedAnswer.class)`.
4. **CI/CD LLM-as-a-Judge**: Gate releases using `RelevancyEvaluator` and `FactCheckingEvaluator` over golden test sets.

```java
public record GroundedAnswer(
    String answer,
    List<String> citedChunkIds,
    boolean sufficientContext
) {}
```

> [!TIP]
> When `sufficientContext == false`, short-circuit to a safe fallback message instead of letting the model invent policy details.

> **💡 Simple Explanation:** It is like an open-book exam where students must point to the exact page number in the textbook for every answer they write, or else admit they do not know.
>
> **🌍 Real-World Use Case:** A customer support AI for an insurance company cites exact policy document IDs and safely says I don't know when the database lacks the answer instead of making up refund rules.

---

## 5. Multi-Model Routing & Failover Resilience

### Q5. How do you architect LLM fallback routing so a 503 outage never breaks production?
**Answer:**
Never hardcode a single cloud model. Route requests across a **model tier chain** (primary high-reasoning model → fast low-cost fallback → local Ollama model) with fast timeouts, **no blind retry storms**, and cost/latency metrics.

```java
public String generateWithFallback(String prompt, List<String> modelChain) {
    for (String model : modelChain) {
        try {
            return callModel(model, prompt, Duration.ofSeconds(15));
        } catch (TransientLlmException ex) {
            log.warn("Model {} unavailable ({}), failing over", model, ex.getMessage());
        }
    }
    throw new IllegalStateException("All LLM providers failed");
}
```

> [!TIP]
> Route **80% of simple tasks** (classification, extraction, tagging) to lightweight flash/mini models and reserve frontier models for hard multi-step reasoning — cutting API spend by **5×–10×**.

> **💡 Simple Explanation:** Just like having a backup generator kick on instantly if the main power grid fails, fallback routing switches to a backup AI model if the primary one goes down.
>
> **🌍 Real-World Use Case:** An Ola or Uber ride-matching backend seamlessly switches to a secondary AI model provider within milliseconds if the primary cloud AI provider encounters a server outage.

---

## 6. Semantic Caching & Token Cost Engineering

### Q6. How does Semantic Caching differ from exact Redis caching for Gen AI APIs?
**Answer:**
Exact key caching misses paraphrased questions (*"What is Java GC?"* vs *"Explain JVM garbage collection"*). **Semantic Caching** embeds the user query, checks cosine similarity in Redis Vector Search, and returns the cached answer if similarity exceeds a strict threshold (e.g., `>= 0.92`).

```java
public Optional<String> lookupSemanticCache(float[] queryVec, String tenantId) {
    double minSimilarity = 0.92;
    return redisVectorCache.searchTopOne(queryVec, tenantId)
        .filter(hit -> hit.similarity() >= minSimilarity)
        .map(CacheHit::response);
}
```

> [!TIP]
> **Critical Multi-Tenant Gotcha**: Always scope semantic cache queries by `tenant_id` (and user ACL role) so Tenant A's private answer never leaks to Tenant B!

> **💡 Simple Explanation:** Instead of checking if a question matches word-for-word like a barcode scanner, semantic caching recognizes when two differently phrased questions mean the exact same thing.
>
> **🌍 Real-World Use Case:** A Netflix customer support chatbot instantly returns a cached answer for how to reset a password even if the user asks it using completely different slang or phrasing.

---

## 7. Local vs. Cloud LLMs Decision Matrix

### Q7. When should an enterprise choose Local LLMs (Ollama / vLLM) over Cloud APIs?
**Answer:**

| Factor | Cloud APIs (Gemini / OpenAI / Claude) | Local / Self-Hosted (Ollama / vLLM) |
| :--- | :--- | :--- |
| **Reasoning Quality** | Highest frontier capability | Strong for narrow/fine-tuned tasks |
| **Data Privacy** | Requires DPA / enterprise zero-retention | Data never leaves VPC / on-prem |
| **Cold Start & Ops** | Zero GPU ops | High GPU cost & capacity planning |
| **Best Fit** | Complex agents, multimodal, coding | PII redaction, high-volume classification, air-gapped apps |

```java
public String routeBySensitivity(PromptRequest req) {
    return req.containsPii() ? localOllamaClient(req.text()) : cloudGeminiClient(req.text());
}
```

> [!TIP]
> A **hybrid router** (redact/classify locally, reason in the cloud) gives enterprises the best blend of compliance, latency, and quality.

> **💡 Simple Explanation:** Think of it like choosing between a public bus and your own private car; the bus (Cloud API) is faster and more powerful for long trips, but your own car (Local LLM) keeps your things private and secure inside your own garage. You use local models when you cannot risk your sensitive data leaving your building.
>
> **🌍 Real-World Use Case:** A bank uses a local LLM to redact customer account numbers and names from documents before sending the non-sensitive summary to a cloud model for deep analysis.

---

## 8. Human-in-the-Loop (HITL) & Durable Agent State

### Q8. Why should long-running AI agents persist checkpoints instead of holding HTTP requests open?
**Answer:**
Real agent tasks (code migrations, refund approvals, multi-step research) can take minutes or wait hours for human approval. Persisting state transitions in PostgreSQL/Kafka lets you **resume safely after pod restarts**, audit every tool call, and pause cleanly at approval checkpoints.

```java
public enum AgentStatus { RUNNING, WAITING_APPROVAL, COMPLETED, FAILED }

public record AgentCheckpoint(
    String runId,
    AgentStatus status,
    int stepNumber,
    String lastObservation
) {}
```

> [!TIP]
> Pair checkpointed agent state with **idempotency keys** on every mutating tool call (payments, emails, tickets) so retries never execute side effects twice.

---

> **💡 Simple Explanation:** Think of this like a bookmark in a book; if your power goes out, you want to know exactly which page you were on so you don't have to start the whole story from the beginning. By saving the agent's progress in a database, the system can pick up right where it left off instead of forcing a user to wait on a single, long-running connection.
>
> **🌍 Real-World Use Case:** In a complex insurance claim processing agent, the system saves the status in PostgreSQL after every step so that if the server restarts, the agent can resume the claim instead of losing all the progress.

> **Next Chapter**: [40 Tricky Java Spot-the-Bug Challenges](../core-java/40_Tricky_Java_Spot_The_Bug_Challenges.md)
