---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Shared IDE Concepts"
importance: "Less Important"
tags:
  - ai-architecture
  - context-engineering
  - git-workflow
---

# PR Description Instructions

> [!abstract]
> PR Description Instructions govern how the IDE drafts a pull-request body from a branch's accumulated diff and commits: required sections (summary, risk, test plan, rollout), linked issues, and reviewer checklists. They lift the model from summarizing *code* to summarizing *change intent and risk* at the granularity a human reviewer needs to approve safely.

## Architectural Core
The generation input is broader than a single commit: the aggregate branch diff, the commit log (shaped by `[[Commit Message Instructions]]`), and often linked issue context. The instruction block imposes a template so the output is a decision-support document, not prose. Structurally it is the widest-scope member of the change-submission instruction family, downstream of `[[Repository Instructions]]` and complementary to `[[Code Review Instructions]]` — one drafts the case *for* the change, the other critiques it. A well-structured PR body is the primary artifact a `[[Human-in-the-Loop Escalation|human approver]]` reads before merging.

## Implementation & Orchestration
The architect fixes the template so every PR — human- or agent-authored — carries the same risk-relevant fields, making review and `[[CI-CD Agent Workflows|CI gating]]` uniform.

```markdown
# PR Description Instructions
## Summary        # what changed and why
## Risk & Blast Radius   # what could break, affected services
## Test Plan       # how it was verified; link CI run
## Rollout / Rollback   # feature flag, migration order
Link: Closes #<issue>
```

For agent-driven development, this is essential: when `[[Agent Mode]]` or a `[[Custom Agents|custom agent]]` opens a PR, the template forces it to articulate a testable plan, which a reviewer can check against `[[AI Diagnostics]]` and the actual diff.

> [!important]
> For scaling autonomous coding, the PR body is the *contract at the human gate*: it is where an agent's opaque `[[ReAct Loop]]` is compressed into a reviewable claim of intent, risk, and verification. Enforce a test-plan section so agents cannot merge unverified work — this is the last checkpoint before `[[Git-as-Memory|history]]` becomes durable.

## Design Trade-offs
- Benefit: uniform, risk-forward PRs speed human review and enable policy-based auto-merge for low-risk classes.
- Cost: template rigidity can produce boilerplate on trivial PRs — allow a "trivial" short-form.
- Failure mode: an agent fabricates a plausible-but-false test plan; cross-check against the actual `[[CI-CD Agent Workflows|CI]]` result, never the narrative alone.

## References
- [AGENTS.md standard](https://agents.md/)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
