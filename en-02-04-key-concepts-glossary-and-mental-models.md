# Key Concepts, Glossary, and Mental Models

To master generative AI engineering, having **precise mental models** of the underlying mathematical, geometric, and architectural phenomena is essential.

This technical glossary formalizes the foundational concepts implemented in **AI RAG Common Framework**.

---

## 1. Tokens and the Context Window

### What is a Token?
Language models do not process text as characters or words, but as numerical identifiers representing statistical subword tokens (via algorithms like Byte-Pair Encoding or BPE).
- In English and Spanish, 1 token roughly corresponds to 4 characters or 0.75 words.
- 1,000 words $\approx$ 1,330 tokens.

```
Raw Text: "Software architecture"
Tokens:   ["Soft", "ware", " architecture"]
```

### The Context Window
The maximum number of tokens a model can attend to in a single forward pass (e.g., 128,000 in GPT-4o, 1,000,000 in Gemini 2.5 Flash).
> [!WARNING]
> While modern models boast million-token windows, stuffing full documents creates the **"Lost in the Middle"** phenomenon (the model ignores facts placed in the center of prompts) and increases costs and latency quadratically. **RAG remains the superior engineering architecture**.

---

## 2. Embeddings and Metric Spaces

An **Embedding** is a projection of natural language into a continuous high-dimensional vector space $\mathbb{R}^d$ (where $d \in \{768, 1536, 3072\}$):

$$\vec{v} = \text{Embedder}(\text{text})$$

In this metric space, the geometric distance between two vectors directly reflects semantic proximity:

```mermaid
flowchart LR
    subgraph Space ["Multidimensional Semantic Vector Space"]
        subgraph ClusterTech ["Technology Cluster (High mutual proximity)"]
            V1["Vector('PostgreSQL')"]
            V2["Vector('SQLite')"]
            V3["Vector('Redis')"]
            V1 <-->|Minimal Cosine Distance| V2
            V2 <-->|Minimal Cosine Distance| V3
        end

        subgraph ClusterBio ["Biology Cluster (High mutual proximity)"]
            V4["Vector('Cat')"]
            V5["Vector('Dog')"]
            V4 <-->|Minimal Cosine Distance| V5
        end

        ClusterTech <-.->|Large Angular Distance / Orthogonal| ClusterBio
    end
```

### Proximity Metrics:

| Metric | Mathematical Formula | Framework Behavior |
| :--- | :---: | :--- |
| **Cosine Similarity** | $\cos(\theta) = \frac{\vec{u} \cdot \vec{v}}{\|\vec{u}\| \|\vec{v}\|}$ | Measures the angle between vectors, normalizing for text length. Range: $[-1, 1]$. Default in `SQLiteVectorStore`. |
| **Dot Product** | $\vec{u} \cdot \vec{v} = \sum_{i=1}^d u_i v_i$ | Identical to cosine similarity when vectors are unit-normalized ($\|\vec{v}\| = 1$). Fastest operation on CPU via BLAS GEMV. |

---

## 3. Sparse Retrieval vs Dense Retrieval

```mermaid
flowchart TD
    subgraph Sparse ["Sparse Retrieval (Lexical - BM25)"]
        BM25Desc["Matches exact keyword terms and inverse document frequency. Excels at: SKUs, IDs, proper names, error codes."]
    end

    subgraph Dense ["Dense Retrieval (Semantic - Embeddings)"]
        DenseDesc["Matches conceptual affinity. Excels at: synonyms, paraphrases, abstract queries."]
    end

    subgraph Hybrid ["Framework Hybrid Search"]
        RRF["Reciprocal Rank Fusion (RRF): Blends the best of both worlds."]
    end

    Sparse --> Hybrid
    Dense --> Hybrid
```

### Why not use simple weighted sum normalization?
Summing raw BM25 and vector scores is flawed: BM25 produces unbounded scores $[0, \infty)$ while cosine similarity is bounded $[-1, 1]$.
The framework utilizes **Reciprocal Rank Fusion (RRF)**, which relies purely on the **relative positional rank** of each document across retrieval lists:

$$RRF\_Score(d) = \sum_{m \in M} \frac{1}{k + r_m(d)}$$

---

## 4. Chunking and Splitting

Dividing large documents into focused context segments:
- **Chunk Size:** Maximum character or token length of each chunk (recommended: 400 to 800 characters for fine-grained retrieval).
- **Chunk Overlap:** Shared characters between consecutive chunks (recommended: 10% to 20%). Prevents context loss across boundary sentences.

---

## 5. Two-Stage Retrieval: Bi-Encoder vs Cross-Encoder

Balancing retrieval speed and deep semantic precision:

```mermaid
flowchart LR
    Docs["100,000 Chunks in DB"] --> Stage1["Stage 1: Bi-Encoder (Independent Vectors)"]
    Stage1 -- "Fast Coarse Filtering (15ms)" --> Top20["Top 20 Candidates"]
    Top20 --> Stage2["Stage 2: Cross-Encoder (Full Attention Query + Doc)"]
    Stage2 -- "Accurate Reranking (60ms)" --> Top3["Top 3 High-Relevance Chunks"]
    Top3 --> LLM["Generative LLM"]
```

1. **Bi-Encoder:** Encodes query and documents independently. Allows pre-computing millions of vectors for ultra-fast nearest-neighbor search.
2. **Cross-Encoder (Reranker):** Feeds query and document together through transformer cross-attention layers. Significantly more accurate, but computationally heavier (hence applied only to Top-20 candidates).

---

## 6. The RAG Triad

A formal mental model for objectively evaluating RAG pipeline quality:

```mermaid
flowchart TD
    Query["User Query"]
    Context["Retrieved Context"]
    Answer["Synthesized Answer"]

    Query <--> |1. Context Relevance: Does retrieved context match query intent?| Context
    Context <--> |2. Groundedness (Faithfulness): Is the answer 100% grounded in context?| Answer
    Query <--> |3. Answer Relevance: Does the answer directly address the user query?| Answer
```

- **Hallucination:** Occurs when **Groundedness** drops, indicating the LLM invented claims not present in the retrieved sources.
