# 01. Vector Databases, HNSW Indexes & RAG Chunking Internals

> **Navigation**: [AI Engineering Index](README.md) | [Master Index](../README.md) | [Next: MCP, A2A & Context](02_MCP_A2A_and_Context_Engineering.md)

---

### Q1. How do HNSW vs. IVF vs. Flat indexes search millions of embeddings in milliseconds?
**Answer:**
Exact brute-force (**Flat**) compares every query vector against all `N` stored vectors ($O(N \cdot d)$) — accurate, too slow at 10M+ chunks! Approximate Nearest Neighbor (**ANN**) indexes trade tiny recall for huge speed:

| Index | Internal Structure | Recall | Query Speed | RAM Usage | Best Fit |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Flat (Exact)** | Linear scan | 100% | Slow ($O(N)$) | Low | < 50k vectors |
| **IVF (Inverted File)** | K-means Voronoi clusters | Good | Fast | Medium | Large disk/budget datasets |
| **HNSW** | **Multi-layer Skip-List graph** | **95–99%+** | **Sub-ms–5ms** | High (in RAM) | Default production RAG (PgVector, Qdrant, Milvus) |

> [!TIP]
> Think of **HNSW** as a **3D Skip List for vectors**: top layers take huge semantic leaps across the graph, lower layers zoom into exact neighbors!

---

### Q2. Cosine Similarity vs. Dot Product vs. Euclidean (L2) Distance — which metric should you pick?
**Answer:**
- **Cosine Similarity:** Measures the **angle** between vectors (ignores length/magnitude) — standard default for text embeddings!
- **Dot Product (Inner Product):** Fastest math; identical to Cosine when vectors are **unit-normalized** (`||v|| = 1`).
- **L2 (Euclidean Distance):** Measures straight-line distance — sensitive to vector magnitude, common in image/metric embeddings.

> [!TIP]
> Use **Scalar Quantization (`int8`) or Binary Quantization (`1-bit`)** to shrink HNSW RAM cost by **4×–32×**, then re-score the top 100 candidates with full `float32` vectors!

---

### Q3. Why is Chunking Strategy often more impactful than upgrading the LLM?
**Answer:**
Bad chunking splits code blocks, tables, or policy rules mid-sentence — forcing the LLM to hallucinate from broken fragments!
1. **Fixed + Overlap:** Simple baseline (e.g., 500 tokens, 50 overlap).
2. **Structure-Aware Splitting:** Split on Markdown headings, AST/class boundaries, or PDF sections.
3. **Parent-Child (Small-to-Big):** Embed small precise child chunks (150 tokens) for sharp retrieval, then pass the larger parent section (800 tokens) to the LLM for complete context!

> [!TIP]
> Before blaming the LLM for bad RAG answers, **always inspect the top-5 retrieved chunks first** — 70%+ of RAG failures are retrieval/chunking bugs, not generation bugs!
