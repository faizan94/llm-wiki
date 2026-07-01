---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Agent Design Patterns"
importance: "Very Important"
tags:
  - ai-architecture
  - agent-patterns
  - planning
---

# Plan-and-Execute

> [!abstract]
> Plan-and-Execute separates a task into an up-front *planning* phase that produces an explicit multi-step plan, followed by an *execution* phase that runs those steps — often with a cheaper model or deterministic runner. Decoupling the two lets you commit reasoning tokens once, then execute predictably, rather than re-deriving the whole strategy at every step like a [[ReAct Loop]].

## Architectural Core
The pattern splits control flow into two stages with a **materialized plan as the intermediate state**. Stage one: a strong planner model decomposes the goal into an ordered (or dependency-graphed) list of subtasks. Stage two: an executor walks that list, invoking tools per step. The plan is a first-class artifact — it can be logged, validated, diffed, resumed, and shown to a human before any side effects occur. This is the structural basis of the [[Planner & Executor Split]] and scales up into [[Hierarchical Task Decomposition]] when steps themselves decompose.

Crucially, execution can be *deterministic* once the plan is fixed: the executor need not reason, only dispatch. That moves the stochastic cost to a single planning call and lets [[Model Routing]] send execution steps to a cheaper, faster model.

## Implementation & Orchestration
Emit the plan as structured data so the executor and any human reviewer consume the same artifact.

```json
{
  "goal": "Backfill Q2 revenue table",
  "steps": [
    { "id": 1, "tool": "list_partitions", "args": { "table": "raw_sales" } },
    { "id": 2, "tool": "run_transform", "args": { "partition": "$1.output" }, "depends_on": [1] },
    { "id": 3, "tool": "validate_row_counts", "depends_on": [2] }
  ]
}
```

Constrain plan generation with [[Strict JSON Schema Outputs]] so steps are machine-executable. Add a **replan** edge: if an executor step fails, hand the failure back to the planner to patch the remaining plan (this is what LangChain's plan-and-execute and BabyAGI-style loops do). Gate destructive steps behind [[Approval Policies]] and [[Human-in-the-Loop Escalation]]. Persist the plan so [[Checkpoint, Rollback & Resume]] can restart mid-run.

> [!important]
> The materialized plan is the pattern's leverage point for production: it is *auditable before execution*. A human or a [[Deterministic Guardrails]] layer can approve, veto, or edit the plan before a single irreversible action fires — something a step-by-step [[ReAct Loop]] cannot offer because it never exposes the full trajectory in advance.

## Design Trade-offs
| Axis | Plan-and-Execute | ReAct Loop |
| --- | --- | --- |
| Adaptivity to surprises | Low (unless replanning) | High |
| Cost predictability | High | Low |
| Auditability pre-execution | Strong | None |
| Best for | Structured, decomposable tasks | Open-ended, interactive tasks |

- Brittle when the environment diverges from the plan's assumptions — mandatory replanning erodes the cost advantage.
- Planning errors are expensive: a flawed plan executes flawlessly toward the wrong outcome. Pair with a [[Critic & Verifier Loop]].
- Over-planning wastes tokens on trivial tasks better served by a direct [[ReAct Loop]].

## References
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [ReAct paper (contrast)](https://arxiv.org/abs/2210.03629)
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
