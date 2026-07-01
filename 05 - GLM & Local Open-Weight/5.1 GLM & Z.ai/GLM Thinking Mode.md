---
author: Faizan Khan
ecosystem: "GLM & Local Open-Weight"
category: "GLM & Z.ai"
importance: "Good to Have"
tags:
  - ai-architecture
  - glm
  - agent-patterns
---

# GLM Thinking Mode

> [!abstract]
> Thinking Mode is GLM's toggleable reasoning path: when enabled the model produces an internal
> deliberation trace before its final answer or tool call, materially improving multi-step planning,
> debugging, and math-heavy code at the cost of extra tokens and latency. It is the concrete GLM
> instantiation of the `[[Reasoning vs Non-Reasoning Models]]` distinction, exposed as a per-request flag.

## Architectural Core
Mechanically, Thinking Mode conditions the decoder to emit a reasoning span (chain-of-thought) that
is separated from the user-facing content. That span is generated tokens — it consumes context budget
and inference time — but it lets the model decompose a problem, weigh tool choices, and self-correct
before committing. In an agent loop it sits at the deliberation step of a `[[ReAct Loop]]`: observe →
*think* → act. The toggle is state you control per call, so you can run a cheap non-thinking pass for
trivial edits and escalate to thinking for planning or a failed test — a routing decision, not a model swap.

## Implementation & Orchestration
Thinking is set via `extra_body` on the `[[GLM OpenAI-Compatible API]]` request; the field is honored
both by hosted Z.ai and by a self-hosted `[[vLLM]]` deployment.

```python
resp = client.chat.completions.create(
    model="glm-4.6",
    messages=history,
    extra_body={"thinking": {"type": "enabled"}},  # or "disabled"
)
```

Gate the toggle on task class. Cheap heuristic: enable thinking when the step involves planning,
a `[[Critic & Verifier Loop]]`, or a prior tool failure; disable it for mechanical rename/format
passes. Pair with `[[GLM Reasoning Effort]]` to control *how much* the model deliberates once enabled,
and with `[[Model Routing]]` to fall back to a non-reasoning path under latency SLAs.

> [!tip]
> Do not feed the reasoning trace back into the next turn's context — it is scratch, not memory.
> Retaining it inflates `[[Context Window Budgeting]]` and can anchor the model to a stale line of
> thought. Keep only the final answer/tool call in history; let `[[Working Memory]]` hold the rest.

## Design Trade-offs
| Axis | Thinking on | Thinking off |
| --- | --- | --- |
| Hard reasoning / debugging | Strong | Weak |
| Latency & token cost | High | Low |
| Determinism | Lower (longer sampling) | Higher |

- The reasoning span can dominate token cost on long agent runs; budget it against
  `[[Cost, Latency & Quality Tradeoffs]]`.
- Over-thinking simple tasks wastes latency and can *introduce* errors by second-guessing correct output.

## References
- [Z.ai GLM docs](https://docs.z.ai/guides/llm/glm-5.2)
- [ReAct paper](https://arxiv.org/abs/2210.03629)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
