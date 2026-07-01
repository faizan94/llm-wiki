---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Automation & Execution"
importance: "Less Important"
tags:
  - ai-architecture
  - ci-cd
  - automation
---

# CI-CD Agent Workflows

> [!abstract]
> CI/CD agent workflows embed a `[[Headless CLI Agents|headless agent]]` as a stage in a pipeline —
> triggered by a push, PR, issue label, or nightly cron — to review diffs, fix failing builds, bump
> dependencies, or draft PRs, all gated by the same deterministic checks that guard human commits. It
> makes the agent a first-class CI participant, not a side-channel.

## Architectural Core
The workflow wraps an agent run in the pipeline's event → job → gate model. A CI event dispatches an
agent into an ephemeral runner (a `[[Code Execution Sandboxes|sandbox]]` with the repo checked out); the
agent produces a change; and — critically — that change is validated by the *same* non-negotiable gates
as any commit: `[[Lint & Typecheck Gates]]`, `[[Unit-Test Verification Loops]]`, `[[Golden Tests]]`.
The agent's stochastic output is thereby quarantined behind deterministic verification, and its result
lands as a PR/artifact rather than a direct push to main. Least-privilege is enforced by short-lived,
job-scoped tokens (OIDC) instead of long-lived secrets.

## Implementation & Orchestration
Define the agent as a job that runs headless and emits a PR; keep the gates *after* it, not inside it:

```yaml
jobs:
  agent-fix:
    if: contains(github.event.label.name, 'agent-fix')
    steps:
      - uses: actions/checkout@v4
      - run: cat "$ISSUE_BODY" | claude -p --output-format json
             --allowedTools "Edit,Bash(pytest*)" > result.json
      - run: pytest -q                    # deterministic gate — agent cannot skip it
      - uses: peter-evans/create-pull-request@v6
```

Trigger nightly variants via `[[Scheduled Automations]]`, block unsafe commands with `[[Hooks]]`, scope
capability through `[[Tool Permission Boundaries]]`, and inject creds per `[[Secrets Isolation]]`. Route
low-confidence changes to `[[Human-in-the-Loop Escalation]]` and capture the full run in `[[Agent Tracing]]`.

> [!important]
> The design rule that makes agentic CI safe: **the agent proposes, the pipeline disposes.** Never let an
> agent both author *and* approve its own change. Keep verification gates outside the agent's control and
> require a human (or a separate `[[Reviewer & Implementer Split|reviewer]]`) on the merge, so a bad diff
> fails the build instead of shipping.

## Design Trade-offs
- **Autonomy vs. supply-chain risk**: an agent with merge rights is a poisoning vector; keep it to PRs.
- **Flakiness amplification**: non-deterministic agents over flaky tests produce noisy pipelines; stabilize
  tests first.
- **Cost & duration**: agent stages add minutes and tokens per pipeline; gate them behind labels/paths.
- **Token/secret exposure**: prefer OIDC job tokens over stored secrets in agent-run steps.

Concrete surfaces: `[[Git-Integrated Coding Agents]]`, `[[Codex Cloud Tasks]]`, `[[Self-Hosted Agent Runners]]`.

## References
- [GitHub Actions documentation](https://docs.github.com/en/actions)
- [Claude Code headless usage](https://code.claude.com/docs/en/headless)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
