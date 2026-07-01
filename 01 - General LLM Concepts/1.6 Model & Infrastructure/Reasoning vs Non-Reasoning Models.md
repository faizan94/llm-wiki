---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Model & Infrastructure"
importance: "Good to Have"
tags:
  - ai-architecture
  - infrastructure
  - reasoning
---

# Reasoning vs Non-Reasoning Models

> [!abstract]
> Reasoning models spend additional *inference-time compute* generating an internal chain of thought before the final answer, trading latency and token cost for accuracy on multi-step problems. Non-reasoning models emit answers directly. Treating them as two distinct tiers — rather than "better vs worse" models — is the key design lever for [[Model Routing]] and the [[Cost, Latency & Quality Tradeoffs]] budget.

## Architectural Core
A reasoning model allocates a variable, often large, block of hidden or visible "thinking" tokens between the prompt and the answer. That token block is real compute: it inflates output length, wall-clock latency, and per-call cost, and it consumes the [[Context Window Budgeting|context budget]]. Many APIs expose a *reasoning effort* dial (low/medium/high) that scales the thinking budget. Non-reasoning models have a flat, predictable cost-per-token profile with no hidden expansion. The architectural consequence: reasoning tokens are frequently **not cacheable** the way a stable system prompt is, so [[Prompt Caching]] recovers less on reasoning-heavy calls. Reasoning excels at planning, math, code synthesis, and constraint satisfaction; non-reasoning is superior for high-throughput classification, extraction, formatting, and routing where latency dominates.

## Implementation & Orchestration
Split responsibilities across an agent loop by phase. Use a reasoning model for the [[Plan-and-Execute|plan]] and [[Critic & Verifier Loop|verification]] steps; use a cheap non-reasoning model for the many mechanical steps.

```python
plan   = call(reasoning_model,  planning_prompt,  effort="high")
for step in plan.steps:
    # dozens of cheap, latency-sensitive calls
    result = call(fast_model, step.prompt)     # non-reasoning tier
review = call(reasoning_model, verify_prompt(results), effort="medium")
```

> [!tip]
> For scaling agentic systems, do not run a reasoning model on every tool-formatting turn — the thinking tokens on trivial steps are pure waste. Gate reasoning behind a [[Model Routing|router]] signal (`needs_reasoning`) so effort is spent only where multi-step inference actually changes the outcome.

## Design Trade-offs
| Axis | Reasoning tier | Non-reasoning tier |
| --- | --- | --- |
| Latency | High, variable | Low, predictable |
| Cost/call | High (thinking tokens) | Low |
| Multi-step accuracy | Strong | Weak |
| Cache efficiency | Lower | Higher (see [[Prompt Caching]]) |
| Streaming UX | Delayed first token | Immediate |

- Variable thinking length makes latency SLAs harder to guarantee — cap effort under tight deadlines.
- Overusing reasoning inflates spend without accuracy gains on simple tasks; measure with [[Evals]].
- Open-weight reasoning models run [[Local Inference|locally]] via [[vLLM]], but the long generations amplify VRAM and throughput pressure.

## References
- [vLLM docs](https://docs.vllm.ai/)
- [GLM reasoning / thinking mode](https://docs.z.ai/guides/llm/glm-5.2)
- [ReAct paper](https://arxiv.org/abs/2210.03629)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
