---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "Coding & Agent Surfaces"
importance: "Less Important"
tags:
  - ai-architecture
  - automation
  - openai
---

# Codex Hooks

> [!abstract]
> Codex Hooks are deterministic scripts that `[[Codex]]` invokes at fixed points in its lifecycle — before a tool call, after a file edit, on session start or stop — to enforce policy the model cannot be trusted to enforce itself. They are the harness's escape hatch from probabilistic behavior into guaranteed behavior: the concrete Codex implementation of the generic `[[Hooks]]` pattern, mirroring `[[Claude Hooks]]`.

## Architectural Core
A hook is a callback bound to a lifecycle event in the reason-act loop. Where the model's tool calls are *advisory and stochastic*, hooks are *mandatory and deterministic* — the harness runs them unconditionally and can veto or mutate the pending action based on their exit code. This inverts control at critical boundaries: a `pre-tool` hook can block a shell command matching a dangerous pattern; a `post-edit` hook can auto-run a formatter or `[[Lint & Typecheck Gates|typecheck]]`; a `stop` hook can refuse to end a session while tests fail. Hooks are thus the deterministic spine threaded through an otherwise non-deterministic loop — the mechanism that turns "the model should" into "the harness will."

They sit alongside `[[Codex Sandboxes]]` and `[[Approval Policies]]` as the three enforcement layers: sandbox bounds *where* actions land, approval bounds *who* authorizes them, hooks bound *what logic* runs around them.

## Implementation & Orchestration
An architect uses hooks to encode non-negotiable engineering discipline as code, checked into the repo beside `[[AGENTS.md]]`:

```jsonc
// codex hooks config
{
  "hooks": {
    "preToolUse": "scripts/guard-forbidden-paths.sh",   // veto writes to infra/prod
    "postEdit":   "scripts/fmt-and-typecheck.sh",        // deterministic cleanup
    "stop":       "scripts/require-green-tests.sh"       // no exit on red
  }
}
```

Because `[[AGENTS.md]]` is advisory prose the model can ignore under context pressure, hooks are where you make its rules *binding*. Wire post-edit hooks into `[[Test-Driven AI Loops]]`, use pre-tool hooks for `[[Deterministic Guardrails]]` and `[[Tool Permission Boundaries]]`, and emit structured events for `[[Tool-Call Audit Logs]]`. Hooks apply uniformly across `[[Codex CLI]]`, `[[Codex IDE Extension]]`, and `[[Codex Cloud Tasks]]`, so policy travels with the repo, not the surface.

> [!important]
> Hooks are the difference between an agent that *usually* follows conventions and one that *cannot* violate them. For production data pipelines, load-bearing constraints — no writes to prod, no commit with failing tests, no secret in a diff — belong in a hook, never in an instruction file. The model is the planner; the hook is the guardrail it cannot argue past.

## Design Trade-offs
- **Guarantee vs. friction**: every hook adds latency and can false-positive block valid actions — keep them fast and precise.
- **Placement matters**: a `stop`-hook that endlessly demands green tests can trap a loop; pair with turn limits and `[[Checkpoint, Rollback & Resume]]`.
- **Maintenance surface**: hooks are code that rots like any script — gate them in `[[CI-CD Agent Workflows]]`.
- **Failure mode**: a hook that shells out unsafely becomes its own vulnerability — treat hook scripts with the same rigor as `[[Secrets Isolation]]` demands.

## References
- [Anthropic Claude Code hooks](https://code.claude.com/docs/en/hooks)
- [OpenAI AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
