---
author: Faizan Khan
ecosystem: "Claude Ecosystem"
category: "Claude Project Context"
importance: "Good to Have"
tags:
  - ai-architecture
  - claude-code
  - context-engineering
---

# Claude Context Compaction

> [!abstract]
> Claude Context Compaction is `[[Claude Code]]`'s runtime mechanism for surviving long sessions: when the conversation approaches the context limit it summarizes prior turns into a dense recap and continues, so an agent loop can run for hundreds of tool calls without hard-truncating history. It is the Claude-specific instance of the generic `[[Context Compaction]]` pattern.

## Architectural Core
As a session grows, accumulated tool outputs, file reads, and dialogue push toward the model's window ceiling. Compaction intercepts this by replacing older, low-signal turns with an LLM-generated summary that preserves decisions, open threads, and state, while dropping verbatim bulk (large diffs, log dumps). The live `[[Working Memory|working window]]` is thereby held under budget without ending the run.

Crucially, compaction operates on the *ephemeral* conversation, not on persisted memory: it does not touch `[[CLAUDE.md]]` or the `[[Additive Directory-Walk Context Loading|loaded memory stack]]`. That durable layer is re-injected fresh each turn regardless of compaction, which is exactly why keeping it lean (via `[[Claude Imports with @file]]` and `[[Memory Pruning]]`) matters — compaction can shrink history but not your always-on memory.

## Implementation & Orchestration
Compaction fires automatically near the threshold and can be invoked deliberately:

```text
/compact                       # summarize now, before a big new phase
/compact focus on the failing auth tests   # steer what the summary keeps
```

Trigger it manually at natural phase boundaries in a `[[Plan-and-Execute]]` or `[[ReAct Loop]]` — after planning, before execution — so the summary is written while intent is fresh. For state that must *outlive* the session entirely, promote it to `[[Claude Auto Memory]]`, `[[Git-as-Memory]]`, or a `[[Checkpoint, Rollback & Resume]]` artifact rather than trusting a lossy recap.

> [!important]
> Compaction is what makes `[[Long-Running Agent Environments|long-running agents]]` viable, but it is *lossy by construction* — every compaction risks dropping a detail the model later needs. Under `[[Context Window Budgeting]]`, the design goal is to compact rarely and cheaply: keep durable facts in memory files and large artifacts on disk, so the window carries reasoning, not payload.

## Design Trade-offs
| Axis | Compact aggressively | Compact rarely |
| --- | --- | --- |
| Session length reachable | Long | Shorter |
| Detail loss risk | Higher | Lower |
| Summarization token cost | Recurring | Minimal |

- **Silent forgetting**: a summarized-away fact resurfaces as a hallucinated or repeated action — anchor critical state outside the window.
- **Cache invalidation**: rewriting history can disrupt `[[Prompt Caching]]`, adding cost right when the session is already heavy.
- **Non-determinism**: two runs compact differently, making failures harder to reproduce; lean on `[[Agent Tracing]]`.

## References
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)
- [Reflexion paper](https://arxiv.org/abs/2303.11366)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
