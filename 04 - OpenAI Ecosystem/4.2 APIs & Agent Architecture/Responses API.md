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

# Responses API

> [!abstract]
> The Responses API is OpenAI's stateful, agent-native successor to raw chat turns: a single endpoint
> that fuses model calls, server-side tool execution, and conversation persistence behind one request
> object. It collapses the multi-round tool loop an architect would otherwise hand-roll on
> [[Chat Completions API]] into a server-managed control loop, exposing `[[Built-in Tools]]`,
> `[[Hosted MCP Tools]]`, and reasoning-item continuity as first-class primitives.

## Architectural Core
The Responses API models a turn as a typed list of *items* (messages, tool calls, tool outputs,
reasoning items) rather than a flat `messages` array. State lives server-side: a `response.id` and
`previous_response_id` chain let the platform retain reasoning traces and tool context across turns,
so the client no longer re-serializes the full transcript on every call. Where `[[Chat Completions API]]`
returns a message the client must inspect, dispatch, and re-submit, the Responses API can execute
`[[Built-in Tools]]` (like the `[[Web Search Tool]]`, `[[File Search Tool]]`, and `[[Code Interpreter]]`)
inside its own loop and return only the settled result. This shifts the tool-dispatch control flow
from your process into OpenAI's, which is the same architectural move `[[OpenAI Function Calling]]`
started but here completes server-side.

## Implementation & Orchestration
An architect wires the Responses API as the execution substrate under the `[[Agents SDK]]`, or calls
it directly for lighter agent loops. Tools are declared once; server-side tools run without a client
round-trip, while custom function tools still surface `[[OpenAI Function Calling]]` events for you to
resolve. Pair it with `[[Structured Outputs]]` for typed terminal responses.

```json
{
  "model": "gpt-5.1",
  "input": "Reconcile Q3 ledgers against the uploaded CSVs.",
  "tools": [{ "type": "code_interpreter" }, { "type": "file_search" }],
  "previous_response_id": "resp_abc123"
}
```

> [!important]
> For scaling agent loops, server-side statefulness is the decisive lever: chaining on
> `previous_response_id` avoids re-uploading a growing transcript every turn, which bounds token cost
> and preserves `[[Reasoning vs Non-Reasoning Models|reasoning]]` items the client would otherwise
> discard. This is what makes durable, long-horizon `[[ReAct Loop]]` execution economical.

## Design Trade-offs
| Axis | Responses API | Chat Completions API |
| --- | --- | --- |
| State | Server-managed (`response.id` chain) | Client-managed transcript |
| Tool loop | Server executes built-in tools | Client dispatches every call |
| Portability | OpenAI-specific | De-facto cross-vendor standard |

- Vendor lock-in: the item model and server state do not map cleanly onto `[[OpenAI-Compatible APIs]]`.
- Opaque control flow: server-side tool execution complicates `[[Agent Tracing]]` unless you consume
  the streamed item events.
- Migration cost: porting a `[[Chat Completions API]]` codebase means rethinking state ownership.

## References
- [OpenAI Agents Guide](https://developers.openai.com/api/docs/guides/agents)
- [OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling)
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
