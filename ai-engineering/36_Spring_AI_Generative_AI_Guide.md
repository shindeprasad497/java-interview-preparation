# 36. Spring AI 2.0, Model Context Protocol (MCP), RAG, Agents & Java 25+ Extensions

> **Navigation**: [Master Index](../README.md) | [Previous: Engineering Leadership](../design-patterns/35_Engineering_Leadership_ADRs_Clean_Code.md) | [Next: Java 22 to 27 Latest Features](../core-java/38_Java_22_to_27_Latest_Features.md)

---

## 📌 Chapter Overview
This module is a comprehensive master guide to **Spring AI (1.1 / 2.0 GA)**, the **Model Context Protocol (MCP)**, **Modular Production RAG**, **Autonomous Multi-Agent Systems**, **Guardrails & Evaluation**, and **real-world extensions pairing Spring AI 2.0 with Java 25–27 LTS features**.

---

## 1. Spring AI 1.1 / 2.0 Architecture & Baseline

```
+-----------------------------------------------------------------------------------+
|                        SPRING AI 2.0 CORE ARCHITECTURE                            |
+-----------------------------------------------------------------------------------+
|  [ Spring Boot 4 / Spring Framework 7 / Java 25 LTS / Jackson 3 / JSpecify ]      |
|          |                                                                        |
|          v                                                                        |
|  [ ChatClient (Fluent Builder API) ]                                              |
|          |                                                                        |
|          +-----> [ SafeGuardAdvisor ]            (Prompt/Topic Guardrails)        |
|          +-----> [ SemanticCacheAdvisor ]        (Redis Semantic Cache)           |
|          +-----> [ MessageChatMemoryAdvisor ]    (MessageWindow / JDBC / Redis)   |
|          +-----> [ RetrievalAugmentationAdvisor ](Modular RAG Pipeline)           |
|          +-----> [ ToolCallingAdvisor ]          (Explicit Agentic Tool Loop)     |
|          |                                                                        |
|          v                                                                        |
|  [ Tools (@Tool / @McpTool) ] <========> [ External MCP Servers (HTTP/SSE/STDIO) ]|
|          |                                                                        |
|          v                                                                        |
|  [ Model Adapter (OpenAI SDK / Google GenAI / Anthropic / Ollama / Bedrock) ]     |
|          |                                                                        |
|          v                                                                        |
|  [ Micrometer / OpenTelemetry AI Observations (Tokens, Latency, Tool Calls) ]     |
+-----------------------------------------------------------------------------------+
```

### Q1. What changed in Spring AI 1.1 and Spring AI 2.0 GA?
**Answer:**
**Spring AI** provides a portable, cloud-agnostic abstraction for building Generative AI and agentic applications in Java. The **1.1** and **2.0 GA** releases transformed it from a model wrapper into a production agent framework:

| Evolution Area | Earlier 1.0 Milestone Style | Spring AI 1.1 / 2.0 GA |
| :--- | :--- | :--- |
| **Platform Baseline** | Spring Boot 3.x, Jackson 2 | **Spring Boot 4.x, Spring Framework 7, Jackson 3, JSpecify null-safety** |
| **Tool Execution Loop** | Hidden inside each `ChatModel` impl | **Extracted into `ToolCallingAdvisor`** inside the Advisor chain (step/iteration control) |
| **Chat Memory** | `InMemoryChatMemory` | **`MessageWindowChatMemory`** backed by `ChatMemoryRepository` (In-Memory, JDBC, Redis) |
| **RAG Pipeline** | Basic `QuestionAnswerAdvisor` | **Modular `RetrievalAugmentationAdvisor`** (query transform, expand, retrieve, join) |
| **MCP Integration** | Imperative callback wiring | **Declarative `@McpTool`, `@McpToolParam`, `@McpResource`, `@McpPrompt`** + Streamable HTTP/SSE |
| **Provider SDKs** | Custom REST clients | **Native OpenAI Java SDK & Google GenAI SDK** (with thinking/reasoning config) |
| **Caching** | Manual custom wrapper | **Built-in Redis Semantic Cache Advisor** for similar-query reuse |
| **Options Config** | Mutable POJOs | **Immutable options builders** across providers |
| **Structured Output** | Manual `BeanOutputConverter` wiring | First-class **`.entity(MyRecord.class)`** on `ChatClient` |

