---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "Coding & Agent Surfaces"
importance: "Less Important"
tags:
  - ai-architecture
  - openai
  - agent-patterns
---

# Codex Cloud Tasks

> [!abstract]
> Codex Cloud Tasks are detached, remotely-executed `[[Codex]]` runs — each a full reason-act loop provisioned in an isolated cloud sandbox with the repository cloned, `[[AGENTS.md]]` loaded, and a task spec to complete. They are the platform's answer to long-horizon and parallel work: fire-and-review agent runs that don't tie up the developer's machine. This is the `[[Long-Running Agent Environments|long-running agent environment]]` layer of the Codex stack.

## Architectural Core
A Cloud Task is an ephemeral, self-contained execution environment. On dispatch, the runner provisions a fresh `[[Codex Sandboxes|sandbox]]`, clones the target repo at a specified ref, injects the discovered `[[AGENTS.md]]` as context, and runs the reason-act loop to completion or timeout. The durable outputs are a **transcript** and a **staged diff / branch**, surfaced back through the `[[Codex App]]` for review. Because each task owns an isolated sandbox and repo checkout, tasks are embarrassingly parallel — there is no shared mutable state between concurrent runs, only a shared upstream to merge into.

This is the cloud analogue of spawning `[[Codex CLI]]` processes across `[[Git Worktrees for Parallel Agents|git worktrees]]`, but with elastic capacity instead of a fixed local machine.

## Implementation & Orchestration
An architect uses Cloud Tasks as the execution substrate for a fan-out pattern, dispatched from the `[[Codex App]]` or programmatically via the `[[Agents SDK]]`:

```text
spec → [ Task A: fix bug ] ─┐
       [ Task B: alt fix  ] ─┼→ review queue → pick best → PR
       [ Task C: add tests] ─┘
   (each: isolated sandbox, own branch, shared AGENTS.md)
```

Each task inherits the same `[[Approval Policies]]`, `[[Codex MCP]]` tools (`[[Model Context Protocol]]` servers), and `[[Codex Hooks]]` as local surfaces. Wire completion into `[[CI-CD Agent Workflows]]` so a finished task opens a PR that runs `[[Lint & Typecheck Gates]]` and `[[Evals]]`. For recurring dispatch, trigger tasks from `[[Codex Automations]]` and `[[Scheduled Automations]]`.

> [!important]
> Cloud Tasks turn agentic engineering from a serial into a *portfolio* activity: dispatch several attempts at the same problem in parallel and keep the one that passes tests. Under `[[Cost, Latency & Quality Tradeoffs]]`, spending 3× tokens across parallel tasks to raise first-pass success is often cheaper than a human debugging one failed serial run.

## Design Trade-offs
| Axis | Codex Cloud Tasks | Local Codex CLI |
| --- | --- | --- |
| Parallelism | Elastic (cloud) | Bounded by local CPU |
| Startup latency | Higher (provision + clone) | Near-zero |
| Machine impact | None (detached) | Saturates local resources |

- Cost scales with parallelism and horizon — each task is an independent token spend; budget with `[[Cost, Latency & Quality Tradeoffs]]`.
- Isolation means no shared learning between concurrent tasks; coordinate via a `[[Multi-Agent Coordinator]]` if they must not collide.
- Failure mode: a task that silently stalls or loops until timeout — instrument with `[[Monitors & Recurring Checks]]` and `[[Agent Tracing]]`.

## References
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [OpenAI AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
