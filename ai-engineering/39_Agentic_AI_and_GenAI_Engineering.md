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

> **Next Chapter**: [40 Tricky Java Spot-the-Bug Challenges](../core-java/40_Tricky_Java_Spot_The_Bug_Challenges.md)