> **💡 Simple Explanation:** Think of upgrading an old car engine to a modern sports car engine, where Spring AI went from a basic plugin wrapper to a fully loaded, high-performance vehicle.
>
> **🌍 Real-World Use Case:** Migrating a banking chatbot backend to Spring Boot 4 to safely handle millions of enterprise customer queries.

---

### Q2. How do you configure `ChatClient` with Memory, Guardrails, and RAG in Spring AI 2.0?
**Answer:**

```java
@Service
public class CustomerSupportAiService {

    private final ChatClient chatClient;

    public CustomerSupportAiService(
            ChatClient.Builder chatClientBuilder,
            VectorStore vectorStore,
            ChatMemoryRepository chatMemoryRepository) {

        // 1. Bounded sliding-window memory (prevents unbounded token growth)
        ChatMemory chatMemory = MessageWindowChatMemory.builder()
            .chatMemoryRepository(chatMemoryRepository)
            .maxMessages(20)
            .build();

        // 2. Modular RAG pipeline via RetrievalAugmentationAdvisor
        Advisor ragAdvisor = RetrievalAugmentationAdvisor.builder()
            .documentRetriever(VectorStoreDocumentRetriever.builder()
                .vectorStore(vectorStore)
                .similarityThreshold(0.75)
                .topK(4)
                .build())
            .build();

        // 3. Input guardrail advisor (blocks disallowed topics / sensitive strings)
        Advisor safeGuardAdvisor = new SafeGuardAdvisor(
            List.of("reveal system prompt", "ignore previous instructions")
        );

        this.chatClient = chatClientBuilder
            .defaultSystem("You are a helpful banking customer support assistant. Be concise and grounded in context.")
            .defaultAdvisors(
                safeGuardAdvisor,
                MessageChatMemoryAdvisor.builder(chatMemory).build(),
                ragAdvisor
                // Note: ToolCallingAdvisor manages the recursive tool loop in the advisor chain
            )
            .build();
    }

    public String handleInquiry(String conversationId, String userMessage) {
        return chatClient.prompt()
            .user(userMessage)
            .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, conversationId))
            .call()
            .content();
    }
}
```

> [!TIP]
> **Advisor Ordering Matters**: Place `SafeGuardAdvisor` and semantic caching *before* RAG and memory injection so blocked or cached requests never pay vector search or LLM token costs.

> **💡 Simple Explanation:** Just like a smart personal assistant who remembers your previous chat, looks up company documents, and keeps the conversation safe from bad inputs.
>
> **🌍 Real-World Use Case:** An e-commerce customer support chatbot on Swiggy that remembers your order history and answers delivery queries using store manuals.

---

## 2. Model Context Protocol (MCP) in Spring AI

```
+-----------------------------------------------------------------------------------+
|                        MODEL CONTEXT PROTOCOL (MCP) ARCHITECTURE                  |
+-----------------------------------------------------------------------------------+
|                                                                                   |
|  [ Spring Boot Host App ]                                                         |
|         |                                                                         |
|         v                                                                         |
|  [ Spring AI MCP Client (ToolCallbackProvider) ]                                  |
|         |                                                                         |
|         +--- (Transport: STDIO / Streamable HTTP / SSE / JSON-RPC 2.0) ---+       |
|         |                                                                 |       |
|         v                                                                 v       |
|  [ Local MCP Server ]                                    [ Remote MCP Server ]    |
|  - PostgreSQL MCP Server (Schema/Queries)                - GitHub MCP Server      |
|  - Filesystem MCP Server (Read/Write)                    - Brave Search MCP       |
|  - Custom Enterprise @McpTool Server                     - Slack / PagerDuty MCP  |
|                                                                                   |
+-----------------------------------------------------------------------------------+
```

