---
author: Faizan Khan
ecosystem: "Claude Ecosystem"
category: "Claude Automation"
importance: "Less Important"
tags:
  - ai-architecture
  - claude-code
  - automation
---

# Claude Session Management

> [!abstract]
> Claude Session Management is how `[[Claude Code]]` persists a conversation's full state — message
> history, tool results, and context — to disk so it can be continued (`--continue`) or resumed by id
> (`--resume`). It turns an otherwise stateless CLI invocation into a durable, threadable unit of work,
> the backbone of multi-step and long-running automation.

## Architectural Core
Each session is serialized to a transcript on disk keyed by a `session_id`, capturing the ordered
sequence of user turns, assistant turns, and tool-call results. Resuming replays that history back into
the context window so the agent regains its `[[Working Memory]]` — the durable analogue of the live
window governed by `[[Claude Context Compaction]]`. Two axes exist: `--continue` picks up the *most
recent* session in the current directory; `--resume <id>` targets a *specific* transcript, which is what
lets an orchestrator thread many independent workstreams.

This is Claude Code's `[[Checkpoint, Rollback & Resume]]` primitive. Combined with `[[Git-as-Memory]]`,
it splits state cleanly: the transcript holds *reasoning* state, while the repository holds *artifact*
state — together they make an interrupted agent recoverable.

## Implementation & Orchestration
Capture the id from a headless run and thread subsequent steps against it:

```bash
sid=$(claude -p "scaffold the service skeleton" --output-format json | jq -r '.session_id')
# ...later, same durable context...
claude -p "now add auth middleware and tests" --resume "$sid"
```

This underpins `[[Claude Code Headless Usage]]`, `[[Scheduled Automations]]`, and
`[[Monitors & Recurring Checks]]` — a scheduler resumes a session to give recurring work continuity
instead of a cold start. For parallelism, isolate per-session working trees with
`[[Git Worktrees for Parallel Agents]]` so concurrent resumes never clobber each other.

> [!tip]
> Treat the `session_id` as the workflow handle: persist it alongside the Git branch a run produced, and
> you can pause, inspect, and resume any autonomous agent hours later with full reasoning context —
> essential for durable pipelines where a single loop spans multiple scheduled invocations.

## Design Trade-offs
- **Context growth**: resumed sessions accumulate history and token cost; compact or checkpoint before they balloon.
- **Staleness**: a resumed transcript may reference files that changed on disk — reasoning state can desync from repo state.
- **Concurrency hazards**: resuming the same session from two workers races; enforce single-writer per id.
- **Retention/PII**: transcripts persist tool outputs and prompts — govern storage under `[[Secrets Isolation]]`.

## References
- [Claude Code sessions & resume](https://code.claude.com/docs/en/cli-reference)
- [Claude Code memory](https://code.claude.com/docs/en/memory)
- [Claude Code common workflows](https://code.claude.com/docs/en/common-workflows)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
