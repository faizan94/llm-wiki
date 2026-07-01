---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Reliability, Validation & Safety"
importance: "Very Important"
tags:
  - ai-architecture
  - validation
  - agent-patterns
---

# Typed Function Calling

> [!abstract]
> Typed Function Calling binds each tool the model can invoke to a strict argument schema, so the arguments the model emits are validated (and ideally grammar-constrained) before your code ever executes them. It is `[[Tool Calling & Function Calling]]` hardened with the same schema discipline as `[[Strict JSON Schema Outputs]]` — the model proposes a typed call, the runtime guarantees the payload matches the function's real signature.

## Architectural Core
A tool definition is a name plus a JSON Schema for its parameters. At the execution layer this schema plays two roles simultaneously: it is the *interface contract* the model plans against, and the *validation gate* between an intention ("call `transfer_funds`") and a side effect. When the provider supports strict tool schemas, the argument object is produced by constrained decoding, so required parameters are always present and typed; when it doesn't, a `[[Pydantic & Zod Validation|Pydantic/Zod]]` model re-validates the arguments at the dispatch boundary.

Control flow is: model → typed tool-call object → schema validation → typed handler → result appended to context → next turn. The typed boundary is what makes an agent loop safe to automate — a malformed or hallucinated argument is caught as data, not as a runtime exception (or worse, a silently wrong write) inside the tool body.

## Implementation & Orchestration
Generate tool schemas from the same typed models used everywhere else, and dispatch through a registry keyed by tool name. This is the wiring the `[[Agents SDK]]`, `[[Model Context Protocol|MCP]]`, and most agent frameworks expect.

```python
tools = [{
  "type": "function",
  "name": "get_metrics",
  "strict": True,
  "parameters": {
    "type": "object",
    "additionalProperties": False,
    "required": ["service", "window"],
    "properties": {
      "service": {"type": "string"},
      "window":  {"type": "string", "enum": ["1h", "24h", "7d"]}
    }
  }
}]

# dispatch: validate BEFORE invoking the real function
args = GetMetrics.model_validate_json(call.arguments)   # raises on bad shape
result = registry[call.name](**args.model_dump())
```

Enforce `[[Tool Permission Boundaries]]` at this dispatch point, and emit each validated call into `[[Tool-Call Audit Logs]]` and `[[Agent Tracing]]`.

> [!important]
> At agentic scale the tool-call boundary is where most production incidents originate — a wrong `enum`, a missing id, a stringified number. Making the boundary *typed* converts a class of runtime failures into schema-validation errors that fail fast, log cleanly, and never reach the sandbox or database. Combined with `[[Approval Policies]]`, it's the control plane for what an agent is actually allowed to do.

## Design Trade-offs
| Axis | Typed / Strict | Free-form JSON args |
| --- | --- | --- |
| Argument validity | Guaranteed / validated | Best-effort |
| Wrong-tool / wrong-arg incidents | Caught pre-execution | Surface inside handler |
| Schema authoring overhead | Per-tool schema | None |
| Model flexibility | Constrained to declared params | Can improvise (risky) |

- Overly rigid enums block legitimate values the model reasonably wants — version schemas rather than over-constrain.
- Strict typing does not stop a *semantically* wrong-but-valid call (delete the right-shaped wrong record); gate destructive tools behind `[[Approval Policies]]` and `[[Deterministic Guardrails]]`.
- Large tool catalogs bloat the context and confuse selection; prune or use tool-search routing.

## References
- [OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
