---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "APIs & Agent Architecture"
importance: "Good to Have"
tags:
  - ai-architecture
  - evals
  - openai
---

# OpenAI Evals

> [!abstract]
> OpenAI Evals is the platform framework for measuring model and agent quality against datasets and
> graders — the OpenAI-hosted instance of the generic `[[Evals]]` discipline. It turns "the agent seems
> better" into a reproducible, versioned metric, giving an architect the regression gate that must sit
> between a prompt/model change and production.

## Architectural Core
An eval binds three things: a *dataset* of inputs (and optional reference outputs), a *task* (the
model/agent configuration under test), and *graders* that score each output — string/JSON match,
schema conformance, or a model-based `[[Critic & Verifier Loop|LLM-as-judge]]`. Runs produce aggregate
scores and per-sample traces, so a change's effect is quantified rather than eyeballed. Architecturally
Evals is the *verification-side* twin of generation: where `[[Structured Outputs]]` and
`[[Strict JSON Schema Validation]]` guarantee a single payload's shape, Evals measures behavior across a
*distribution* of inputs — catching quality regressions those per-call guards cannot see. It is the
control point that makes model swaps, prompt edits, and `[[Model Routing]]` changes safe.

## Implementation & Orchestration
Define the eval as config, wire it into `[[CI-CD Agent Workflows]]` as a gate, and fail the build on
score regression. Feed production failures — bad-payload rates from validation, `[[Tool-Call Audit Logs]]`,
`[[Agent Tracing]]` spans — back in as new eval cases so the suite hardens over time.

```json
{
  "name": "extraction-quality",
  "data_source": "gs://evals/invoices.jsonl",
  "testing_criteria": [{ "type": "json_schema", "schema_ref": "Invoice" },
                       { "type": "model_grader", "model": "gpt-5.1" }]
}
```

> [!important]
> Evals is the flywheel of a reliable agent program: every incident becomes a permanent regression test.
> Without a distribution-level gate, a model or prompt upgrade that improves 90% of cases and silently
> breaks 10% ships undetected — the dominant failure mode of unmeasured agent systems at scale.

## Design Trade-offs
- Model-graded evals are flexible but noisy and costly; anchor with deterministic graders where possible.
- Dataset curation is the real work — a stale or biased set gives false confidence.
- Hosted convenience vs. portability: for `[[OpenAI-Compatible APIs]]` or local models, a framework-agnostic
  harness may fit better than the hosted product.
- Eval latency/cost can gate CI velocity; sample or tier suites (smoke vs. full).

## References
- [OpenAI Agents Guide](https://developers.openai.com/api/docs/guides/agents)
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
