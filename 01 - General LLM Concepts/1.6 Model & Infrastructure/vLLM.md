---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Model & Infrastructure"
importance: "Good to Have"
tags:
  - ai-architecture
  - local-inference
  - vllm
---

# vLLM

> [!abstract]
> vLLM is a high-throughput inference server whose core innovation, **PagedAttention**, manages the KV cache like OS virtual memory — in fixed-size pages — to eliminate fragmentation and enable near-arbitrary batching. It is the default choice for serving open-weight models at production concurrency, exposing an [[OpenAI-Compatible APIs|OpenAI-compatible]] endpoint out of the box.

## Architectural Core
Classic serving pre-allocates a contiguous KV-cache slab per request sized to the max sequence length, wasting most of it. PagedAttention instead allocates KV memory in small pages on demand and maps them via a per-request block table, so memory tracks *actual* generated length. This yields two decisive properties: **continuous batching** (new requests join the running batch at the token level instead of waiting for the batch to drain) and **automatic prefix caching** (requests sharing a prompt prefix share the underlying KV pages — a serving-layer implementation of [[Prompt Caching]]). Together they push GPU utilization and tokens/sec far above naive serving. vLLM is the throughput-oriented engine of the [[Local Inference]] stack, complementary to [[Ollama]]'s single-user ergonomics.

## Implementation & Orchestration
Serve a [[Quantization|quantized]] (AWQ/GPTQ) or full-precision model; vLLM presents `/v1/chat/completions` so [[Model Routing]] and [[Model Fallback]] treat it like any provider. Size `--max-model-len` against your VRAM and expected [[Long-Context Scaling|context length]].

```bash
vllm serve Qwen/Qwen2.5-Coder-32B-Instruct-AWQ \
  --quantization awq \
  --max-model-len 32768 \
  --gpu-memory-utilization 0.92 \
  --enable-prefix-caching
```

> [!important]
> For scaling agentic systems, vLLM's continuous batching is what lets one GPU serve many concurrent [[ReAct Loop|agent loops]] economically, and `--enable-prefix-caching` collapses the cost of re-sending identical tool schemas and system prompts every turn — the two dominant cost centers in agent traffic.

## Design Trade-offs
| Axis | vLLM | Ollama |
| --- | --- | --- |
| Target | Server / high concurrency | Single box / dev |
| Batching | Continuous, token-level | Basic |
| Prefix caching | Automatic, cross-request | Session-scoped |
| Setup | Heavier (GPU, config) | One command |

- Best on GPU; not aimed at CPU-only laptops (use [[Ollama]]/llama.cpp there).
- Aggressive `--gpu-memory-utilization` maximizes batch size but risks OOM under long-context spikes.
- Prefix caching gains vanish if prompts aren't ordered stable-prefix-first — see [[Prompt Caching]].
- Quant format must match (AWQ/GPTQ, not GGUF); plan [[Quantization]] to the engine.

## References
- [vLLM docs](https://docs.vllm.ai/)
- [GLM open-weight deployment](https://docs.z.ai/guides/llm/glm-5.2)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
