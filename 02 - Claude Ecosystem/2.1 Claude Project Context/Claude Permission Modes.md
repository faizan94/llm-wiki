---
author: Faizan Khan
ecosystem: "Claude Ecosystem"
category: "Claude Project Context"
importance: "Good to Have"
tags:
  - ai-architecture
  - claude-code
  - security
---

# Claude Permission Modes

> [!abstract]
> Claude Permission Modes are `[[Claude Code]]`'s coarse-grained execution policies — `default` (prompt on sensitive actions), `acceptEdits` (auto-approve file edits), `plan` (read-only, no mutations), and `bypassPermissions` (unattended, no prompts) — that set how much autonomy the agent has before it touches the filesystem, runs commands, or calls tools. They are the enforcing counterpart to advisory `[[CLAUDE.md]]` prose.

## Architectural Core
Where memory files *advise* behavior, permission modes *gate* it: they sit in the tool-execution path and decide, per action class, whether to run, prompt, or block. This is the Claude-specific implementation of `[[Approval Policies]]` and the interactive surface over `[[Tool Permission Boundaries]]`. `plan` mode is architecturally notable — it forces a read-only reconnaissance phase, letting the agent produce a `[[Plan-and-Execute|plan]]` with zero side effects before any mutation is authorized.

Modes compose with finer-grained allow/deny rules (glob-scoped bash and edit permissions in `settings.json`), so the mode sets the default posture and the rules carve exceptions — a two-tier `[[Deterministic Guardrails|guardrail]]`.

## Implementation & Orchestration
Set the posture per context — interactive dev vs. autonomous CI — and pin allow/deny lists in a `[[Project .claude CLAUDE.md|.claude]]` `settings.json`:

```json
{
  "permissions": {
    "defaultMode": "acceptEdits",
    "allow": ["Bash(pnpm test:*)", "Edit(src/**)"],
    "deny":  ["Bash(rm -rf:*)", "Read(.env)", "Edit(infra/**)"]
  }
}
```

For `[[Headless CLI Agents|headless]]` and `[[CI-CD Agent Workflows]]` runs, `bypassPermissions` removes prompts — only safe when paired with `[[Sandboxed Execution]]`, `[[Secrets Isolation]]`, and `[[Claude Hooks]]` that hard-block dangerous calls. Deterministic pre-tool hooks are the right place to enforce what a mode alone cannot express.

> [!warning]
> `bypassPermissions` is the standard configuration for autonomous agents *and* the single largest blast-radius risk in the ecosystem — an unattended agent with no prompts can `rm`, push, or exfiltrate if a prompt-injection payload slips through. Never run it outside a sandbox with a hard `deny` list and `[[Prompt Injection Defense]]` in front.

## Design Trade-offs
| Mode | Autonomy | Risk | Use |
| --- | --- | --- | --- |
| `plan` | None (read-only) | Minimal | Recon / review |
| `default` | Prompted | Low | Interactive dev |
| `acceptEdits` | Edits auto | Medium | Trusted flow |
| `bypassPermissions` | Full | High | Sandboxed CI only |

- **Throughput vs. safety**: fewer prompts mean faster loops but a wider unattended blast radius.
- **Prompt fatigue**: over-prompting trains users to reflexively approve — tune allow-lists so prompts stay meaningful.
- **Advisory gap**: modes gate *actions*, not *intent*; combine with `[[Human-in-the-Loop Escalation]]` for judgment calls and `[[Tool-Call Audit Logs]]` for forensics.

## References
- [Anthropic Claude Code hooks](https://code.claude.com/docs/en/hooks)
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
