---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Cursor"
importance: "Less Important"
tags:
  - ai-architecture
  - cursor
  - agent-patterns
---

# Agent-Requested Rules

> [!abstract]
> An Agent-Requested Rule is a [[Cursor Rules|Cursor Rule]] whose `[[.mdc Rules|.mdc]]` frontmatter carries a `description` but no `globs` and is not `alwaysApply`. The model reads the description, judges relevance to the current task, and *pulls* the body into context on demand. It is the model-driven, semantically-gated tier of Cursor's four activation modes.

## Architectural Core
This mode inverts control: instead of the resolver deciding attachment from static metadata, the agent itself decides — the `description` acts as a retrieval key the model matches against its task intent. Functionally it turns the rule set into a small, model-navigable knowledge base, conceptually a lightweight form of the retrieval seen in [[Standard RAG]] but over instructions rather than documents. The description is the *only* signal the model has; a vague description strands the rule permanently out of reach.

It complements the other three modes precisely. Where [[Always-Attached Rules]] fire unconditionally and [[Auto-Attached Rules]] fire on path globs (deterministic, [[File-Pattern Instructions]]), Agent-Requested fires on *semantics*. Where [[Manual Rules]] require a human `@` mention, Agent-Requested lets the model self-serve. This is the mode best suited to task-shaped guidance ("how to write a migration", "our incident-response checklist") that no glob cleanly captures.

## Implementation & Orchestration
Invest in the `description`: it is a discovery interface, not a comment. Write it as the model would query it.

```mdc
---
description: Use when creating or altering a database migration
alwaysApply: false
---
- Generate reversible migrations; always define `down`.
- Never edit an already-applied migration; add a new one.
```

Pair this mode with [[Agent Mode]] loops where the plan is emergent: the planner surfaces a sub-task, the model retrieves the matching rule, and execution proceeds with the right convention loaded. Keep descriptions mutually distinct so the model's selection is unambiguous.

> [!important]
> This mode moves attachment into the model's judgment, which is a reliability surface: a rule can be *silently skipped* when the model misjudges relevance. For hard invariants that must never be missed, use [[Always-Attached Rules]] or [[Auto-Attached Rules]] instead — reserve Agent-Requested for guidance, not guarantees.

## Design Trade-offs
| Axis | Agent-Requested | Auto-Attached | Always-Attached |
| --- | --- | --- | --- |
| Gate | Model judgment | Path glob | None |
| Determinism | Low | High | Total |
| Token cost | On demand | On path match | Constant |

- **Non-deterministic**: the same task may or may not load the rule depending on model behavior — untestable without evals.
- **Description quality is load-bearing**: poor wording makes the rule invisible; this is the dominant failure mode.
- Best for large rule libraries where always-loading everything would blow the [[Context Window Budgeting|context budget]].

## References
- [Cursor Rules](https://cursor.com/docs/rules)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
