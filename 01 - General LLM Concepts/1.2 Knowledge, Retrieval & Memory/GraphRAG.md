---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Knowledge, Retrieval & Memory"
importance: "Very Important"
tags:
  - ai-architecture
  - knowledge-graph
  - rag
---

# GraphRAG

> [!abstract]
> GraphRAG augments retrieval by indexing a corpus as an entity-relationship graph and running community detection over it, so the model can reason over *global* structure (themes, multi-hop connections) rather than only the top-k nearest chunks returned by a vector search. It trades heavier ingestion cost for answers that require synthesis across many documents, and it excels precisely where [[Standard RAG]] degrades: "what are the recurring themes across this whole dataset?"

## Architectural Core
At ingestion, an LLM extracts entities and relationships from each chunk, which are merged into a [[Knowledge Graphs|knowledge graph]] via [[Entity Resolution]] to collapse duplicate mentions of the same node. Hierarchical community detection (typically Leiden) partitions the graph into nested clusters, and the pipeline pre-computes a natural-language *community summary* for each cluster at every level. At query time the system routes between two modes:

- **Local search** — anchor on the entities named in the query, walk their neighborhood, and pull the connected chunks, relationships, and covariates. This is entity-centric and answers "tell me about X."
- **Global search** — a map-reduce over community summaries: each summary independently answers the query, then a reduce step aggregates partial answers into a final response. This answers thematic, dataset-wide questions.

The graph is the durable state; the community summaries are a derived, cache-friendly projection of that state. GraphRAG sits *upstream* of the generation call, as an offline index feeding an online retrieval service.

## Implementation & Orchestration
Integrate GraphRAG as an offline indexing pipeline feeding an online retrieval service. The index build is a batch DAG (extract → resolve → cluster → summarize) run on a schedule; the query path is a thin router that picks local vs. global and assembles context. A query dispatch looks like:

```json
{ "query_type": "global", "community_level": 2, "response_type": "multiple paragraphs" }
```

Pair the graph store with a `[[Vector Databases|vector index]]` for hybrid recall — use [[Embeddings]] over entity descriptions and community summaries so `[[Semantic Search]]` can seed the graph walk, then expand along edges. Expose the whole retriever to agents as a `[[Model Context Protocol|MCP]]` tool so a planner can call `graphrag.global()` or `graphrag.local()` as a typed function. Attach [[Source Provenance]] to every extracted claim so answers remain auditable back to source chunks.

> [!important]
> For agentic pipelines, GraphRAG's global summaries collapse "read 400 chunks" into a bounded, cache-friendly context — critical when [[Context Window Budgeting]] and [[Prompt Caching]] govern per-call cost. A single global query that would blow the window under naive [[Standard RAG]] becomes a fixed-size map-reduce whose intermediate summaries are reusable across many queries.

## Design Trade-offs
| Axis | GraphRAG | [[Standard RAG]] |
| --- | --- | --- |
| Ingestion cost | High (LLM extraction per chunk) | Low (embed + upsert) |
| Global/thematic queries | Strong | Weak |
| Point-lookup latency | Moderate (graph walk) | Low (single ANN hop) |
| Freshness / incremental update | Harder | Easy |

- Token overhead at index time can be 10–100× [[Standard RAG]]; budget for it explicitly.
- Graph drift requires re-extraction; see [[Memory Refresh & Drift Detection]] and pair with [[Memory Pruning]] to bound graph size.
- Extraction quality caps everything downstream — a bad [[Entity Resolution]] pass fractures nodes and silently degrades recall.
- **Failure mode:** hallucinated edges during extraction propagate into community summaries, so a single bad relationship can bias every global answer touching that community.

## References
- [Microsoft GraphRAG](https://microsoft.github.io/graphrag/)
- [From Local to Global: A GraphRAG Approach (paper)](https://arxiv.org/abs/2404.16130)
- [Leiden community detection](https://www.nature.com/articles/s41598-019-41695-z)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
