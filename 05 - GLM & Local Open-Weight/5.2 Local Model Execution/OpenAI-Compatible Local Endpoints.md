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

# OpenAI-Compatible Local Endpoints

> [!abstract]
> An OpenAI-compatible local endpoint is a self-hosted HTTP server that implements the `/v1/chat/completions`,
> `/v1/completions`, and `/v1/embeddings` schema so existing OpenAI SDK code retargets to it by changing
> only `base_url`. It is the universal seam that lets `[[llama.cpp]]`, `[[Ollama]]`, `[[LM Studio]]`, and
> `[[vLLM]]` be swapped behind `[[Local Model Routing]]` without touching agent logic — the local
> instantiation of the generic `[[OpenAI-Compatible APIs]]` contract.

## Architectural Core
The value here is *interface conformance*, not model behavior. Every local server converges on the same
wire format — a JSON request with `model`, `messages`, `tools`, `response_format`, and an SSE stream of
`chat.completion.chunk` deltas back. This turns model choice into a routing/deployment concern rather
than a code concern: the same client drives a cloud model, a GLM open-weight, or a quantized 8B on a
laptop. In a pipeline the endpoint is the boundary between *orchestration* (agent loops, retries,
`[[Model Routing]]`) and *execution* (the engine actually running weights).

## Implementation & Orchestration
Standardize on the OpenAI SDK and inject the base URL from config so environments differ only by a
string. This is what makes `[[Model Fallback]]` and `[[Cost, Latency & Quality Tradeoffs|cost/latency routing]]`
trivial — local for cheap bulk, cloud for hard tasks.

```python
from openai import OpenAI
local  = OpenAI(base_url="http://localhost:8080/v1", api_key="none")
cloud  = OpenAI(base_url="https://api.openai.com/v1")
client = local if task.is_bulk else cloud   # identical call site
```

Compatibility is *partial*: `[[Structured Outputs]]` (strict JSON schema), `[[Tool Calling & Function Calling]]`,
`logprobs`, and `n>1` vary by server and model template. Probe capabilities per backend and gate features
in `[[Local Model Routing]]` rather than assuming parity.

> [!important]
> The endpoint is a portability contract, *not* a behavior contract. A prompt tuned against GPT-class
> models can regress badly on a quantized local model behind the same schema. Guard every swap with
> `[[Evals]]` and `[[Golden Tests]]`; the identical `base_url` hides a very different quality surface.

## Design Trade-offs
| Concern | Benefit | Failure mode |
| --- | --- | --- |
| Retargeting | One-line `base_url` swap | Silent quality regression |
| Tooling reuse | Full OpenAI SDK ecosystem | Uneven tool/JSON-mode support |
| Vendor lock-in | Eliminated | Non-standard extensions creep back |

- Streaming/token-usage accounting may be approximate on local servers — don't bill or budget off it blindly.
- Auth is usually a no-op key; enforce network isolation and `[[Tool Permission Boundaries]]` yourself.

## References
- [OpenAI Chat Completions API](https://platform.openai.com/docs/guides/function-calling)
- [vLLM OpenAI-compatible server](https://docs.vllm.ai/)
- [Ollama OpenAI compatibility](https://docs.ollama.com/api/introduction)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
