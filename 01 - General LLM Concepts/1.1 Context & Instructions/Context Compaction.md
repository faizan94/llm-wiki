---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Context, Instructions & Project Knowledge"
importance: "Good to Have"
tags:
  - ai-architecture
  - context-engineering
  - memory
---

# Context Compaction

> [!abstract]
> Context Compaction is the runtime process of summarizing or pruning an agent's accumulated conversation and tool-output history to fit the context window while preserving task-critical state. It is what keeps a long-running agent coherent past the point where raw history would overflow — trading verbatim recall for a distilled, lower-token representation of what matters.

## Architectural Core
As an agent loop runs, its transcript grows: user turns, model reasoning, tool calls, and (often the bulk) tool *outputs*. Compaction intercepts this before it exceeds the window and replaces older spans with a synthesized summary — typically an LLM-generated digest of decisions made, files touched, and open goals — while retaining recent turns verbatim. It is a state-compression operation over `[[Working Memory]]`, converting an unbounded append-only log into a bounded sliding representation. Where `[[Context Window Budgeting]]` is the *static* allocation of the window across system prompt, tools, and history, compaction is the *dynamic* mechanism that enforces the history portion of that budget over time.

The compacted summary can be persisted to `[[Long-Term Memory Stores]]` or `[[Git-as-Memory]]` so state survives even a full session reset (`[[Checkpoint, Rollback & Resume]]`).

## Implementation & Orchestration
```text
if tokens(history) > threshold:
    summary = summarize(history[:-k])   # digest all but last k turns
    history = [summary] + history[-k:]  # keep recent verbatim
```

Trigger compaction on a token threshold, a turn count, or explicitly (Claude's `/compact`, `[[Claude Context Compaction]]`). Curate *what* is summarized: preserve decisions, file paths, and unresolved goals; discard resolved tool chatter. Push heavy reference material out of the transcript entirely into an on-demand `[[LLM Wiki Pattern]]` or `[[Standard RAG]]` so it never needs compacting. For agents that must resume cleanly, write the summary to durable storage as a checkpoint.

> [!warning]
> Compaction is lossy by construction — the classic failure mode is summarizing away a constraint the agent later needs ("must not touch prod"), producing confident but out-of-bounds behavior. Anchor non-negotiables in the always-loaded `[[CLAUDE.md]]` / `[[AGENTS.md]]`, not in compactable history, so they survive every summarization pass.

## Design Trade-offs
- **Fidelity vs. footprint**: aggressive compaction frees tokens but drops nuance; conservative compaction preserves detail but delays the overflow it was meant to prevent.
- **Summarization cost**: each compaction is itself an LLM call — latency and token spend that scale with session length.
- **Determinism**: summaries are non-deterministic, complicating `[[Agent Tracing]]` and reproducibility.
- **Timing**: compact too late and you truncate mid-task; too early and you churn.

## References
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
