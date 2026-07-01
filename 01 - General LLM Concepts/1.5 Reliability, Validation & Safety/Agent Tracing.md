---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Reliability, Validation & Safety"
importance: "Very Important"
tags:
  - ai-architecture
  - observability
  - agent-patterns
---

# Agent Tracing

> [!abstract]
> Agent Tracing captures the full causal tree of an agent run — every model call, tool invocation, retrieval, sub-agent handoff, and their inputs/outputs/latencies/token counts — as nested spans you can replay after the fact. It is the observability substrate that makes non-deterministic multi-step agents debuggable, without it, a wrong final answer is an opaque black box.

## Architectural Core
A trace is a tree of spans: a root span per run, child spans per step (LLM call, `[[Tool Calling & Function Calling|tool call]]`, retrieval, guardrail check), each carrying attributes — prompt, completion, tool args/result, token usage, latency, model version, cost. Spans nest to reflect control flow, so a `[[Multi-Agent Coordinator]]` delegating to `[[Specialist Subagents]]` produces a nested trace that mirrors the actual `[[Agent Handoff]]` topology. This is distributed tracing (OpenTelemetry lineage) specialized for LLM semantics, where the "payloads" are prompts and completions rather than RPC bodies.

The architectural payoff is *replayability*: because the trace records the exact inputs at each step, you can reconstruct why the agent chose a tool, what context it saw, and where a `[[Reflection & Reflexion|reflexion]]` loop diverged. Traces are also the raw material for evaluation and monitoring — a failing production run becomes an `[[Evals|eval]]` case, and aggregate span metrics drive `[[Monitors & Recurring Checks]]`.

## Implementation & Orchestration
Adopt OpenTelemetry-compatible tracing (OpenLLMetry, LangSmith, Langfuse, or the `[[Agents SDK]]` built-in tracer) and propagate a trace id across sub-agents and tools so the tree stays connected.

```python
with tracer.start_span("agent.run", trace_id=tid) as root:
    root.set(user_input=q)
    with tracer.start_span("llm.plan") as s:
        s.set(model=m, prompt=p, tokens=usage, latency_ms=dt)
    with tracer.start_span("tool.search") as s:
        s.set(args=args, result=res)      # child span
```

Link each span to its `[[Tool-Call Audit Logs|audit log]]` entry and eval result; redact secrets so traces don't become a `[[Secrets Isolation|leak surface]]`.

> [!important]
> At agentic scale, tracing is non-negotiable: mean-time-to-diagnosis for a multi-step failure without traces can be hours of guesswork, versus minutes of reading the span that went wrong. It's also the feedback source that feeds `[[Evals]]`, cost attribution, and `[[Model Routing]]` decisions — you cannot optimize what you cannot see.

## Design Trade-offs
- **Payload volume & cost**: full prompt/completion capture is high-cardinality, high-storage — sample, truncate, or tier retention.
- **PII / secret exposure**: traces contain raw model I/O; enforce redaction and access control or the trace store becomes a compliance liability.
- **Instrumentation overhead**: naive synchronous export adds latency — export async/batched off the hot path.
- **Signal vs. noise**: over-instrumenting produces unreadable trees; span at meaningful boundaries (call, tool, handoff), not every function.

## References
- [OpenTelemetry](https://opentelemetry.io/docs/)
- [OpenAI Agents SDK — Tracing](https://developers.openai.com/api/docs/guides/agents)
- [Langfuse Tracing](https://langfuse.com/docs/tracing)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
