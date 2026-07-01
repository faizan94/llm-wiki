---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Automation & Execution"
importance: "Less Important"
tags:
  - ai-architecture
  - automation
  - agent-patterns
---

# Headless CLI Agents

> [!abstract]
> A headless CLI agent is a coding agent invoked non-interactively — one command, piped input, a
> structured (often JSON) result, and an exit code — so it runs unattended inside scripts, cron, and
> pipelines instead of a chat UI. It is the primitive that turns an interactive assistant into a
> composable Unix-style building block for automation.

## Architectural Core
Headless mode strips the human turn-taking loop: the agent receives a prompt (and optional context
flags), executes its full plan-act-observe cycle autonomously against a repo, and terminates with a
machine-readable result. Because there is no human to approve steps, the *control plane* shifts entirely
to pre-configured policy — permission modes, allow-listed tools, and a `[[Code Execution Sandboxes|sandbox]]`
— rather than live confirmation. Output is designed for machine consumption (stream-json / final JSON),
and the process exit code becomes the success signal that the surrounding orchestrator branches on. This
is the same underlying `[[ReAct Loop]]` engine as interactive mode, run to completion without a UI.

## Implementation & Orchestration
The canonical pattern is prompt-in, JSON-out, composed with standard shell tooling:

```bash
cat task.md | claude -p --output-format stream-json \
  --allowedTools "Edit,Bash(pytest*)" --permission-mode acceptEdits \
  | jq '.result'
# exit 0 → gate passes; nonzero → open a fix loop
```

This is what powers `[[CI-CD Agent Workflows]]`, `[[Scheduled Automations]]`, and
`[[Monitors & Recurring Checks]]`. Feed it a `[[Spec-Driven AI Development|spec]]` or a failing test and
let it run a `[[Test-Driven AI Loops|TDD loop]]`; capture everything to `[[Tool-Call Audit Logs]]` and
`[[Agent Tracing]]` since no human is watching. Set tool scope via `[[Tool Permission Boundaries]]` and
inject creds through `[[Secrets Isolation]]`.

> [!important]
> Headless mode is the seam where agents become *infrastructure*. Once an agent is a deterministic
> command with an exit code, you can parallelize it across `[[Git Worktrees for Parallel Agents|worktrees]]`,
> retry it, budget it, and slot it into any orchestrator — the same way you'd treat a linter or a
> compiler in CI.

## Design Trade-offs
- **Autonomy vs. safety**: no human gate means misconfigured permissions run unchecked; default to
  least-privilege tool allow-lists.
- **Non-determinism**: same prompt can yield different diffs; wrap in verification gates
  (`[[Lint & Typecheck Gates]]`, `[[Unit-Test Verification Loops]]`) rather than trusting the output.
- **Cost control**: unattended loops can burn tokens on a wedged task; enforce turn/time budgets.
- **Observability debt**: failures surface only in logs — invest in tracing up front.

Concrete surfaces: `[[Claude Code Headless Usage]]`, `[[Codex CLI]]`, `[[Aider]]`, and `[[OpenHands]]`.

## References
- [Claude Code headless usage](https://code.claude.com/docs/en/headless)
- [Aider scripting](https://aider.chat/docs/scripting.html)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
