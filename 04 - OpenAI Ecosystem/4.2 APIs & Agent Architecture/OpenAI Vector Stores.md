---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "APIs & Agent Architecture"
importance: "Good to Have"
tags:
  - ai-architecture
  - rag
  - openai
---

# OpenAI Vector Stores

> [!abstract]
> OpenAI Vector Stores are the managed index backing the `[[File Search Tool]]`: you upload files and
> OpenAI chunks, `[[Embeddings|embeds]]`, indexes, and reranks them for you — a hosted
> `[[Vector Databases|vector database]]` that removes embedding-pipeline operations from your plate. They
> are the persistence layer of OpenAI's managed `[[Standard RAG]]` stack.

## Architectural Core
A vector store is a named collection that ingests raw files and materializes a searchable index:
chunking, embedding-model selection, upsert, and reranking are all handled server-side. Each object
carries metadata attributes usable for `[[Metadata Filtering]]` at query time, and the store is queried
implicitly through the `[[File Search Tool]]` during a `[[Responses API]]` call. Structurally it is the
same role a self-hosted `[[Vector Databases|vector DB]]` plays in `[[Standard RAG]]` — dense retrieval
over `[[Semantic Search|semantic]]` space — but with the ingestion and index lifecycle owned by OpenAI
rather than your data pipeline. The trade is opacity: the embedding model, chunking strategy, and
reranker are largely fixed.

## Implementation & Orchestration
Create a store, upload files (async ingestion), attach it to a File Search tool, and use metadata for
scoped retrieval. Treat store IDs as a resource in `[[CI-CD Agent Workflows]]` so index builds are
reproducible.

```python
store = client.vector_stores.create(name="policies")
client.vector_stores.files.upload_and_poll(vector_store_id=store.id, file=open("h.pdf","rb"))
# then reference store.id in a file_search tool
```

> [!tip]
> Vector Stores are ideal for getting grounded retrieval live fast, but they are a *black box* index.
> When you need `[[Hybrid Search]]`, `[[GraphRAG]]`, custom rerankers, or `[[Source Provenance]]`
> guarantees, run your own `[[Vector Databases|vector DB]]` and expose it via
> `[[Model Context Protocol|MCP]]` instead.

## Design Trade-offs
| Axis | OpenAI Vector Stores | Self-hosted vector DB |
| --- | --- | --- |
| Ops | Managed ingestion + index | You own the pipeline |
| Control | Fixed embedding/chunking | Full control |
| Residency | OpenAI-hosted | Your infrastructure |

- Zero-ops indexing vs. no control over embedding model or chunking granularity.
- Retrieval quality is opaque — instrument recall/precision with `[[Evals]]`.
- Cost scales with stored bytes and query volume; prune stale files like any `[[Memory Pruning]]` policy.

## References
- [OpenAI Agents Guide](https://developers.openai.com/api/docs/guides/agents)
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