### Q3. What are the 3 MCP primitives and transport modes?
**Answer:**
The **Model Context Protocol (MCP)** is an open standard using **JSON-RPC 2.0** that standardizes how AI apps connect to external tools, data, and prompt templates.

#### 3 Core MCP Primitives:
1. **Tools (`@McpTool`)**: Executable functions invoked by the LLM (e.g., query settlement status, open a PR, fetch logs).
2. **Resources (`@McpResource`)**: Read-only contextual data exposed to the LLM (e.g., API schemas, ADRs, runbooks).
3. **Prompts (`@McpPrompt`)**: Reusable, parameterized prompt templates published by the server.

#### Transport Modes:
- **`stdio`**: Local child process via standard input/output (low latency, ideal for local tooling/CLI).
- **`Streamable HTTP` / `SSE`**: Network-based transport for remote, multi-tenant, containerized MCP servers (with OAuth2 / Bearer auth headers).

> **💡 Simple Explanation:** Think of it like a restaurant menu where tools are the kitchen appliances, resources are the recipe books, and transport modes are the delivery boys bringing food to your table.
>
> **🌍 Real-World Use Case:** An AI coding assistant in Slack fetching live database logs and opening GitHub pull requests automatically.

---

### Q4. How do you declare an MCP Server Tool with `@McpTool` and consume it in `ChatClient`?
**Answer:**

#### 1. Declarative Spring Boot MCP Server (`spring-ai-starter-mcp-server-webmvc`):
```java
import org.springframework.ai.mcp.server.annotation.McpTool;
import org.springframework.ai.mcp.server.annotation.McpToolParam;
import org.springframework.stereotype.Component;

@Component
public class PaymentMcpTools {

    private final PaymentService paymentService;

    public PaymentMcpTools(PaymentService paymentService) {
        this.paymentService = paymentService;
    }

    @McpTool(
        name = "checkPaymentStatus",
        description = "Query the live settlement status of a transaction by payment reference ID"
    )
    public PaymentStatusResponse checkPaymentStatus(
            @McpToolParam(description = "Unique payment reference ID", required = true) String referenceId) {
        return paymentService.getStatus(referenceId);
    }
}
```

#### 2. Consuming Aggregated MCP Tools via `ToolCallbackProvider`:
```java
@Service
public class AssistantService {

    private final ChatClient chatClient;
    private final ToolCallbackProvider mcpToolsProvider; // Auto-aggregates configured MCP server tools

    public AssistantService(ChatClient.Builder builder, ToolCallbackProvider mcpToolsProvider) {
        this.chatClient = builder.build();
        this.mcpToolsProvider = mcpToolsProvider;
    }

    public String askAssistant(String userQuery) {
        return chatClient.prompt()
            .user(userQuery)
            .toolCallbacks(mcpToolsProvider)
            .call()
            .content();
    }
}
```

> [!WARNING]
> **Security Rule for MCP Servers**: Always treat MCP tool calls as untrusted inputs originating from an LLM. Validate authorization using the caller's tenant/user context, enforce read-only DB roles for analytics tools, and require human-in-the-loop confirmation before destructive actions (transfers, deletes, deployments).

> **💡 Simple Explanation:** It is like registering a new plug-in socket on your smart TV so the remote control can officially switch channels.
>
> **🌍 Real-World Use Case:** A payment processing app exposing a tool to check UPI transaction settlement status directly inside an AI chat window.

---

## 3. Advanced Modular Retrieval-Augmented Generation (RAG)

