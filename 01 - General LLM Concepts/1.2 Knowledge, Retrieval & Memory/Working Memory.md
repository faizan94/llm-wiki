---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Knowledge, Retrieval & Memory"
importance: "Good to Have"
tags:
  - ai-architecture
  - memory
---

# Working Memory

> [!abstract]
> Working memory is the model's *in-context* scratchpad: everything currently inside the context window — the system prompt, the running conversation, retrieved chunks, tool results, and intermediate reasoning. It is fast, volatile, and hard-capped by the context length, which makes it the scarcest resource in any agentic loop and the reason [[Long-Term Memory Stores]] and [[Context Compaction]] exist.

## Architectural Core
Working memory is not a store you write to — it *is* the prompt. Its defining property is that it is bounded and volatile: nothing persists past the call unless it is externalized to a durable tier. Everything competes for the same finite budget:

- **Static overhead** — system prompt, tool schemas, instructions.
- **Dynamic content** — conversation history, retrieved [[Standard RAG|RAG]] context, tool outputs.
- **Reasoning traces** — chain-of-thought and scratch work in reasoning models.

The architectural job is *curation*: decide what earns a slot each turn. This is [[Context Window Budgeting]] in action — retrieval hydrates working memory from [[Semantic Memory]] / [[Episodic Memory]], and compaction evicts what no longer earns its tokens.

## Implementation & Orchestration
Treat the window as a budget with reserved lanes, and retrieve just-in-time rather than front-loading everything:

```text
[system + tools]      ~10%   (fixed)
[retrieved facts]     ~30%   (top-k from Semantic/Episodic memory)
[live conversation]   ~50%
[reasoning headroom]  ~10%
```

Externalize durable state to [[Long-Term Memory Stores]] and pull it back on demand; summarize aging turns via [[Context Compaction]] before they crowd out the live task. In agent frameworks, wrap this as a context manager that ranks and trims candidates each turn, and lean on [[Prompt Caching]] so the static prefix isn't re-billed.

> [!important]
> Working memory is where token cost and quality collide. The "lost in the middle" effect means a bloated window doesn't just cost more — it degrades reasoning as relevant content gets buried. Disciplined curation via [[Context Window Budgeting]] and [[Context Compaction]] is the single highest-leverage lever on both [[Cost, Latency & Quality Tradeoffs|cost and quality]] in a long-running agent.

## Design Trade-offs
- **Capacity vs. cost:** larger windows fit more but linearly raise per-call token cost and latency.
- **Recall vs. dilution:** stuffing more context can *lower* answer quality (lost-in-the-middle), not raise it.
- **Volatility:** nothing survives the call — forgetting to externalize a hard-won result loses it entirely.
- **Failure mode:** silent truncation when the window overflows drops the oldest turns, and the agent forgets the original goal mid-task.

## References
- [Lost in the Middle (paper)](https://arxiv.org/abs/2307.03172)
- [Anthropic prompt caching](https://code.claude.com/docs/en/prompt-caching)
- [MemGPT: LLMs as operating systems (paper)](https://arxiv.org/abs/2310.08560)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
