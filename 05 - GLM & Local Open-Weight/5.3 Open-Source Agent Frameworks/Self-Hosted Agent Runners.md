---
author: Faizan Khan
ecosystem: "GLM & Local Open-Weight"
category: "Open-Source Agent Frameworks"
importance: "Good to Have"
tags:
  - ai-architecture
  - infrastructure
  - local-inference
---

# Self-Hosted Agent Runners

> [!abstract]
> A self-hosted agent runner is the control plane you operate yourself to accept agent tasks, provision
> isolated workspaces, drive the reasoning loop against a local model, and return reviewed artifacts —
> the on-prem equivalent of a managed agent cloud. It stitches together `[[Local Sandboxed Workspaces]]`,
> `[[Docker & Kubernetes Agent Execution|container orchestration]]`, and `[[vLLM]]` inference into one
> queue-driven service under your governance.

## Architectural Core
The runner is fundamentally a scheduler with four responsibilities: **intake** (a task queue fed by
webhooks, `[[CI-CD Agent Workflows|CI/CD]]`, or `[[Scheduled Automations|schedules]]`), **provisioning**
(spin up an isolated workspace per task, usually a `[[Git Worktrees for Parallel Agents|git worktree]]` in
a container), **execution** (run the `[[ReAct Loop]]` or `[[Plan-and-Execute]]` loop of a
`[[SWE-Agent-Style Agents|SWE-agent-style]]` scaffold or `[[OpenHands]]` against a local endpoint), and
**egress** (collect the diff, tests, and trace, then route through review). Because the runner owns the
whole lifecycle, it is also the natural enforcement point for `[[Approval Policies]]`,
`[[Tool Permission Boundaries|permission boundaries]]`, and `[[Secrets Isolation|secret injection]]` —
nothing reaches an agent except through the runner. Inference is decoupled: the runner calls an
`[[OpenAI-Compatible APIs|OpenAI-compatible]]` server (`[[vLLM]]` or `[[Ollama]]`) so the reasoning model
scales independently of the orchestration tier.

## Implementation & Orchestration
Model the runner as a stateless dispatcher over a durable queue; each task materializes as a
`[[Docker & Kubernetes Agent Execution|Kubernetes Job]]`. Persist checkpoints and traces out-of-band for
`[[Checkpoint, Rollback & Resume|resume]]` and audit.

```yaml
runner:
  queue: redis://tasks
  inference: { base_url: "http://vllm/v1", model: "glm-coder-local" }
  per_task:
    isolation: worktree+container       # Local Sandboxed Workspaces
    max_wallclock: 1800s
    on_complete: open_pr                # hand off to CI/CD
  policy:
    approvals: [ network_egress, prod_write ]
    secrets: vault://ci/agent           # injected, never baked into the image
```

Pair the runner with `[[Agent Tracing]]` and `[[Tool-Call Audit Logs]]` so every autonomous run is
replayable — the minimum bar for putting these into a real engineering pipeline.

> [!important]
> The runner is the single choke point where governance actually holds: centralizing intake, isolation,
> approvals, and `[[Secrets Isolation|secret handling]]` here means an open-weight agent fleet inherits
> your existing `[[Deterministic Guardrails|guardrails]]` and `[[Human-in-the-Loop Escalation|escalation]]`
> policy instead of each framework reinventing them.

## Design Trade-offs
| Axis | Self-Hosted Runner | Managed Agent Cloud |
| --- | --- | --- |
| Data & model residency | Fully on-prem | Vendor-side |
| Governance surface | You own it (choke point) | Vendor-defined |
| Ops burden | High (queue, GPUs, upgrades) | Low |
| Cost model | Fixed infra | Per-task / per-token |

- Highest operational burden of the frameworks here — justified only past a few concurrent
  `[[Long-Running Agent Environments|long-running]]` agents.
- The runner becomes a single point of failure; needs its own HA and `[[Monitors & Recurring Checks|monitoring]]`.
- Underpins local coding agents like `[[Aider]]` and `[[OpenHands]]` when run as a shared team service.

## References
- [OpenHands docs](https://docs.openhands.dev/overview/introduction)
- [vLLM docs](https://docs.vllm.ai/)
- [Ollama docs](https://docs.ollama.com/api/introduction)
- [Aider docs](https://aider.chat/docs/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
