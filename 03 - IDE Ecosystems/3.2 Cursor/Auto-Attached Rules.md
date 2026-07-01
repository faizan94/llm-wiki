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

# Auto-Attached Rules

> [!abstract]
> An Auto-Attached Rule is a [[Cursor Rules|Cursor Rule]] whose `[[.mdc Rules|.mdc]]` frontmatter declares a `globs` array; the resolver injects its body only when a file matching one of those globs is in scope for the turn. It is Cursor's implementation of [[File-Pattern Instructions]] — path-conditional context that keeps instructions local to the code they govern.

## Architectural Core
The resolver treats the `globs` field as a predicate over the current request's file set (open file, edited files, files the agent touches). If any path matches, the rule body attaches; otherwise it stays out of context entirely. This makes the effective prompt a *function of editor state*, so the token cost is paid only where the rule is relevant — the conditional counterpart to [[Always-Attached Rules]].

Among the four activation modes, Auto-Attached sits between the unconditional [[Always-Attached Rules]] and the model-driven [[Agent-Requested Rules]]: it is deterministic (glob matching, not model judgment) yet selective (path-gated, not global). Compared to [[Manual Rules]], it requires no human `@` mention — attachment is automatic once the path matches. This is the standard mechanism behind [[Directory-Scoped Instruction Loading]] in a large repository.

## Implementation & Orchestration
Scope each rule to the narrowest glob that captures its domain. Broad globs (`**/*`) collapse the mode back into an always-on rule and defeat the purpose:

```mdc
---
description: GraphQL resolver conventions
globs: ["src/graphql/**/*.ts"]
alwaysApply: false
---
- Resolvers must be thin; push logic into the service layer.
- Return typed errors via `GraphQLError`, never throw raw.
```

Co-locate the rule with the code it governs by nesting the `.mdc` under the relevant subtree in the `[[.cursor rules directory]]`. In [[Agent Mode]], several Auto-Attached rules may fire together as the agent edits across directories; keep bodies short so their sum stays within [[Context Window Budgeting|budget]].

> [!tip]
> Auto-Attached is the workhorse mode for scaling agentic loops: instructions arrive *just-in-time* with the files they constrain, so the agent sees relevant conventions without carrying every rule on every turn. Favor it over promoting rules to [[Always-Attached Rules]].

## Design Trade-offs
- **Glob precision is the whole game**: too broad and it behaves like an always rule; too narrow and it silently never fires.
- **Multi-directory edits** can attach many rules at once, spiking token cost mid-loop — monitor cumulative body size.
- **Deterministic but blind to intent**: unlike [[Agent-Requested Rules]], it cannot attach on task semantics, only on paths; a rule needed by task but not matched by an open file will be missed.

## References
- [Cursor Rules](https://cursor.com/docs/rules)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
