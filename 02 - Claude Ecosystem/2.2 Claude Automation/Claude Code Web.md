---
author: Faizan Khan
ecosystem: "Claude Ecosystem"
category: "Claude Automation"
importance: "Less Important"
tags:
  - ai-architecture
  - claude-code
  - automation
---

# Claude Code Web

> [!abstract]
> Claude Code Web runs the `[[Claude Code]]` agent in Anthropic-managed cloud sandboxes rather than on a
> local machine, letting you dispatch tasks against a cloned repository from a browser or mobile client.
> It is the managed instance of a `[[Long-Running Agent Environments|long-running agent environment]]`:
> each task gets an isolated container, executes autonomously, and returns a branch or pull request.

## Architectural Core
Each task provisions an ephemeral, network-isolated sandbox with the repo cloned in. The same agent loop
runs there — file tools, shell, `[[Model Context Protocol|MCP]]` — but the execution substrate is a
managed container rather than the developer's laptop, which shifts the trust and permission model. Work
is expressed as a Git delta: the agent operates on a branch and surfaces results as a diff or PR, making
`[[Git-as-Memory]]` the durable state boundary between the sandbox and the outside world.

Parallelism is native: dispatch N tasks and get N isolated sandboxes, the cloud analogue of
`[[Git Worktrees for Parallel Agents]]`. Because the environment is remote and unattended, the guardrail
surface leans on `[[Sandboxed Execution]]`, network egress limits, and `[[Tool Permission Boundaries]]`
rather than an interactive human at the keyboard.

## Implementation & Orchestration
Point Claude Code Web at a connected repository, describe the task, and it runs asynchronously — a fleet
of `[[Headless CLI Agents]]` with a hosted control plane. Because the underlying engine matches the
`[[Claude Code CLI]]`, the sandbox honors committed `[[CLAUDE.md]]`, `[[Claude Subagents]]`, and
`[[Claude Skills]]`, so behavior stays consistent with local runs.

```
task: "add retry+backoff to the ingestion worker, with tests"
→ cloud sandbox: clone → agent loop → run tests → commit branch → open PR
```

Fold the resulting PRs into `[[CI-CD Agent Workflows]]` where `[[Lint & Typecheck Gates]]` and
`[[Human-in-the-Loop Escalation]]` gate the merge.

> [!important]
> Moving execution off the developer's machine turns coding agents into a *dispatchable, horizontally
> scalable* resource: you queue tasks against a pool of sandboxes and reap PRs, decoupling agent
> throughput from any single workstation. The Git-delta boundary keeps every autonomous run auditable.

## Design Trade-offs
- **Isolation vs. access**: sandboxes are safe but can't reach private infra without explicit, audited egress.
- **Latency**: cold sandbox provisioning and clone add startup cost vs. an already-warm local session.
- **Cost/observability**: managed compute is metered; long autonomous runs need `[[Agent Tracing]]`.
- **Trust inversion**: no human in the loop mid-run — correctness rests entirely on tests and gates.

## References
- [Claude Code on the web](https://code.claude.com/docs/en/claude-code-web)
- [Claude Code overview](https://code.claude.com/docs/en/overview)
- [Claude Code headless usage](https://code.claude.com/docs/en/headless)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
