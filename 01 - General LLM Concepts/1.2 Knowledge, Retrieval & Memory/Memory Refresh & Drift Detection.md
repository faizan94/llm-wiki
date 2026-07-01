---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Knowledge, Retrieval & Memory"
importance: "Less Important"
tags:
  - ai-architecture
  - memory
---

# Memory Refresh & Drift Detection

> [!abstract]
> Memory refresh and drift detection keep stored knowledge *current*: detecting when a fact in [[Semantic Memory]], an index in a [[Vector Databases|vector store]], or a [[Knowledge Graphs|knowledge graph]] has gone stale relative to its source, and re-verifying or expiring it. It is the maintenance loop that stops a retrieval system from confidently serving yesterday's truth.

## Architectural Core
Drift is the divergence between stored state and ground truth. It shows up in several forms, each needing a different detector:

- **Source drift** — the underlying document changed; detect via content hash or version mismatch against [[Source Provenance]].
- **Fact drift** — a stored [[Semantic Memory]] assertion is now false; detect by re-verification against the live source.
- **Embedding drift** — the [[Embeddings]] model was upgraded, so old vectors are incomparable with new ones; detect by model-version tag mismatch and repair by re-embedding.
- **Graph drift** — new documents invalidate [[GraphRAG]] community summaries; repair by incremental re-extraction.

Refresh is the repair action: re-verify, re-embed, or re-extract. The two run as a paired detect→repair loop over [[Long-Term Memory Stores]].

## Implementation & Orchestration
Stamp every record with a source version, a model version, and an `as_of` timestamp so drift is *detectable* — you cannot refresh what you can't date. Run detection as a [[Monitors & Recurring Checks|recurring check]]:

```python
for m in store.iter():
    if source_hash(m.provenance) != m.stored_hash:      # source drift
        enqueue_refresh(m)
    if m.embed_model_version != CURRENT_EMBED_VERSION:  # embedding drift
        enqueue_reembed(m)
```

Schedule refresh as a [[Scheduled Automations|scheduled automation]], batch re-embeds off-peak, and coordinate with [[Memory Pruning]] so hopelessly stale memories are expired rather than endlessly re-verified. Emit drift events into [[Agent Tracing|traces]] so silent staleness becomes an observable signal.

> [!important]
> Staleness is the failure mode retrieval systems hide best. A stale fact retrieves and reads exactly like a fresh one, so without an explicit drift loop the system degrades invisibly — right up until it confidently cites a deprecated API or an expired policy. Versioned [[Source Provenance]] plus a scheduled detect→repair pass is what converts silent rot into a managed, observable process.

## Design Trade-offs
- **Freshness vs. cost:** frequent re-verification keeps memory current but burns tokens and compute — tune cadence to how fast each source actually changes.
- **Detection precision:** hash-based source drift is cheap and exact; semantic fact drift needs an LLM re-check and is costlier and noisier.
- **Repair blast radius:** an [[Embeddings|embedding]]-model upgrade forces a full re-embed — the most expensive refresh — so version deliberately.
- **Failure mode:** no drift loop at all means confidently-served stale answers, the hardest retrieval bug to notice.

## References
- [Continual learning / concept drift survey](https://arxiv.org/abs/2004.05785)
- [Microsoft GraphRAG incremental indexing](https://microsoft.github.io/graphrag/)
- [W3C PROV provenance model](https://www.w3.org/TR/prov-overview/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
