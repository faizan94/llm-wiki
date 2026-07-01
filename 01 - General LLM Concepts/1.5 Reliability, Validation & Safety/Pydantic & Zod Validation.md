---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Reliability, Validation & Safety"
importance: "Very Important"
tags:
  - ai-architecture
  - validation
  - structured-outputs
---

# Pydantic & Zod Validation

> [!abstract]
> Pydantic (Python) and Zod (TypeScript) are runtime schema libraries that serve as the single source of truth for LLM I/O contracts: one model definition compiles to a JSON Schema for generation, coerces/validates the returned payload, and gives you a statically typed object. They turn "trust the model's output" into a parse-or-raise boundary at the edge of every agent step.

## Architectural Core
Both libraries are declarative type schemas that carry executable validation and coercion logic. At the data layer they occupy the seam between the model's stochastic string output and the deterministic, typed code that consumes it. A Pydantic `BaseModel` or a Zod object schema does three jobs from one definition: (1) emits a JSON Schema used to drive `[[Strict JSON Schema Outputs]]`, (2) parses the raw response — coercing `"3"`→`3`, rejecting extra fields, applying custom validators — and (3) hands downstream control flow a value whose type the compiler/IDE can reason about.

Because validation is *code*, it expresses constraints that a JSON Schema alone cannot: cross-field invariants (`end > start`), semantic checks (a URL resolves, an enum maps to a live SKU), and normalization. This makes the model boundary a hard, typed contract rather than a `dict[str, Any]` that leaks shape errors deep into the pipeline.

## Implementation & Orchestration
The canonical pattern is to define the schema once and let it flow through generation, validation, and `[[Typed Function Calling]]`. Frameworks like the OpenAI `[[Agents SDK]]` and PydanticAI accept a model class directly and register its schema as the tool/response contract.

```python
from pydantic import BaseModel, field_validator

class Invoice(BaseModel):
    total: float
    currency: str
    @field_validator("currency")
    @classmethod
    def known_currency(cls, v: str) -> str:
        if v not in {"USD", "EUR", "GBP"}:
            raise ValueError(f"unsupported currency {v}")
        return v

# schema drives generation; parse enforces the contract at the boundary
invoice = Invoice.model_validate_json(response.output_text)
```

`Invoice.model_json_schema()` produces the exact object you feed to a strict-schema request, closing the loop. On the JS side, `zodResponseFormat(schema, "name")` does the equivalent.

> [!tip]
> Attach these validators as the assertion layer inside `[[Unit-Test Verification Loops]]` and `[[Golden Tests]]`: a parse failure becomes a failing test, and a `ValidationError` surfaces in `[[Agent Tracing]]` with the exact offending field — far more actionable than a generic "invalid response" 500 three services downstream.

## Design Trade-offs
- **Coercion vs. strictness**: Pydantic's default coercion is forgiving (helpful for messy model output) but can mask real errors; use `strict=True` / Zod `.strict()` when you want fail-fast.
- **Runtime cost**: validation is microseconds for small payloads but non-trivial for large nested lists at high QPS — cache compiled schemas; Pydantic v2's Rust core largely removes this concern.
- **Duplication risk**: keeping Pydantic and Zod copies in sync across a Python backend and TS frontend invites drift — generate one from the other or from a shared JSON Schema.
- **Semantic gap**: these validate *shape and rules*, not *correctness of meaning* — a schema-valid but factually wrong extraction still needs `[[Evals]]` and a `[[Critic & Verifier Loop]]`.

## References
- [Pydantic Documentation](https://docs.pydantic.dev/latest/)
- [Zod Documentation](https://zod.dev/)
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
