---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Context, Instructions & Project Knowledge"
importance: "Very Important"
tags:
  - ai-architecture
  - context-engineering
  - github-copilot
---

# copilot-instructions.md

> [!abstract]
> `.github/copilot-instructions.md` is GitHub Copilot's repository-wide custom-instructions file: a single Markdown document auto-attached to every Copilot Chat and agent request in that repo. It is Copilot's answer to the same persistent-context problem solved by `[[CLAUDE.md]]` and standardized by `[[AGENTS.md]]`, scoped tightly to the GitHub/VS Code surface.

## Architectural Core
The file lives at a fixed path — `.github/copilot-instructions.md` — which is the discovery contract; unlike the directory-walk loaders of Claude or the nearest-wins nesting of `[[AGENTS.md]]`, Copilot's repo-level file is a single well-known location. At request time, VS Code (or github.com) prepends its contents to the model's system context for chat, edits, and agent-mode turns. It is the coarse-grained layer of Copilot's instruction stack, sitting above finer-grained `[[Copilot .instructions.md Files]]` that use `applyTo` globs for `[[File-Pattern Instructions]]`.

Functionally it is advisory context, not policy: it shapes generation but does not gate tool calls. It composes with `[[VS Code Custom Instructions]]` (user/workspace settings) and Copilot's `[[VS Code AGENTS.md Support]]`, letting a team standardize on a portable `[[AGENTS.md]]` while still populating this file for Copilot-specific behavior.

## Implementation & Orchestration
Keep it terse and imperative — Copilot weights concise, rule-shaped statements better than prose:

```markdown
# Copilot instructions
- Language: TypeScript, strict mode. No `any`.
- Tests: Vitest. Every new function ships a unit test.
- Validate all external input with Zod — see [[Pydantic & Zod Validation]].
- Never edit generated files under `src/gen/**`.
```

For task-specific reuse, pair it with `[[Copilot Prompt Files]]` (`.prompt.md`) and `[[Prompt Files]]` generally; for review and commit behavior, add `[[Copilot Code Review Instructions]]` and PR/commit instruction files. In a monorepo, combine the single repo file with directory-scoped `[[Copilot .instructions.md Files]]` to approximate `[[Directory-Scoped Instruction Loading]]`. Organizations can push `[[Copilot Organization Instructions]]` above the repo file for policy that individual repos cannot override.

> [!important]
> For teams already on GitHub, `copilot-instructions.md` is the lowest-friction way to enforce conventions at PR time — Copilot's coding agent reads it before opening pull requests, so build/lint/test expectations propagate into autonomous `[[CI-CD Agent Workflows]]` without human relay. Treat it as the first line of a defense-in-depth stack, backed by `[[Lint & Typecheck Gates]]` that actually block merges.

## Design Trade-offs
- **Single fixed path**: simpler discovery than nested schemes, but less granular — offload per-directory nuance to `applyTo`-scoped files.
- **Surface lock-in**: only Copilot reads it; a heterogeneous fleet still needs `[[AGENTS.md]]` as the portable source of truth.
- **Soft enforcement**: shapes suggestions, does not block them — the model may drop instructions under `[[Context Window Budgeting|context pressure]]`.
- **Token cost**: re-attached every request; keep under ~1–2 KB of rules.

## References
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