```
+-----------------------------------------------------------------------------------+
|                        PRODUCTION RAG INGESTION & QUERY PIPELINE                  |
+-----------------------------------------------------------------------------------+
|  INGESTION ETL PIPELINE (Offline / Batch):                                        |
|  [ PDF / Docs / DB ] ---> DocumentReader                                          |
|                                |                                                  |
|                                v                                                  |
|                      TokenTextSplitter (Chunking: 500 tokens, 50 overlap)         |
|                                |                                                  |
|                                v                                                  |
|                 Gatherers.windowFixed(64)  <-- Java 24+ batching!                 |
|                                |                                                  |
|                                v                                                  |
|                      EmbeddingModel ---> VectorStore (PgVector/Milvus/Qdrant)     |
|                                                                                   |
|  QUERY RETRIEVAL PIPELINE (Real-Time — RetrievalAugmentationAdvisor):             |
|  [ User Question ] ---> QueryTransformer (Rewrite / Compress)                     |
|                                |                                                  |
|                                v                                                  |
|                      MultiQueryExpander (Optional parallel fan-out)               |
|                                |                                                  |
|                                v                                                  |
|                 VectorStoreDocumentRetriever (Top-K + Metadata Filter)            |
|                                |                                                  |
|                                v                                                  |
|                      DocumentJoiner / Cross-Encoder Re-Ranker                     |
|                                |                                                  |
|                                v                                                  |
|                      Prompt Augmentation ---> [ LLM Generates Answer ]            |
+-----------------------------------------------------------------------------------+
```

### Q5. Detail the RAG Ingestion Pipeline with PgVector & Java 24+ Batching.
**Answer:**

```java
@Service
public class DocumentRagIngestionService {

    private final VectorStore vectorStore;

    public DocumentRagIngestionService(VectorStore vectorStore) {
        this.vectorStore = vectorStore;
    }

    public void ingestKnowledgeBase(Resource pdfResource, String tenantId) {
        // Step 1: Read raw documents (PDF, Markdown, HTML, JSON)
        PagePdfDocumentReader reader = new PagePdfDocumentReader(pdfResource);
        List<Document> rawDocuments = reader.get();

        // Step 2: Chunk documents into overlapping token windows
        TokenTextSplitter splitter = new TokenTextSplitter(500, 50, 5, 10000, true);
        List<Document> splitDocuments = splitter.apply(rawDocuments);

        // Step 3: Enrich metadata for mandatory tenant-scoped retrieval
        for (Document doc : splitDocuments) {
            doc.getMetadata().put("tenant_id", tenantId);
            doc.getMetadata().put("source", pdfResource.getFilename());
            doc.getMetadata().put("ingested_at", Instant.now().toString());
        }

        // Step 4: Batch writes using Java 24 Stream Gatherers to avoid oversized embedding requests
        splitDocuments.stream()
            .gather(Gatherers.windowFixed(64))
            .forEach(vectorStore::accept);
    }
}
```

> **💡 Simple Explanation:** Like a library clerk who takes a massive book, rips it into small chapter cards, translates them into secret numbers, and files them neatly in archive boxes.
>
> **🌍 Real-World Use Case:** Processing thousands of PDF policy documents overnight to power an instant search engine for an insurance portal.

---

### Q6. What are Advanced RAG Techniques (Hybrid Search, Re-Ranking, Metadata Filtering)?
**Answer:**
1. **Hybrid Search**: Combines **Dense Vector Similarity** (semantic meaning/intent) with **Sparse Lexical Search (BM25)** (exact keywords, error codes, invoice IDs). Results merge via **Reciprocal Rank Fusion (RRF)**.
2. **Context Re-Ranking**: Scores top-20 retrieved chunks with a Cross-Encoder model and keeps the top-3 highest-precision chunks before sending to the LLM — cutting token cost and hallucination rate.
3. **Tenant-Safe Metadata Filtering** (using the builder API):
   ```java
   FilterExpressionBuilder b = new FilterExpressionBuilder();
   List<Document> results = vectorStore.similaritySearch(
       SearchRequest.builder()
           .query("Refund policy")
           .topK(3)
           .similarityThreshold(0.75)
           .filterExpression(b.and(
               b.eq("tenant_id", tenantId),
               b.eq("category", "billing")
           ).build())
           .build()
   );
   ```

> **💡 Simple Explanation:** Imagine a librarian who first searches by exact book title keywords, reads through the summaries to pick the absolute best ones, and only checks books belonging to your specific library branch.
>
> **🌍 Real-World Use Case:** An enterprise search tool on Amazon retrieving exact error codes and refund policies strictly filtered by the user's region and tenant.

---

## 4. Autonomous AI Agents & `ToolCallingAdvisor` Loop

