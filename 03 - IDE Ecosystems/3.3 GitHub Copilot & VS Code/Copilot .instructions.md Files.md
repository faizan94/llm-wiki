---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "GitHub Copilot & VS Code"
importance: "Good to Have"
tags:
  - ai-architecture
  - copilot
  - file-pattern-instructions
---

# Copilot .instructions.md Files

> [!abstract]
> Copilot `.instructions.md` files live under `.github/instructions/*.instructions.md` and attach scoped guidance to matched files via an `applyTo` glob in their frontmatter. Unlike the single monolithic `[[copilot-instructions.md]]`, they let an architect partition instruction context per subsystem — API layer, migrations, IaC — so the model only sees the rules relevant to the file under edit. This is Copilot's concrete implementation of `[[File-Pattern Instructions]]`.

## Architectural Core
Each `*.instructions.md` file is a Markdown body preceded by YAML frontmatter whose `applyTo` field is one or more glob patterns. At request-assembly time, VS Code walks `.github/instructions/`, evaluates every `applyTo` against the active file's path, and injects the bodies of matching files into the system context alongside the repo-wide `[[copilot-instructions.md]]`. Control flow is purely declarative and additive: matches union, they do not override, so overlapping globs stack their instructions. This mirrors the generic `[[Directory-Scoped Instruction Loading]]` pattern but keyed on file *pattern* rather than directory position, making it a sibling of Claude's `[[.instructions.md]]` and Cursor's `[[Auto-Attached Rules]]`.

## Implementation & Orchestration
An architect authors one file per concern and lets globs route them. The context surface is the frontmatter:

```markdown
---
applyTo: "src/db/**/*.ts"
---
- All queries go through the repository layer; never inline SQL in handlers.
- Migrations are append-only; never edit a shipped migration file.
```

Wire these into CI/CD by lint-gating the `applyTo` globs so no file falls through the cracks, and pair them with `[[Custom Agents]]` and `[[Prompt Files]]` so reusable task recipes inherit the same scoped rules. For runtime tool access, keep `[[Model Context Protocol]]` server config orthogonal — instructions shape *behavior*, MCP grants *capability*.

> [!tip]
> For scaling, granular `applyTo` files keep per-request token cost bounded: a monorepo with 40 subsystems never pays to inject 40 subsystems' worth of rules on a single-file edit. This is the same economy that makes `[[Context Window Budgeting]]` tractable across large agent loops.

## Design Trade-offs
| Axis | `.instructions.md` files | Monolithic `[[copilot-instructions.md]]` |
| --- | --- | --- |
| Token cost per edit | Low (only matches load) | High (whole file always loads) |
| Authoring overhead | Higher (many files, glob hygiene) | Low (one file) |
| Precision | High (per-path) | Coarse (repo-wide) |

- Glob drift is a silent failure mode: a renamed directory can orphan a rule set with no error surfaced.
- Overlapping globs compound token load unpredictably — audit unions the way you would `[[Repository Instructions]]`.

## References
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
