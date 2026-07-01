---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Model & Infrastructure"
importance: "Good to Have"
tags:
  - ai-architecture
  - local-inference
  - ollama
---

# Ollama

> [!abstract]
> Ollama is a single-binary runtime that packages llama.cpp behind a clean model registry and HTTP API, making [[Local Inference]] a one-command experience on laptops and single-GPU boxes. It ships an [[OpenAI-Compatible APIs|OpenAI-compatible]] endpoint and handles model pulling, [[Quantization|quant]] selection, and GPU/CPU offload automatically — optimized for developer ergonomics rather than server-scale throughput.

## Architectural Core
Ollama wraps a llama.cpp inference core with a Docker-like model management layer: a `Modelfile` defines a base model, quantization, system prompt, and parameters, and models are pulled from a registry as GGUF artifacts. It automatically splits layers between GPU VRAM and system RAM when a model doesn't fully fit, which is what lets oversized models *run* (slowly) on modest hardware. Context and KV cache are managed per-session, giving intra-session reuse but not the cross-request [[Prompt Caching|prefix caching]] of a batching server. It sits at the ergonomic end of the [[Local Inference]] spectrum, opposite [[vLLM]]: trivial to start, but with basic batching and lower peak concurrency.

## Implementation & Orchestration
Point application code at Ollama's OpenAI-compatible surface so [[Model Routing]] and [[Model Fallback]] can treat it as just another backend. Define reproducible model configs in a `Modelfile` and version it alongside your agent code.

```bash
ollama pull qwen2.5-coder:32b          # GGUF, quantized

# OpenAI-compatible endpoint at http://localhost:11434/v1
curl http://localhost:11434/v1/chat/completions \
  -d '{"model":"qwen2.5-coder:32b","messages":[{"role":"user","content":"..."}]}'
```

> [!tip]
> For scaling agentic systems, Ollama is the right *developer-loop* and *edge* backend: it powers offline coding tools like [[Aider]] and [[Cline]] and gives long-running [[Headless CLI Agents|headless agents]] a private, rate-limit-free model — but promote to [[vLLM]] once you need concurrent multi-agent throughput.

## Design Trade-offs
- **Throughput ceiling**: single-user-optimized; concurrency and continuous batching are weak vs. [[vLLM]].
- **CPU/GPU offload**: enables big models on small VRAM, but partial offload tanks tokens/sec.
- **Format**: GGUF-only — a GGUF quant won't move to a vLLM (AWQ/GPTQ) deployment without re-quantizing; see [[Quantization]].
- **Caching**: session-scoped only; no cross-request prefix cache, so multi-agent fan-out re-prefills shared context.
- Great as a [[Model Fallback|fallback]] floor and for [[Local RAG|local RAG]] on a single box.

## References
- [Ollama API](https://docs.ollama.com/api/introduction)
- [Aider docs](https://aider.chat/docs/)
- [vLLM docs](https://docs.vllm.ai/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
