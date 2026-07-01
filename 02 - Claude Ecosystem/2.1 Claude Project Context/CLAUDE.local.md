---
author: Faizan Khan
ecosystem: "Claude Ecosystem"
category: "Claude Project Context"
importance: "Less Important"
tags:
  - ai-architecture
  - claude-code
  - context-engineering
---

# CLAUDE.local.md

> [!abstract]
> `CLAUDE.local.md` is the project-scoped, gitignored sibling of `[[CLAUDE.md]]` — a place to inject developer-specific context (local paths, sandbox URLs, personal shortcuts, secret-adjacent hints) into `[[Claude Code]]` without polluting the shared, committed instruction file. It exists to keep the team contract and the individual's environment cleanly separated at the memory layer.

## Architectural Core
In the `[[Additive Directory-Walk Context Loading|additive load chain]]`, `CLAUDE.local.md` is concatenated alongside the checked-in `[[CLAUDE.md]]` at the same directory level, but it is expected to live in `.gitignore`. Functionally it is not a distinct discovery tier so much as a *visibility boundary*: identical injection semantics, different persistence and sharing policy. Because it is loaded every session, it competes for the same `[[Context Window Budgeting|token budget]]` as all other memory, so it should stay terse.

Note that Anthropic now nudges teams away from `CLAUDE.local.md` toward `[[Global CLAUDE.md (User-Level)]]` for cross-project personal defaults and toward `@`-imported gitignored fragments for local secrets — but the file remains supported and is still the lowest-friction way to keep one repo's local overrides out of version control.

## Implementation & Orchestration
Create it beside the committed file and exclude it from Git:

```bash
# .gitignore
CLAUDE.local.md

# CLAUDE.local.md
- Local API runs at http://localhost:8788 (not the staging URL in CLAUDE.md)
- My scratch DB: postgres://localhost/dev_faizan
- Skip the slow integration suite locally; CI runs it
```

For anything sensitive, prefer `[[Claude Imports with @file]]` pointing at a gitignored fragment rather than inlining values, and keep hard enforcement in `[[Approval Policies]]` and `[[Claude Permission Modes]]` rather than trusting prose. This mirrors the generic `[[Directory-Scoped Instruction Loading]]` contract, just partitioned by commit visibility instead of by path.

> [!tip]
> Treat `CLAUDE.local.md` as *ephemeral, per-machine state* — never the source of truth. If a rule matters to the whole team, promote it into `[[CLAUDE.md]]` or a `[[Project .claude CLAUDE.md]]` so it survives a fresh clone. Local files that drift from the shared contract are a silent onboarding hazard.

## Design Trade-offs
- **Isolation vs. drift**: it keeps personal noise out of the repo, but rules living only here are invisible to teammates and to `[[CI-CD Agent Workflows]]` — divergence goes unnoticed until it breaks a shared run.
- **Secrets leakage risk**: gitignored is not encrypted; a stray `git add -f` or backup can expose it. Keep real credentials in `[[Secrets Isolation|a vault]]`, not in the file.
- **Additive accumulation**: same failure mode as the parent — it concatenates, never overrides, so contradictory local + shared rules quietly stack.
- **Deprecation drift**: Anthropic's guidance is shifting; audit periodically with the `[[Claude Memory Command]]`.

## References
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
