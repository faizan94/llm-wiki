---
author: Faizan Khan
ecosystem: "GLM & Local Open-Weight"
category: "GLM & Z.ai"
importance: "Good to Have"
tags:
  - ai-architecture
  - glm
  - openai
---

# GLM OpenAI-Compatible API

> [!abstract]
> Z.ai serves GLM through an `[[OpenAI-Compatible APIs|OpenAI-compatible]]` surface — the familiar
> `/chat/completions` shape, `tools`/`tool_calls` schema, and streaming semantics — so any client or
> orchestrator built for OpenAI can target GLM with a base-URL and model-name change. This is the
> integration seam that makes GLM a drop-in reasoning/coding backend for existing agent stacks.

## Architectural Core
Compatibility here is a *protocol contract*, not shared infrastructure. The endpoint accepts the same
request/response envelope (messages, roles, `tools`, `tool_choice`, `stream`) and returns the same
`choices[].message` structure, including `tool_calls` for `[[GLM Function Calling]]`. GLM-specific
capabilities — `[[GLM Thinking Mode]]` and `[[GLM Reasoning Effort]]` — ride on `extra_body`
fields that OpenAI SDKs pass through untouched. In a pipeline this means the model endpoint is an
interchangeable node: your agent loop, retries, and `[[Tool-Call Audit Logs]]` are written once against
the OpenAI shape and work across hosted GLM, a self-hosted `[[vLLM]]` copy, and closed models alike.

## Implementation & Orchestration
Point an existing OpenAI client at the Z.ai base URL (or a local endpoint for
`[[GLM Open-Weight Deployment]]`):

```python
from openai import OpenAI
client = OpenAI(base_url="https://api.z.ai/api/paas/v4", api_key=KEY)
resp = client.chat.completions.create(
    model="glm-4.6",
    messages=history,
    tools=tools,
    stream=True,
    extra_body={"thinking": {"type": "enabled"}},
)
```

The same code path serves a `[[vLLM]]` deployment by swapping `base_url` to the local host, enabling
clean `[[Model Routing]]` and `[[Model Fallback]]` across hosted and self-hosted GLM.

> [!tip]
> Wire only against the OpenAI contract, never GLM-specific SDK internals. That discipline keeps GLM,
> `[[Ollama]]`, `[[vLLM]]`-served weights, and closed models behind one adapter — the precondition for
> cost-driven routing and for tools like `[[Claude Code]]`, `[[Cline]]`, `[[Kilo Code]]`, and
> `[[OpenCode]]` to consume GLM unchanged.

## Design Trade-offs
| Axis | OpenAI-compatible GLM | Native/proprietary SDK |
| --- | --- | --- |
| Client reuse | Full | None |
| Access to GLM-only features | Via `extra_body` | Direct |
| Portability across models | High | Low |

- Compatibility is high-fidelity but not total; edge behaviors (some tool-choice modes, streaming
  chunk shapes) can differ — cover them with `[[Evals]]` and contract tests.
- `extra_body` fields are silently ignored by non-GLM endpoints, so guard feature use behind capability flags.

## References
- [Z.ai GLM docs](https://docs.z.ai/guides/llm/glm-5.2)
- [OpenAI function calling](https://platform.openai.com/docs/guides/function-calling)
- [vLLM docs](https://docs.vllm.ai/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
