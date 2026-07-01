---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "GitHub Copilot & VS Code"
importance: "Less Important"
tags:
  - ai-architecture
  - copilot
  - code-review
---

# Copilot Code Review Instructions

> [!abstract]
> Copilot Code Review Instructions steer the behavior of Copilot's automated PR reviewer — the guidance the model applies when it comments on a diff. Defined via dedicated review instruction files and settings, they let an architect encode a team's review standards (security invariants, naming, forbidden patterns) so machine review is consistent and auditable. This is Copilot's binding of the generic `[[Code Review Instructions]]` pattern.

## Architectural Core
The reviewer runs as a distinct execution path from code generation: it takes a diff as input and emits structured review comments, and it reads a *separate* instruction channel so that "how to review" is decoupled from "how to write code." At the data layer this is the same additive injection as `[[VS Code Custom Instructions]]`, but scoped to the review context — it composes on top of `[[copilot-instructions.md]]` and any matching `[[File-Pattern Instructions]]`. Positioned in a pipeline, it is an automated first pass in a `[[Reviewer & Implementer Split]]`, upstream of human review and a natural fit for `[[Critic & Verifier Loop|critic/verifier]]` gating.

## Implementation & Orchestration
Encode standards as review guidance and enforce it in the PR pipeline:

```markdown
- Flag any raw SQL outside the repository layer.
- Flag `any`/untyped exports and missing error handling on I/O.
- Do not approve; only comment. Security findings block merge.
```

Wire the review as a required check in `[[CI-CD Agent Workflows]]` and pair it with deterministic `[[Lint & Typecheck Gates]]` so the LLM handles judgment and the linters handle the mechanical. Run it under a read-only `[[Copilot Custom Agents|reviewer agent]]` to enforce the `[[Tool Permission Boundaries|no-write boundary]]`, and escalate ambiguous findings via `[[Human-in-the-Loop Escalation]]`.

> [!important]
> For scaling, the value of automated review is *consistency at zero marginal cost per PR* — but only if it stays advisory. Let it comment and block on hard rules, never auto-approve; an LLM reviewer that rubber-stamps is worse than none because it manufactures false assurance across every merge.

## Design Trade-offs
- Coverage vs. noise: broad review rules surface real issues but also false positives that erode trust; tune toward high-precision blocking rules.
- Latency added to the PR path vs. defects caught earlier — weigh against `[[Cost, Latency & Quality Tradeoffs]]`.
- Non-determinism: the same diff can draw different comments run-to-run, unlike a `[[Golden Tests|golden test]]`.

## References
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
