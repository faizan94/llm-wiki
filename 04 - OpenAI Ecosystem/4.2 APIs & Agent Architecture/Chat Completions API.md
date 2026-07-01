---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "APIs & Agent Architecture"
importance: "Good to Have"
tags:
  - ai-architecture
  - openai
  - agent-patterns
---

# Chat Completions API

> [!abstract]
> The Chat Completions API is the stateless `messages`-in / `message`-out primitive that became the
> de-facto industry contract for LLM inference. It is deliberately minimal: the client owns the full
> transcript, the tool-dispatch loop, and all state, which is exactly what makes it the interface every
> `[[OpenAI-Compatible APIs|OpenAI-compatible]]` server — vLLM, Ollama, GLM, local endpoints — mirrors.

## Architectural Core
A request is a flat, ordered array of role-tagged messages (`system`, `user`, `assistant`, `tool`).
The endpoint is pure: it holds no memory between calls, so *every* turn re-submits the entire
conversation. Tool use follows `[[OpenAI Function Calling]]`: the model emits `tool_calls`, the client
executes them, appends `tool` messages, and re-invokes — the agent loop lives entirely in your process.
This is the opposite of the `[[Responses API]]`, which internalizes state and server-side tool
execution. The statelessness is a feature for pipeline design: it makes calls idempotent, trivially
horizontally scalable, and easy to place behind a `[[Model Routing]]` or `[[Model Fallback]]` layer.

## Implementation & Orchestration
Wire it as the inference leaf under any orchestrator. Because the wire format is near-universal, a
`[[Model Routing]]` proxy can fan the same request across OpenAI, `[[vLLM]]`, `[[Ollama]]`, and
`[[GLM OpenAI-Compatible API]]` backends. Attach `[[Structured Outputs]]` via `response_format` for
typed returns and `[[Typed Function Calling]]` for tools.

```json
{
  "model": "gpt-5.1",
  "messages": [{ "role": "system", "content": "..." }, { "role": "user", "content": "..." }],
  "tools": [{ "type": "function", "function": { "name": "get_rows", "strict": true } }],
  "response_format": { "type": "json_schema", "json_schema": { "strict": true } }
}
```

> [!important]
> For data pipelines, statelessness is the scaling win: no server session to pin, so calls shard across
> workers freely and retries are safe. The cost is that *you* pay to re-send the transcript every turn —
> making `[[Prompt Caching]]` and `[[Context Window Budgeting]]` load-bearing at high turn counts.

## Design Trade-offs
| Axis | Chat Completions API | Responses API |
| --- | --- | --- |
| Portability | Universal standard | OpenAI-specific |
| State ownership | Client | Server |
| Tool loop | Client-driven, explicit | Server-executed built-ins |

- Token blow-up: linear transcript re-send makes long `[[ReAct Loop]]` runs costly without caching.
- No native reasoning-item continuity — the client must persist any scratchpad itself.
- Manual tool orchestration is more code but yields full control for `[[Agent Tracing]]` and guardrails.

## References
- [OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling)
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [vLLM Docs](https://docs.vllm.ai/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
