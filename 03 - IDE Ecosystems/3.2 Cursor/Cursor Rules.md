---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Cursor"
importance: "Good to Have"
tags:
  - ai-architecture
  - cursor
  - agent-patterns
---

# Cursor Rules

> [!abstract]
> Cursor Rules are the system-prompt injection layer that steers Cursor's agent and inline models with persistent, versioned instructions. They are the Cursor-native realization of the generic [[Repository Instructions]] pattern, resolved from `[[.mdc Rules]]` files under the `[[.cursor rules directory]]`, plus user- and org-scoped tiers. The rule engine decides *which* rules enter context per request, making it a context-budgeting problem, not a static prompt.

## Architectural Core
A Cursor Rule is a unit of durable, model-facing instruction that the client materializes into the system/context frame of an [[Agent Mode]] turn or an [[Inline Chat]] completion. Rules are not free text sprayed at every call; each rule carries metadata (activation type, glob scope, description) that a resolver evaluates against the current request state — active file paths, the user prompt, and the agent's tool intents. The resolver output is a filtered, ordered set of rule bodies concatenated ahead of the task, so effective context is a function of *editor state* rather than a fixed blob.

Four activation modes partition the rule space: [[Always-Attached Rules]] (unconditional), [[Auto-Attached Rules]] (glob-triggered, the Cursor form of [[File-Pattern Instructions]]), [[Agent-Requested Rules]] (model pulls by description), and [[Manual Rules]] (explicit `@rule` mention). Layered above the project scope sit [[User Rules]] (per-developer, machine-local) and [[Team Rules]] (org-synced), giving a three-tier precedence stack analogous to [[Global User-Level Instructions]] over [[Project-Specific System Files]].

## Implementation & Orchestration
Author rules as `.mdc` files under `.cursor/rules/`; nested directories scope rules to subtrees, enabling [[Directory-Scoped Instruction Loading]] in a monorepo. Each file's frontmatter drives the resolver:

```mdc
---
description: Enforce repository DB access conventions
globs: ["src/db/**/*.ts"]
alwaysApply: false
---
- Route all queries through the `QueryBuilder`; never inline raw SQL.
- Wrap multi-statement writes in `withTransaction()`.
```

For agent loops, keep rule bodies short and imperative so the model spends tokens on reasoning, not parsing prose. Reference shared conventions rather than duplicating them, and treat the `.cursor/rules/` tree as code: PR-reviewed, CI-linted, and diffed like any other [[Repository Instructions]] surface.

> [!important]
> At scale, the failure mode is *rule bloat*: [[Always-Attached Rules]] silently consume the [[Context Window Budgeting|context budget]] on every turn, degrading agent focus. Prefer [[Auto-Attached Rules]] and [[Agent-Requested Rules]] so instructions load *only* when path- or task-relevant — this keeps the effective prompt sparse and cache-friendly.

## Design Trade-offs
| Axis | Broad (Always-Attached) | Scoped (Auto/Agent-Requested) |
| --- | --- | --- |
| Token overhead per turn | High, constant | Low, conditional |
| Determinism | High | Depends on globs / model choice |
| Maintenance | Simple | Needs glob + description hygiene |

- Over-broad globs cause rules to attach in irrelevant files, wasting context and diluting signal.
- Rules conflict silently when multiple tiers ([[User Rules]], [[Team Rules]], project) assert opposing conventions; precedence must be documented.
- No hard schema validation on rule bodies — a malformed instruction fails open, unlike [[Strict JSON Schema Outputs]].

## References
- [Cursor Rules](https://cursor.com/docs/rules)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
