---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Agent Design Patterns"
importance: "Good to Have"
tags:
  - ai-architecture
  - agent-patterns
  - durability
---

# Checkpoint, Rollback & Resume

> [!abstract]
> Checkpointing periodically serializes an agent's full state — transcript, plan, memory, and tool outputs — so a run can be paused, rolled back to a known-good point, or resumed after a crash or human pause. It is the durability layer that turns fragile long-running agents into restartable, recoverable workflows, the agentic analog of database savepoints.

## Architectural Core
The pattern makes **agent state a first-class, persistable artifact**. At defined boundaries — after each [[ReAct Loop]] step, each [[Plan-and-Execute]] stage, or each [[Hierarchical Task Decomposition|subtree]] completion — the runtime snapshots the state to durable storage keyed by a run ID. Three operations follow: *resume* (reload the latest snapshot and continue), *rollback* (reload an *earlier* snapshot to undo a bad trajectory), and *fork* (branch from a snapshot to explore alternatives). The hard part is capturing enough state to be faithful — messages, pending tool calls, memory buffers, RNG/seed — while keeping snapshots small enough to write frequently.

This is what makes [[Human-in-the-Loop Escalation]] viable: a run can suspend for an arbitrary human-reply latency and resume exactly where it paused. [[Git-as-Memory]] and durable-execution engines (Temporal-style) are common substrates.

## Implementation & Orchestration
Snapshot at loop boundaries; make writes idempotent and keyed by step.

```python
def step_with_checkpoint(run_id, state):
    state = agent_step(state)
    store.put(run_id, state.step_id, serialize(state))   # durable snapshot
    return state

def resume(run_id):
    return deserialize(store.latest(run_id))             # crash recovery
```

Store snapshots in a durable backend and version them so rollback can target any prior step. For coding agents, [[Git Worktrees for Parallel Agents]] give near-free rollback — each checkpoint is a commit, and reverting is a `git reset`. Tie checkpoint IDs into [[Agent Tracing]] so a trace step maps to a recoverable state. Combine with [[Reflection & Reflexion]]: on failure, roll back *and* inject the lesson before retrying.

> [!important]
> For scaling, checkpointing is what makes expensive agent runs *economically survivable*. A 40-minute, $12 agent trajectory that dies at minute 38 with no checkpoint is a total loss; with per-step snapshots it resumes for cents. Durability is not a nicety on long-horizon or overnight agents — it is the difference between a production system and a demo.

## Design Trade-offs
| Axis | Frequent checkpoints | Sparse / none |
| --- | --- | --- |
| Recovery granularity | Fine (per step) | Coarse / total loss |
| Storage + write overhead | High | Low |
| Rollback precision | Precise | Restart-only |

- State capture is easy to get subtly wrong — miss a memory buffer or seed and the resumed run diverges. Test resume paths as first-class code.
- Snapshot storage grows fast on long runs; prune or compact via [[Memory Pruning]].
- Rollback of *side effects* is the real challenge — reverting the transcript does not un-send an email. Pair with [[Approval Policies]] so irreversible actions gate before they fire.

## References
- [Anthropic Claude Code hooks](https://code.claude.com/docs/en/hooks)
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
