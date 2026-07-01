---
author: Faizan Khan
ecosystem: "Claude Ecosystem"
category: "Claude Project Context"
importance: "Good to Have"
tags:
  - ai-architecture
  - claude-code
  - memory
---

# Claude Auto Memory

> [!abstract]
> Claude Auto Memory is the self-updating loop in `[[Claude Code]]` where the agent appends learned facts — discovered build quirks, corrected conventions, resolved gotchas — back into a `[[CLAUDE.md]]` during a session, so knowledge earned once persists across future runs. It turns the memory file from a static contract into a write-back `[[Long-Term Memory Stores|long-term store]]`.

## Architectural Core
Where a plain instruction file is read-only context, auto memory closes the read-write loop: the agent detects a durable fact (e.g. "the test DB must be seeded before `pytest`"), and writes it into the appropriate memory layer resolved by `[[Additive Directory-Walk Context Loading]]`. Conceptually this is `[[Procedural Memory|procedural]]` and `[[Semantic Memory|semantic]]` memory consolidation — moving a fact from ephemeral `[[Working Memory]]` in the current window into durable storage that survives context reset.

Because writes land in a real file, they participate in the same discovery, `[[Claude Imports with @file|import]]`, and additive-load semantics as hand-authored memory — and, critically, in Git history, making the learning auditable and reversible.

## Implementation & Orchestration
Auto memory is typically prompted ("remember that…") or offered by the agent, and is edited/inspected through the `[[Claude Memory Command]]`. To keep it disciplined:

```text
- Route personal quirks → CLAUDE.local.md (gitignored)
- Route team-durable facts → committed CLAUDE.md / Project .claude CLAUDE.md
- Gate committed memory writes behind review in CI-CD Agent Workflows
```

Treat written memory as data that can drift; pair it with `[[Memory Refresh & Drift Detection]]` and `[[Memory Pruning]]` so stale facts get retired. Contrast it with runtime `[[Claude Context Compaction]]`, which summarizes a *live* window — auto memory instead persists *across* windows.

> [!important]
> Auto memory is how an agentic loop stops re-learning the same lesson every session, but unbounded write-back is a slow-motion context leak: every appended fact permanently inflates the durable footprint governed by `[[Context Window Budgeting]]`. Pair it with pruning, or the file grows until it competes with the task it was meant to help.

## Design Trade-offs
- **Persistence vs. bloat**: each write is paid for on every future session; without `[[Memory Pruning]]` the file monotonically grows.
- **Trust & correctness**: the agent can persist a *wrong* inference as durable fact — review committed writes; keep un-vetted ones in `[[CLAUDE.local.md]]`.
- **Merge conflicts**: automated edits to a committed `[[CLAUDE.md]]` collide with human edits; gate via `[[CI-CD Agent Workflows]]`.
- **Advisory, not enforcing**: remembered rules are still soft context; safety-critical constraints belong in `[[Claude Permission Modes]]` and `[[Approval Policies]]`.

## References
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)
- [Reflexion paper](https://arxiv.org/abs/2303.11366)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