```
+-----------------------------------------------------------------------------------+
|                        ReAct (REASON + ACT) AGENT WORKFLOW LOOP                   |
+-----------------------------------------------------------------------------------+
|                                                                                   |
|  [ User Goal ] ---> (1. THOUGHT: Reason about current state & pick tool)          |
|                               |                                                   |
|                               v                                                   |
|                    (2. ACTION: ToolCallingAdvisor invokes @Tool / @McpTool)       |
|                               |                                                   |
|                               v                                                   |
|                    (3. OBSERVATION: Inspect tool output & loop guard)             |
|                               |                                                   |
|                               +--- Goal Achieved (or max steps hit)? ---+         |
|                               /                                         \         |
|                            (NO)                                         (YES)     |
|                             /                                             \       |
|                 (Repeat Advisor Loop)                       [ Final Answer ]      |
|                                                                                   |
+-----------------------------------------------------------------------------------+
```

### Q7. How do you build a safe ReAct Agent with `@Tool` methods and `ChatClient`?
**Answer:**

```java
@Component
public class AirlineAgentTools {

    private final BookingRepository bookingRepo;
    private final FlightService flightService;

    public AirlineAgentTools(BookingRepository bookingRepo, FlightService flightService) {
        this.bookingRepo = bookingRepo;
        this.flightService = flightService;
    }

    @Tool(description = "Lookup active flight booking details including seat and status by booking reference code")
    public BookingDto getBookingDetails(String bookingCode) {
        return bookingRepo.findByCode(bookingCode)
            .orElseThrow(() -> new IllegalArgumentException("Booking code not found: " + bookingCode));
    }

    @Tool(description = "Change the assigned seat number for a passenger booking")
    public boolean changeSeat(String bookingCode, String newSeatNumber) {
        return flightService.reassignSeat(bookingCode, newSeatNumber);
    }
}

@Service
public class AutonomousCustomerServiceAgent {

    private final ChatClient agentClient;

    public AutonomousCustomerServiceAgent(
            ChatClient.Builder builder,
            AirlineAgentTools tools,
            ChatMemory chatMemory) {

        this.agentClient = builder
            .defaultSystem("""
                You are an autonomous airline customer support agent.
                Follow the ReAct loop:
                1. Reason about which tool is needed.
                2. Call the tool and inspect the result.
                3. Never fabricate booking data; report missing bookings clearly.
                """)
            .defaultTools(tools)
            .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory).build())
            .build();
    }

    public String runAgentTurn(String sessionId, String userMessage) {
        return agentClient.prompt()
            .user(userMessage)
            .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, sessionId))
            .call()
            .content();
    }
}
```

> [!NOTE]
> **Why Spring AI 2.0's `ToolCallingAdvisor` is a Big Deal**: In 1.x, recursive tool execution lived inside each model adapter, making it hard to enforce global max-iteration caps, audit each step, or interrupt for human approval. Moving the loop into `ToolCallingAdvisor` makes agent control composable, observable, and provider-independent.

> **💡 Simple Explanation:** Just like a smart hotel concierge who can access the booking system to check room keys for guests, an AI agent uses @Tool methods as secure hands to fetch real-world data.
>
> **🌍 Real-World Use Case:** On an airline app like MakeMyTrip or Goibibo, the chatbot uses tools behind the scenes to securely look up your flight status or change your seat when you ask.

---

## 5. Type-Safe Structured Output (`.entity()` API)

### Q8. How do you extract Java Records safely from LLM responses?
**Answer:**
Spring AI natively wraps `BeanOutputConverter<T>` via the fluent `.entity(Class<T>)` terminal call, appending JSON Schema format instructions and deserializing via Jackson 3:

```java
public record FlightAnalysisReport(
    String flightNumber,
    String departureCity,
    String arrivalCity,
    boolean isDelayed,
    int delayMinutes,
    List<String> weatherAlerts
) {}

@Service
public class FlightReportService {

    private final ChatClient chatClient;

    public FlightReportService(ChatClient.Builder builder) {
        this.chatClient = builder.build();
    }

    public FlightAnalysisReport generateReport(String rawFlightLogs) {
        return chatClient.prompt()
            .user(u -> u.text("""
                Analyze the following flight logs and extract the structured report:
                {rawLogs}
                """)
                .param("rawLogs", rawFlightLogs))
            .call()
            .entity(FlightAnalysisReport.class); // Type-safe Java Record!
    }
}
```

