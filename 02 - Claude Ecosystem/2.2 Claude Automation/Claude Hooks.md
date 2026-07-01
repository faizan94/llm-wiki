---
author: Faizan Khan
ecosystem: "Claude Ecosystem"
category: "Claude Automation"
importance: "Good to Have"
tags:
  - ai-architecture
  - automation
  - claude-code
---

# Claude Hooks

> [!abstract]
> Claude Hooks are user-defined shell commands that `[[Claude Code]]` executes at fixed points in the
> agent lifecycle — before/after a tool call, on user prompt submit, on session start/stop. They are the
> Anthropic implementation of the generic `[[Hooks]]` pattern: deterministic, code-enforced guardrails
> that fire regardless of what the model "decides," moving policy out of the prompt and into the harness.

## Architectural Core
Hooks bind a shell command to a lifecycle event. `PreToolUse` runs *before* a tool executes and can
**block or modify** the call via exit code and JSON on stdout — the enforcement primitive for
`[[Deterministic Guardrails]]`. `PostToolUse` runs after (lint, format, log). `UserPromptSubmit` can
inject context or reject input; `Stop`/`SessionStart` bracket the session. Each hook receives structured
JSON on stdin (tool name, arguments, cwd) and communicates back through exit codes: non-zero from a
`PreToolUse` hook vetoes the action and returns the message to the model.

The distinction from prompt instructions is the whole value: a hook is *code the harness runs*, not a
request the model may ignore. This makes it the correct layer for `[[Tool Permission Boundaries]]`,
`[[Secrets Isolation]]`, and `[[Prompt Injection Defense]]` that must hold even when the model is
adversarially steered.

## Implementation & Orchestration
Hooks are declared in `settings.json` and matched by tool pattern:

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{ "type": "command",
        "command": "python .claude/guard_bash.py" }]
    }],
    "PostToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{ "type": "command", "command": "prettier --write \"$FILE\"" }]
    }]
  }
}
```

Here `guard_bash.py` inspects the proposed command and exits non-zero to block `rm -rf`, curl-to-shell,
or secret exfiltration. Post-edit formatting keeps every agent write conformant, feeding
`[[Lint & Typecheck Gates]]`. Hooks pair with `[[Claude Permission Modes]]` and stream into
`[[Tool-Call Audit Logs]]`.

> [!important]
> Hooks are what make an autonomous agent *operationally trustworthy*: in `[[Claude Code Headless Usage]]`
> or `[[CI-CD Agent Workflows]]` there is no human to catch a bad tool call, so the `PreToolUse` veto
> becomes your last, model-independent line of defense. Policy enforced here scales to every agent
> invocation for free.

## Design Trade-offs
- **Latency tax**: every hook is a subprocess on the hot path; slow hooks throttle the whole loop.
- **Silent failure**: a broken hook can block all tool calls or, worse, fail open — test hooks like production code.
- **Portability**: hooks are shell-specific and OS-dependent; a Bash hook won't run unchanged on Windows.
- **Maintenance**: policy logic in `settings.json` drifts from code; version and review hooks explicitly.

## References
- [Claude Code hooks](https://code.claude.com/docs/en/hooks)
- [Claude Code hooks reference](https://code.claude.com/docs/en/hooks-guide)
- [Claude Code settings](https://code.claude.com/docs/en/settings)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
