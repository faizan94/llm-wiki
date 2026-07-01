---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Knowledge, Retrieval & Memory"
importance: "Good to Have"
tags:
  - ai-architecture
  - memory
---

# Long-Term Memory Stores

> [!abstract]
> Long-term memory stores are the durable, external tiers an agent reads from and writes to across sessions — the persistent counterpart to volatile [[Working Memory]]. They back [[Semantic Memory]], [[Episodic Memory]], and [[Procedural Memory]], and are physically realized as [[Vector Databases]], [[Knowledge Graphs|knowledge graphs]], and append logs like [[Git-as-Memory|git]].

## Architectural Core
Long-term memory implements the classic hierarchy: a small, fast, volatile tier ([[Working Memory]]) over a large, slow, durable tier (the store). The store's contract is *retrieve-on-demand* — memory lives outside the context window and is paged in only when relevant, so capacity is decoupled from the model's context length. The backing engine is chosen by access pattern:

- **[[Vector Databases]]** — fuzzy similarity recall for [[Semantic Memory]] and [[Episodic Memory]].
- **[[Knowledge Graphs]]** — exact, multi-hop structured facts.
- **Append log / [[Git-as-Memory|git]]** — time-ordered, auditable event history.

The store is shared state across sessions and often across agents, which makes concurrency, consistency, and [[Source Provenance]] first-class concerns.

## Implementation & Orchestration
Expose the store behind a uniform `read` / `write` / `search` interface — an [[Model Context Protocol|MCP]] memory server is the clean abstraction — so the agent doesn't hard-code a backend:

```json
{ "op": "search", "tier": "episodic",
  "query": "settle_invoice 429 error", "top_k": 5 }
```

Gate writes by memory type (durable facts → [[Semantic Memory]], events → [[Episodic Memory]]), stamp each record with [[Source Provenance]] and a timestamp, and run background [[Memory Pruning]] and [[Memory Refresh & Drift Detection|refresh]] jobs so the store stays bounded and current. Retrieval hydrates [[Working Memory]] each turn under a strict [[Context Window Budgeting|context budget]].

> [!important]
> Externalized memory is what turns a stateless model into a stateful agent. By paging durable knowledge in and out on demand, the store makes an agent's effective memory unbounded while keeping each call's [[Working Memory]] small — the architectural move that lets [[Cost, Latency & Quality Tradeoffs|cost and quality]] scale sub-linearly with total knowledge.

## Design Trade-offs
| Axis | In-context ([[Working Memory]]) | External store |
| --- | --- | --- |
| Capacity | Hard-capped | Effectively unbounded |
| Latency | Zero (already loaded) | Retrieval hop |
| Persistence | Volatile | Durable across sessions |
| Cost model | Per-token, every call | Storage + retrieval |

- **Latency vs. capacity:** every retrieval adds a hop; caching hot memories hides it.
- **Consistency:** shared stores need write policies or agents overwrite each other's memory.
- **Growth:** unbounded stores degrade retrieval precision — [[Memory Pruning]] is not optional.
- **Failure mode:** retrieving a stale memory that contradicts current reality, absent [[Memory Refresh & Drift Detection]].

## References
- [MemGPT: LLMs as operating systems (paper)](https://arxiv.org/abs/2310.08560)
- [Letta memory architecture](https://www.letta.com/)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
