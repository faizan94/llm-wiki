---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Reliability, Validation & Safety"
importance: "Very Important"
tags:
  - ai-architecture
  - security
  - agent-patterns
---

# Sandboxed Execution

> [!abstract]
> Sandboxed Execution runs agent-generated code and commands inside a strongly-isolated environment — container, microVM, or WASM — with constrained filesystem, network, and syscall access, so a malicious or buggy action is contained rather than loose on the host. This is the *isolation/security* framing of running untrusted code; `[[Code Execution Sandboxes]]` covers the same boundary from the runtime/capability angle.

## Architectural Core
The premise is that LLM-authored code is untrusted by default — it may be wrong, or it may be steered by `[[Prompt Injection Defense|prompt injection]]` into hostile behavior. Sandboxing enforces isolation at the kernel/hypervisor boundary rather than trusting the code to behave: a container namespaces the process and limits capabilities; a microVM (Firecracker, gVisor) adds a hardware/virtualized syscall barrier for stronger tenant isolation; WASM sandboxes offer capability-based, deny-by-default access at fine grain. The controlled axes are filesystem (read-only or scratch-only mounts), network (default-deny egress), compute (CPU/memory/time limits to bound runaway loops), and syscalls.

Ephemerality is central: each run gets a fresh, disposable environment torn down afterward, so contamination and persistence attacks don't survive across invocations. The sandbox is the enforcement layer beneath `[[Unit-Test Verification Loops]]` and `[[Browser Automation]]` — the place where "run the agent's code" is safe to automate.

## Implementation & Orchestration
Provision disposable, network-restricted environments and pass code in, artifacts out, secrets by reference only. Hosted sandboxes (Codex/OpenHands runners, E2B, Modal) or self-managed containers/microVMs all fit.

```yaml
sandbox:
  runtime: microvm            # or container / wasm
  filesystem: { mount: scratch, mode: rw-ephemeral }
  network:    { egress: deny, allow: ["pkg-mirror"] }
  limits:     { cpu: 2, mem: 2Gi, timeout: 60s }
  secrets:    ref-only        # via Secrets Isolation, never inlined
  lifecycle:  destroy-on-exit
```

Gate what enters the sandbox with `[[Tool Permission Boundaries]]`, inject credentials via `[[Secrets Isolation]]`, and record executions to `[[Tool-Call Audit Logs]]`.

> [!important]
> For any agent that executes code, the sandbox is the containment of last resort — the layer that assumes verification, permissions, and injection defenses *all fail* and still keeps the blast radius to a disposable box. Default-deny egress specifically neutralizes the dominant exfiltration path, making it the highest-value single setting for autonomous code-running agents.

## Design Trade-offs
| Axis | Container | microVM | WASM |
| --- | --- | --- | --- |
| Isolation strength | Moderate | Strong | Strong (capability) |
| Startup latency | ~100ms–1s | ~100–300ms | ~ms |
| Language/tool coverage | Broad | Broad | Limited |
| Escape surface | Shared kernel | Virtualized | Host runtime |

- **Isolation vs. latency/cost**: microVMs are safer but heavier per-invocation; containers are cheaper but share the kernel.
- **Utility vs. lockdown**: default-deny egress breaks legit package installs and API tool calls — allowlist specific hosts rather than opening the network.
- **State loss**: ephemerality defeats persistence attacks but complicates multi-step workflows needing continuity — use `[[Checkpoint, Rollback & Resume]]`.
- **Resource limits as a DoS guard**: without CPU/time caps an agent loop can pin the host — always bound compute.

## References
- [gVisor](https://gvisor.dev/docs/)
- [Firecracker microVMs](https://firecracker-microvm.github.io/)
- [Codex Sandboxes / OpenHands](https://docs.openhands.dev/overview/introduction)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
