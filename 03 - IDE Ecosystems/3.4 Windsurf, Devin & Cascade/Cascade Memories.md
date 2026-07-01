---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Windsurf, Devin & Cascade"
importance: "Good to Have"
tags:
  - ai-architecture
  - windsurf
  - memory
---

# Cascade Memories

> [!abstract]
> Cascade Memories are Windsurf's auto-and-manual memory store: facts the Cascade agent captures during a session — architectural decisions, naming conventions, gotchas — and persists so they resurface in later sessions without re-prompting. Where `[[Cascade Rules]]` are author-written policy, Memories are agent-learned state, giving Cascade a form of durable `[[Long-Term Memory Stores|long-term memory]]` scoped to a workspace.

## Architectural Core
A memory is a small, retrievable record the agent writes to a persistent store and reads back at session start or on relevance. Functionally it spans two of the classic memory types: `[[Semantic Memory]]` (stable facts — "the auth service uses JWT with a 15-minute TTL") and `[[Episodic Memory]]` (what happened — "we tried X, it failed because Y"). Capture is dual-mode: the agent auto-records salient facts as it works, and the user can explicitly command a memory to be saved.

Because it is a write-back store, it closes a self-updating loop distinct from static instruction files: the agent's `[[Working Memory]]` (turn transcript) is lossy and compacted, but memories survive as consolidated knowledge — the same consolidation move that separates transient context from `[[Procedural Memory]]`.

## Implementation & Orchestration
Treat memories as a retrieval layer, not a dumping ground. In practice the store behaves like a lightweight `[[Semantic Search]]` index over captured facts, surfaced into context when relevant:

```text
# auto-captured
[decision] Migrations run via `make migrate`, never raw alembic.
[gotcha]   The ingest worker is NOT idempotent; dedupe upstream.
[convention] All timestamps stored UTC; convert at the edge.
```

Complement with `[[Cascade Rules]]` for durable policy and `[[Cascade Workflows]]` for procedures. For teams, promote high-value memories into the version-controlled `[[.windsurf rules directory]]` or the portable `[[AGENTS.md]]` so knowledge is shared and reviewed rather than trapped in one developer's private store. Apply `[[Memory Pruning]]` and `[[Memory Refresh & Drift Detection]]` to keep the store from accreting stale claims.

> [!tip]
> Memories are highest-value as an antidote to context loss across long sessions: when `[[Context Compaction]]` discards the transcript, a consolidated memory ("we already ruled out approach A") prevents the agent from re-deriving dead ends — the same leverage `[[Episodic Memory]]` gives any long-horizon agent.

## Design Trade-offs
| Axis | Cascade Memories | Static rules file |
| --- | --- | --- |
| Origin | Agent-learned + manual | Human-authored |
| Freshness | Self-updating | Manual edits |
| Trust | Needs pruning/validation | Reviewed in PR |

- Stale or wrong auto-captured facts silently steer the agent; schedule `[[Memory Refresh & Drift Detection]]`.
- Unbounded growth dilutes retrieval precision — enforce `[[Memory Pruning]]`.
- Private-by-default: not code-reviewed, so a bad memory bypasses PR scrutiny; promote critical ones to `[[.windsurf rules directory]]`.
- Retrieval miss: a relevant memory that doesn't surface is worse than none for reliability-critical steps.

## References
- [Cursor rules](https://cursor.com/docs/rules)
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
