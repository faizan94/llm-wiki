---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "APIs & Agent Architecture"
importance: "Very Important"
tags:
  - ai-architecture
  - validation
  - openai
---

# Strict JSON Schema Validation

> [!abstract]
> Strict JSON Schema Validation is the *verification-side* gate that asserts an LLM payload conforms to
> a contract before any downstream system trusts it. Where `[[Structured Outputs]]` constrains tokens
> *as they are generated*, this validates the *produced* object against the full schema — enforcing
> types, required fields, enums, ranges, and `additionalProperties: false` that constrained decoding
> alone may not fully capture. It is the platform-level realization of `[[Strict JSON Schema Outputs]]`
> at the trust boundary.

## Architectural Core
Validation runs *after* generation as a deterministic pass/fail check: a validator walks the payload
against the JSON Schema and rejects anything non-conforming. This matters even when
`[[Structured Outputs]]` guaranteed structural validity, because (a) semantic constraints — numeric
bounds, cross-field invariants, format patterns — often exceed what a decoding grammar enforces, and
(b) any payload arriving from a tool, an `[[OpenAI-Compatible APIs|OpenAI-compatible]]` backend, or a
`[[Hosted MCP Tools|remote MCP tool]]` must be re-validated at *your* boundary regardless of who
generated it. Architecturally it is the second half of a generate-then-verify pair: generation-side
shaping plus verification-side gating gives defense in depth against malformed or adversarial data.

## Implementation & Orchestration
Compile the schema from `[[Pydantic & Zod Validation|Pydantic/Zod]]` so generation and validation share
one contract, then run it as a guard in the agent loop — reject-and-repair on failure, feeding the
validator's error back to the model for a bounded number of retries.

```python
try:
    record = Invoice.model_validate_json(tool_output)   # strict, verification-side
except ValidationError as e:
    return repair_prompt(e.errors())                     # bounded retry / escalate
```

> [!important]
> In production agent loops, validation is the circuit breaker: it converts a silent data-corruption
> bug (a warehouse row with a wrong-typed field) into a loud, catchable failure at the exact call site.
> Wire its rejections into `[[Tool-Call Audit Logs]]` and `[[Agent Tracing]]` so bad-payload rates
> become a monitored `[[Evals]]` signal, not a downstream mystery.

## Design Trade-offs
- Redundant with strict `[[Structured Outputs]]` for *structure*, but not for *semantics* — keep it for
  cross-field and range invariants.
- Repair loops add latency and token cost; cap retries and route persistent failures to
  `[[Human-in-the-Loop Escalation]]`.
- Schema drift between generation and validation contracts causes silent breakage — enforce a single
  shared source via `[[Typed Function Calling]]`.

## References
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [JSON Schema Specification](https://json-schema.org/specification)
- [OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
