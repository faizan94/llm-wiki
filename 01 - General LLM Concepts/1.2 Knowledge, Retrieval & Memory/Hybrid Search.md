---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Knowledge, Retrieval & Memory"
importance: "Good to Have"
tags:
  - ai-architecture
  - rag
---

# Hybrid Search

> [!abstract]
> Hybrid search fuses dense [[Semantic Search]] with sparse lexical retrieval (BM25/SPLADE) so a single query captures both conceptual similarity and exact-token matches. It is the production-grade retrieval layer for [[Standard RAG]], closing the identifier-recall gap that pure [[Embeddings|embedding]] search leaves open.

## Architectural Core
Hybrid search runs two retrievers over the same corpus and fuses their result lists:

- **Dense** — ANN over [[Embeddings]] in a [[Vector Databases|vector store]], strong on paraphrase and concept.
- **Sparse** — an inverted index (BM25) or learned sparse vectors (SPLADE), strong on rare terms, IDs, error codes, and code symbols.

The two ranked lists are combined, most robustly with **Reciprocal Rank Fusion (RRF)**, which merges by rank position rather than by raw score — sidestepping the fact that cosine distances and BM25 scores live on incomparable scales. The fused list is then optionally reranked. The dense and sparse indexes are two projections of one corpus; consistency between them is the operational invariant to maintain.

## Implementation & Orchestration
Generate both dense and sparse representations from the *same* chunks at index time, then fuse at query time:

```python
dense = store.query(vector=embed(q), top_k=50)
sparse = bm25.search(q, top_k=50)
fused  = rrf([dense, sparse], k=60)          # rank-based fusion
top    = reranker.rank(q, fused)[:8]
```

Many [[Vector Databases]] now support native sparse+dense hybrid, avoiding a separate lexical engine. Tune the RRF `k` constant and per-retriever weights on a held-out [[Evals|eval]] set — never by eyeballing. Constrain both retrievers with the same [[Metadata Filtering]] predicate so the fused set stays scoped.

> [!important]
> For code and technical corpora, hybrid search is not optional. Function names, config keys, and stack-trace tokens are exactly where dense [[Semantic Search]] fails and BM25 shines — retrieval over a [[Codebase Knowledge Graphs|codebase]] that skips the lexical channel will consistently miss the one symbol the agent was asked about.

## Design Trade-offs
| Axis | Dense only | Hybrid |
| --- | --- | --- |
| Paraphrase / concept recall | Strong | Strong |
| Exact identifier recall | Weak | Strong |
| Infra complexity | One index | Two indexes + fusion |
| Tuning surface | Small | Larger (weights, RRF k) |

- **Complexity vs. recall:** two indexes plus a fusion step is more to build, operate, and keep in sync.
- **Score fusion is the trap:** normalizing raw scores across retrievers is brittle; RRF is the robust default.
- **Latency:** two retrievals run in parallel add little wall-clock time but roughly double retrieval compute.
- **Failure mode:** stale sparse index after a re-chunk desyncs the two channels and silently degrades fusion quality.

## References
- [Reciprocal Rank Fusion (paper)](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf)
- [SPLADE learned sparse retrieval](https://arxiv.org/abs/2107.05720)
- [Qdrant hybrid search guide](https://qdrant.tech/documentation/concepts/hybrid-queries/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
