---
author: Faizan Khan
ecosystem: "GLM & Local Open-Weight"
category: "Open-Source Agent Frameworks"
importance: "Good to Have"
tags:
  - ai-architecture
  - sandboxing
  - local-inference
---

# Local Sandboxed Workspaces

> [!abstract]
> A local sandboxed workspace is an isolated, disposable filesystem-and-process environment where an
> open-weight agent reads, edits, and executes code without touching the host. It is the on-premise
> analogue of a hosted `[[Code Execution Sandboxes|code sandbox]]`: same isolation guarantees, but the
> container and the model both run inside your own perimeter, keeping proprietary source and secrets off
> third-party infrastructure.

## Architectural Core
The workspace binds three isolated resources: a scoped filesystem (a copied or bind-mounted repo slice), a
process namespace, and a network policy — typically default-deny egress. The agent's tool layer (shell,
file I/O, test runner) is proxied into this boundary so that every `[[Tool Calling & Function Calling|tool call]]`
mutates only the sandbox, never the host. This is the concrete substrate under `[[Sandboxed Execution]]`
as a safety property: it converts "the model could run anything" into "the model can only run things
inside a revertible, network-limited jail." State is deliberately ephemeral — the whole tree is
snapshotted at entry so a bad run is discarded via `[[Checkpoint, Rollback & Resume|rollback]]` rather
than manually cleaned. For parallel agents, each gets its own workspace, usually cut as a
`[[Git Worktrees for Parallel Agents|git worktree]]` over a shared object store to avoid re-cloning.

## Implementation & Orchestration
Back the workspace with a container runtime and pin resource limits; drive it from a
`[[SWE-Agent-Style Agents|SWE-agent-style]]` scaffold or `[[OpenHands]]`, with the model served locally by
`[[vLLM]]`.

```yaml
workspace:
  image: python:3.12-slim
  mounts: [ "./repo:/work:rw" ]
  network: none                 # default-deny egress; whitelist pip mirror if needed
  limits: { cpus: 4, memory: 8Gi, pids: 512 }
  ephemeral: true               # discard on exit unless a patch is exported
```

Export only the reviewed diff back to the host — never the whole mutated tree — so the sandbox stays a
one-way valve. Escalate boundary crossings (new egress, host writes) through
`[[Approval Policies|approval gates]]`.

> [!tip]
> Keeping both the workspace and the open-weight model on-prem is what lets regulated data teams run
> autonomous agents at all: source, `[[Secrets Isolation|secrets]]`, and inference never leave the
> boundary, so the `[[Tool Permission Boundaries|permission boundary]]` is enforced by the OS, not by a
> vendor's promise.

## Design Trade-offs
| Axis | Local Sandbox | Hosted `[[Code Execution Sandboxes|Sandbox]]` |
| --- | --- | --- |
| Data residency | On-prem (full control) | Vendor-side |
| Ops burden | High (you run it) | Low (managed) |
| Cold-start latency | Container spin-up | Often pre-warmed |
| Isolation strength | As strong as your config | Vendor-hardened |

- Weak container config (privileged mode, host networking) silently voids the isolation guarantee.
- Ephemeral trees demand disciplined artifact export or work is lost; log via `[[Tool-Call Audit Logs]]`.
- Scales best under `[[Docker & Kubernetes Agent Execution|orchestrated container execution]]` and `[[Self-Hosted Agent Runners]]`.

## References
- [OpenHands docs](https://docs.openhands.dev/overview/introduction)
- [vLLM docs](https://docs.vllm.ai/)
- [Aider docs](https://aider.chat/docs/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
