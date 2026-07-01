---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Knowledge, Retrieval & Memory"
importance: "Less Important"
tags:
  - ai-architecture
  - knowledge-graph
---

# Entity Resolution

> [!abstract]
> Entity resolution (a.k.a. deduplication or record linkage) collapses multiple surface mentions — "IBM", "I.B.M.", "International Business Machines" — into a single canonical entity. It is the correctness gate for any [[Knowledge Graphs|knowledge graph]], the step that decides whether [[GraphRAG]] extraction produces one coherent node or a fractured cloud of near-duplicates.

## Architectural Core
Entity resolution runs as a merge stage between extraction and graph construction. It has three logical steps:

- **Blocking:** partition candidate mentions into buckets (by normalized name, type, or [[Embeddings|embedding]] neighborhood) so you compare O(n·b) pairs instead of O(n²).
- **Matching:** score candidate pairs via string similarity, embedding distance, or an LLM adjudication call.
- **Clustering / merging:** group matched mentions into one canonical node and reconcile their attributes.

The output is an identity map from raw mentions to canonical IDs. Every downstream traversal, community-detection pass in [[GraphRAG]], and count depends on this map being correct — resolution errors don't degrade gracefully, they corrupt structure.

## Implementation & Orchestration
Blend cheap signals first, escalate to expensive ones only for ambiguous pairs:

```python
if name_normalize(a) == name_normalize(b):        # deterministic
    merge(a, b)
elif cosine(embed(a.ctx), embed(b.ctx)) > 0.92:   # embedding block
    merge(a, b)
else:
    merge_if(llm_adjudicate(a, b))                # LLM tie-breaker
```

In a [[Codebase Knowledge Graphs|codebase graph]] this is nearly free — a fully-qualified symbol name *is* the canonical ID. For prose graphs, keep a persistent alias table so resolution is stable across incremental [[Memory Refresh & Drift Detection|refreshes]] rather than re-deciding identity every run, and preserve [[Source Provenance]] on each merged mention.

> [!tip]
> Make merges reversible. Store the mention→canonical map as data, not as a destructive in-place merge, so a bad resolution can be split back apart when a later [[Memory Refresh & Drift Detection|drift-detection]] pass surfaces the error. Irreversible merges are how a knowledge graph silently rots.

## Design Trade-offs
- **Precision vs. recall:** aggressive matching merges distinct entities (over-merge); conservative matching leaves duplicates (under-merge). Both quietly break [[Knowledge Graphs|graph]] queries.
- **Cost:** LLM adjudication on every pair is prohibitive — blocking is what makes it tractable.
- **Stability:** without a persistent alias table, incremental runs reassign identities and thrash the graph.
- **Failure mode:** an over-merge fuses two real entities into one node, corrupting every relationship attached to both — often invisible until a downstream count looks wrong.

## References
- [dedupe.io record linkage](https://docs.dedupe.io/en/latest/)
- [Entity resolution survey](https://arxiv.org/abs/2008.04443)
- [Microsoft GraphRAG](https://microsoft.github.io/graphrag/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
