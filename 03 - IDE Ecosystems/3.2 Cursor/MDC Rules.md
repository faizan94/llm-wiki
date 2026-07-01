---
aliases:
  - ".mdc Rules"
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Cursor"
importance: "Good to Have"
tags:
  - ai-architecture
  - cursor
  - agent-patterns
---

# .mdc Rules

> [!abstract]
> `.mdc` (Markdown-with-frontmatter) is Cursor's on-disk file format for encoding a single [[Cursor Rules|Cursor Rule]]. The YAML frontmatter carries activation metadata (`alwaysApply`, `globs`, `description`) that the rule resolver reads to place the Markdown body into agent context. It is the physical substrate under the `[[.cursor rules directory]]` and the format that makes rules diffable, reviewable, and version-controlled.

## Architectural Core
An `.mdc` file is a two-part document: a structured frontmatter header and a free-form Markdown body. The header is the *control plane* — it declares how the rule activates and what it scopes to — while the body is the *data plane*, the actual instruction text injected into the model frame. This separation lets the resolver make attachment decisions from metadata alone, without parsing the body, which keeps rule selection cheap on every [[Agent Mode]] turn.

The frontmatter fields map one-to-one onto the four activation modes: `alwaysApply: true` yields an [[Always-Attached Rules|Always-Attached]] rule; a populated `globs` array yields an [[Auto-Attached Rules|Auto-Attached]] rule (Cursor's [[File-Pattern Instructions]]); a `description` with no globs yields an [[Agent-Requested Rules|Agent-Requested]] rule the model can pull by relevance; an empty header yields a [[Manual Rules|Manual]] rule fetched only via explicit `@` mention. The format is Cursor's concrete answer to the same problem [[Repository Instructions]] solve generically.

## Implementation & Orchestration
Store each concept as one `.mdc` file — one rule, one file — mirroring the atomic-note discipline. Nest directories to scope rules to a subtree, enabling [[Directory-Scoped Instruction Loading]]:

```
.cursor/rules/
  global.mdc            # alwaysApply: true
  api/
    routing.mdc         # globs: ["src/api/**"]
  tests.mdc             # description-only, agent-requested
```

```mdc
---
description: React component conventions
globs: ["**/*.tsx"]
alwaysApply: false
---
Prefer function components and hooks. Co-locate tests as `*.test.tsx`.
```

Lint the frontmatter in CI to catch malformed globs and enforce that `description` is present on non-`alwaysApply` rules, since an empty description strands an Agent-Requested rule the model can never discover.

> [!tip]
> Treat `.mdc` frontmatter as a typed contract: keep bodies under ~30 lines and factor shared conventions into a single Always-Attached file. Bloated bodies inflate the [[Context Window Budgeting|context budget]] and blunt the agent's attention on the real task.

## Design Trade-offs
- **Metadata correctness is load-bearing**: a wrong glob or missing `description` silently disables the rule — a failure mode invisible without CI validation.
- **No cross-file schema**: unlike [[Strict JSON Schema Outputs]], `.mdc` bodies are unvalidated prose; conflicting instructions across files resolve by opaque precedence.
- **Portability**: `.mdc` is Cursor-specific; parallel formats ([[copilot-instructions.md]], `[[.instructions.md]]`, [[CLAUDE.md]]) do not interoperate, so multi-tool shops maintain duplicated intent.

## References
- [Cursor Rules](https://cursor.com/docs/rules)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
