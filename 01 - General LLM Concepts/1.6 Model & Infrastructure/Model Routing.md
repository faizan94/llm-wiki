---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Model & Infrastructure"
importance: "Good to Have"
tags:
  - ai-architecture
  - infrastructure
  - model-routing
---

# Model Routing

> [!abstract]
> Model routing is the control-plane layer that dispatches each request to the *cheapest model that will still satisfy it*, using signals like task class, prompt length, required reasoning depth, and SLA. It turns a fleet of heterogeneous models into a single logical endpoint, letting an architect optimize the [[Cost, Latency & Quality Tradeoffs]] curve per-call instead of picking one model for the whole system.

## Architectural Core
A router sits in front of one or more inference backends and makes a per-request decision *before* the expensive forward pass. The routing function `f(request) -> model_id` consumes features — token count, detected task type, structured-output requirement, user tier, latency budget — and emits a target. Two dominant strategies: **rule/heuristic routing** (deterministic policy over metadata, e.g. "if prompt > 200k tokens route to a long-context model") and **learned/classifier routing** (a small cheap model predicts whether a strong model is needed). The router is stateless per-call but often reads shared state: live capacity, error rates, and price tables. It composes naturally with [[Model Fallback]] — routing chooses the *first* target, fallback chooses the *next* one when the first fails.

## Implementation & Orchestration
Expose the router behind an [[OpenAI-Compatible APIs|OpenAI-compatible endpoint]] so downstream [[ReAct Loop|agent loops]] treat it as one model. Wire the decision into your gateway or an orchestrator like a proxy layer; keep the policy in config, not code, so it is auditable in CI/CD.

```yaml
routes:
  - match: { max_tokens_in: 4000, needs_reasoning: false }
    target: haiku-tier          # cheap, fast
  - match: { needs_reasoning: true }
    target: reasoning-tier       # see Reasoning vs Non-Reasoning Models
  - match: { tokens_in: ">200000" }
    target: long-context-tier    # see Long-Context Scaling
  default: balanced-tier
```

> [!tip]
> For scaling agentic systems, route by *loop phase*: use a strong [[Reasoning vs Non-Reasoning Models|reasoning model]] for the planning step and a cheap non-reasoning model for the dozens of tool-formatting and summarization steps. This single split routinely cuts 40–70% of spend without touching plan quality.

## Design Trade-offs
| Axis | Heuristic router | Learned router |
| --- | --- | --- |
| Setup cost | Low (write rules) | High (label data, train classifier) |
| Adaptivity | Static | Adapts to prompt content |
| Debuggability | Transparent | Opaque decisions |
| Added latency | ~0 | One extra small inference |

- A misroute to a weak model degrades quality silently — pair with [[Evals]] to catch regressions.
- Router itself is a single point of failure; it must degrade to a safe default, not error.
- Learned routers add a pre-flight call that eats into the [[Cost, Latency & Quality Tradeoffs|latency budget]].
- Locally, route open-weight models by size/[[Quantization]] tier via a [[Local Inference|local]] gateway or [[Ollama]].

## References
- [vLLM docs](https://docs.vllm.ai/)
- [OpenAI-compatible API reference](https://platform.openai.com/docs/guides/function-calling)
- [Ollama API](https://docs.ollama.com/api/introduction)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
