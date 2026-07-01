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

# Context-Length Planning

> [!abstract]
> Context-length planning decides the maximum sequence length a local serve will support and how that
> choice cascades into KV-cache memory, latency, and answer quality. For self-hosted models it is a hard
> capacity constraint, not a billing line — the served `max-model-len` directly consumes VRAM via the KV
> cache, so it sits at the intersection of `[[GPU & VRAM Planning]]`, `[[Long-Context Scaling]]`, and the
> generic discipline of `[[Context Window Budgeting]]`.

## Architectural Core
Two lengths must be reconciled: the model's *trained/effective* context and the *served* context you
configure. Setting `max-model-len` allocates KV-cache capacity up front, and that buffer grows linearly
with sequence length × layers × batch — often outweighing the weights at 128k. Beyond memory, effective
recall degrades before the nominal limit ("lost in the middle"), and RoPE-scaled extensions
(`[[Long-Context Scaling]]`) can further soften mid-context attention. So the served number is a joint
memory-and-quality decision, not a spec sheet copy.

## Implementation & Orchestration
Set the served context to the *real* workload distribution, not the model maximum, to avoid pre-allocating
KV cache you never use. Then feed context efficiently rather than filling it.

```bash
# Serve 32k when the p99 prompt is ~24k — reclaim VRAM for batch/concurrency
vllm serve zai-org/GLM-4.6 --max-model-len 32768 --kv-cache-dtype fp8
```

Prefer `[[Local RAG]]` and `[[Standard RAG]]` to retrieve the relevant slice over dumping whole corpora
into the window; pair with `[[Context Compaction]]` in long agent loops. Route genuinely long jobs (whole
`[[Offline Codebase Ingestion|codebase]]` reads) to high-VRAM nodes via `[[Local Model Routing]]`, keeping
short-context bulk on cheaper serves.

> [!important]
> On local hardware, "just raise the context window" is never free — every extra token of `max-model-len`
> is pre-committed VRAM stolen from batch size and throughput. Budget context like a memory allocation:
> size it to the p99 prompt, quantize the KV cache, and lean on retrieval for the tail. This is
> `[[Context Window Budgeting]]` made physical.

## Design Trade-offs
| Lever | Effect | Risk |
| --- | --- | --- |
| Higher `max-model-len` | Longer inputs | Linear KV-cache VRAM cost |
| KV-cache quant | Reclaims VRAM | Long-context recall loss |
| RoPE/YaRN scaling | Extends range | Mid-context attention softening |
| RAG over full context | Cuts tokens | Retrieval-quality dependency |

- Long context raises time-to-first-token (prefill scales with prompt length) — a latency, not just memory, tax.
- Effective context often < advertised; validate recall with needle-in-haystack `[[Evals]]` at target length.

## References
- [Long context / RoPE scaling (vLLM)](https://docs.vllm.ai/)
- [GLM 1M-context guidance (Z.ai)](https://docs.z.ai/guides/llm/glm-5.2)
- [llama.cpp (GitHub)](https://github.com/ggml-org/llama.cpp)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
