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

# Codex App

> [!abstract]
> The Codex App is the hosted, browser- and mobile-accessible front end to `[[Codex]]` — a control plane for launching, monitoring, and reviewing agent runs that execute remotely rather than on the developer's machine. It is the human-facing dashboard over `[[Codex Cloud Tasks]]`: where you dispatch work, watch parallel runs, and approve or reject the diffs they produce. It parallels `[[Claude Code Web]]` in role.

## Architectural Core
The App is a stateless UI over a stateful backend. It does not run the reason-act loop itself; it *orchestrates* loops that run in OpenAI's cloud runners. Its durable state is the **task queue and run history** — each dispatched task carries a repo binding, an `[[AGENTS.md]]`-derived instruction set, a sandbox policy, and a status. The App streams each run's transcript and staged diffs to the reviewer, inserting an asynchronous `[[Human-in-the-Loop Escalation]]` gate: work executes detached, but merge requires human sign-off through the App's review surface.

This decouples *dispatch* from *execution* from *review*, the three phases a `[[Long-Running Agent Environments|long-running agent environment]]` needs to keep humans in the loop without blocking on them.

## Implementation & Orchestration
An architect uses the App as the fan-out/fan-in console for an agent fleet. The workflow:

```text
1. Dispatch: point the App at repo + branch + task spec (backed by AGENTS.md)
2. Fan out: launch N parallel Codex Cloud Tasks, isolated per sandbox
3. Monitor: stream transcripts, diffs, and test results
4. Fan in: review staged diffs, approve → open PR, or reject → discard
```

Every run inherits the same `[[AGENTS.md]]`, `[[Approval Policies]]`, `[[Codex MCP]]` tools, and `[[Codex Sandboxes]]` policy as the local surfaces, so behavior is identical whether launched from the App, the `[[Codex CLI]]`, or the `[[Codex IDE Extension]]`. For programmatic dispatch (e.g. from an internal platform), bypass the UI and drive runs through the `[[Agents SDK]]` and `[[Responses API]]`.

> [!important]
> The App's real leverage is **asynchronous parallelism with a review checkpoint**. A `[[Multi-Agent Coordinator]]` can fan a spec into a dozen detached runs and the App collapses them into a single review queue — turning "wait for one agent" into "pick the best of many," the scaling pattern that makes agentic engineering economical at team scale.

## Design Trade-offs
- **Latency vs. throughput**: remote runs have higher per-task startup cost than `[[Codex CLI]]` but scale out far past local CPU limits.
- **Visibility vs. control**: the App abstracts the loop; deep debugging still needs `[[Agent Tracing]]` and raw transcripts.
- **Review bottleneck**: fan-out is only as fast as the human review queue — pair with automated `[[Evals]]` and `[[Golden Tests]]` to pre-filter.
- **Failure mode**: approving a diff that passes tests but violates unstated intent — encode intent in `[[AGENTS.md]]` and `[[Spec-Driven AI Development]]`.

## References
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [OpenAI AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
