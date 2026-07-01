---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Shared IDE Concepts"
importance: "Less Important"
tags:
  - ai-architecture
  - context-engineering
  - code-review
---

# Code Review Instructions

> [!abstract]
> Code Review Instructions are a specialized instruction slice that governs the model's behavior specifically when reviewing a diff or PR: what to flag, what severity to assign, which conventions are non-negotiable, and what to ignore. They redirect the general `[[Repository Instructions]]` toward a *critique* task rather than an authoring one, turning the IDE's review surface into a consistent, policy-driven first-pass reviewer.

## Architectural Core
Structurally these are context injected only into the review path — the model receives the diff, the surrounding files, and a review-scoped instruction block, then emits comments keyed to line ranges. This is a `[[Critic & Verifier Loop]]` applied to changesets: the reviewer agent has no authoring authority, only annotation. Because review criteria differ from authoring criteria (a reviewer cares about test coverage, security, and API stability, not just "make it compile"), separating the instruction slice prevents the two concerns from bleeding together. It can be `[[File-Pattern Instructions|pattern-scoped]]` so, e.g., migrations get stricter scrutiny than docs.

## Implementation & Orchestration
The architect encodes the review policy as a distinct file and wires it into both the IDE review action and, ideally, a `[[CI-CD Agent Workflows|CI review job]]` so local and pipeline reviews share one policy.

```markdown
# Code Review Instructions
- Block: any new endpoint without authz + input validation.
- Flag: N+1 query patterns in the data layer.
- Require: a test for every bug-fix commit.
- Ignore: formatting (handled by the linter).
```

Pair it with `[[Commit Message Instructions]]` and `[[PR Description Instructions]]` to standardize the whole change-submission surface, and feed findings into `[[AI Diagnostics]]` for inline surfacing.

> [!tip]
> For scaling review throughput, an instruction-driven AI reviewer offloads the *mechanical* review pass — convention checks, missing tests, obvious injection risks — so human reviewers spend their scarce attention on design and correctness. Keep it a `[[Human-in-the-Loop Escalation|non-blocking advisor]]` unless the rule is deterministic enough for a `[[Lint & Typecheck Gates|hard gate]]`.

## Design Trade-offs
- Benefit: consistent, tireless first-pass review; policy lives in version control.
- Risk: false positives erode trust — over-flagging trains reviewers to ignore the bot.
- Failure mode: reviewing without whole-repo context misses cross-file regressions; attach `[[Workspace Indexing]]` retrieval.
- Boundary: advisory by default; promote to blocking only for `[[Deterministic Guardrails]]`.

## References
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
