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

# Claude Code Headless Usage

> [!abstract]
> Headless usage runs `[[Claude Code]]` non-interactively via `claude -p`, turning the agent into a
> scriptable process that reads a prompt, executes the full loop, and emits a machine-parseable result.
> It is the concrete Anthropic realization of the generic `[[Headless CLI Agents]]` pattern and the
> primitive on which all Claude Code automation — CI, cron, batch — is built.

## Architectural Core
`-p/--print` collapses the interactive REPL into a single deterministic-shaped invocation: assemble
context (`[[CLAUDE.md]]` tree, MCP fabric, tool schemas) → run the `[[ReAct Loop]]` to termination →
serialize the outcome → exit with a status code. The critical enabler is structured output:
`--output-format json` returns a single envelope, and `stream-json` emits an event stream (assistant
turns, tool calls, and a terminal `result` carrying `session_id`, cost, and duration).

Because there is no human, control moves entirely into config: `--permission-mode`, `--allowedTools`,
and `[[Claude Hooks]]` become the guardrails that an interactive user would otherwise supply. State
persists through `[[Claude Session Management]]` (`--resume`), letting a headless call be one step in a
longer, durable workflow.

## Implementation & Orchestration
Headless Claude Code composes like any Unix filter — pipe in, parse out, chain on exit code:

```bash
result=$(claude -p "triage failing tests and propose a fix" \
  --output-format json \
  --allowedTools "Bash(pytest:*),Read,Edit" \
  --permission-mode acceptEdits)

echo "$result" | jq -r '.session_id' > .last_session   # thread next step
echo "$result" | jq -r '.total_cost_usd'               # budget/observability
```

This is the substrate for `[[CI-CD Agent Workflows]]`, `[[Scheduled Automations]]`, and
`[[Monitors & Recurring Checks]]`. Scope tools tightly, run inside `[[Sandboxed Execution]]`, and stream
events into `[[Agent Tracing]]` for post-hoc audit.

> [!important]
> Headless mode is the seam between a coding *assistant* and coding *infrastructure*. Once the agent is a
> stdin→stdout process with a stable JSON contract, it slots into schedulers, queues, and pipelines —
> and fleets of `[[Git Worktrees for Parallel Agents]]` — so throughput scales with compute, not with
> developer attention.

## Design Trade-offs
| Axis | Headless (`-p`) | Interactive TUI |
| --- | --- | --- |
| Automatable | Yes (JSON contract) | No |
| Human correction | None mid-run | Continuous |
| Failure handling | Exit codes + gates | Live intervention |
| Reproducibility | Higher (pinned flags) | Lower |

- **No safety net**: a wrong turn runs to completion — depend on tests, `[[Lint & Typecheck Gates]]`, and permission scoping.
- **Cost blindness**: unattended loops can burn tokens; enforce budgets from the `result` envelope.
- **Prompt brittleness**: without clarification turns, ambiguous prompts fail silently — invest in specs (`[[Spec-Driven AI Development]]`).

## References
- [Claude Code headless usage](https://code.claude.com/docs/en/headless)
- [Claude Code CLI reference](https://code.claude.com/docs/en/cli-reference)
- [Claude Code GitHub Actions](https://code.claude.com/docs/en/github-actions)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
