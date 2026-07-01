---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "ChatGPT Product Extensions"
importance: "Good to Have"
tags:
  - ai-architecture
  - memory
  - openai
---

# ChatGPT Memory

> [!abstract]
> ChatGPT Memory is a managed, cross-conversation store that extracts salient user facts and preferences,
> persists them, and injects relevant items into future context automatically. It is a productized
> [[Long-Term Memory Stores|long-term memory store]] combining [[Semantic Memory|semantic]] facts and
> [[Episodic Memory|episodic]] history, distinct from the always-on declared overlay of [[Custom Instructions]].

## Architectural Core
Memory operates as a write-then-retrieve loop bolted onto the chat runtime. On the write path, a model
pass distills durable facts from a conversation (name, stack, standing preferences) and persists them as
discrete entries — this is [[Semantic Memory]] extraction. On the read path, before responding, the runtime
selects relevant entries (recency + [[Semantic Search|semantic relevance]]) and injects them into context,
functioning as an implicit [[Standard RAG]] over the user's own history. A parallel "reference chat history"
mode provides broader [[Episodic Memory]] recall across past sessions. The store is per-user, opaque, and
managed: you do not control its embedding model, [[Metadata Filtering]], or [[Memory Pruning]] policy. It
sits *outside* the conversation as a durable side-store, versus [[Working Memory]], which is the in-context
scratchpad of a single turn.

## Implementation & Orchestration
As an architect you consume rather than build this store, so the design work is boundary management:
decide what should be *declared* (stable policy → [[Custom Instructions]]) versus *learned* (evolving
preferences → Memory). For programmatic systems, this is the pattern to replicate explicitly with a
[[Long-Term Memory Stores|memory store]] over [[OpenAI Vector Stores]] plus a retrieval step:

```python
# self-managed analogue of ChatGPT Memory in an Agents SDK pipeline
facts = extract_durable_facts(conversation)     # write path (semantic memory)
store.upsert(user_id, embed(facts))             # persist to vector store
ctx = store.query(user_id, embed(user_msg), k=5)  # read path before responding
```

Own the write path so you can enforce provenance and [[Source Provenance]], and schedule
[[Memory Refresh & Drift Detection]] so stale facts do not silently steer behavior — the managed ChatGPT
store gives you none of these controls.

> [!important]
> Managed memory quietly grows the injected context and can encode stale or wrong facts that bias every
> future turn — a slow, hard-to-debug failure mode. In self-hosted pipelines, gate memory writes, attach
> [[Source Provenance|provenance]], and run [[Memory Pruning]] + [[Memory Refresh & Drift Detection]] so the
> store stays a trustworthy [[Long-Term Memory Stores|long-term store]] rather than an accumulating liability.

## Design Trade-offs
| Axis | ChatGPT Memory (managed) | Self-hosted memory store |
| --- | --- | --- |
| Setup | Zero | Build write + retrieve |
| Control (pruning, filters) | None | Full |
| Provenance / audit | Opaque | Explicit |
| Context cost | Auto-injected, uncapped | Budgeted by you |

- **Silent drift:** wrong learned facts persist until manually deleted; no [[Memory Refresh & Drift Detection]].
- **Privacy surface:** durable user data leaves the ephemeral turn — a compliance consideration for org use.
- **Overlap with instructions:** learned Memory can contradict declared [[Custom Instructions]]; keep the two roles crisp.

## References
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
