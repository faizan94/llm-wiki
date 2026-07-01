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

# Model-Decision Rules

> [!abstract]
> Model-Decision Rules are the agent-requested activation class of `[[JetBrains Project Rules]]`: rules the model itself chooses to pull into context, based on a natural-language description, when it judges them relevant to the current task. They shift context selection from a static predicate to the model's own reasoning — the JetBrains analog of Cursor's `[[Agent-Requested Rules]]`.

## Architectural Core
Each Model-Decision Rule advertises a short `description` that the assembler exposes to the model as a menu of *available* guidance. Rather than injecting the full body, the system offers the descriptions; the model, mid-task, requests the ones it deems applicable — a retrieval decision delegated to the LLM. This sits between `[[Always Rules]]` (unconditionally resident) and `[[File-Pattern Rules]]` (glob-predicated): the trigger is neither always-on nor path-mechanical but *semantic*.

The mechanism trades a small always-present cost (the descriptions) for on-demand loading of full bodies, a self-selecting application of `[[Context Window Budgeting]]` where the model prunes its own context and only pays for depth it actually needs.

## Implementation & Orchestration
The `description` is the entire contract — write it as a precise trigger, not a summary:

```markdown
---
activation: model-decision
description: >
  Apply when writing or modifying database migrations, schema
  changes, or Alembic/Flyway scripts.
---
- Migrations must be reversible; provide an explicit down-step.
- Never DROP a column in the same release that stops writing it.
```

A vague description ("database stuff") causes misfires; a sharp one ("when writing migrations") lands reliably. Use this tier for expertise that is *conditionally* relevant across the codebase — performance patterns, security review checklists — where a glob is too crude but always-on is too costly. Pair with `[[File-Pattern Rules]]` for path-deterministic cases and keep the portable baseline in `[[AGENTS.md]]`.

> [!warning]
> The failure mode is silent under-retrieval: if the model doesn't recognize a task as matching a rule's description, the rule never fires and the guidance is silently absent. For reliability-critical constraints do not depend on model judgment — encode them as `[[Always Rules]]` or enforce with `[[Deterministic Guardrails]]`.

## Design Trade-offs
| Axis | Model-Decision Rules | File-Pattern Rules |
| --- | --- | --- |
| Trigger | Semantic (model-chosen) | Mechanical (glob) |
| Flexibility | High (cross-cutting concerns) | Low (path-bound) |
| Reliability | Depends on description quality | Deterministic |

- Description quality is load-bearing; vague triggers mean missed or spurious attachment.
- Non-deterministic — the same task may or may not pull the rule across runs.
- Adds a small always-present description cost even when never activated.

## References
- [Cursor rules](https://cursor.com/docs/rules)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
