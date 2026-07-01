---
author: Faizan Khan
ecosystem: "GLM & Local Open-Weight"
category: "Local Model Execution"
importance: "Good to Have"
tags:
  - ai-architecture
  - local-inference
  - glm
---

# Quantized Model Serving

> [!abstract]
> Quantized model serving is the practice of running inference on weights (and often the KV cache)
> stored at reduced precision — 8-bit, 4-bit, or lower — to cut VRAM footprint and raise throughput at
> a measured accuracy cost. It is the enabling discipline for `[[Local Inference]]` on consumer hardware
> and the operational counterpart to the `[[Quantization]]` technique, turning a precision choice into a
> served endpoint governed by `[[GPU & VRAM Planning]]`.

## Architectural Core
Serving decisions split across two axes: **weight quantization** (how the parameter matrices are stored)
and **KV-cache quantization** (how attention state is stored per token). Weight formats cluster by engine
— GGUF k/i-quants for `[[llama.cpp]]`, AWQ/GPTQ/FP8 for `[[vLLM]]`. Lower precision shrinks the resident
model linearly (a 32B model: ~64 GB at FP16, ~18 GB at Q4), which directly moves the `[[GPU & VRAM Planning]]`
math. KV-cache quantization (e.g. `q8_0`) is the lever that makes long `[[Context-Length Planning]]`
affordable, since cache size grows with sequence length × layers and can dwarf the weights at 128k tokens.

## Implementation & Orchestration
Pick the quant per engine and validate, don't assume. In `[[llama.cpp]]`, Q4_K_M / Q5_K_M are the common
quality/size sweet spots; in `[[vLLM]]`, FP8 or AWQ preserve more accuracy at higher throughput. Serve it
behind an `[[OpenAI-Compatible Local Endpoints|OpenAI-compatible endpoint]]` so `[[Local Model Routing]]`
sees a normal upstream.

```bash
# vLLM serving an AWQ 4-bit GLM checkpoint with FP8 KV cache
vllm serve zai-org/GLM-4.6-AWQ \
  --quantization awq --kv-cache-dtype fp8 \
  --max-model-len 65536 --gpu-memory-utilization 0.90
```

Route by task: bulk classification/extraction can tolerate Q4; a `[[Critic & Verifier Loop]]` or code
generation should escalate to a higher-precision serve. Gate every quant swap behind `[[Evals]]`.

> [!important]
> Quantization damage is *non-uniform* across capabilities. Perplexity may barely move while
> `[[Tool Calling & Function Calling]]` accuracy, long-context recall, and math degrade sharply. Always
> measure the *specific* task, not aggregate loss — a 4-bit model that "looks fine" can silently break a
> `[[Structured Outputs]]` schema-adherence path.

## Design Trade-offs
| Precision | VRAM | Throughput | Quality risk |
| --- | --- | --- | --- |
| FP16/BF16 | 1.0× | Baseline | None |
| 8-bit (Q8/FP8) | ~0.55× | Higher | Negligible |
| 4-bit (Q4/AWQ) | ~0.30× | Highest | Task-dependent, sometimes severe |

- KV-cache quant can hurt long-context recall more than weight quant hurts short prompts.
- Sub-4-bit (Q3, Q2, IQ2) is often a false economy — steep quality cliff for marginal VRAM gain.
- Serving throughput gains partly come from memory-bandwidth relief, not just fit; benchmark on target GPU.

## References
- [llama.cpp quantization](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md)
- [vLLM quantization docs](https://docs.vllm.ai/)
- [Z.ai GLM docs](https://docs.z.ai/guides/llm/glm-5.2)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
