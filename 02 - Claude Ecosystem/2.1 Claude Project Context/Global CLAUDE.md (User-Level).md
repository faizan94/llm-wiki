---
author: Faizan Khan
ecosystem: "Claude Ecosystem"
category: "Claude Project Context"
importance: "Less Important"
tags:
  - ai-architecture
  - claude-code
  - memory
---

# Global CLAUDE.md (User-Level)

> [!abstract]
> The user-level `~/.claude/CLAUDE.md` is the top of `[[Claude Code]]`'s memory hierarchy — a single file, resolved once per machine, that injects your cross-project defaults (coding style, preferred tools, standing instructions) into *every* session regardless of which repo you open. It is the personal, always-on layer beneath any project-specific `[[CLAUDE.md]]`.

## Architectural Core
During the `[[Additive Directory-Walk Context Loading|additive walk]]`, Claude Code reads `~/.claude/CLAUDE.md` first, before it touches the project root or any nested files. Because it loads unconditionally and is never committed to a repo, it functions as your `[[Global User-Level Instructions|global user-level instruction]]` surface — the Claude-specific instance of a pattern every major agent tool now supports. It sits *above* the project contract in precedence-of-discovery but, per the additive model, it does not override lower files; it stacks with them.

The trade-off it manages is scope: rules that are true of *you* (never `git push --force`, prefer `ruff` over `flake8`, always write tests first) belong here so you don't restate them in every `[[Project .claude CLAUDE.md]]`.

## Implementation & Orchestration
It lives at a fixed path and is edited directly or via the `[[Claude Memory Command]]`:

```markdown
# ~/.claude/CLAUDE.md  (loads in every project)
## Standing rules
- Explain non-obvious diffs; never force-push shared branches
- Python: uv + ruff + pytest. TypeScript: pnpm + vitest
- Default to `[[Test-Driven AI Loops|test-first]]` on new modules

@~/.claude/snippets/my-review-checklist.md
```

You can compose it from `[[Claude Imports with @file]]` fragments just like a project file, keeping the root lean. For anything organization-wide rather than personal, escalate to `[[Organization-Level Instructions]]`; for repo-specific truth, keep it in `[[CLAUDE.md]]`. Hard limits still belong in `[[Claude Permission Modes]]` and `[[Approval Policies]]`, not prose.

> [!important]
> Because this file rides *every* session, a bloated global memory silently taxes your whole workflow — it competes with real task context under `[[Context Window Budgeting]]` and is re-read even for a one-line fix. Keep it to durable, universally-true preferences; push situational detail down into project files.

## Design Trade-offs
- **Reach vs. cost**: maximum leverage (write once, applies everywhere) but maximum blast radius — a bad global rule degrades unrelated projects.
- **Per-machine, not per-account**: it lives on one workstation; syncing across machines/`[[Claude Code Web]]` is your responsibility (dotfiles repo, symlink).
- **Precedence confusion**: teams often assume global *overrides* project rules; it doesn't — it's `[[Directory-Scoped Instruction Loading|additive]]`, so conflicts stack rather than resolve.
- **Invisible to collaborators**: nothing here is shared, so reproducibility bugs ("works on my machine") can originate in global memory.

## References
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
