---
author: Faizan Khan
ecosystem: "GLM & Local Open-Weight"
category: "Open-Source Agent Frameworks"
importance: "Good to Have"
tags:
  - ai-architecture
  - agent-patterns
  - local-inference
---

# SWE-Agent-Style Agents

> [!abstract]
> SWE-agent-style agents are software-engineering-specialized loops that operate a repository through a
> constrained, LLM-friendly *agent-computer interface* (ACI): view, edit, search, and run commands scoped
> to a codebase rather than an open-ended shell. By narrowing the action space to a small, well-typed set
> of file operations, they dramatically raise resolve rates on real GitHub issues versus generic
> `[[AutoGPT-Style Agents]]`.

## Architectural Core
The key design insight is the ACI: instead of exposing a raw terminal, the agent gets a curated command
set — `open`, `goto`, `scroll`, `edit <range>`, `search_dir`, `run_tests` — each returning compact,
line-numbered, model-legible output. This bounds the observation and action spaces so the model spends
tokens on reasoning rather than parsing shell noise. Control flow is a disciplined `[[ReAct Loop]]`:
observe the current file window, reason, emit one ACI command, observe the diff, repeat. State is the
working tree itself plus a linter that validates every edit before it commits, so malformed patches are
rejected in-loop rather than surfacing as a broken build later. This is the pattern that powers
production runners like `[[OpenHands]]` and the editing discipline behind `[[Aider]]`.

## Implementation & Orchestration
Drive it against a local `[[GLM Coding Models|GLM]]` or other open-weight model over an
`[[OpenAI-Compatible APIs|OpenAI-compatible]]` endpoint from `[[vLLM]]`. Isolate the working tree per run
with `[[Git Worktrees for Parallel Agents|git worktrees]]` so multiple issues resolve in parallel without
contention, and execute inside `[[Local Sandboxed Workspaces]]`.

```jsonc
{
  "model": "glm-coder-local",           // served via vLLM OpenAI endpoint
  "aci": { "window": 100, "edit_linter": true },
  "task": "fix #482: null deref in parser",
  "verification": "pytest -q",           // Test-Driven AI Loop gate
  "worktree": "./.wt/issue-482"
}
```

Wire the `run_tests` command into a `[[Test-Driven AI Loops|test-driven loop]]` so the agent's stopping
condition is a green suite, not a self-assessed verdict — the decisive advantage over open-ended agents.

> [!important]
> The ACI abstraction is what makes local open-weight models viable for autonomous SWE work: constraining
> actions to typed, linted file ops keeps every observation inside the `[[Context Window Budgeting|budget]]`
> and turns "did it work?" into a deterministic `[[Unit-Test Verification Loops|test result]]` instead of
> an unreliable LLM judgment.

## Design Trade-offs
- Higher engineering resolve rate than `[[AutoGPT-Style Agents]]`, but narrower scope — poor at non-code goals.
- The linted-edit gate adds latency per step yet prevents cascading `[[Checkpoint, Rollback & Resume|rollback]]` storms.
- Strong `[[Agent Tracing|traceability]]` because every action is a discrete, logged ACI command.
- Best paired with `[[Docker & Kubernetes Agent Execution|containerized execution]]` for reproducibility.

## References
- [ReAct paper](https://arxiv.org/abs/2210.03629)
- [OpenHands docs](https://docs.openhands.dev/overview/introduction)
- [Aider docs](https://aider.chat/docs/)
- [Reflexion](https://arxiv.org/abs/2303.11366)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
