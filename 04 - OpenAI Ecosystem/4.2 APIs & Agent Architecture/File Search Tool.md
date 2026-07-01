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

# File Search Tool

> [!abstract]
> The File Search Tool is a hosted `[[Built-in Tools|built-in]]` that turns `[[OpenAI Vector Stores]]`
> into managed retrieval for the `[[Responses API]]`: attach store IDs and the model retrieves relevant
> chunks, grounds its answer, and cites them — a fully managed `[[Standard RAG]]` stack with no
> embedding, chunking, or `[[Vector Databases|vector DB]]` operation on your side. It is the private-corpus
> counterpart to the `[[Web Search Tool]]`.

## Architectural Core
OpenAI handles the full retrieval path server-side: ingestion chunks and `[[Embeddings|embeds]]` files
into a `[[OpenAI Vector Stores|vector store]]`, and at query time the model runs `[[Semantic Search]]`
(with optional keyword blending toward `[[Hybrid Search]]`) plus reranking, then synthesizes a grounded
answer with citations. This collapses the classic ingest → embed → index → retrieve → rerank pipeline
into two API calls (create store, attach tool). The cost is loss of fine control: you cannot swap the
embedding model, tune the reranker, or apply arbitrary `[[Metadata Filtering]]` logic beyond what the
tool exposes.

## Implementation & Orchestration
Create a vector store, upload files, and reference the store on the tool. Use metadata attributes for
scoped retrieval and pass the results through `[[Structured Outputs]]` when you need typed extraction.

```json
{
  "model": "gpt-5.1",
  "tools": [{
    "type": "file_search",
    "vector_store_ids": ["vs_docs"],
    "filters": { "type": "eq", "key": "team", "value": "data-eng" }
  }]
}
```

> [!tip]
> File Search is the fastest route to grounded answers over private docs, but for advanced needs —
> custom rerankers, `[[GraphRAG]]`, `[[Hybrid Search]]` tuning, or on-prem data residency — a self-run
> `[[Vector Databases|vector index]]` exposed via `[[Model Context Protocol|MCP]]` gives control the
> managed tool cannot.

## Design Trade-offs
| Axis | File Search Tool | Self-hosted RAG |
| --- | --- | --- |
| Ops burden | Minimal (managed) | High (own the pipeline) |
| Tunability | Limited knobs | Full control of chunking/rerank |
| Data residency | OpenAI-hosted | Your infrastructure |

- Managed convenience vs. no control over embedding model or chunking strategy.
- Retrieval quality is opaque — instrument with `[[Evals]]` to catch recall regressions.
- Vendor coupling: no equivalent on `[[OpenAI-Compatible APIs]]`.

## References
- [OpenAI Agents Guide](https://developers.openai.com/api/docs/guides/agents)
- [Microsoft GraphRAG](https://microsoft.github.io/graphrag/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
