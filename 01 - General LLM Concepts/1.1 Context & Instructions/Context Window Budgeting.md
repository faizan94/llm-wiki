---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Context, Instructions & Project Knowledge"
importance: "Good to Have"
tags:
  - ai-architecture
  - context-engineering
---

# Context Window Budgeting

> [!abstract]
> Context Window Budgeting is the deliberate allocation of a model's finite token window across competing consumers — system instructions, tool schemas, retrieved knowledge, and conversation history — so the highest-value context is always resident. It is the capacity-planning discipline of agent design: every token spent on ambient context is a token unavailable for reasoning and output.

## Architectural Core
The context window is a fixed resource (e.g. 200k tokens) partitioned each turn among: the system prompt and instruction files (`[[AGENTS.md]]`, `[[CLAUDE.md]]`), tool/function schemas, retrieved documents, few-shot examples, conversation history, and the reservation for the model's own generation. Budgeting is the allocation policy over this partition. It interacts with two runtime mechanisms: `[[Context Compaction]]` enforces the *history* line item dynamically, and retrieval (`[[Standard RAG]]`, `[[LLM Wiki Pattern]]`) governs the *knowledge* line item by loading on demand instead of statically.

Critically, budgeting also accounts for *position*: models degrade on information buried mid-context ("lost in the middle"), so the policy governs not just *how much* but *where* — high-priority constraints go at the edges. This is why `[[Long-Context Scaling]]` alone doesn't dissolve the problem; a bigger window still needs disciplined allocation.

## Implementation & Orchestration
```text
budget (200k) =
  system + instructions   ~4k   (keep CLAUDE.md lean, @import on demand)
+ tool schemas            ~6k   (prune unused tools per task)
+ retrieved knowledge    ~40k   (top-k, not the whole corpus)
+ history (compacted)    ~80k   (sliding + summary)
+ generation reserve     ~20k
```

Instrument token accounting per turn and set thresholds that trigger `[[Context Compaction]]` or eviction. Push static reference material out of the always-loaded prompt into `[[Reusable Agent Skills]]` (progressive disclosure) and on-demand retrieval. Use `[[Prompt Caching]]` to make a large stable prefix cheap so it doesn't crowd the *cost* budget even when it fits the *token* budget. Prune tool schemas per task — dozens of unused function definitions silently consume the window.

> [!important]
> Budgeting is the master constraint under which nearly every context pattern in this section exists: `[[Reusable Agent Skills]]`, the `[[LLM Wiki Pattern]]`, `[[Context Compaction]]`, and `applyTo`-scoped `[[File-Pattern Instructions]]` are all techniques for keeping the resident set small. Ignore the budget and even a 1M-token model produces vague, "lost-in-the-middle" output because the signal is drowned.

## Design Trade-offs
- **Breadth vs. depth**: more resident context improves recall but dilutes attention and raises cost/latency.
- **Static vs. on-demand**: pinning knowledge is simple but wasteful; retrieval is lean but adds a failure surface.
- **Cost coupling**: tokens map directly to spend — the budget is a bill, not just a limit.
- **Position sensitivity**: allocation must consider ordering, not only volume.

## References
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
