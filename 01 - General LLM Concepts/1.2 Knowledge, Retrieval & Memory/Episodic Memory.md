---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Knowledge, Retrieval & Memory"
importance: "Good to Have"
tags:
  - ai-architecture
  - memory
---

# Episodic Memory

> [!abstract]
> Episodic memory records *events*: what happened, when, in what order, and with what outcome — the timestamped log of an agent's past interactions and actions. It complements the fact store of [[Semantic Memory]] and the skill store of [[Procedural Memory]], and it is what lets an agent say "last time I tried this, it failed with a rate-limit error."

## Architectural Core
Episodic memory is an append-mostly, time-ordered stream of interaction records: user turns, tool calls and their results, decisions, and outcomes. Each episode carries a timestamp, a session/task ID, and often an outcome label (success/failure). Two access patterns matter:

- **Recency:** the most recent episodes, cheap to fetch by time.
- **Relevance:** the most *similar* past episodes to the current situation, fetched by [[Semantic Search]] over embedded episode summaries.

It is the raw material from which [[Semantic Memory]] (stable facts) and [[Procedural Memory]] (reusable strategies) are later distilled by a reflection pass. Unbounded, it is the fastest-growing memory tier and the primary target of [[Memory Pruning]].

## Implementation & Orchestration
Log episodes as structured records, embed a short summary for relevance retrieval, and retrieve a small, ranked set into [[Working Memory]]:

```json
{ "episode_id": "e-8842", "ts": "2026-06-30T14:02Z",
  "task": "reconcile-ledger", "action": "call settle_invoice",
  "outcome": "error: 429 rate_limit", "session": "s-19" }
```

Feed failure episodes into a [[Reflection & Reflexion|Reflexion]] loop so the agent learns from prior errors rather than repeating them — this is the mechanism behind self-improving agents. Pair time-ordered storage in [[Git-as-Memory|git]] or an append log with an [[Embeddings|embedding]] index for hybrid recency+relevance retrieval, and expose it through an [[Model Context Protocol|MCP]] tool.

> [!important]
> Episodic memory is the substrate for learning from failure. A [[Critic & Verifier Loop|critic loop]] or [[Reflection & Reflexion|Reflexion]] step that retrieves "similar past failures" before acting is how agents stop repeating mistakes across sessions — but only if [[Memory Pruning]] keeps the log from growing unbounded and drowning the signal.

## Design Trade-offs
- **Recency vs. relevance:** time-ordered fetch is cheap but misses semantically similar older episodes; embedding retrieval catches them at added cost.
- **Growth:** the fastest-growing tier — without eviction, retrieval quality and storage cost both degrade.
- **Signal-to-noise:** most episodes are unremarkable; summarizing or scoring by outcome keeps retrieval useful.
- **Failure mode:** replaying a stale successful episode whose preconditions no longer hold leads the agent to repeat an action that now fails.

## References
- [Reflexion (paper)](https://arxiv.org/abs/2303.11366)
- [Generative Agents (paper)](https://arxiv.org/abs/2304.03442)
- [MemGPT / Letta](https://www.letta.com/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
