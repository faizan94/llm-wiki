---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Cursor"
importance: "Good to Have"
tags:
  - ai-architecture
  - cursor
  - agent-patterns
---

# Cursor Composer & Agent Workflows

> [!abstract]
> Composer is Cursor's multi-file agent surface: the operator states an objective and the agent plans, edits across files, runs commands, and iterates against feedback. It is Cursor's concrete [[Agent Mode]] realization — a bounded [[ReAct Loop]] wired to the editor, the terminal, [[Cursor Codebase Indexing|codebase index]], and [[Cursor MCP Integrations|MCP tools]].

## Architectural Core
Composer runs an agentic loop where the model alternates reasoning and action: it reads relevant context (retrieved via [[Cursor Codebase Indexing]]), proposes multi-file diffs, invokes tools (shell, search, MCP), observes results, and repeats until the goal is met or a checkpoint is hit. State lives in the editor's working tree and the conversation transcript; the agent's control flow is a plan-then-act cycle closer to [[Plan-and-Execute]] than a single completion. Every turn is shaped by the resolved [[Cursor Rules]] set — [[Always-Attached Rules]] plus any [[Auto-Attached Rules]] triggered by the files it touches.

Because the loop touches the real filesystem and shell, its trust surface matters: tool calls should run under [[Tool Permission Boundaries]] and, ideally, a [[Sandboxed Execution|sandbox]]. Human review of proposed diffs before apply is the built-in [[Human-in-the-Loop Escalation|escalation]] point that keeps an autonomous edit loop safe.

## Implementation & Orchestration
Wire Composer for reliable loops by making context precise and tools scoped:

```
Objective: extract PaymentService from the monolith handler.
Context:   #src/api/checkout.ts  (index-retrieved neighbors auto-added)
Rules:     auto-attached src/api/** conventions apply
Tools:     shell (tests), MCP: linear (ticket), db-schema (read-only)
```

Drive the agent with a spec and a verification signal — let it run tests each iteration so failures feed the next reasoning step, a practical [[Test-Driven AI Loops|test-driven]] cycle. Keep [[Cursor Rules]] short so the agent spends its [[Context Window Budgeting|context budget]] on the codebase, not boilerplate, and expose external systems through [[Cursor MCP Integrations]] rather than ad-hoc shell.

> [!important]
> The scaling lever is the *feedback signal*, not the model. A Composer loop wired to fast tests and typed [[Lint & Typecheck Gates|typecheck gates]] self-corrects; one without a signal drifts and requires constant human steering. Design the verification loop before scaling autonomy.

## Design Trade-offs
| Axis | Autonomous loop | Tight human-in-loop |
| --- | --- | --- |
| Throughput | High | Lower |
| Error blast radius | Larger | Contained |
| Review burden | Batched at end | Per step |

- **Multi-file diffs** amplify a single bad plan into wide breakage — checkpoint and review before apply.
- **Cost/latency**: each iteration re-injects context and re-invokes tools; long loops accrue token cost fast.
- **Non-determinism**: plan quality varies run to run; pair with [[Evals]] on critical workflows.

## References
- [Cursor Rules](https://cursor.com/docs/rules)
- [ReAct paper](https://arxiv.org/abs/2210.03629)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
