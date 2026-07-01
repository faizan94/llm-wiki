---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Agent Design Patterns"
importance: "Good to Have"
tags:
  - ai-architecture
  - agent-patterns
  - orchestration
---

# Planner & Executor Split

> [!abstract]
> The planner/executor split assigns strategy and execution to two distinct roles — often two different models — so the expensive reasoning model plans while a cheaper, faster model (or deterministic runner) executes. It is the role-level realization of [[Plan-and-Execute]], turning a phase separation into an organizational one with independent scaling and cost profiles.

## Architectural Core
Two agents share a **plan artifact as their contract**. The planner consumes the goal and emits a structured, ordered set of steps; the executor consumes that plan and runs each step, reporting outcomes back. The interface between them is the leverage point: a strict schema means the executor never has to *interpret* — it dispatches. State lives in the plan document plus the executor's per-step results, which flow back to trigger replanning on failure.

This split is what lets [[Model Routing]] send the planning call to a reasoning-heavy model and every execution call to a small, cheap one — the economics that make long agent runs affordable. It generalizes upward into a [[Multi-Agent Coordinator]] (planner = coordinator, executors = workers) and pairs naturally with a [[Reviewer & Implementer Split]] when execution needs a quality gate.

## Implementation & Orchestration
Keep the two roles as separate model calls with a typed plan between them and a replan feedback edge.

```python
plan = planner_model(goal)                         # strong/reasoning model
for step in plan.steps:
    result = executor_model(step)                  # cheap/fast model
    if result.failed:
        plan = planner_model(goal, feedback=result)  # replan remainder
        break
```

Constrain the plan with [[Strict JSON Schema Outputs]] so the executor's input is machine-consumable. Use [[Reasoning vs Non-Reasoning Models]] to justify the split — reasoning for planning, non-reasoning for execution. Persist the plan for [[Checkpoint, Rollback & Resume]], and route destructive executor steps through [[Human-in-the-Loop Escalation]].

> [!important]
> The cost asymmetry is the entire argument. Planning is a small number of high-value tokens; execution is a large number of low-value ones. Sending both to a frontier model is the most common quiet budget leak in agentic systems — split the roles and route each to its right-sized model to cut execution cost by an order of magnitude without hurting plan quality.

## Design Trade-offs
| Axis | Planner/Executor split | Single-model loop |
| --- | --- | --- |
| Cost efficiency | High (right-sized models) | Low |
| Coordination complexity | Higher | Lower |
| Replanning responsiveness | Lower (round-trip) | N/A |

- The interface schema is a rigidity: if the executor hits situations the plan did not anticipate, it must round-trip to the planner, adding latency.
- Two models mean two failure surfaces and a handoff to debug — invest in [[Agent Tracing]].
- Weaker adaptivity than a unified [[ReAct Loop]]; best when the task decomposes cleanly and execution is mechanical.

## References
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [ReAct paper](https://arxiv.org/abs/2210.03629)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
