---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Agent Design Patterns"
importance: "Very Important"
tags:
  - ai-architecture
  - agent-patterns
  - validation
---

# Critic & Verifier Loop

> [!abstract]
> A critic/verifier loop wraps a generator with an evaluation step that judges each candidate output and either accepts it or sends it back for revision. The verifier can be deterministic (tests, schema checks, linters) or a model-based judge; the loop's reliability is bounded entirely by the verifier's discrimination. It is the generate-and-check backbone of every self-correcting agent.

## Architectural Core
The loop maintains **two roles and a decision gate**: a generator proposes, a verifier scores against a criterion, and a controller routes on the verdict — accept, revise, or escalate. The critical architectural distinction is *verifier grounding*. A **hard verifier** (unit test, JSON Schema validator, typecheck) returns ground truth cheaply and deterministically; a **soft verifier** (LLM-as-judge) is flexible but stochastic and gameable. Production loops prefer hard verifiers where they exist and reserve soft ones for judgments no rule can express.

This loop is the mechanism inside [[Reflection & Reflexion]] (which adds verbal memory of *why* it failed) and inside [[Reviewer & Implementer Split]] (which adds context isolation between the roles). It is where an [[Evals]] harness plugs into a live agent.

## Implementation & Orchestration
Prefer objective checks; use a model judge only for the residue rules cannot capture.

```python
for _ in range(MAX_ITERS):
    candidate = generator(task, feedback=last_feedback)
    ok, feedback = verifier(candidate)     # hard checks first, judge last
    if ok:
        return candidate
    last_feedback = feedback
escalate_to_human(candidate)
```

Chain verifiers cheapest-first: [[Lint & Typecheck Gates]] → [[Strict JSON Schema Outputs]]/[[Pydantic & Zod Validation]] → [[Unit-Test Verification Loops]] → [[Golden Tests]] → LLM judge. Only run the expensive judge on candidates that pass the cheap gates. Log every verdict to [[Tool-Call Audit Logs]] and surface the loop as an [[Agent Tracing]] span. This is the loop that powers [[Test-Driven AI Loops]] in coding agents.

> [!important]
> The single highest-leverage decision in an agentic system is *what your verifier trusts*. A soft LLM judge that the generator learns to satisfy — telling the judge what it wants to hear — produces confident garbage. Ground the verifier in executable truth (tests, schemas, types) wherever the domain allows; treat model-based judging as a fallback, not a foundation, and validate it with [[Evals]].

## Design Trade-offs
| Axis | Hard verifier | Soft (LLM) verifier |
| --- | --- | --- |
| Reliability | High, deterministic | Variable, gameable |
| Coverage | Narrow (only what's checkable) | Broad (subjective quality) |
| Cost per check | Low | High (extra model call) |

- Each iteration adds a full generate+verify round-trip — cap `MAX_ITERS` and escalate via [[Human-in-the-Loop Escalation]].
- A weak verifier is worse than none: it launders bad output with false confidence.
- Soft verifiers can be adversarially satisfied ("reward hacking"); anchor with hard checks and [[Deterministic Guardrails]].

## References
- [Reflexion paper](https://arxiv.org/abs/2303.11366)
- [OpenAI Evals](https://platform.openai.com/docs/guides/structured-outputs)
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
