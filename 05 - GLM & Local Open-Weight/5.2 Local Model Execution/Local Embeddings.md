---
author: Faizan Khan
ecosystem: "GLM & Local Open-Weight"
category: "Local Model Execution"
importance: "Good to Have"
tags:
  - ai-architecture
  - rag
  - local-inference
---

# Local Embeddings

> [!abstract]
> Local embeddings run an open-weight embedding model (e.g. BGE, E5, Nomic, GTE) on self-hosted hardware
> to turn text into vectors without a network call, keeping data on-prem and cost near-zero at scale. They
> are the vectorization stage of `[[Local RAG]]`, the local instantiation of generic `[[Embeddings]]`, and
> a natural fit behind an `[[OpenAI-Compatible Local Endpoints|OpenAI-compatible /v1/embeddings endpoint]]`.

## Architectural Core
An embedding model is an encoder that maps a chunk to a fixed-dimension vector whose geometry encodes
semantic similarity. Locally, the operative concerns are *dimensionality* (384–1024 typical; larger =
more index storage and slower `[[Semantic Search]]`), *pooling/normalization*, and *max input tokens*
(embedding context is far shorter than generation context). Throughput is embarrassingly parallel and
batch-friendly, so a small GPU — or even CPU via `[[llama.cpp]]` — can index large corpora. The output
vectors are then upserted into `[[Vector Databases]]`, making this the front half of every retrieval loop.

## Implementation & Orchestration
Serve the encoder behind the OpenAI embeddings schema so ingestion code is provider-agnostic. `[[Ollama]]`,
`[[LM Studio]]`, `[[llama.cpp]]`, and `[[vLLM]]` all expose `/v1/embeddings`; route to it via
`[[Local Model Routing]]`.

```python
from openai import OpenAI
enc = OpenAI(base_url="http://localhost:11434/v1", api_key="none")
vecs = enc.embeddings.create(model="bge-m3", input=chunks).data   # batch of chunks
# upsert vecs into a local vector store for retrieval
```

Pin the model **and** version — changing embedders invalidates the entire index (query and corpus vectors
must share the same space), so re-embedding is a migration, tracked like a schema change. Apply
`[[Metadata Filtering]]` at query time and consider `[[Hybrid Search]]` (dense + BM25) for recall.

> [!tip]
> The single most consequential rule for `[[Local RAG]]`: **the query and the corpus must be embedded by
> the identical model+version.** Swapping the local embedder silently degrades retrieval to noise. Treat
> the embedding model as a versioned data contract, not a hot-swappable component.

## Design Trade-offs
| Axis | Local embeddings | Hosted embeddings |
| --- | --- | --- |
| Data residency | On-prem, private | Leaves the boundary |
| Marginal cost | ~Free (compute only) | Per-token billing |
| Quality ceiling | Good OSS models | Often higher (frontier) |
| Ops burden | You run/version it | Managed |

- Higher dimensions improve recall but inflate `[[Vector Databases]]` storage and query latency.
- Embedding-context truncation silently drops chunk tails; size chunks to the encoder's real max tokens.

## References
- [MTEB embedding leaderboard](https://huggingface.co/spaces/mteb/leaderboard)
- [Ollama embeddings](https://docs.ollama.com/api/introduction)
- [BGE / FlagEmbedding](https://github.com/FlagOpen/FlagEmbedding)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
