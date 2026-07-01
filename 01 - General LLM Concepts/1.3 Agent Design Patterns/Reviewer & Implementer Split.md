---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Agent Design Patterns"
importance: "Good to Have"
tags:
  - ai-architecture
  - multi-agent
  - quality-gate
---

# Reviewer & Implementer Split

> [!abstract]
> The reviewer/implementer split pairs an agent that produces work (code, a plan, a document) with a distinct agent that critiques it against a rubric before it ships. Separating authorship from review breaks the self-grading blind spot — a fresh-context reviewer catches errors the implementer is primed to miss — and is the multi-agent analog of a pull-request review.

## Architectural Core
Two roles operate on a **shared artifact with an approval gate between them**. The implementer generates a candidate; the reviewer, running in its own context with an explicit rubric, returns a verdict plus actionable feedback. Rejected work loops back to the implementer with the critique attached. The reviewer's *context isolation* is what gives it power: it evaluates the artifact on its merits, not the implementer's rationalizations, avoiding the sycophancy that plagues a single model grading its own output.

This is a specialization of the [[Critic & Verifier Loop]] — the reviewer is the critic, the implementer is the actor — and it maps to real CI: the reviewer plays the role of [[Code Review Instructions]] and [[Lint & Typecheck Gates]] in an agentic [[CI-CD Agent Workflows|CI/CD]] pipeline.

## Implementation & Orchestration
Run the two as separate agents with a bounded revision loop and a hard iteration cap.

```python
artifact = implementer(task)
for _ in range(MAX_REVISIONS):
    verdict = reviewer(artifact, rubric=review_rubric)   # fresh context
    if verdict.approved:
        return artifact
    artifact = implementer(task, feedback=verdict.issues)
escalate(artifact)   # to a human after cap
```

Give the reviewer a concrete rubric and, where possible, objective tools — let it *run* the [[Unit-Test Verification Loops|tests]] and [[Golden Tests]] rather than eyeball the diff. In Claude this is naturally two [[Specialist Subagents]]; in OpenAI, two agents in the [[Agents SDK]]. On a cap breach, route to [[Human-in-the-Loop Escalation]] rather than shipping unreviewed work.

> [!tip]
> The split's value collapses if the reviewer shares the implementer's context or biases. Keep the reviewer *cold* — fresh window, independent rubric, ideally a different model via [[Model Routing]] — so its critique is genuinely adversarial. A warm reviewer that has watched the implementer's reasoning tends to approve out of sympathy.

## Design Trade-offs
- Doubles cost per iteration and adds review latency; the revision loop can churn if the reviewer is too strict.
- Reviewer quality caps the whole system — a lenient reviewer is theater; an over-strict one blocks valid work. Calibrate against [[Evals]].
- Adds real value only where errors are costly (production code, financial ops); for low-stakes drafts it is overhead over a plain [[ReAct Loop]].
- Infinite ping-pong is a failure mode — always cap revisions and escalate.

## References
- [Anthropic Claude Code subagents](https://code.claude.com/docs/en/sub-agents)
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [Reflexion paper](https://arxiv.org/abs/2303.11366)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
