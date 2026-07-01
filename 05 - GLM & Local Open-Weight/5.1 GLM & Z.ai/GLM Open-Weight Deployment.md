---
author: Faizan Khan
ecosystem: "GLM & Local Open-Weight"
category: "GLM & Z.ai"
importance: "Good to Have"
tags:
  - ai-architecture
  - local-inference
  - glm
---

# GLM Open-Weight Deployment

> [!abstract]
> GLM ships open-weight checkpoints you can self-host, turning the model from a metered API into
> owned infrastructure with full data residency and fixed cost. The engineering shifts from token
> billing to GPU/VRAM planning, `[[Quantization]]`, and serving throughput — the domain of
> `[[Local Inference]]` runtimes like `[[vLLM]]`.

## Architectural Core
Self-hosting GLM means loading the weights into an inference server that exposes the same
`[[GLM OpenAI-Compatible API]]` surface as hosted Z.ai, so nothing downstream changes. The core
constraints are memory and throughput: model parameters plus the KV cache must fit VRAM, and the KV
cache grows with concurrency × context length — acute for the `[[GLM 1M-Context Workflows]]` regime.
`[[Quantization]]` (e.g. INT8/FP8/AWQ) shrinks the weight footprint to fit the model on fewer or
smaller GPUs at some accuracy cost, and `[[Quantized Model Serving]]` covers the runtime side of that
trade. The server sits in your pipeline exactly where a hosted endpoint would, behind the same
`[[OpenAI-Compatible APIs|OpenAI-compatible]]` adapter.

## Implementation & Orchestration
Serve with `[[vLLM]]` for high-throughput batched inference; smaller quantized variants can also run
under `[[Ollama]]`. Either exposes `/v1/chat/completions`.

```bash
vllm serve zai-org/GLM-4.6 \
  --tensor-parallel-size 4 \
  --max-model-len 200000 \
  --quantization fp8
```

Front the endpoint with `[[Model Routing]]` and `[[Model Fallback]]` so agents degrade to hosted GLM
or a smaller local model under load. Any client speaking OpenAI — `[[Claude Code]]`, `[[Cline]]`,
`[[Kilo Code]]`, `[[OpenCode]]`, or your own `[[GLM Agentic Engineering]]` loop — connects by pointing
`base_url` at the local host.

> [!important]
> The decisive planning number is KV-cache VRAM, not weight size. At long context and real concurrency
> the cache can rival or exceed the weights; size `--max-model-len` and batch limits to your GPU budget
> or `[[GLM 1M-Context Workflows]]` will OOM under load, not in a smoke test.

## Design Trade-offs
| Axis | Self-hosted GLM | Hosted Z.ai |
| --- | --- | --- |
| Data residency | Full | Vendor-bound |
| Cost model | Fixed (GPU) | Per-token |
| Ops burden | High | None |
| Peak throughput scaling | You provision | Elastic |

- Quantization trades a few accuracy points for a large VRAM saving — validate the drop with
  `[[Evals]]` before production.
- Idle GPUs are pure cost; self-hosting wins at sustained high volume, loses at spiky low volume.

## References
- [Z.ai GLM docs](https://docs.z.ai/guides/llm/glm-5.2)
- [vLLM docs](https://docs.vllm.ai/)
- [Ollama docs](https://docs.ollama.com/api/introduction)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
