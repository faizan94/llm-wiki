---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Automation & Execution"
importance: "Less Important"
tags:
  - ai-architecture
  - automation
  - agent-patterns
---

# Scheduled Automations

> [!abstract]
> Scheduled automations run an agent on a time trigger — cron, an interval, or a one-shot future time —
> so recurring work (digests, triage, dependency bumps, report generation) happens unattended without a
> human kicking it off. It converts an on-demand assistant into a background worker on a clock.

## Architectural Core
The pattern is a **trigger → dispatch → agent run → delivery** pipeline. A scheduler holds cron/interval
definitions and, on fire, dispatches a `[[Headless CLI Agents|headless agent]]` with a fixed task prompt
into a fresh `[[Long-Running Agent Environments|environment]]`. Because the run is unattended and
periodic, two properties dominate: **idempotency** (a run must be safe to repeat or retry without
double-acting) and **state carry-over** (what did last run leave for this one?). State is externalized —
a journal, a git branch, an issue — rather than held in memory between fires. This distinguishes a
scheduled *automation* (fire-and-forget, produces an artifact) from a `[[Monitors & Recurring Checks|monitor]]`
(fires only to *alert on a condition*).

## Implementation & Orchestration
Declare the schedule alongside the task and the delivery channel; the runner injects a fresh context each
fire:

```json
{
  "name": "nightly-dep-audit",
  "cron": "0 3 * * *",
  "prompt": "Audit lockfile for CVEs; open a PR with safe bumps.",
  "environment": "repo-devcontainer",
  "on_complete": "notify:slack#eng-bots"
}
```

Combine with `[[CI-CD Agent Workflows]]` for repo-scoped jobs, and drive alerting variants through
`[[Monitors & Recurring Checks]]`. Anchor cross-run continuity in `[[Git-as-Memory]]`, scope tools via
`[[Tool Permission Boundaries]]`, and log every run to `[[Tool-Call Audit Logs]]`. Escalate ambiguous
outcomes through `[[Human-in-the-Loop Escalation]]` rather than silently guessing.

> [!tip]
> The failure mode that kills scheduled agents is *silent drift*: the job keeps firing green while the
> underlying task quietly stops mattering (or worse, acts on stale assumptions). Make every run emit a
> visible artifact — a PR, a message, a dashboard row — so a dead automation is *loud*, not invisible.

## Design Trade-offs
- **Idempotency burden**: retries and overlapping fires can double-act; design tasks to be re-runnable.
- **Cost accrual**: a nightly agent that wedges burns tokens until timeout; enforce per-run budgets.
- **Staleness**: prompts baked at creation drift from reality; review scheduled tasks periodically.
- **Concurrency**: back-to-back long runs can overlap; add locking or skip-if-running semantics.

Concrete surfaces: `[[Codex Automations]]` and `[[Codex Cloud Tasks]]`.

## References
- [cron(5) — crontab format](https://man7.org/linux/man-pages/man5/crontab.5.html)
- [Claude Code headless usage](https://code.claude.com/docs/en/headless)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
