---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Knowledge, Retrieval & Memory"
importance: "Very Important"
tags:
  - ai-architecture
  - rag
---

# Vector Databases

> [!abstract]
> A vector database stores high-dimensional [[Embeddings]] alongside their source payloads and serves approximate-nearest-neighbor (ANN) queries at scale. It is the storage and index engine underneath [[Standard RAG]], [[Semantic Search]], [[GraphRAG]], and every [[Long-Term Memory Stores|long-term memory store]] — the durable substrate that turns "similarity" into a fast, filterable lookup.

## Architectural Core
A vector DB is fundamentally an ANN index plus a payload store plus a metadata filter engine. The index (HNSW, IVF-PQ, DiskANN) trades exact search for sub-linear query time by navigating a graph or partitioning the space into cells. Three decisions define the system:

- **Distance metric** — cosine, dot product, or L2 — which *must* match how the [[Embeddings]] model was trained.
- **Index type** — HNSW for high recall in RAM, IVF-PQ or DiskANN for memory-constrained or billion-scale corpora.
- **Filter execution** — pre-filter (restrict candidates before search, exact but slower) vs. post-filter (search then drop, faster but can under-fill top-k). This is the mechanism behind [[Metadata Filtering]].

The vectors are the queryable index; the payload (source text, IDs, [[Source Provenance]]) is what actually gets injected downstream. State is durable and shared across all retrieval callers.

## Implementation & Orchestration
Model the collection schema up front: vector dimension, distance metric, and the metadata fields you will filter on. Upsert is the write path; query with a filter is the read path.

```python
client.upsert(collection="docs", points=[
    {"id": uid, "vector": embed(chunk),
     "payload": {"source": "handbook", "team": "data-eng", "text": chunk}}
])
hits = client.query(collection="docs", vector=embed(q), limit=8,
                    filter={"team": "data-eng"})   # pre-filter
```

Wire the store behind a retrieval service and expose it as an [[Model Context Protocol|MCP]] tool. For production, plan sharding/replication early, pin the [[Embeddings]] model version into collection metadata (re-embedding on a model change is a full rebuild), and combine dense vectors with a lexical index for [[Hybrid Search]].

> [!important]
> At scale the binding constraint is memory, not compute: HNSW keeps the full graph in RAM, so a billion 1024-dim float32 vectors is ~4 TB before overhead. Quantization (PQ, scalar, or binary) and DiskANN are the levers that keep [[Cost, Latency & Quality Tradeoffs|cost, latency and quality]] in balance — treat index choice as a first-class capacity-planning decision.

## Design Trade-offs
| Axis | HNSW | IVF-PQ / DiskANN |
| --- | --- | --- |
| Recall | Highest | Tunable, lower |
| Memory footprint | High (in-RAM graph) | Low (compressed / on-disk) |
| Build cost | Moderate | Higher |
| Best for | < 100M vectors, high recall | Billion-scale, memory-bound |

- **Recall vs. cost:** ANN is approximate by design; pushing recall toward 1.0 costs memory and query time.
- **Pre- vs. post-filter:** aggressive [[Metadata Filtering]] with post-filtering can silently return fewer than k results.
- **Failure mode:** mixing vectors from two embedding models (or versions) in one collection makes distances meaningless — enforce one model per collection.
- **Operational burden:** re-embedding on model upgrades is a full rebuild; version everything.

## References
- [HNSW paper](https://arxiv.org/abs/1603.09320)
- [DiskANN paper](https://suhasjs.github.io/files/diskann_neurips19.pdf)
- [OpenAI Vector Stores](https://platform.openai.com/docs/guides/retrieval)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
