---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "Coding & Agent Surfaces"
importance: "Good to Have"
tags:
  - ai-architecture
  - sandboxing
  - openai
---

# Codex Sandboxes

> [!abstract]
> Codex Sandboxes are the isolated execution environments in which `[[Codex]]` runs shell commands and mutates files — bounding the agent's blast radius by controlling filesystem write scope and network access. They are the concrete Codex implementation of `[[Code Execution Sandboxes]]` and the load-bearing safety layer that makes autonomous, self-executing agents deployable against real repositories. Without them, a `[[ReAct Loop|reason-act loop]]` with shell access is an unbounded liability.

## Architectural Core
A sandbox defines the *capability envelope* of the agent's `exec` tool along two axes: **filesystem** (read-only, workspace-write, or full write) and **network** (disabled, allowlisted, or open). Every command the model proposes runs *inside* this envelope — the harness cannot exceed it regardless of what the model reasons. This is the deterministic containment boundary beneath the probabilistic loop: the model decides *what* to run, the sandbox decides *what is even possible* to run. State is contained to the sandboxed working tree, so a bad edit or a runaway script is recoverable — the isolation is what makes `[[Checkpoint, Rollback & Resume]]` meaningful.

Sandboxes are one of three enforcement layers with `[[Codex Hooks]]` (deterministic logic) and `[[Approval Policies]]` (human gates); together they bound *where*, *what*, and *who*.

## Implementation & Orchestration
An architect chooses the tightest sandbox that still lets the task complete, per surface:

```text
read-only        → analysis / review tasks (no mutation)
workspace-write  → default coding loop (writes confined to repo tree)
danger-full      → only with explicit approval + audit
network: none    → default; allowlist only what a task provably needs
```

Pair sandbox policy with `[[Secrets Isolation]]` so credentials never enter the environment, `[[Tool Permission Boundaries]]` for MCP tools reached via `[[Codex MCP]]`, and `[[Prompt Injection Defense]]` because a network-enabled sandbox is the primary exfiltration path. The same policy travels across `[[Codex CLI]]`, `[[Codex IDE Extension]]`, and `[[Codex Cloud Tasks]]` — cloud runs get natural OS-level isolation, local runs rely on the harness's OS sandboxing primitives. This is `[[Sandboxed Execution]]` applied to agentic coding.

> [!important]
> The single highest-leverage safety decision in an agentic coding deployment is the *default* sandbox posture: `workspace-write` + `network: none`. That default neutralizes the two worst failure modes at once — writes escaping the repo and prompt-injected exfiltration over the network — while leaving the normal coding loop fully functional. Widen the envelope per-task, never globally.

## Design Trade-offs
| Axis | Tight sandbox | Loose sandbox |
| --- | --- | --- |
| Blast radius | Minimal | Whole machine / network |
| Task coverage | Some tasks blocked | Everything runs |
| Injection exposure | Low | High (esp. with network) |

- **Capability vs. containment**: too tight and legitimate tasks fail (can't install a dep); too loose and a single injection is catastrophic.
- **Escape risk**: local OS sandboxing is weaker than cloud VM isolation — prefer `[[Codex Cloud Tasks]]` for untrusted or high-blast-radius work.
- **Failure mode**: a task that "needs" network for a dependency becoming a standing exfiltration hole — allowlist specific hosts, don't open the gate.
- Operational burden: per-task policy tuning; encode sensible defaults in `[[AGENTS.md]]` and `[[Codex Plugins]]`.

## References
- [OpenAI AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
