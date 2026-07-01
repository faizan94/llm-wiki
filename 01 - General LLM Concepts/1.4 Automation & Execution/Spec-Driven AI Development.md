---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Automation & Execution"
importance: "Good to Have"
tags:
  - ai-architecture
  - verification
  - agent-patterns
---

# Spec-Driven AI Development

> [!abstract]
> Spec-driven AI development makes a written, versioned specification the *source of truth* that drives
> agent implementation: the human authors intent (requirements, acceptance criteria, interfaces), the
> agent decomposes it into a plan and tests, then implements against it. It inverts vibe-coding — the
> spec, not the chat transcript, is the durable artifact you review, diff, and regenerate from.

## Architectural Core
The pattern front-loads a **specify → plan → generate tests → implement → verify** pipeline. The spec is
a persistent document (markdown, with explicit acceptance criteria) that survives across sessions and
context compaction, giving the agent a stable target that a scrollback of chat cannot. Because the spec
is precise and testable, it directly compiles into the executable gate of a `[[Test-Driven AI Loops|TDD loop]]`:
acceptance criteria become tests, and implementation is bounded search against them. This maps onto
`[[Plan-and-Execute]]` and `[[Hierarchical Task Decomposition]]` — the spec is decomposed into a plan,
the plan into verifiable units — and it keeps a `[[Planner & Executor Split]]` grounded in a shared,
reviewable contract rather than implicit intent.

## Implementation & Orchestration
Version the spec in-repo next to the code so it lives in `[[Git-as-Memory]]` and evolves under review;
regenerate downstream artifacts from it rather than hand-patching:

```
spec/feature-x.md         # intent + acceptance criteria (the source of truth)
  └─ agent: decompose → plan.md
  └─ agent: derive → tests/          (frozen; the objective gate)
  └─ agent: implement → src/         (iterate until tests green)
  └─ verify: Lint & Typecheck Gates + Evals
```

Store the spec alongside `[[AGENTS.md]]`/`[[CLAUDE.md]]` context so agents load intent automatically via
`[[Directory-Scoped Instruction Loading]]`. Feed acceptance criteria into `[[Test-Driven AI Loops]]`, run
implementation through `[[CI-CD Agent Workflows]]`, and grade against `[[Evals]]`. Route spec ambiguity —
not implementation detail — to `[[Human-in-the-Loop Escalation]]`.

> [!tip]
> Spec-driven development is the scaling lever for *multi-agent* work: a precise shared spec is the
> coordination contract that lets a `[[Multi-Agent Coordinator]]` and its `[[Specialist Subagents]]` work
> in parallel without a human re-explaining intent to each. The spec, not the operator, becomes the
> single source of truth every agent grounds against.

## Design Trade-offs
- **Upfront cost vs. rework**: writing a rigorous spec is slow but collapses downstream churn and
  ambiguity-driven retries.
- **Spec drift**: code that diverges from the spec silently re-introduces the vibe-coding problem — treat
  the spec as authoritative and reconcile.
- **Over-specification**: an overly rigid spec removes the model's freedom to find better designs; specify
  *what*, not *how*, where possible.
- **Only as good as its criteria**: vague acceptance criteria compile into weak tests and false confidence.

## References
- [agents.md standard](https://agents.md/)
- [OpenAI AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
