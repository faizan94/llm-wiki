---
author: Faizan Khan
ecosystem: "GLM & Local Open-Weight"
category: "GLM & Z.ai"
importance: "Less Important"
tags:
  - ai-architecture
  - glm
  - agent-patterns
---

# GLM Function Calling

> [!abstract]
> GLM Function Calling is the model's ability to emit structured `tool_calls` — a name plus
> JSON-schema-validated arguments — instead of prose, so an agent harness can execute real actions and
> feed results back. It is GLM's implementation of the generic `[[Tool Calling & Function Calling]]`
> pattern, exposed through the same schema as the `[[GLM OpenAI-Compatible API]]`.

## Architectural Core
The model is trained to recognize when a task requires an external capability and to serialize the
call as a structured object matching a supplied tool schema. At the execution layer this is the
action edge of a `[[ReAct Loop]]`: the model observes context, decides to act, and returns a
`tool_calls` array; the harness dispatches, captures the result, and appends it as a `tool` message
for the next turn. Because arguments are JSON constrained by schema, the boundary is machine-checkable —
the natural place to enforce `[[Strict JSON Schema Outputs]]` and reject malformed calls before they
reach a `[[Sandboxed Execution]]` layer.

## Implementation & Orchestration
Declare tools in the OpenAI shape; GLM returns `tool_calls` you dispatch and loop back.

```python
tools = [{
  "type": "function",
  "function": {
    "name": "run_tests",
    "parameters": {"type": "object",
      "properties": {"path": {"type": "string"}},
      "required": ["path"]}}}]

resp = client.chat.completions.create(model="glm-4.6", messages=history, tools=tools)
for call in resp.choices[0].message.tool_calls:
    result = dispatch(call.function.name, json.loads(call.function.arguments))
    history.append({"role": "tool", "tool_call_id": call.id, "content": result})
```

Validate every argument object against the declared schema (`[[Pydantic & Zod Validation]]`,
`[[Typed Function Calling]]`) and gate execution behind `[[Tool Permission Boundaries]]`. Log each
call for `[[Tool-Call Audit Logs]]` and `[[Agent Tracing]]`.

> [!warning]
> Never execute a tool call on trust. GLM — like any model — can be steered by
> `[[Prompt Injection Defense|prompt injection]]` into emitting a destructive call with valid-looking
> arguments. Schema validity proves *shape*, not *intent*; keep an `[[Approval Policies|approval policy]]`
> and `[[Secrets Isolation]]` between the model and any real side effect.

## Design Trade-offs
- **Structured reliability vs. flexibility** — strict schemas cut parse failures but reject creative
  arguments the model might legitimately need.
- **Latency** — each tool round-trip adds a full model call; batch independent calls where the model
  supports parallel tool use.
- **Schema drift** — tool definitions and handlers can desync; contract-test them in
  `[[CI-CD Agent Workflows]]`.

## References
- [Z.ai GLM docs](https://docs.z.ai/guides/llm/glm-5.2)
- [OpenAI function calling](https://platform.openai.com/docs/guides/function-calling)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
