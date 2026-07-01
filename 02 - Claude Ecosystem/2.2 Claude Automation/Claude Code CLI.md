---
author: Faizan Khan
ecosystem: "Claude Ecosystem"
category: "Claude Automation"
importance: "Good to Have"
tags:
  - ai-architecture
  - claude-code
  - automation
---

# Claude Code CLI

> [!abstract]
> The Claude Code CLI (`claude`) is the terminal entrypoint to the `[[Claude Code]]` agent — a REPL-style
> interactive session plus a rich flag surface for scripting. It is the reference implementation of a
> `[[Headless CLI Agents|headless CLI agent]]`: the same binary drives an interactive TUI or a
> pipe-driven, non-interactive worker, which makes it the natural building block for automation.

## Architectural Core
Invoked bare (`claude`), the binary opens a persistent interactive loop: it reads stdin, assembles the
`[[CLAUDE.md]]` context tree via `[[Additive Directory-Walk Context Loading]]`, negotiates configured
`[[Claude MCP Servers]]`, and runs the agent loop with a live TUI. Invoked with `-p/--print`, it flips
to one-shot mode — read a prompt, execute the loop to completion, emit the result to stdout, exit — the
foundation of `[[Claude Code Headless Usage]]`.

The CLI is the surface that materializes the config hierarchy: `--model`, `--permission-mode`,
`--allowedTools`, `--mcp-config`, `--append-system-prompt`, and session flags (`--continue`,
`--resume`) each map to a distinct axis of the underlying engine. Everything the interactive UI exposes
as a `[[Claude Slash Commands|slash command]]` has a scriptable equivalent.

## Implementation & Orchestration
Architects use the CLI as a composable Unix citizen — it reads stdin, writes stdout, and honors exit
codes, so it drops into pipelines and `Makefile` targets:

```bash
# Non-interactive, JSON output, scoped tools, resumed session
claude -p "run the migration and summarize schema drift" \
  --output-format stream-json \
  --allowedTools "Bash,Read,Edit" \
  --permission-mode acceptEdits \
  --resume "$SESSION_ID"
```

`--output-format json|stream-json` yields machine-parseable envelopes (result, cost, session id) for
downstream orchestration; pair with `[[CI-CD Agent Workflows]]` and `[[Scheduled Automations]]`. Session
flags hook into `[[Claude Session Management]]`, and `--mcp-config` swaps the whole tool fabric per
invocation.

> [!tip]
> Treat `--output-format stream-json` as the integration contract: parse the terminal `result` event for
> cost, duration, and `session_id`. Persisting that id lets a scheduler thread multi-step work across
> runs via `--resume`, turning a stateless CLI call into a durable, resumable agent.

## Design Trade-offs
- **Interactive vs. print**: the TUI aids exploration; `-p` is required for anything CI-scriptable and log-parseable.
- **Flag sprawl**: config can live in flags, `settings.json`, or env — pick one source of truth per environment to avoid drift.
- **Output parsing**: text output is human-friendly but brittle to scrape; always use `--output-format json` for machines.
- **Session growth**: long resumed sessions accumulate context and cost; budget with `[[Claude Context Compaction]]`.

## References
- [Claude Code CLI reference](https://code.claude.com/docs/en/cli-reference)
- [Claude Code headless usage](https://code.claude.com/docs/en/headless)
- [Claude Code settings](https://code.claude.com/docs/en/settings)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
