---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Automation & Execution"
importance: "Very Important"
tags:
  - ai-architecture
  - sandboxing
  - security
---

# Code Execution Sandboxes

> [!abstract]
> A code execution sandbox is an isolated, resource-bounded environment where an agent's
> model-generated code and shell commands actually run — filesystem, network, and CPU/memory scoped so
> that a hallucinated `rm -rf`, a prompt-injected exfiltration, or a runaway loop cannot escape into the
> host. It is the load-bearing safety and reproducibility layer beneath every autonomous coding agent.

## Architectural Core
The sandbox sits between the agent loop and the operating system, mediating three capability planes:
**filesystem** (writable scratch vs. read-only mounts), **network** (default-deny egress with an
allow-list), and **compute** (cgroup CPU/memory/PID limits plus wall-clock timeouts). Isolation
strength is a spectrum: OS-level primitives (namespaces, seccomp-bpf, containers) are fast to boot but
share a kernel; microVMs (Firecracker, gVisor) give a hardware/hypervisor boundary at ~125 ms boot; and
per-request ephemeral VMs give the strongest tenancy separation at higher cold-start cost.

State is deliberately **ephemeral**: each session or task gets a fresh rootfs so runs are reproducible
and side-effect-free. Anything meant to persist (artifacts, a repo, results) is explicitly checked out
via `[[Git-as-Memory]]` or mounted, not left in the sandbox. This is the execution substrate for the
`[[ReAct Loop]]` and for `[[Test-Driven AI Loops]]`, where the model writes code, the sandbox runs it,
and the observation (stdout/exit code) feeds the next step.

## Implementation & Orchestration
An architect provisions sandboxes as a pool of warm workers to amortize cold-start, then routes each
agent turn to one. The tool interface is typically exposed over `[[Model Context Protocol|MCP]]` so any
host can request execution:

```python
result = sandbox.exec(
    cmd=["pytest", "-q"],
    timeout_s=120,
    network="deny",              # egress off by default
    mounts={"/repo": "ro"},      # source read-only; /workspace writable
)
# feed result.stdout + result.exit_code back into the agent observation
```

Wire the sandbox into agent loops so that every command is `[[Sandboxed Execution|sandboxed]]` and every
call is captured in `[[Tool-Call Audit Logs]]`. Pair egress control with `[[Secrets Isolation]]` (inject
short-lived creds, never long-lived keys) and gate destructive commands behind `[[Approval Policies]]`.
Concrete realizations include `[[Codex Sandboxes]]`, `[[Local Sandboxed Workspaces]]`, and
`[[Docker & Kubernetes Agent Execution]]`.

> [!important]
> For scaling agentic systems, the sandbox is what makes autonomy *affordable*: because runs are
> ephemeral and isolated, you can fan out dozens of parallel agents (each on its own
> `[[Git Worktrees for Parallel Agents|worktree]]`) without them corrupting shared state, and you can
> `[[Checkpoint, Rollback & Resume|roll back]]` a bad run by discarding the container rather than
> untangling mutations on a live host.

## Design Trade-offs
| Isolation | Boot latency | Blast radius | Use case |
| --- | --- | --- | --- |
| Container (namespaces) | ~10–50 ms | Shared kernel | Trusted internal loops |
| microVM (Firecracker) | ~125 ms | Hypervisor | Multi-tenant code exec |
| Ephemeral full VM | seconds | Strong | Untrusted third-party code |

- **Latency vs. isolation**: stronger boundaries cost cold-start; warm pools trade memory for p50.
- **Statelessness tax**: ephemeral rootfs means re-installing deps per run unless you snapshot a base image.
- **Egress control is non-negotiable** — an agent with open network + a prompt-injection payload is a
  data-exfiltration primitive; see `[[Prompt Injection Defense]]`.
- **Observability**: without `[[Agent Tracing]]`, sandboxed failures are opaque post-mortems.

## References
- [gVisor — application kernel sandbox](https://gvisor.dev/docs/)
- [Firecracker microVMs](https://firecracker-microvm.github.io/)
- [OpenAI Code Interpreter](https://platform.openai.com/docs/assistants/tools/code-interpreter)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
