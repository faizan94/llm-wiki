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

# OpenAI Function Calling

> [!abstract]
> OpenAI Function Calling is the concrete wire protocol behind the generic `[[Tool Calling & Function Calling]]`
> pattern: you advertise JSON-Schema-typed functions, and the model emits structured `tool_calls`
> naming a function and its arguments instead of prose. It is the mechanism that turns a text model into
> an actuator, and — with `strict: true` — the same schema-constrained decoding engine that powers
> `[[Structured Outputs]]`.

## Architectural Core
Functions are declared as JSON Schema in the request `tools`. At inference the model chooses zero or
more functions and populates an `arguments` object; on the `[[Chat Completions API]]` your client
executes the call and returns a `tool` message, while on the `[[Responses API]]` and `[[Agents SDK]]`
the loop is partly server-managed. With `strict: true`, decoding is constrained to the schema via a
compiled grammar, so argument objects are guaranteed to parse — this is the verification-adjacent side
of `[[Strict JSON Schema Validation]]`. Function calling is thus the control-flow join between the LLM
and every deterministic system in the pipeline: databases, `[[Model Context Protocol|MCP]]` servers,
`[[Code Execution Sandboxes]]`, and internal services.

## Implementation & Orchestration
Model your tool surface as narrow, orthogonal functions; over-broad tools degrade selection accuracy.
Generate schemas from `[[Pydantic & Zod Validation|Pydantic/Zod]]` types so the contract has a single
source of truth, and set `strict: true` to guarantee `[[Typed Function Calling]]`.

```json
{
  "type": "function",
  "function": {
    "name": "upsert_vector",
    "strict": true,
    "parameters": {
      "type": "object",
      "additionalProperties": false,
      "required": ["collection", "id"],
      "properties": { "collection": { "type": "string" }, "id": { "type": "string" } }
    }
  }
}
```

> [!important]
> At fleet scale, tool count is the dominant failure mode: past ~15–20 tools per call, selection error
> and token overhead climb sharply. Prefer `[[Agent Handoff]]` between narrow specialists or dynamic
> `[[Tool Search]]` over one agent holding every function.

## Design Trade-offs
- Strict mode trades a small first-call latency (grammar compile) for eliminating parse-retry loops.
- Schema breadth vs. accuracy: rich enums and descriptions help selection but inflate prompt tokens.
- Hallucinated arguments still occur for semantically wrong-but-valid inputs — pair with
  `[[Deterministic Guardrails]]` and `[[Tool-Call Audit Logs]]`.
- Cross-vendor drift: `[[OpenAI-Compatible APIs]]` vary in strict-mode fidelity; test each backend.

## References
- [OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling)
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