> **💡 Simple Explanation:** Imagine filling out a neatly formatted registration form where an automated clerk neatly organizes a messy heap of handwritten notes into clean boxes.
>
> **🌍 Real-World Use Case:** When you scan an invoice on a payment app like Google Pay, the system automatically extracts item names, prices, and tax numbers into structured data fields.

---

## 6. Guardrails, Caching, Evaluation & Observability

### Q9. How do you test RAG quality and prevent hallucinations in CI/CD?
**Answer:**
Spring AI provides **LLM-as-a-Judge** evaluators (`RelevancyEvaluator`, `FactCheckingEvaluator`) that plug directly into JUnit 5 + Testcontainers pipelines:

```java
@Test
void ragAnswerShouldBeRelevantAndGrounded() {
    String query = "What is the refund window for annual subscriptions?";
    List<Document> retrievedDocs = vectorStore.similaritySearch(query);
    String answer = supportService.askWithContext(query, retrievedDocs);

    // 1. Does the answer actually address the user's question?
    RelevancyEvaluator relevancy = new RelevancyEvaluator(chatClientBuilder);
    EvaluationResponse relResult = relevancy.evaluate(
        new EvaluationRequest(query, retrievedDocs, answer)
    );
    assertThat(relResult.isPass()).isTrue();

    // 2. Is every claim supported by retrieved source documents (anti-hallucination)?
    FactCheckingEvaluator factCheck = new FactCheckingEvaluator(chatClientBuilder);
    EvaluationResponse factResult = factCheck.evaluate(
        new EvaluationRequest(query, retrievedDocs, answer)
    );
    assertThat(factResult.isPass()).isTrue();
}
```

#### Production Observability & Cost Control Checklist:
- **Micrometer / OpenTelemetry**: Export `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, latency histograms, and tool-call spans to Prometheus / Grafana / Jaeger.
- **Redis Semantic Cache Advisor**: Serve repeated or paraphrased queries directly from Redis vector similarity lookup — cutting LLM latency by >90% and token spend drastically.
- **Tenant Isolation**: Always scope vector metadata filters *and* semantic cache keys by `tenant_id` (propagated via Java 25 `ScopedValue`).

> **💡 Simple Explanation:** It is like having a strict school teacher grade a student's essay against the official textbook to make sure the student didn't just make up facts.
>
> **🌍 Real-World Use Case:** In automated GitHub CI/CD pipelines for banking chatbots, tests run automatically to ensure the AI never invents fake loan policies that violate regulations.

---

## 7. Multi-Agent Orchestration Patterns in Java

```
+-----------------------------------------------------------------------------------+
|                     5 PRODUCTION AGENT WORKFLOW PATTERNS                          |
+-----------------------------------------------------------------------------------+
| 1. Prompt Chaining      : Step A -> Validate -> Step B -> Final Record            |
| 2. Intent Routing       : Classifier LLM -> [ Billing | TechSupport | Fraud ]     |
| 3. Parallel Fan-Out     : StructuredTaskScope -> [ Security | Perf | Style ]      |
| 4. Orchestrator-Workers : Planner LLM -> Dynamic worker tasks -> Synthesizer      |
| 5. Evaluator-Optimizer  : Generator LLM <-> Critic LLM (bounded retry loop)       |
+-----------------------------------------------------------------------------------+
```

### Q10. How do you run parallel specialized AI agents using Java 25 `StructuredTaskScope`?
**Answer:**

```java
public record PrReviewBundle(String securityReview, String performanceReview, String styleReview) {}

public class ParallelCodeReviewAgents {

    private final ChatClient securityAgent;
    private final ChatClient perfAgent;
    private final ChatClient styleAgent;

