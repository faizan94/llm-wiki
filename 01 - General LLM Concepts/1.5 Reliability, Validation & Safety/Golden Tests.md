---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Reliability, Validation & Safety"
importance: "Good to Have"
tags:
  - ai-architecture
  - verification
  - evals
---

# Golden Tests

> [!abstract]
> Golden tests (snapshot/characterization tests) pin a system's output to a stored reference artifact — the "golden" file — and fail on any diff. For LLM pipelines they lock the *exact* structured output, prompt-rendered payload, or tool-call sequence for a fixed input, making otherwise-invisible drift from a prompt tweak or model swap loud and reviewable.

## Architectural Core
A golden test captures the full serialized output of a deterministic (or deterministically-seeded) run and stores it as a committed artifact. Subsequent runs diff against the golden; a difference is either a regression (fix the code) or an intended change (review and re-bless the golden). The artifact *is* the specification — this is characterization testing, capturing current behavior exactly rather than asserting hand-written expectations.

For LLMs the challenge is nondeterminism, so golden tests apply to the *deterministic surfaces* of the pipeline: the rendered prompt, the compiled `[[Strict JSON Schema Outputs|JSON Schema]]`, the tool-call arguments under a pinned seed, or a canonicalized/normalized model output. This makes them the natural companion to `[[Evals]]`: evals measure aggregate quality on a distribution, while golden tests catch *specific, exact* regressions in the plumbing that evals would average away.

## Implementation & Orchestration
Store goldens next to the tests, review diffs in PRs, and re-bless deliberately (never auto-accept). Run as a fast gate in `[[CI-CD Agent Workflows|CI]]` alongside `[[Unit-Test Verification Loops]]`.

```python
def test_extraction_prompt_golden(snapshot):
    rendered = build_prompt(case="invoice_v3")
    snapshot.assert_match(rendered, "invoice_v3.prompt.txt")

# CI: any diff fails; `--snapshot-update` re-blesses under human review
```

Normalize volatile fields (timestamps, ids, floating-point) before comparison, and feed a golden diff into `[[Agent Tracing]]` so a reviewer sees exactly what shifted.

> [!tip]
> Golden tests are the cheapest way to make a prompt or model migration *safe to review*: instead of "trust that the refactor didn't change behavior," the diff shows every changed byte of every output. Pair them with a gated `[[Evals]]` run so you catch both exact-plumbing drift and aggregate-quality drift in the same pipeline.

## Design Trade-offs
- **Brittleness**: an overly literal golden fails on cosmetic, harmless changes — normalize aggressively and scope goldens to stable surfaces.
- **Blind re-blessing**: the failure mode is a reviewer rubber-stamping `--update` without reading the diff, which silently launders regressions into the reference. Enforce review discipline.
- **Nondeterminism**: raw generative output is a poor golden; pin seeds/temperature or golden only the deterministic layers.
- **Coverage skew**: goldens verify *exactness*, not *correctness of meaning* — a wrong-but-stable output stays green. Complement with `[[Golden Tests|semantic]]` rubric checks in `[[Evals]]` and a `[[Critic & Verifier Loop]]`.

## References
- [Jest Snapshot Testing](https://jestjs.io/docs/snapshot-testing)
- [Working Effectively with Legacy Code — Characterization Tests](https://martinfowler.com/bliki/CharacterizationTest.html)
- [syrupy (pytest snapshots)](https://github.com/syrupy-project/syrupy)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
