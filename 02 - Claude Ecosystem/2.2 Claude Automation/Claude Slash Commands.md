---
author: Faizan Khan
ecosystem: "Claude Ecosystem"
category: "Claude Automation"
importance: "Less Important"
tags:
  - ai-architecture
  - claude-code
  - automation
---

# Claude Slash Commands

> [!abstract]
> Claude Slash Commands are reusable prompt templates in `[[Claude Code]]`, invoked with `/name` and
> expanded into a full instruction (optionally with arguments and injected shell output) before the agent
> loop runs. They are the *user-triggered* counterpart to model-triggered `[[Claude Skills]]` —
> parameterized, version-controlled `[[Prompt Files]]` that encode a team's repeatable workflows.

## Architectural Core
A command is a Markdown file in `.claude/commands/<name>.md` (project scope) or `~/.claude/commands/`
(user scope); the filename becomes the command. Its body is a prompt template supporting `$ARGUMENTS`
(or positional `$1`, `$2`), frontmatter to constrain `allowed-tools`, `@file` references to inline
project files, and — powerfully — `!`-prefixed shell lines whose **output is captured and injected** at
invocation time. So `/review` can run `git diff` and hand the model live context, not a stale snapshot.

Semantically a slash command is deterministic prompt assembly: the same `/name args` always expands to
the same structured instruction, making agent behavior more reproducible than free-form chat. This is
the Claude-specific surface of the generic `[[Prompt Files]]` pattern shared with `[[Copilot Prompt
Files]]` and `[[Cursor Rules]]`.

## Implementation & Orchestration
Encode a recurring engineering ritual once and invoke it anywhere the agent runs:

```markdown
---
allowed-tools: Bash(git diff:*), Read, Grep
description: Review the staged diff for bugs and security issues
---
Review the following staged changes. Flag correctness and security defects with file:line.

Diff:
!`git diff --staged`
```

Commands compose with `[[Claude Subagents]]` (a command can delegate) and are equally available in
`[[Claude Code IDE Integrations]]`. Committed to `.claude/commands/`, they standardize workflows across
a team the way `[[CI-CD Agent Workflows]]` standardize pipelines.

> [!tip]
> Shell-injection (`!`) is the differentiator: a slash command becomes a *dynamic* template that pulls
> fresh repo state at call time, so `/deploy-check` or `/triage` always reasons over current reality.
> This turns tribal, copy-pasted prompts into governed, reviewable assets under version control.

## Design Trade-offs
- **User- vs. model-triggered**: commands need explicit invocation; for relevance-based auto-loading use `[[Claude Skills]]` instead.
- **Shell-injection risk**: `!` runs commands with agent permissions — gate with `allowed-tools` and `[[Claude Hooks]]`.
- **Sprawl**: unmanaged command libraries fragment; name and document them like an API.
- **Scope collisions**: user vs. project commands can shadow each other; keep names namespaced.

## References
- [Claude Code slash commands](https://code.claude.com/docs/en/slash-commands)
- [Claude Code common workflows](https://code.claude.com/docs/en/common-workflows)
- [Claude Code settings](https://code.claude.com/docs/en/settings)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
