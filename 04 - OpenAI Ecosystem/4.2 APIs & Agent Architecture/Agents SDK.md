---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "APIs & Agent Architecture"
importance: "Good to Have"
tags:
  - ai-architecture
  - openai
  - agent-patterns
---

# Agents SDK

> [!abstract]
> The OpenAI Agents SDK is a thin, code-first orchestration layer over the `[[Responses API]]` that
> encodes agents, tools, handoffs, guardrails, and tracing as composable primitives. It gives an
> architect a typed loop for building multi-agent systems without hand-rolling the tool-dispatch and
> state-threading machinery, while keeping the runtime model provider-agnostic enough to target
> `[[OpenAI-Compatible APIs]]`.

## Architectural Core
The SDK defines an `Agent` as a bundle of instructions, a tool set, an output type, and optional
handoff targets. Its runner drives the agent loop: call the model, execute any resolved tool or
`[[OpenAI Function Calling]]` request, feed results back, and repeat until a terminal
`[[Structured Outputs|typed output]]` is produced or a `[[Human-in-the-Loop Escalation|handoff]]`
fires. Two control-flow primitives matter most: `[[Agent Handoff]]`, which transfers the conversation
to a specialist agent (a `[[Multi-Agent Coordinator]]` pattern), and *guardrails*, which run
validation in parallel to short-circuit unsafe or off-policy runs — a concrete
`[[Deterministic Guardrails]]` hook. `[[Agent Tracing]]` is built in, capturing every span for replay.

## Implementation & Orchestration
Agents are declared as data, tools as decorated functions with auto-generated
`[[Strict JSON Schema Validation|strict schemas]]`, and specialists as handoff targets. The runner
sits on the `[[Responses API]]` by default but can swap the model backend.

```python
from agents import Agent, Runner, function_tool

@function_tool
def query_warehouse(sql: str) -> str: ...

triage = Agent(name="triage", instructions="Route to a specialist.",
               handoffs=[analyst_agent], tools=[query_warehouse])
result = Runner.run_sync(triage, "Summarize churn by cohort.")
```

> [!tip]
> Model your fleet as a `[[Planner & Executor Split]]` or `[[Reviewer & Implementer Split]]` of narrow
> agents joined by `[[Agent Handoff]]`, not one god-agent with 40 tools. Fewer tools per agent means
> smaller schemas, cheaper context, and far more reliable tool selection at scale.

## Design Trade-offs
- Simplicity vs. control: the runner hides the loop, so custom retry, `[[Checkpoint, Rollback & Resume]]`,
  or `[[Model Fallback]]` logic must be threaded through hooks rather than owned outright.
- Lock-in gradient: handoffs and guardrails are portable Python, but built-in `[[Agent Tracing]]` and
  server-side tools bias you toward the OpenAI runtime.
- Debuggability: multi-agent handoff chains obscure causality; lean on tracing spans and
  `[[Tool-Call Audit Logs]]`.

## References
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling)
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