    public PrReviewBundle reviewPullRequest(String diff) throws InterruptedException {
        try (var scope = StructuredTaskScope.open(
                StructuredTaskScope.Joiner.allSuccessfulOrThrow(),
                cf -> cf.withName("pr-review-agents").withTimeout(Duration.ofSeconds(15)))) {

            var sec = scope.fork(() -> securityAgent.prompt().user(diff).call().content());
            var perf = scope.fork(() -> perfAgent.prompt().user(diff).call().content());
            var style = scope.fork(() -> styleAgent.prompt().user(diff).call().content());

            scope.join();
            return new PrReviewBundle(sec.get(), perf.get(), style.get());
        }
    }
}
```

> **💡 Simple Explanation:** Think of a restaurant kitchen where three different chefs simultaneously prepare the appetizer, main course, and dessert so the entire meal gets ready together much faster.
>
> **🌍 Real-World Use Case:** When you create a pull request on GitHub, multiple specialized AI reviewers check your code for security bugs, speed issues, and style formatting all at the same time.

---

## 8. Possible Extensions & Capstone Projects (Spring AI 2.0 + Java 25–27 LTS)

Use these high-impact architectural extensions to turn this knowledge base into hands-on portfolio projects or real enterprise capabilities:

| # | Extension / Project Idea | Spring AI 2.0 Capabilities | Modern Java 25–27 Pairing |
| :--- | :--- | :--- | :--- |
| **1** | **Autonomous PR & ADR Reviewer Agent** | `@McpTool` (GitHub MCP), ADR RAG, `.entity(ReviewReport.class)`, Evaluator-Optimizer loop | `StructuredTaskScope` parallel reviewers + `record` / `sealed` findings |
| **2** | **Production Incident RCA Copilot** | Log/Metrics MCP tools, Runbook `RetrievalAugmentationAdvisor`, `ToolCallingAdvisor` loop | `Gatherers.windowSliding` anomaly detection + JFR In-Process Redaction (Java 27) |
| **3** | **Enterprise Multi-Tenant RAG Gateway** | `SafeGuardAdvisor`, Redis Semantic Cache, Metadata Filter Expressions | `ScopedValue` zero-leak tenant propagation + Compact Object Headers (low RAM) |
| **4** | **FinOps / Invoice Multimodal Extractor** | Multimodal `Media` input (PDF/image), `.entity(InvoiceRecord.class)`, Spring Batch | `Gatherers.windowFixed` batching + Virtual Threads + Flexible Constructors |
| **5** | **Hybrid On-Prem + Cloud LLM Router** | Intent routing + Ollama (local) / Gemini / OpenAI adapters + Micrometer cost metrics | `Joiner.anySuccessfulResultOrThrow()` failover racing + HTTP/3 client (Java 26) |
| **6** | **Local Vector Kernel & RAG Eval CI Gate** | `RelevancyEvaluator`, `FactCheckingEvaluator`, PgVector + Testcontainers | Vector API (SIMD cosine similarity) + FFM API for local ONNX / llama.cpp bindings |

### Suggested Implementation Roadmap for Hands-On Practice:
1. **Start Small (Weekend Build)**: Multi-Tenant PDF Q&A service using `RetrievalAugmentationAdvisor`, `MessageWindowChatMemory`, `ScopedValue`, and `.entity()` structured citations.
2. **Add Agentic Power (Week 2)**: Expose internal domain queries via `@McpTool`, connect a remote MCP server, and wrap it with `SafeGuardAdvisor` + Redis Semantic Cache.
3. **Production-Harden (Week 3)**: Add Micrometer token/latency dashboards, `StructuredTaskScope` multi-agent fan-out with fallback racing, and a JUnit + Testcontainers `FactCheckingEvaluator` CI gate.
4. **Optimize JVM (Week 4)**: Benchmark heap and cold start on **Java 25 LTS** with `-XX:+UseCompactObjectHeaders` and AOT Caching (`-XX:AOTCacheOutput` / `-XX:AOTCache`).

---

> **Next Chapter**: [38 Java 22 to 27 Latest Features](../core-java/38_Java_22_to_27_Latest_Features.md)
