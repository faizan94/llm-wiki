---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Agent Design Patterns"
importance: "Good to Have"
tags:
  - ai-architecture
  - multi-agent
  - orchestration
---

# Multi-Agent Coordinator

> [!abstract]
> A multi-agent coordinator is the orchestration node that decomposes a goal, dispatches subtasks to [[Specialist Subagents]], and integrates their results — the "conductor" in an orchestrator-workers topology. It centralizes planning and routing so individual agents stay focused, context-isolated, and independently scalable.

## Architectural Core
The coordinator owns **global task state and the routing policy**; workers own local execution. Control flow follows a scatter-gather: the coordinator plans (often via [[Plan-and-Execute]] or [[Hierarchical Task Decomposition]]), spawns workers with scoped instructions and tool subsets, collects their outputs, and either synthesizes a final answer or issues the next round. Each worker runs in its *own context window*, which is the whole point: it keeps the coordinator's window clean and lets specialists carry deep, domain-specific context without polluting siblings.

This topology sits above [[Agent Handoff]] (which is peer-to-peer delegation) — the coordinator is a hub-and-spoke controller, not a chain. It is the pattern behind Claude's orchestrator/[[Specialist Subagents|subagent]] model and OpenAI's [[Agents SDK]] handoffs when a triage agent fans out work.

## Implementation & Orchestration
Define workers as addressable roles with typed I/O contracts; the coordinator dispatches and merges.

```python
plan = coordinator.plan(goal)                  # decompose into subtasks
results = parallel_map(
    lambda t: spawn_worker(role=t.role, ctx=t.scoped_context, tools=t.tools),
    plan.subtasks
)                                              # each worker = fresh context
final = coordinator.synthesize(goal, results)  # integrate + resolve conflicts
```

Give each worker only the tools and context it needs — least-privilege via [[Tool Permission Boundaries]]. Persist subtask state so partial failures resume through [[Checkpoint, Rollback & Resume]] rather than restarting the whole fan-out. Trace the entire tree with [[Agent Tracing]]; without a coordinated span hierarchy, multi-agent runs are undebuggable. In Claude this maps to [[Claude Subagents]]; in OpenAI to the [[Agents SDK]].

> [!tip]
> The coordinator's real job is **context isolation as a scaling lever**. A single mega-agent degrades as its window fills with unrelated subtask detail; fanning out to fresh-context workers keeps each reasoning problem small and cache-friendly. The cost you trade is coordination overhead and the risk of the coordinator becoming a serialization bottleneck.

## Design Trade-offs
- Token cost multiplies — every worker re-pays for its system prompt and tool schemas; N workers is roughly N× the base overhead.
- Coordinator is a single point of failure and a potential bottleneck; a bad decomposition dooms every downstream worker.
- Conflict resolution is non-trivial: two workers can return contradictory results, forcing a [[Critic & Verifier Loop]] or [[Reviewer & Implementer Split]] to arbitrate.
- Often overkill — a single [[ReAct Loop]] beats a multi-agent swarm on tasks that do not genuinely parallelize.

## References
- [Anthropic Claude Code subagents](https://code.claude.com/docs/en/sub-agents)
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
