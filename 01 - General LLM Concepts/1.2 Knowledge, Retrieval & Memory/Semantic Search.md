---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Knowledge, Retrieval & Memory"
importance: "Good to Have"
tags:
  - ai-architecture
  - rag
---

# Semantic Search

> [!abstract]
> Semantic search retrieves by *meaning* rather than surface tokens: the query and corpus are projected into the same [[Embeddings|embedding]] space and ranked by vector distance. It is the read-side operation that powers [[Standard RAG]] and seeds the graph walk in [[GraphRAG]], and it is what a [[Vector Databases|vector database]] exists to serve.

## Architectural Core
Semantic search is an approximate-nearest-neighbor (ANN) query over an embedding index. The query is embedded with the same model used at index time, then the [[Vector Databases|vector store]] returns the top-k payloads ranked by cosine or dot-product distance. Its strength and weakness are the same coin: because it matches on *concept*, it recovers paraphrases and synonyms that lexical search misses — but it also blurs exact identifiers (SKUs, error codes, function names) into their semantic neighborhood, where a near-miss can outrank the exact match.

The operation is stateless per query; all durable state lives in the [[Vector Databases|index]]. Ranking quality is bounded entirely by [[Embeddings|embedding]] quality and chunking — the retriever cannot recover information the encoder threw away.

## Implementation & Orchestration
Wire it as `embed(query) → ANN(top_k) → rerank`. A cross-encoder reranker over the top-k candidates is the single biggest precision lever, because ANN distance is a coarse similarity signal:

```python
cands = store.query(vector=embed(q), top_k=50)          # cheap, high-recall
top = reranker.rank(q, cands)[:8]                        # expensive, high-precision
```

Combine with lexical retrieval as [[Hybrid Search]] to recover exact-match cases, and constrain the candidate set with [[Metadata Filtering]] before ranking. Expose the retriever as an [[Model Context Protocol|MCP]] tool so an agent invokes it deliberately, and carry [[Source Provenance]] through the ranked results.

> [!tip]
> Retrieve wide, rerank narrow. Pulling `top_k=50` cheaply and reranking to 8 with a cross-encoder consistently beats asking the ANN index for `top_k=8` directly — you decouple recall (the index's job) from precision (the reranker's job), which also keeps the final [[Context Window Budgeting|context budget]] tight.

## Design Trade-offs
- **Concept recall vs. exact match:** wins on paraphrase, loses on identifiers — the core reason [[Hybrid Search]] exists.
- **Latency:** reranking adds a second model pass; skip it for latency-critical paths and rely on a larger `top_k`.
- **Recall vs. cost:** wider candidate sets raise recall but cost more rerank compute.
- **Failure mode:** an out-of-domain query lands in a sparse region of the [[Embeddings|embedding]] space and returns confidently-ranked but irrelevant neighbors.
- **Opacity:** distance scores are not calibrated probabilities; a threshold that works on one corpus rarely transfers.

## References
- [Sentence-Transformers semantic search](https://www.sbert.net/examples/applications/semantic-search/README.html)
- [MS MARCO passage ranking](https://microsoft.github.io/msmarco/)
- [OpenAI Embeddings guide](https://platform.openai.com/docs/guides/embeddings)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
