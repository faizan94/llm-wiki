---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Automation & Execution"
importance: "Good to Have"
tags:
  - ai-architecture
  - automation
  - agent-patterns
---

# Hooks

> [!abstract]
> Hooks are deterministic, user-defined callbacks that fire at fixed points in an agent's lifecycle —
> before/after a tool call, on session start, on stop — letting you inject validation, formatting,
> logging, or a hard block *without* relying on the model to remember to do it. They convert
> "please always run the linter" from a probabilistic prompt instruction into a guaranteed hook.

## Architectural Core
A hook is a rule of the shape **event → matcher → command → decision**. The runtime pauses at a
lifecycle event (`PreToolUse`, `PostToolUse`, `SessionStart`, `Stop`, …), evaluates a matcher against
the event payload, and executes an external command. The command's exit code / structured output feeds
back a **decision**: allow, deny/block, or modify. Crucially this is *deterministic control flow around
a stochastic core* — the model proposes, the hook disposes. That makes hooks the enforcement layer for
policy that must hold 100% of the time, which model instructions never can. They are how
`[[Deterministic Guardrails]]` and `[[Approval Policies]]` get physically wired into the loop.

## Implementation & Orchestration
Register hooks in config, keyed by event and matcher; the command receives the event as JSON on stdin:

```json
{
  "hooks": {
    "PreToolUse": [
      { "matcher": "Bash",
        "command": "./guard.sh",     // exit 2 → block the command
        "description": "deny rm -rf / and unpinned curl|sh" }
    ],
    "PostToolUse": [
      { "matcher": "Edit|Write", "command": "prettier --write $FILE" }
    ]
  }
}
```

Use `PreToolUse` hooks to enforce `[[Tool Permission Boundaries]]` and `[[Secrets Isolation]]`;
`PostToolUse` to run `[[Lint & Typecheck Gates]]` and auto-format; `Stop`/`SessionStart` to snapshot to
`[[Git-as-Memory]]` or emit `[[Tool-Call Audit Logs]]`. This generic mechanism is realized concretely as
`[[Claude Hooks]]` and `[[Codex Hooks]]`.

> [!important]
> For agentic systems at scale, hooks are the difference between "the agent usually behaves" and "the
> agent *cannot* misbehave." Anything safety-critical — blocking destructive commands, forcing tests to
> pass before a commit, redacting secrets from logs — belongs in a hook, not a prompt, because a hook is
> the only layer the model cannot argue its way past.

## Design Trade-offs
- **Determinism vs. flexibility**: hooks are rigid by design; over-blocking frustrates legitimate work.
- **Latency**: every matched event pays the hook command's runtime; keep hooks fast.
- **Debuggability**: a silent hook that blocks a tool looks like model failure — log hook decisions.
- **Portability**: hook config is host-specific (`[[Claude Hooks]]` ≠ `[[Codex Hooks]]`); abstract shared
  logic into shared scripts.

## References
- [Anthropic Claude Code hooks](https://code.claude.com/docs/en/hooks)
- [git hooks documentation](https://git-scm.com/docs/githooks)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
