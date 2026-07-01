---
aliases:
  - ".cursor rules directory"
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Context, Instructions & Project Knowledge"
importance: "Good to Have"
tags:
  - ai-architecture
  - cursor
  - context-engineering
---

# .cursor rules directory

> [!abstract]
> The `.cursor/rules/` directory holds Cursor's project rules as individual `.mdc` files, each a scoped instruction unit with YAML-like metadata controlling *when* it attaches to the model's context. It replaces the legacy single `.cursorrules` file with a composable, per-rule activation model — the directory-native analog of a fat `[[CLAUDE.md]]` or `[[copilot-instructions.md]]`.

## Architectural Core
Structurally, `.cursor/rules/` is a folder of `[[.mdc Rules]]` files. Each file carries frontmatter (`description`, `globs`, `alwaysApply`) plus a Markdown body, and Cursor's context assembler decides inclusion per turn based on that metadata. This yields four activation classes: `[[Always-Attached Rules]]` (injected every request), `[[Auto-Attached Rules]]` (triggered by `globs` matching edited files), `[[Agent-Requested Rules]]` (the model pulls them by `description` when relevant), and `[[Manual Rules]]` (explicitly `@`-referenced). Rules can nest — a `.cursor/rules/` inside a subpackage layers onto the root set, implementing `[[Directory-Scoped Instruction Loading]]`.

The design pushes context *selection* into metadata rather than dumping everything into one blob, so the effective prompt stays lean and relevant — a per-rule realization of `[[Context Window Budgeting]]`.

## Implementation & Orchestration
A rule file:

```mdc
---
description: API handler conventions
globs: ["src/api/**/*.ts"]
alwaysApply: false
---
- All handlers validate input with Zod ([[Pydantic & Zod Validation]]).
- Return [[Strict JSON Schema Outputs|schema-typed]] responses only.
```

Architect the directory as a taxonomy: a small set of `alwaysApply` rules for non-negotiables, glob-scoped rules per subsystem, and description-only rules the `[[Cursor Composer & Agent Workflows|agent]]` requests on demand. Keep a portable `[[AGENTS.md]]` as the cross-tool source and let Cursor-specific nuance live here. Distinguish these project rules from `[[User Rules]]` (personal, global) and `[[Team Rules]]` (org-shared). See `[[Cursor Rules]]` for the umbrella feature.

> [!tip]
> Glob-scoped `[[Auto-Attached Rules]]` are the highest-leverage pattern for large monorepos: the model only sees the payments rules when it edits payments code, so per-turn context stays sharp and you sidestep the "10 KB of irrelevant conventions crowding out the task" failure that plagues single-file instruction schemes.

## Design Trade-offs
| Axis | `.cursor/rules/*.mdc` | Single instruction file |
| --- | --- | --- |
| Context precision | High (metadata-gated) | Low (all-or-nothing) |
| Authoring overhead | Higher (many files + frontmatter) | Lower |
| Portability | Cursor-only | `[[AGENTS.md]]` is portable |

- Rule sprawl: dozens of `.mdc` files become hard to reason about; the model may still miss an `[[Agent-Requested Rules|agent-requested]]` rule if its `description` is vague.
- Cursor lock-in — mirror non-negotiables into `[[AGENTS.md]]` for other tools.
- Still advisory; back critical constraints with `[[Deterministic Guardrails]]`.

## References
- [Cursor rules](https://cursor.com/docs/rules)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
