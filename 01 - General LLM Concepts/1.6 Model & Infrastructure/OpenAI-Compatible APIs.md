---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Model & Infrastructure"
importance: "Good to Have"
tags:
  - ai-architecture
  - infrastructure
  - openai
---

# OpenAI-Compatible APIs

> [!abstract]
> The OpenAI Chat Completions schema — `/v1/chat/completions`, `messages`, `tools`, `stream` — has become the de-facto lingua franca for LLM inference. An "OpenAI-compatible API" is any endpoint that speaks it, letting a single client library talk to hosted providers, open-weight servers, and local runtimes interchangeably. It is the interface contract that makes [[Model Routing]] and [[Model Fallback]] possible without per-provider code.

## Architectural Core
Compatibility means implementing the same request/response envelope: the `messages` array with roles, the `tools`/`tool_calls` shape for [[Tool Calling & Function Calling|function calling]], SSE `stream` deltas, and increasingly `response_format` for [[Strict JSON Schema Outputs|structured outputs]]. Because the contract is stable, the concrete backend behind a base URL is swappable — hosted APIs, [[vLLM]], [[Ollama]], and GLM's endpoint all expose it. This decouples *application logic* from *model choice*: the client depends on the schema, not the vendor. The practical caveat is that "compatible" is a spectrum — core chat and streaming are near-universal, but strict-schema enforcement, tool-call fidelity, and reasoning-token fields vary, so the abstraction leaks at the edges.

## Implementation & Orchestration
Standardize every backend behind the same client by varying only `base_url` and `api_key`. This is the seam a [[Model Routing|router]] and [[Model Fallback|fallback chain]] plug into.

```python
from openai import OpenAI

backends = {
  "hosted": OpenAI(base_url="https://api.provider.com/v1", api_key=A),
  "local":  OpenAI(base_url="http://localhost:8000/v1",  api_key="x"),  # vLLM
  "dev":    OpenAI(base_url="http://localhost:11434/v1", api_key="x"),  # Ollama
}
# identical call surface across all three
resp = backends[route(req)].chat.completions.create(model=m, messages=msgs, tools=tools)
```

> [!important]
> For scaling agentic systems, standardizing on this contract is what lets you swap a hosted model for a [[Local Inference|self-hosted]] one — or shift providers during an outage — with a config change instead of a rewrite. It is the foundation of provider independence and multi-model [[Cost, Latency & Quality Tradeoffs|cost optimization]].

## Design Trade-offs
- **Lowest common denominator**: coding to the shared subset forfeits provider-specific features (native structured outputs, hosted tools, caching controls).
- **Silent behavioral drift**: same schema, different tokenization/refusals/tool-call quality — [[Model Fallback|fallback]] hops are not truly interchangeable; validate each with [[Evals]].
- **Schema evolution**: the newer Responses-style APIs diverge from raw Chat Completions; pick one contract and adapt at the edge.
- **Compatibility gaps**: local servers may partially implement `tools` or `response_format`; test [[Tool Calling & Function Calling|tool calling]] before trusting it.

## References
- [OpenAI function calling](https://platform.openai.com/docs/guides/function-calling)
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [vLLM OpenAI-compatible server](https://docs.vllm.ai/)
- [Ollama API](https://docs.ollama.com/api/introduction)
- [GLM OpenAI-compatible API](https://docs.z.ai/guides/llm/glm-5.2)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
