---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Windsurf, Devin & Cascade"
importance: "Less Important"
tags:
  - ai-architecture
  - windsurf
  - context-engineering
---

# Cascade Rules

> [!abstract]
> Cascade Rules are the always-available instruction layer for Windsurf's Cascade agent — persistent, user-authored constraints that shape every plan-and-act cycle rather than a single completion. They are the umbrella feature that the `[[.windsurf rules directory]]` stores on disk, spanning global (user-level) and workspace (project-level) scope, with per-rule activation modes that mirror the `[[Cursor Rules]]` model.

## Architectural Core
Cascade is Windsurf's agentic flow: a `[[ReAct Loop]]`-style controller that reads the workspace, edits files, runs commands, and iterates. Rules are the durable steering signal injected into that loop's system context, distinct from the ephemeral turn transcript. They resolve at two scopes — a global rule set (personal defaults, akin to `[[Global User-Level Instructions]]`) and workspace rules under `.windsurf/rules/` (project-shared) — layered additively.

Each rule declares an activation mode that governs inclusion: *always-on* (every turn), *glob* (attached when edited paths match, a form of `[[File-Pattern Instructions]]`), *model-decision* (the agent pulls it by description when relevant), and *manual* (explicitly invoked). This metadata-gated assembly is a per-rule application of `[[Context Window Budgeting]]`.

## Implementation & Orchestration
Split the rule surface by volatility and scope. Non-negotiables go always-on; subsystem conventions go glob-scoped; specialized guidance stays model-decision so it costs no tokens until relevant:

```markdown
---
activation: glob
globs: ["services/ingest/**"]
---
- Batch inserts async; never block the event loop.
- Emit [[Source Provenance]] tags on every ingested record.
```

Keep the cross-tool contract in `[[AGENTS.md]]`, which Windsurf honors alongside its native rules, and pair rules with `[[Cascade Memories]]` (auto-captured facts) and `[[Cascade Workflows]]` (repeatable procedures). Extend Cascade's reach with `[[Model Context Protocol]]` tools for CI, ticketing, or a `[[Codebase Knowledge Graphs|knowledge graph]]`.

> [!important]
> For scaling, the discipline is the same as any instruction system: total always-on rule text is re-injected every turn and directly taxes the `[[Context Window Budgeting|context budget]]`. Reserve always-on for a tight core and lean on glob and model-decision modes so a large `[[Multi-File Refactoring]]` doesn't burn budget on rules the current step never touches.

## Design Trade-offs
| Axis | Cascade Rules | Ad-hoc prompting |
| --- | --- | --- |
| Persistence | Durable across turns | Per-message only |
| Precision | Activation-mode gated | None |
| Portability | Windsurf-native | `[[AGENTS.md]]` portable |

- Advisory only — soft context the agent can deprioritize under load; back critical constraints with `[[Deterministic Guardrails]]`.
- Scope collisions between global and workspace rules; audit precedence when behavior surprises you.
- Overlaps `[[AGENTS.md]]`; keep one source of truth to avoid conflicting guidance.

## References
- [Cursor rules](https://cursor.com/docs/rules)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
