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

# Structured Outputs

> [!abstract]
> Structured Outputs is OpenAI's *generation-side* guarantee: by attaching a JSON Schema with
> `strict: true`, the model's decoding is constrained by a compiled grammar so the returned payload is
> guaranteed to conform to the schema — no post-hoc parsing, no "please output valid JSON" prompting.
> It is the platform implementation of the generic `[[Strict JSON Schema Outputs]]` pattern and the
> foundation for reliable machine-to-machine LLM pipelines.

## Architectural Core
Structured Outputs works by constrained decoding: the schema is compiled into a context-free grammar
(a token mask / finite-state machine) that, at each step, permits only tokens keeping the output on a
valid path through the schema. The result is a *hard* invariant — the string parses and type-checks —
not a soft, prompt-coaxed tendency. This is the generation-side counterpart to the verification-side
`[[Strict JSON Schema Validation]]`: one shapes the tokens as they are produced, the other confirms an
already-produced payload against a contract. Structurally it sits at the boundary between the
stochastic model and the deterministic pipeline, converting free text into a typed record that
downstream `[[Typed Function Calling]]` and services can consume without defensive parsing.

## Implementation & Orchestration
Define the schema once from `[[Pydantic & Zod Validation|Pydantic or Zod]]` and pass it as
`response_format` (or as a strict tool for `[[OpenAI Function Calling]]`). It is available on
`[[Chat Completions API]]` and `[[Responses API]]`.

```python
from pydantic import BaseModel
class Extraction(BaseModel):
    entity: str
    confidence: float
resp = client.responses.parse(model="gpt-5.1", input=doc, text_format=Extraction)
rec: Extraction = resp.output_parsed  # guaranteed to validate
```

> [!important]
> For data-engineering loops this eliminates the retry-on-malformed-JSON tax that otherwise dominates
> extraction pipelines: a guaranteed-valid payload removes an entire class of `[[Evals]]` failures and
> makes each call's cost and latency deterministic — essential when the LLM feeds a warehouse load.

## Design Trade-offs
| Axis | Structured Outputs (strict) | Prompt-and-parse |
| --- | --- | --- |
| Validity | Guaranteed by grammar | Best-effort, needs retries |
| First-call latency | +grammar compile (cached after) | None |
| Schema constraints | No open `additionalProperties`, bounded recursion | Anything |

- Grammar constraints ban unbounded schemas — model your contract accordingly.
- Structural validity is not *semantic* correctness: fields can be valid yet wrong; guard with
  `[[Deterministic Guardrails]]` and `[[Evals]]`.
- Over-constraining can suppress reasoning; let `[[Reasoning vs Non-Reasoning Models|reasoning models]]`
  think before the final constrained emit.

## References
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
