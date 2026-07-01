---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Windsurf, Devin & Cascade"
importance: "Less Important"
tags:
  - ai-architecture
  - windsurf
  - agent-patterns
---

# Cascade Workflows

> [!abstract]
> Cascade Workflows are Windsurf's reusable, parameterized procedure definitions — checked-in Markdown files that encode a repeatable multi-step task (scaffold a service, cut a release, migrate a schema) the Cascade agent can invoke on demand. They convert ad-hoc `[[Plan-and-Execute]]` runs into named, version-controlled `[[Procedural Memory]]`, so recurring engineering rituals execute the same way every time.

## Architectural Core
A workflow is a declarative script of steps the agent walks through, each step a natural-language instruction that expands into `[[Tool Calling & Function Calling|tool calls]]` — edits, shell commands, checks. Unlike `[[Cascade Rules]]` (always-available constraints) or `[[Cascade Memories]]` (learned facts), a workflow is *invoked*: it is dormant until called, then it seeds the agent's `[[ReAct Loop]]` with an ordered plan. This is procedure-as-code — the durable "how we do X here" that would otherwise live only in a senior engineer's head or a stale wiki page.

Because steps are natural language rather than a rigid DAG, the agent retains latitude to adapt within each step (observe, re-plan) while the workflow guarantees the overall sequence and its checkpoints.

## Implementation & Orchestration
Store workflows under `.windsurf/workflows/` and invoke by name. A tight, verifiable structure:

```markdown
# workflow: release
1. Run the full test suite; abort on any failure.
2. Bump version in package.json and update CHANGELOG.
3. Create branch release/vX.Y.Z and open a PR.
4. Post the PR link and wait for [[Human-in-the-Loop Escalation|human approval]].
```

Bake verification into steps — a `[[Unit-Test Verification Loops|test gate]]` and `[[Lint & Typecheck Gates]]` — so a workflow is a `[[Test-Driven AI Loops|test-driven]]` procedure, not a blind script. Extend steps with `[[Model Context Protocol]]` tools to reach CI, ticketing, or deploy systems, and pair with `[[Cascade Rules]]` so conventions hold inside each step. This mirrors `[[Spec-Driven AI Development]]`: the workflow *is* an executable spec.

> [!important]
> For scaling agentic operations, workflows are where you encode *approval gates and rollback points* into otherwise autonomous runs. A release workflow that halts for `[[Human-in-the-Loop Escalation]]` before publish and records a `[[Checkpoint, Rollback & Resume|checkpoint]]` after each step turns a risky autonomous action into an auditable, resumable pipeline.

## Design Trade-offs
| Axis | Cascade Workflows | Ad-hoc agent run |
| --- | --- | --- |
| Repeatability | High (named, versioned) | Low |
| Setup cost | Upfront authoring | None |
| Auditability | Step-level checkpoints | Opaque |

- Rigidity vs. flexibility: over-specified steps fight the agent's judgment; under-specified ones drift — tune granularity.
- Maintenance burden: workflows rot as the codebase changes; gate them in `[[CI-CD Agent Workflows]]`.
- Windsurf-specific format; the *pattern* ports, the file does not — capture intent in `[[AGENTS.md]]` where cross-tool.

## References
- [Cursor rules](https://cursor.com/docs/rules)
- [ReAct paper](https://arxiv.org/abs/2210.03629)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
