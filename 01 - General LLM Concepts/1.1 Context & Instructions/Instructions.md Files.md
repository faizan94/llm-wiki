---
aliases:
  - ".instructions.md"
  - ".instructions"
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Context, Instructions & Project Knowledge"
importance: "Less Important"
tags:
  - ai-architecture
  - context-engineering
  - github-copilot
---

# .instructions.md

> [!abstract]
> `*.instructions.md` files are VS Code / GitHub Copilot's fine-grained, glob-scoped instruction units — each file carries an `applyTo` frontmatter pattern that binds its rules to matching paths. They are the granular tier beneath the repo-wide `[[copilot-instructions.md]]`, giving Copilot per-directory and per-file-type context without a single monolithic blob.

## Architectural Core
An `.instructions.md` file lives under `.github/instructions/` (or a workspace-configured folder) and consists of frontmatter plus a Markdown body. The load-bearing field is `applyTo`, a glob (or comma-separated globs) that determines which edited files activate the rule. At request time VS Code's context assembler evaluates every instruction file's `applyTo` against the active file set and injects only the matches — the same conditional-attachment model as Cursor's `[[Auto-Attached Rules]]` in the `[[.cursor rules directory]]`. This implements `[[File-Pattern Instructions]]` and, by extension, `[[Directory-Scoped Instruction Loading]]`.

It sits below the coarse `[[copilot-instructions.md]]` (always-on, repo-wide) and beside `[[VS Code Custom Instructions]]` (settings-based). The layering lets an architect keep the always-on file tiny and push specificity down into path-scoped units.

## Implementation & Orchestration
```markdown
---
applyTo: "src/db/**/*.ts"
---
- Use the repository pattern; no raw SQL in service code.
- All migrations are reversible and tested — see [[Integration-Test Verification Loops]].
```

Structure `.github/instructions/` as a mirror of your subsystem boundaries: one file per bounded context, each `applyTo`-scoped. Combine with `[[Copilot Prompt Files]]` for task templates and `[[Prompt Files]]` generally. Keep a portable `[[AGENTS.md]]` as the cross-tool root so non-Copilot agents still get the conventions; this file is the Copilot-specific refinement layer, analogous to Cursor's `[[.mdc Rules]]`.

> [!tip]
> `applyTo` scoping is the antidote to instruction-file bloat: instead of one 8 KB `copilot-instructions.md` that the model half-reads on every turn, the payments rules only load when payments files are open. This keeps the effective prompt aligned with the task and preserves `[[Context Window Budgeting|context budget]]` for actual code.

## Design Trade-offs
- **Glob correctness is load-bearing**: a too-broad `applyTo` re-introduces the bloat you were avoiding; a too-narrow one silently drops rules.
- **Copilot-only surface**: not read by Claude or Codex — mirror essentials into `[[AGENTS.md]]`.
- **Discoverability**: many small files are harder to audit than one; keep a naming convention.
- **Still advisory**: pair with `[[Lint & Typecheck Gates]]` for enforcement.

## References
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
