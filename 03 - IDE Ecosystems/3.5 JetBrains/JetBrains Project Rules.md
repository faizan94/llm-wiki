---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "JetBrains"
importance: "Less Important"
tags:
  - ai-architecture
  - jetbrains
  - context-engineering
---

# JetBrains Project Rules

> [!abstract]
> JetBrains Project Rules are the workspace-scoped instruction units for JetBrains AI Assistant — individual Markdown rule files, stored in the `[[.aiassistant rules directory]]`, that encode a project's conventions and constraints for the model. They are JetBrains' answer to `[[Cursor Rules]]` and `[[Repository Instructions]]`: composable, activation-gated, and shared across the team via version control.

## Architectural Core
A project rule is a Markdown body plus metadata that declares its activation mode, and that mode is the whole architecture. Four classes exist: `[[Always Rules]]` (injected every request), `[[File-Pattern Rules]]` (attached when the edited path matches a glob), `[[Model-Decision Rules]]` (the model pulls them by description when relevant), and `[[JetBrains Manual Rules]]` (explicitly invoked). The context assembler evaluates these per turn, so the effective instruction set is computed, not fixed — a direct realization of `[[Context Window Budgeting]]` where cheap-to-include rules stay resident and expensive ones load on demand.

Because rules are additive and can be scoped by directory, they also implement `[[Directory-Scoped Agent Instructions]]`, layering subsystem conventions onto a repo-root baseline.

## Implementation & Orchestration
Treat the rule set as a taxonomy across the four activation modes:

```markdown
---
activation: file-pattern
globs: ["src/pipeline/**/*.kt"]
---
- Use coroutine-based batching for inserts.
- Emit [[Source Provenance]] on every emitted record.
- Validate config with [[Pydantic & Zod Validation|typed schemas]].
```

Reserve `[[Always Rules]]` for a tight core of non-negotiables, push subsystem detail into `[[File-Pattern Rules]]`, and keep specialized guidance in `[[Model-Decision Rules]]` so it costs nothing until relevant. Mirror the portable baseline into `[[AGENTS.md]]`, and wire enforcement through `[[Lint & Typecheck Gates]]` and `[[JetBrains MCP Integration]]` for tool reach.

> [!important]
> For scaling, the activation mix *is* the token-cost knob: every `[[Always Rules|always]]` rule is re-sent each turn and competes with task context, so a disciplined split toward `[[File-Pattern Rules|file-pattern]]` and `[[Model-Decision Rules|model-decision]]` modes keeps large-codebase context sharp and per-call cost bounded.

## Design Trade-offs
| Axis | Project Rules | Single instruction blob |
| --- | --- | --- |
| Precision | High (mode-gated) | Low |
| Authoring overhead | Higher (many files) | Lower |
| Portability | JetBrains-only | `[[AGENTS.md]]` portable |

- Rule sprawl becomes unmanageable; naming and description hygiene are load-bearing.
- Advisory only — enforce hard constraints with `[[Deterministic Guardrails]]`.
- Duplication against `[[AGENTS.md]]`; designate one source of truth.

## References
- [Cursor rules](https://cursor.com/docs/rules)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
