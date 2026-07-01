---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Shared IDE Concepts"
importance: "Good to Have"
tags:
  - ai-architecture
  - context-engineering
  - editor-context
---

# File-Pattern Instructions

> [!abstract]
> File-Pattern Instructions are glob-scoped rules that attach to the context only when the files under edit match a pattern (e.g. `**/*.test.ts`, `src/api/**`). They make the instruction layer *conditional* — injecting the right conventions for the right subtree — so the model isn't force-fed the entire ruleset on every call. They are the surgical complement to always-on `[[Repository Instructions]]`.

## Architectural Core
Where `[[Repository Instructions]]` load unconditionally, File-Pattern Instructions are gated by a matcher evaluated against the active file set. Implementations expose this as frontmatter `applyTo`/`globs` metadata on `.instructions.md` files (VS Code / Copilot) or the `globs` field of `.cursor` `.mdc` rules. The resolver walks the tree, evaluates each pattern against the files in scope, and composes only the matching blocks into context — a form of `[[Directory-Scoped Instruction Loading]]` keyed on path rather than location. This keeps working context lean while letting a monorepo carry many distinct, non-conflicting rule sets (frontend vs. data pipeline vs. infra).

## Implementation & Orchestration
The architect decomposes conventions by subtree and encodes the boundary in frontmatter, so `[[Agent Mode]]` and `[[Inline Chat]]` receive exactly the applicable rules.

```markdown
---
applyTo: "src/pipelines/**/*.py"
---
- Use Polars, not Pandas, for transforms.
- Emit OpenLineage events at each stage boundary.
- No pickle; serialize with Arrow/Parquet.
```

This composes cleanly with `[[Prompt Files]]` (task templates) and specialized flows like `[[Code Review Instructions]]`, which can themselves be pattern-scoped. Under the hood the mechanism is the IDE-generic form of `.cursor rules directory` auto-attachment and JetBrains file-pattern rules.

> [!tip]
> For scaling a monorepo, pattern-scoping is what keeps a large ruleset from collapsing under its own token weight: each `[[Agent Mode]]` run pays only for the rules its files actually match, so a 40-package repo can carry hundreds of lines of governance while any single task sees a handful. It also localizes blast radius — a bad rule only affects its glob.

## Design Trade-offs
- Precision win: conventions travel with their subtree; no global dilution.
- Cost: glob maintenance and overlap resolution — conflicting patterns need a documented precedence.
- Failure mode: over-narrow globs silently skip files (a new `.mts` extension misses a `*.ts` rule) — audit coverage.
- Interaction: pairs with `[[Lint & Typecheck Gates]]` so violated conventions fail deterministically, not just in prompt.

## References
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [Cursor rules](https://cursor.com/docs/rules)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
