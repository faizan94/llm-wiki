---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Knowledge, Retrieval & Memory"
importance: "Good to Have"
tags:
  - ai-architecture
  - memory
---

# Procedural Memory

> [!abstract]
> Procedural memory stores *how to do things* — reusable skills, workflows, and action sequences an agent has learned or been given. It is the "muscle memory" tier alongside the facts of [[Semantic Memory]] and the events of [[Episodic Memory]], and in practice it materializes as [[Reusable Agent Skills]], tool-use recipes, and prompt templates.

## Architectural Core
Procedural memory encodes *policy* rather than *fact*: given a situation, what sequence of tool calls and steps reliably produces the goal. It shows up in several concrete forms:

- **Skills / workflows** — named, parameterized action sequences ([[Reusable Agent Skills]], [[Claude Skills]]) loaded on demand.
- **Distilled strategies** — successful trajectories mined from [[Episodic Memory]] and generalized into a reusable plan.
- **Tool-use recipes** — the correct argument shapes and call order for a given API, cached to avoid re-deriving them.

Unlike declarative memory, procedural knowledge is *executable*: it directly shapes control flow. It is what lets an agent skip re-planning a task it has solved before, cutting both latency and token cost.

## Implementation & Orchestration
Store procedures as invocable units — a skill file, a saved plan, or a tool schema — and retrieve the relevant one into context rather than re-deriving the method each time:

```yaml
skill: reconcile-ledger
when: "task involves matching payments to invoices"
steps:
  - call: fetch_open_invoices
  - call: match_payments      # retry on 429 with backoff
  - call: post_reconciliation
```

Wire procedures into a [[Plan-and-Execute]] loop as the executor's playbook, and let a [[Reflection & Reflexion|reflection]] pass promote a repeatedly-successful [[Episodic Memory|episode]] into a durable procedure. Distribute them as [[Directory-Scoped Instruction Loading|directory-scoped]] instruction files or [[Model Context Protocol|MCP]]-exposed skills so the right procedure loads only when relevant.

> [!tip]
> Promote strategies, don't hard-code them. The highest-leverage self-improvement loop is mining [[Episodic Memory]] for successful trajectories and distilling them into named procedures — the agent gets faster and cheaper at recurring tasks without any retraining, and [[Context Window Budgeting|the context budget]] stays lean because only the matching skill loads.

## Design Trade-offs
- **Reuse vs. staleness:** a cached procedure saves planning cost but silently breaks when the underlying API or environment changes — pair with [[Memory Refresh & Drift Detection]].
- **Generalization risk:** over-generalizing one success into a "skill" produces a procedure that misfires on edge cases.
- **Discovery:** the agent must retrieve the *right* procedure; too many skills without good indexing degrades selection.
- **Failure mode:** an outdated recipe (wrong argument shape after an API change) executes confidently and fails deep in a workflow.

## References
- [Anthropic Claude Skills](https://code.claude.com/docs/en/skills)
- [Voyager: skill library agent (paper)](https://arxiv.org/abs/2305.16291)
- [Reflexion (paper)](https://arxiv.org/abs/2303.11366)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
