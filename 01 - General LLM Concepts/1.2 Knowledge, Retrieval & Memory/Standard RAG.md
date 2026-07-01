---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Knowledge, Retrieval & Memory"
importance: "Very Important"
tags:
  - ai-architecture
  - rag
---

# Standard RAG

> [!abstract]
> Standard RAG (Retrieval-Augmented Generation) grounds a model's output in an external corpus by embedding a query, retrieving the top-k nearest chunks from a vector index, and injecting them into the prompt as context. It is the baseline pattern for reducing hallucination and keeping answers fresh without retraining, and it is the substrate on which [[GraphRAG]], [[Hybrid Search]], and agentic retrieval are all built.

## Architectural Core
Standard RAG splits into two decoupled phases operating over the same [[Vector Databases|vector store]]:

- **Indexing (offline):** documents are chunked, each chunk is passed through an [[Embeddings]] model, and the resulting vectors — plus their source text and metadata — are upserted into a [[Vector Databases|vector database]]. This is pure ETL and is where chunking strategy, overlap, and [[Metadata Filtering|metadata]] design are fixed.
- **Retrieval + generation (online):** the query is embedded with the *same* model, an approximate-nearest-neighbor (ANN) search returns the top-k chunks via [[Semantic Search]], and those chunks are concatenated into the prompt template ahead of the user turn.

The retrieved context is ephemeral [[Working Memory]] for a single call; the durable state lives entirely in the index. Control flow is stateless per request, which makes the pattern trivially horizontally scalable but blind to anything outside the returned k chunks.

## Implementation & Orchestration
An architect wires RAG as `embed → search → assemble → generate`. Keep the embedding model identical across indexing and query paths — a mismatch silently destroys recall. A minimal retrieval config:

```python
results = store.query(
    vector=embed(user_query),
    top_k=8,
    filter={"source": "docs", "lang": "en"},   # see Metadata Filtering
)
context = "\n\n".join(r.text for r in results)
```

Expose retrieval as an [[Model Context Protocol|MCP]] tool so an agent decides *when* to retrieve rather than retrieving on every turn. Layer [[Hybrid Search]] (dense + lexical) to catch exact identifiers, apply a reranker to sharpen the top-k, and carry [[Source Provenance]] through to the final answer for citation and auditability.

> [!tip]
> The highest-leverage RAG knob is rarely the model — it is chunking and [[Metadata Filtering]]. Well-scoped chunks with clean metadata often beat a larger context window or a fancier retriever, and they slash token cost by keeping [[Context Window Budgeting|the context budget]] tight.

## Design Trade-offs
- **Latency vs. accuracy:** larger `top_k` improves recall but inflates prompt tokens and time-to-first-token; a reranker recovers precision at a fixed k.
- **Freshness:** trivially incremental — upsert new chunks — unlike [[GraphRAG]], which needs re-extraction.
- **Failure mode:** the "lost in the middle" effect means relevant chunks buried mid-context get ignored; order retrieved chunks by relevance.
- **Blind to structure:** cannot answer global/thematic questions that require synthesis across many documents — that is exactly the gap [[GraphRAG]] fills.
- **Stale answers** on drifting corpora unless paired with [[Memory Refresh & Drift Detection]].

## References
- [OpenAI File Search Tool](https://platform.openai.com/docs/guides/retrieval)
- [Lost in the Middle (paper)](https://arxiv.org/abs/2307.03172)
- [Retrieval-Augmented Generation (original paper)](https://arxiv.org/abs/2005.11401)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
