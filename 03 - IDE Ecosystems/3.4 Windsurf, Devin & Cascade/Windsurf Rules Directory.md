---
aliases:
  - ".windsurf rules directory"
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Windsurf, Devin & Cascade"
importance: "Less Important"
tags:
  - ai-architecture
  - windsurf
  - context-engineering
---

# .windsurf rules directory

> [!abstract]
> The `.windsurf/rules/` directory is Windsurf's project-scoped rule store — a folder of Markdown files that shape how the `[[Cascade Rules|Cascade]]` agent reasons over a codebase. It is the Windsurf-native analog of the `[[.cursor rules directory]]` and `[[.claude rules directory]]`: composable, per-file instruction units with activation metadata, replacing the legacy single `.windsurfrules` file.

## Architectural Core
Windsurf's Cascade agent assembles its context per turn from open files, retrieval hits, and the rule set discovered under `.windsurf/rules/`. Each rule file carries an activation mode that governs *when* it enters context — always-on, glob/pattern-matched, model-decided, or manual — which is the same metadata-gated selection model that `[[File-Pattern Instructions]]` formalize. This pushes context *selection* out of a monolithic prompt and into per-rule metadata, a directory-level realization of `[[Context Window Budgeting]]`.

The directory is additive and nestable: a `.windsurf/rules/` inside a subpackage layers onto the root set, implementing `[[Directory-Scoped Agent Instructions]]` so conventions attach at the granularity of the code they govern.

## Implementation & Orchestration
Organize rules as a taxonomy — a few always-on non-negotiables, glob-scoped rules per subsystem, and description-only rules Cascade pulls on demand:

```text
.windsurf/
  rules/
    global.md          # always-on: language, style, security posture
    api-handlers.md    # glob: src/api/**  -> validation + error contract
    data-pipeline.md   # model-decision: attached when relevant
```

Keep the portable contract in `[[AGENTS.md]]`, which Windsurf also honors, and let Windsurf-specific nuance live here. Complement rules with `[[Cascade Memories]]` for auto-captured facts and `[[Cascade Workflows]]` for repeatable multi-step procedures, and extend the agent's tool boundary via `[[Model Context Protocol]]` servers.

> [!tip]
> Glob-scoped rules are the highest-leverage pattern in a monorepo: Cascade only sees the payments conventions when it edits payments code, keeping per-turn context sharp and avoiding the "10 KB of irrelevant rules crowding out the task" failure of single-file schemes.

## Design Trade-offs
| Axis | `.windsurf/rules/` | Single `.windsurfrules` |
| --- | --- | --- |
| Context precision | High (metadata-gated) | Low (all-or-nothing) |
| Authoring overhead | Higher (many files) | Lower |
| Portability | Windsurf-only | `[[AGENTS.md]]` portable |

- Rule sprawl: dozens of files become hard to reason about; vague descriptions cause missed model-decision attachments.
- Windsurf lock-in — mirror non-negotiables into `[[AGENTS.md]]` for cross-tool use.
- Still advisory; enforce hard constraints with `[[Deterministic Guardrails]]` and `[[Lint & Typecheck Gates]]`.

## References
- [Cursor rules](https://cursor.com/docs/rules)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
