---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Model & Infrastructure"
importance: "Less Important"
tags:
  - ai-architecture
  - local-inference
  - quantization
---

# Quantization

> [!abstract]
> Quantization compresses model weights (and sometimes activations and the KV cache) from 16-bit floats to lower-precision integers — 8, 4, or fewer bits — shrinking VRAM footprint and increasing throughput at a measurable, usually small, quality cost. It is the enabling technology for [[Local Inference]]: it is what lets a large open-weight model fit on commodity GPUs.

## Architectural Core
A dense model in FP16 needs roughly `2 × parameters` bytes just for weights; a 70B model is ~140GB, far beyond a single consumer GPU. Quantization maps high-precision values to a discrete low-precision grid with per-group scales, so a 4-bit quant of that model drops to ~35–40GB. Formats fall into families: **weight-only** post-training quant (GGUF k-quants for CPU/Metal, GPTQ and AWQ for GPU) and **activation-aware** schemes that also quantize the runtime tensors. Precision is a spectrum — Q8 is near-lossless, Q4 is the common sweet spot, Q2/Q3 degrade noticeably. Separately, **KV-cache quantization** attacks the memory that dominates [[Long-Context Scaling|long-context]] serving. The trade is always the same: fewer bits → less memory and faster memory-bound decode → some accuracy loss.

## Implementation & Orchestration
Pick the format for the runtime: GGUF for [[Ollama]] / llama.cpp CPU-GPU hybrid, AWQ or GPTQ for [[vLLM]] on GPU. Size the quant to your VRAM budget, then verify quality with task-specific [[Evals]] rather than trusting a generic perplexity number.

```text
VRAM ≈ (params × bits / 8) × 1.2  +  KV cache
  70B @ Q4  ≈ 70e9 × 0.5 × 1.2 ≈ ~42 GB weights   (fits 2×24GB)
  70B @ FP16 ≈ 140 GB                              (needs a node)
```

> [!tip]
> For scaling agentic systems, quantization is what makes a [[Model Fallback|fallback tail]] of self-hosted models affordable — a Q4 model on a single GPU can be your always-available floor when hosted APIs rate-limit, without provisioning a full-precision cluster.

## Design Trade-offs
| Precision | VRAM | Quality | Typical use |
| --- | --- | --- | --- |
| FP16/BF16 | 1× | Reference | Training, max fidelity |
| Q8 / INT8 | ~0.5× | ~Lossless | Latency-sensitive serving |
| Q4 | ~0.25× | Slight loss | Default local sweet spot |
| Q2–Q3 | <0.2× | Visible loss | Extreme memory limits |

- Quality loss is task-dependent — code and math are more sensitive than chat; always re-run [[Evals]].
- Low-bit quants can *degrade* [[Reasoning vs Non-Reasoning Models|reasoning]] disproportionately.
- Aggressive KV-cache quant interacts badly with very [[Long-Context Scaling|long contexts]].
- Format lock-in: a GGUF quant won't load in [[vLLM]]; plan the quant to the [[Local Inference|serving stack]] up front.

## References
- [vLLM quantization docs](https://docs.vllm.ai/)
- [Ollama docs](https://docs.ollama.com/api/introduction)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
