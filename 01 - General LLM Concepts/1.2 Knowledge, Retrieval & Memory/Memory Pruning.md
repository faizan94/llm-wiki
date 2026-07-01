---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Knowledge, Retrieval & Memory"
importance: "Less Important"
tags:
  - ai-architecture
  - memory
---

# Memory Pruning

> [!abstract]
> Memory pruning is the eviction and consolidation policy that keeps [[Long-Term Memory Stores]] bounded — deciding which memories to drop, compress, or merge as the store grows. Without it, [[Episodic Memory]] grows without limit, retrieval precision decays, and cost climbs; pruning is the garbage collector of the memory hierarchy.

## Architectural Core
Pruning runs as a background maintenance job over the durable store, scoring each memory on a retention function and evicting or compressing the losers. Typical signals:

- **Recency** — time since last access (an LRU-style decay).
- **Frequency / utility** — how often a memory is actually retrieved and used.
- **Redundancy** — near-duplicate memories that [[Entity Resolution]]-style consolidation can merge into one.
- **Confidence / outcome** — low-confidence or failed-outcome [[Episodic Memory|episodes]] that no longer earn their storage.

Rather than hard-deleting, mature systems *consolidate*: summarize a cluster of episodes into one distilled [[Semantic Memory]] fact or [[Procedural Memory]] skill, preserving signal while shedding volume. Pruning shapes what the store *emphasizes*, not just its size.

## Implementation & Orchestration
Schedule pruning as a [[Scheduled Automations|scheduled]] or [[Monitors & Recurring Checks|recurring]] job that scores, then evicts or consolidates:

```python
for m in store.iter("episodic"):
    m.score = 0.5*recency(m) + 0.3*use_freq(m) + 0.2*m.confidence
evict(sorted_by_score[:overflow])        # drop the tail
consolidate(cluster_near_duplicates())   # merge redundant memories
```

Keep an audit trail ([[Source Provenance]]) of what was pruned so an eviction can be reviewed, and coordinate with [[Memory Refresh & Drift Detection]] so *stale* memories are refreshed or expired rather than merely aged out. Never prune on the hot path — it belongs in a background loop, not a request.

> [!tip]
> Consolidate before you delete. Summarizing a hundred routine [[Episodic Memory|episodes]] into one durable [[Procedural Memory|procedure]] or [[Semantic Memory|fact]] preserves the learning while reclaiming the space — hard deletion throws away signal you paid tokens to acquire. Pruning done right makes the store *sharper*, not just smaller.

## Design Trade-offs
- **Recall vs. footprint:** aggressive eviction shrinks the store and speeds retrieval but risks dropping a rarely-used memory that mattered.
- **Consolidation cost:** summarization burns tokens; batch it and run off-peak.
- **Irreversibility:** hard deletes are unrecoverable — prefer tiered archival over destructive eviction.
- **Failure mode:** pruning a memory still referenced by a [[Knowledge Graphs|graph]] edge or a [[Procedural Memory|procedure]] leaves a dangling reference.

## References
- [Generative Agents: memory retrieval + reflection (paper)](https://arxiv.org/abs/2304.03442)
- [MemGPT (paper)](https://arxiv.org/abs/2310.08560)
- [Letta memory management](https://www.letta.com/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
