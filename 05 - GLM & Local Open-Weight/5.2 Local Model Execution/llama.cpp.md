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

# llama.cpp

> [!abstract]
> llama.cpp is the reference C/C++ inference engine for GGUF-quantized transformer weights, designed
> to run open-weight models on commodity CPUs and consumer GPUs with minimal dependencies. It is the
> substrate beneath most local tooling — `[[Ollama]]`, `[[LM Studio]]`, and countless wrappers embed
> its `libllama` core — and it exposes an `[[OpenAI-Compatible Local Endpoints|OpenAI-compatible server]]`
> so agentic workloads can target it without SDK changes.

## Architectural Core
At the execution layer, llama.cpp memory-maps a single GGUF file (weights + tokenizer + metadata) and
runs a hand-rolled tensor graph across a pluggable backend (CPU AVX/NEON, CUDA, Metal, Vulkan, ROCm).
Its defining trait is aggressive `[[Quantization]]` support: k-quants and i-quants (Q4_K_M, Q5_K_S,
IQ4_XS, etc.) let a 70B model fit in ~40 GB, and **partial offload** splits layers between GPU VRAM and
host RAM so a model larger than VRAM still runs — the crux of `[[GPU & VRAM Planning]]`. The KV cache is
a first-class, separately-quantizable buffer, which makes `[[Context-Length Planning]]` an explicit knob
rather than a hidden cost. Control flow is single-process, synchronous per request, with continuous
batching in the server binary.

## Implementation & Orchestration
Architects almost never link `libllama` directly; they run `llama-server`, which speaks the
`/v1/chat/completions` schema, and point `[[Local Model Routing]]` at it. Key surfaces are `-ngl`
(GPU layers), `-c` (context), `--kv-cache-type` (e.g. `q8_0`), and `--parallel` for concurrent slots.

```bash
llama-server -m ./glm-4.6-Q4_K_M.gguf \
  -ngl 99 -c 32768 --kv-cache-type q8_0 \
  --parallel 4 --host 0.0.0.0 --port 8080
```

Wire this into an agent loop exactly like a cloud provider: the OpenAI SDK's `base_url` targets
`http://localhost:8080/v1`, so `[[Tool Calling & Function Calling]]` and `[[Structured Outputs]]` flow
through unchanged — grammar-constrained sampling (GBNF) even enforces JSON at the token level.

> [!tip]
> For CI and offline agent fleets, llama.cpp's zero-runtime footprint (one static binary + one file) is
> a deployment superpower: no Python, no CUDA toolkit at runtime, reproducible across `[[Local Inference]]`
> nodes. It is the most portable way to pin a model version into a hermetic build.

## Design Trade-offs
| Axis | llama.cpp | `[[vLLM]]` |
| --- | --- | --- |
| Peak throughput (batched) | Moderate | High (PagedAttention) |
| VRAM-poor / CPU offload | Excellent | Weak |
| Dependency footprint | Minimal (static binary) | Heavy (Python/CUDA) |
| Quant format breadth | Broadest (GGUF k/i-quants) | Narrower (AWQ/GPTQ/FP8) |

- Single-file GGUF simplifies distribution but forces re-quantization to change precision.
- CPU/partial-offload latency can be 5–20× a fully-resident GPU serve; unacceptable for high-QPS APIs.
- Continuous batching exists but lacks vLLM-grade scheduling; prefer it for edge/single-user, not fleets.

## References
- [llama.cpp (GitHub)](https://github.com/ggml-org/llama.cpp)
- [GGUF format spec](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md)
- [Ollama docs](https://docs.ollama.com/api/introduction)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
