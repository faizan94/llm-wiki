---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Model & Infrastructure"
importance: "Good to Have"
tags:
  - ai-architecture
  - infrastructure
  - cost-optimization
---

# Cost, Latency & Quality Tradeoffs

> [!abstract]
> Every LLM deployment decision optimizes a point on a three-way surface: **cost** (tokens × price), **latency** (time-to-first-token and total wall-clock), and **quality** (task accuracy). No configuration maximizes all three — improving one usually degrades another — so the architect's job is to place each *call class* deliberately on that surface rather than defaulting the whole system to one model.

## Architectural Core
Treat this as a constrained optimization, not a single model choice. The three axes are coupled: a [[Reasoning vs Non-Reasoning Models|reasoning model]] buys quality with latency and cost; [[Quantization]] buys cost/latency with a quality haircut; [[Prompt Caching]] buys cost *and* latency for free on stable prefixes; [[Long-Context Scaling|long context]] buys recall with quadratic cost and slower prefill. The decisive move is **segmentation**: different call classes in the same pipeline have different priorities. A user-facing chat turn is latency-bound; an offline batch enrichment job is cost-bound; a final verification step is quality-bound. [[Model Routing]] is the mechanism that lets each class sit at its own optimum, and [[Model Fallback]] guarantees the point degrades gracefully under failure instead of dropping off the surface entirely.

## Implementation & Orchestration
Define an explicit priority per call class, then route accordingly and measure the realized point with tracing and [[Evals]] — assumptions about a model's cost/quality rarely survive contact with real traffic.

```text
call class          priority        placement
─────────────────────────────────────────────────────────────
interactive turn    latency    →   fast non-reasoning + Prompt Caching
batch enrichment    cost       →   quantized Local Inference (vLLM)
plan / verify       quality    →   reasoning tier, high effort
```

> [!tip]
> For scaling agentic systems, the biggest wins come from *removing tokens*, not swapping models: [[Prompt Caching]] on the re-sent tool schema, [[Context Compaction]] on the growing transcript, and [[Standard RAG]] instead of stuffing a [[Long-Context Scaling|long window]] each dominate any per-token price difference.

## Design Trade-offs
| Lever | Cost | Latency | Quality |
| --- | --- | --- | --- |
| [[Reasoning vs Non-Reasoning Models\|Reasoning tier]] | ↑↑ | ↑↑ | ↑↑ |
| [[Prompt Caching]] | ↓↓ | ↓↓ | = |
| [[Quantization]] (local) | ↓↓ | ↓ | ↓ |
| [[Long-Context Scaling\|Long context]] | ↑↑ | ↑ | ↑/↓ (mid-loss) |
| [[Local Inference]] | fixed, low marginal | varies | ↓ (open-weight gap) |

- Optimize per call class, never globally — one model for everything is always Pareto-dominated.
- Measure realized cost/latency with [[Agent Tracing]]; provider list prices ignore caching and thinking tokens.
- Guard quality regressions from cheap routing with [[Evals]] before shipping a cost cut.

## References
- [vLLM docs](https://docs.vllm.ai/)
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [GLM docs](https://docs.z.ai/guides/llm/glm-5.2)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
