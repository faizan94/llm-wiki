---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Reliability, Validation & Safety"
importance: "Very Important"
tags:
  - ai-architecture
  - evals
  - validation
---

# Evals

> [!abstract]
> Evals are the test suite for non-deterministic systems: a versioned dataset of inputs paired with graders (exact-match, schema, rubric, or LLM-as-judge) that score model or agent behavior on quality, not just shape. They convert prompt/model/tool changes from vibes-based guesswork into a measurable regression signal you can gate a deploy on. Where `[[Unit-Test Verification Loops]]` assert code correctness, evals assert *behavioral* correctness.

## Architectural Core
An eval is a triple: a dataset (representative and adversarial cases), a task runner (the exact prompt/agent under test), and one or more graders that map an output to a score. The defining problem is that the system under test is stochastic, so a single pass/fail is meaningless — evals aggregate over a distribution and report a metric (accuracy, pass@k, groundedness, latency-p95) with enough samples to be stable.

Graders span a spectrum of rigor: deterministic (string/`[[Strict JSON Schema Validation|schema]]` match), programmatic (a `[[Pydantic & Zod Validation|Pydantic]]` validator or unit assertion), and model-graded (`[[Critic & Verifier Loop|LLM-as-judge]]` against a rubric). Model graders scale to open-ended tasks but introduce their own variance and bias, so they must themselves be calibrated against human labels. The eval set is a living asset: every production failure becomes a new case, so the suite ratchets coverage upward over time — closely related to `[[Golden Tests]]`.

## Implementation & Orchestration
Treat the eval set as versioned code and run it in `[[CI-CD Agent Workflows|CI]]` on every prompt, model, or tool change, blocking merges on regression thresholds. Hosted runners (`[[OpenAI Evals]]`) and open frameworks both fit this shape.

```yaml
# eval spec: dataset + graders, gated in CI
dataset: extraction_v7.jsonl        # 340 cases, incl. 40 adversarial
graders:
  - type: json_schema               # structural
  - type: exact_match:normalized     # deterministic fields
  - type: model_graded               # rubric: faithfulness, completeness
    judge: strong-reasoning-model
gate:
  min_accuracy: 0.92
  max_p95_latency_ms: 4000
```

Wire the run into `[[Agent Tracing]]` so every failing case links to its full execution trace, and feed regressions back into the dataset.

> [!important]
> For agentic systems, evals are the only mechanism that catches *silent quality regressions* — a model upgrade or a "harmless" prompt tweak that keeps outputs schema-valid while quietly dropping 8% accuracy. Without a gated eval, `[[Model Fallback]]`, `[[Model Routing]]`, and prompt refactors are deployed blind. This is the safety net that makes iterating on a live pipeline sane.

## Design Trade-offs
- **Judge cost & variance**: model-graded evals add tokens, latency, and their own noise — sample enough and pin the judge model/version.
- **Overfitting to the set**: optimizing prompts against a static eval can game the metric; rotate in fresh production cases and hold out a private slice.
- **Dataset drift**: real inputs move; a stale eval gives false confidence — schedule refreshes via `[[Monitors & Recurring Checks]]`.
- **Signal vs. cost**: full model-graded suites are expensive to run per-commit; tier them (cheap deterministic on every push, full suite nightly / pre-release).

## References
- [OpenAI Evals](https://platform.openai.com/docs/guides/evals)
- [Anthropic — Building Evals](https://docs.anthropic.com/en/docs/test-and-evaluate/develop-tests)
- [OpenAI Evals (open source)](https://github.com/openai/evals)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
