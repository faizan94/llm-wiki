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

# JetBrains Manual Rules

> [!abstract]
> JetBrains Manual Rules are the on-demand activation class of `[[JetBrains Project Rules]]`: instruction files that stay out of context until a developer explicitly references them in a prompt. They are the deterministic, human-triggered end of the activation spectrum — the JetBrains analog of Cursor's `[[Manual Rules]]` — used for heavy or situational guidance you never want auto-loaded.

## Architectural Core
A Manual Rule carries no predicate the assembler evaluates automatically; it is dormant by default and enters context only on an explicit `@`-style reference in a message. This inverts the control model of `[[Always Rules]]` (always resident) and `[[Model-Decision Rules]]` (model-chosen): the *human* decides inclusion, making activation fully deterministic and auditable. It is the manual, zero-ambient-cost tier of the codebase's `[[Procedural Memory]]`.

The design exists precisely for rules too large or too niche to justify a token footprint on every turn — a detailed migration playbook, a one-off refactoring protocol — where you want the guidance available but not competing for the `[[Context Window Budgeting|context budget]]` in the common case.

## Implementation & Orchestration
Reserve Manual Rules for weighty, situational procedures and invoke them only when the task calls for it:

```markdown
---
activation: manual
name: db-migration-protocol
---
1. Snapshot schema; write a reversible migration.
2. Run against a staging replica; verify row counts.
3. Gate behind [[Human-in-the-Loop Escalation|human approval]] before prod.
```

Invoked in a prompt as `@db-migration-protocol`, the rule seeds a `[[Plan-and-Execute]]` run without polluting unrelated sessions. This complements the auto-tiers: keep universal invariants in `[[Always Rules]]`, subsystem conventions in `[[File-Pattern Rules]]`, and route the heavy, rare playbooks here. Cross-reference the portable form in `[[AGENTS.md]]` if the procedure should be tool-agnostic.

> [!tip]
> Manual Rules are the right home for guidance whose *value density is high but frequency is low*. Auto-loading a 2 KB migration protocol on every turn is pure waste; making it one deliberate `@`-reference gives you the full playbook exactly when relevant and zero cost otherwise — a clean separation of ambient vs. invoked context.

## Design Trade-offs
| Axis | Manual Rules | Auto-activated rules |
| --- | --- | --- |
| Control | Human, deterministic | Predicate/model |
| Ambient token cost | Zero until invoked | Recurring |
| Failure mode | Human forgets to invoke | False attach/miss |

- Reliance on recall: if the developer forgets the rule exists, it never fires — discoverability matters.
- Not a safety mechanism: since it may be skipped, never use it for invariants — those belong in `[[Always Rules]]` plus `[[Deterministic Guardrails]]`.
- Naming discipline is load-bearing so rules are findable at invocation time.

## References
- [Cursor rules](https://cursor.com/docs/rules)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
