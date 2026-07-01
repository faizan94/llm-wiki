---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Knowledge, Retrieval & Memory"
importance: "Less Important"
tags:
  - ai-architecture
  - rag
---

# Metadata Filtering

> [!abstract]
> Metadata filtering constrains a retrieval query with structured predicates — tenant, source, date, language, permission scope — so [[Semantic Search]] runs only over the eligible subset of a [[Vector Databases|vector store]]. It is the mechanism that makes [[Standard RAG]] multi-tenant, permission-aware, and precise, and it is often a bigger quality lever than the embedding model itself.

## Architectural Core
Every chunk in the index carries a metadata payload alongside its vector. A filtered query pairs the vector similarity with a boolean predicate over that payload. The execution strategy is the whole game:

- **Pre-filtering** — restrict the candidate set to matching payloads *before* ANN search. Exact and safe, but can be slow when the filter is highly selective against an index not built for it.
- **Post-filtering** — run ANN search, then drop non-matching results. Fast, but a selective filter can leave *fewer than k* results — a silent recall failure.

Filtering is where retrieval meets access control and correctness: it is how you enforce that tenant A never retrieves tenant B's data, and how you scope [[Long-Term Memory Stores|memory]] reads to the right session.

## Implementation & Orchestration
Design the metadata schema at index time — you cannot filter on a field you didn't store. Index high-cardinality filter fields so pre-filtering stays fast:

```python
store.query(
    vector=embed(q), top_k=8,
    filter={"tenant": "acme", "lang": "en",
            "created": {"$gte": "2026-01-01"}})   # pre-filter
```

Push *security* filters (tenant, permission) server-side and treat them as [[Tool Permission Boundaries|non-negotiable boundaries]] — never let the model choose whether to apply them. Combine with [[Hybrid Search]] so the same predicate scopes both dense and sparse channels, and carry [[Source Provenance]] fields as filterable metadata.

> [!important]
> Metadata is where retrieval security lives. A permission or tenant filter is not a relevance tweak — it is an access-control boundary, and it must be enforced server-side and independently of model output. A prompt-injected instruction must never be able to widen the filter; wire it as a [[Deterministic Guardrails|deterministic guardrail]], not a suggestion.

## Design Trade-offs
| Axis | Pre-filter | Post-filter |
| --- | --- | --- |
| Correctness | Exact | Can under-fill top-k |
| Latency | Slower on selective filters | Faster |
| Recall guarantee | Full k over subset | Fewer than k possible |

- **Precision vs. speed:** pre-filtering is safe but can be slow; post-filtering is fast but risks empty results.
- **Schema lock-in:** you can only filter fields captured at index time — re-indexing to add a field is expensive.
- **Cardinality:** unindexed high-cardinality filters degrade pre-filter performance sharply.
- **Failure mode:** a missing or misconfigured tenant filter leaks cross-tenant data — a security incident, not a bug.

## References
- [Qdrant filtering docs](https://qdrant.tech/documentation/concepts/filtering/)
- [Pinecone metadata filtering](https://docs.pinecone.io/guides/data/filter-with-metadata)
- [OpenAI retrieval guide](https://platform.openai.com/docs/guides/retrieval)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
