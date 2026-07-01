---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Knowledge, Retrieval & Memory"
importance: "Good to Have"
tags:
  - ai-architecture
  - memory
---

# Semantic Memory

> [!abstract]
> Semantic memory is an agent's store of durable, context-free *facts* — "the invoice service is owned by team data-eng," "the API rate limit is 100 rps." It is the knowledge-base tier of the memory hierarchy, distinct from [[Episodic Memory]] (what happened) and [[Procedural Memory]] (how to act), and it is typically backed by [[Vector Databases]] or a [[Knowledge Graphs|knowledge graph]].

## Architectural Core
Semantic memory holds decontextualized assertions that remain true independent of the session in which they were learned. Two backing shapes dominate:

- **Vector-backed:** facts stored as embedded text, retrieved by [[Semantic Search]] — flexible, fuzzy, easy to write.
- **Graph-backed:** facts stored as typed triples in a [[Knowledge Graphs|knowledge graph]], enabling exact multi-hop queries and clean [[Entity Resolution]] but demanding schema discipline.

It functions as the agent's [[Long-Term Memory Stores|long-term]] world model. Writes are extractions of stable facts from conversation or documents; reads are retrievals that hydrate [[Working Memory]] for the current task. The invariant is *staleness control* — a fact that was true is not necessarily true now.

## Implementation & Orchestration
Gate writes so only durable facts enter — not transient session state, which belongs in [[Episodic Memory]]. Retrieve the top-k relevant facts and inject them into the prompt:

```json
{ "memory_type": "semantic",
  "fact": "invoice-svc SLA = 99.9%",
  "confidence": 0.9,
  "source": "runbook#sla",
  "as_of": "2026-06-01" }
```

Carry a `source` ([[Source Provenance]]) and an `as_of` timestamp so a [[Memory Refresh & Drift Detection|drift check]] can expire stale facts and [[Memory Pruning]] can evict low-value ones. Expose reads/writes as [[Model Context Protocol|MCP]] tools so an agent updates its world model deliberately rather than silently.

> [!tip]
> Version facts, don't overwrite them. Keeping `as_of` timestamps and confidence turns semantic memory from a fragile key-value blob into something a [[Memory Refresh & Drift Detection|refresh]] pass can reason about — letting the agent prefer the newest assertion and flag contradictions instead of silently trusting whatever was written last.

## Design Trade-offs
| Axis | Vector-backed | Graph-backed |
| --- | --- | --- |
| Write ease | High | Lower (schema) |
| Multi-hop query | Weak | Strong |
| Contradiction handling | Manual | Structural |

- **Staleness vs. cost:** aggressive refresh keeps facts current but re-verification burns tokens.
- **Trust:** an unverified extracted fact can poison every future answer that retrieves it — provenance is mandatory.
- **Failure mode:** contradictory facts coexist with no resolution policy, and the model retrieves whichever ranks higher, nondeterministically.

## References
- [MemGPT / Letta memory tiers](https://www.letta.com/)
- [Generative Agents (paper)](https://arxiv.org/abs/2304.03442)
- [Neo4j knowledge graph docs](https://neo4j.com/docs/getting-started/appendix/graphdb-concepts/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
