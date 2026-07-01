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

# GPU & VRAM Planning

> [!abstract]
> GPU and VRAM planning is the capacity model that decides whether a given open-weight model, quant, and
> context length will fit and serve at target latency on available accelerators. It is the sizing spine
> under `[[Local Inference]]`, tying together `[[Quantized Model Serving]]`, `[[Context-Length Planning]]`,
> and engine choice (`[[llama.cpp]]` vs `[[vLLM]]`) into one budget an architect must close before deploying.

## Architectural Core
VRAM consumption is the sum of three resident buffers plus overhead: **weights** (params × bytes-per-param
by `[[Quantization]]`), the **KV cache** (2 × layers × kv_heads × head_dim × seq_len × batch × bytes),
and **activations/workspace**. Weights are fixed once you pick a quant; the KV cache scales with sequence
length and concurrency, which is why long-context serving can exceed the model itself. Under-provisioning
forces CPU offload (`[[llama.cpp]]` partial `-ngl`) that trades a fit for a 5–20× latency penalty — the
central control-flow decision of a local serve.

## Implementation & Orchestration
Compute the budget before choosing hardware, then leave headroom for fragmentation. A rough closed form:

```text
VRAM ≈ (params × bytes_per_param)                         # weights
     + (2 × n_layers × n_kv_heads × head_dim
          × context_len × batch × kv_bytes)               # KV cache
     + ~1–3 GB workspace
# GLM-4.6 ~32B @ Q4 → ~18 GB weights; 64k ctx KV @ q8 adds several GB
```

Serve behind an `[[OpenAI-Compatible Local Endpoints|OpenAI-compatible endpoint]]` and let
`[[Local Model Routing]]` place large-context jobs on high-VRAM nodes and bulk jobs on the rest. In
`[[vLLM]]`, `--gpu-memory-utilization` and PagedAttention reclaim fragmentation; in `[[llama.cpp]]`,
`-ngl` chooses the CPU/GPU split explicitly.

> [!tip]
> Plan for the KV cache, not just the weights. A model that "fits at 4k" can OOM at 128k because the cache
> grows linearly with context and batch. Reserve VRAM for *peak* concurrent sequence length, and quantize
> the KV cache to reclaim it — this is where `[[Context-Length Planning]]` and VRAM budgeting fuse.

## Design Trade-offs
| Lever | Frees VRAM | Cost |
| --- | --- | --- |
| Lower weight quant | Large | Task-dependent quality loss |
| KV-cache quant (q8/fp8) | Medium | Long-context recall risk |
| Shorter max context | Medium | Truncated inputs / retrieval pressure |
| CPU offload | Full fit | Severe latency penalty |
| Smaller batch/concurrency | Medium | Lower throughput |

- Multi-GPU tensor parallelism adds VRAM but also interconnect overhead; NVLink vs PCIe matters.
- Consumer cards lack ECC and cap at 24 GB — plan quant + context to that ceiling or shard.

## References
- [vLLM docs](https://docs.vllm.ai/)
- [llama.cpp (GitHub)](https://github.com/ggml-org/llama.cpp)
- [Z.ai GLM docs](https://docs.z.ai/guides/llm/glm-5.2)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
