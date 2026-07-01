---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Knowledge, Retrieval & Memory"
importance: "Very Important"
tags:
  - ai-architecture
  - rag
---

# Embeddings

> [!abstract]
> An embedding is a dense vector that projects text (or code, images, audio) into a geometry where semantic proximity equals vector proximity. Embeddings are the encoding layer beneath [[Vector Databases]], [[Semantic Search]], [[Standard RAG]], and [[Long-Term Memory Stores]] — the function that makes "meaning" a distance you can index and query.

## Architectural Core
An embedding model maps a variable-length input to a fixed-dimension vector (commonly 384–3072 dims) such that cosine or dot-product distance approximates semantic similarity. Three properties dominate architecture:

- **Model symmetry:** the *same* model must embed both documents (at index time) and queries (at read time). Some models are asymmetric and expect a `query:` / `passage:` prefix — mismatching them silently tanks recall.
- **Dimensionality:** higher dims capture more nuance but cost more memory in the [[Vector Databases|vector store]] and more compute per comparison. Matryoshka-style models let you truncate dims to trade recall for footprint.
- **Domain fit:** general-purpose embeddings underperform on code, legal, or medical text; domain-tuned models (or fine-tuned adapters) materially lift retrieval quality.

Embeddings are deterministic given a fixed model version, which is what makes the index cacheable — but it also means a model upgrade invalidates the entire corpus.

## Implementation & Orchestration
Embed in batches through an API or a [[Local Embeddings|local embeddings]] endpoint, normalize if the index uses cosine, and upsert with payload and metadata in one pass:

```python
vecs = embed_model.encode(chunks, normalize_embeddings=True)  # batch
store.upsert([{ "id": i, "vector": v, "payload": {"text": c} }
             for i, (v, c) in enumerate(zip(vecs, chunks))])
```

Pin the model name and version into collection metadata so a drift check can detect a mismatch. Chunk *before* embedding — embedding quality collapses on inputs longer than the model's training window. For [[Hybrid Search]], generate both dense embeddings and sparse (BM25/SPLADE) vectors from the same chunks. For fully offline stacks, serve embeddings via [[vLLM]] or [[Ollama]].

> [!tip]
> Re-embedding is the most expensive silent liability in a retrieval stack. Because an embedding-model upgrade requires re-encoding the *entire* corpus, treat the model choice as a long-lived contract: benchmark on your own data with a small [[Evals|eval]] set before committing, not on a public leaderboard.

## Design Trade-offs
- **Quality vs. cost:** larger models and higher dims improve recall but raise per-token API cost and [[Vector Databases|index]] memory linearly.
- **Latency:** query-time embedding adds a network/compute hop before search; cache hot queries.
- **Portability:** switching providers usually means a full re-embed — vendor lock-in lives here.
- **Failure mode:** asymmetric-model prefix mismatch or a stale model version produces plausible-but-wrong neighbors that are hard to detect without an eval harness.
- **Truncation vs. recall:** Matryoshka truncation cuts memory but shaves recall — measure the cliff on your data.

## References
- [OpenAI Embeddings guide](https://platform.openai.com/docs/guides/embeddings)
- [MTEB embedding benchmark](https://huggingface.co/spaces/mteb/leaderboard)
- [Matryoshka Representation Learning](https://arxiv.org/abs/2205.13147)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
