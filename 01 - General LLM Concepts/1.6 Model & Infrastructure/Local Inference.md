---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Model & Infrastructure"
importance: "Good to Have"
tags:
  - ai-architecture
  - local-inference
---

# Local Inference

> [!abstract]
> Local inference runs open-weight models on your own hardware — a workstation GPU, an on-prem node, or a private-cloud instance — instead of a hosted API. It buys data residency, zero per-token cost, offline capability, and freedom from rate limits and deprecations, at the price of owning capacity planning, throughput tuning, and model quality gaps.

## Architectural Core
The stack is layered. At the bottom sits an **inference engine** that loads weights and runs the forward pass — a throughput-optimized server like [[vLLM]] for concurrent production traffic, or a single-user-friendly runtime like [[Ollama]] / llama.cpp for developer machines. Above it, weights are typically [[Quantization|quantized]] to fit available VRAM. On top, the engine exposes an [[OpenAI-Compatible APIs|OpenAI-compatible]] HTTP surface so application code is provider-agnostic. The binding constraint is almost always **memory**: model weights plus the KV cache (which grows with [[Long-Context Scaling|context length]] and concurrency) must fit in VRAM, or you page to system RAM and collapse throughput. Local inference therefore shifts the architect's problem from *API spend* to *hardware utilization*: batching, KV-cache management, and quantization determine tokens-per-second-per-dollar.

## Implementation & Orchestration
Front the local engine with the same [[OpenAI-Compatible APIs|OpenAI-compatible]] endpoint your hosted models use, so [[Model Routing]] and [[Model Fallback]] treat local and hosted identically. Use [[vLLM]] when you need batching and high concurrency; use [[Ollama]] for a laptop or a low-QPS internal tool.

```bash
# vLLM: production-grade, OpenAI-compatible, batched
vllm serve Qwen/Qwen2.5-Coder-32B-Instruct-AWQ --max-model-len 32768

# Ollama: single-box developer ergonomics
ollama run qwen2.5-coder:32b
```

> [!important]
> For scaling agentic systems, a local backend is the natural *floor* of a resilience strategy: put it at the tail of a [[Model Fallback]] chain so long-running [[Headless CLI Agents|headless agents]] keep progressing when hosted providers rate-limit — and enable [[Prompt Caching]] (prefix caching in vLLM) so re-sent tool schemas aren't re-prefilled every turn.

## Design Trade-offs
- **Cost shape**: high fixed hardware cost, ~zero marginal token cost — economical only above a break-even QPS.
- **Quality gap**: top open-weight models trail frontier hosted models on hard reasoning; validate with [[Evals]].
- **Ops burden**: you own drivers, batching, autoscaling, and OOM debugging that a hosted API hides.
- **Concurrency ceiling**: KV cache caps simultaneous long contexts; [[Quantization]] and paged attention push it up.
- **Data control**: nothing leaves your perimeter — the decisive advantage for regulated pipelines.

## References
- [vLLM docs](https://docs.vllm.ai/)
- [Ollama API](https://docs.ollama.com/api/introduction)
- [GLM open-weight deployment](https://docs.z.ai/guides/llm/glm-5.2)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
