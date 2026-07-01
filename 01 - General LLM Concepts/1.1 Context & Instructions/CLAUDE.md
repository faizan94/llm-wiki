---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Context, Instructions & Project Knowledge"
importance: "Very Important"
tags:
  - ai-architecture
  - context-engineering
  - claude-code
---

# CLAUDE.md

> [!abstract]
> `CLAUDE.md` is Claude Code's persistent memory file — a Markdown document auto-loaded into every session that encodes build commands, architectural conventions, and behavioral guardrails for the agent. It is Anthropic's concrete implementation of the same contract the vendor-neutral `[[AGENTS.md]]` standardizes, distinguished by an `@file` import mechanism and a hierarchical directory-walk loader.

## Architectural Core
`CLAUDE.md` sits at the boundary between static project knowledge and the live context window. Claude Code discovers it via an additive walk: it reads a global user file (`~/.claude/CLAUDE.md`), then the project-root file, then any `CLAUDE.md` in ancestor directories of the working path — concatenating rather than overriding (`[[Additive Directory-Walk Context Loading]]`). The result is injected as durable context that persists across turns without re-prompting, functioning as the agent's `[[Long-Term Memory Stores|long-term project memory]]`.

Its defining feature over plain `[[AGENTS.md]]` is `[[Claude Imports with @file]]`: a line like `@docs/architecture.md` transcludes another file's contents at load time, letting you compose a lean root file from modular fragments and keep the `[[Context Window Budgeting|token budget]]` under control.

## Implementation & Orchestration
Bootstrap with `/init` to generate a scaffold, then curate it. The high-value structure:

```markdown
# CLAUDE.md
## Commands
- Build: `pnpm build`  · Test: `pnpm test`  · Lint: `pnpm lint`
## Architecture
@docs/service-map.md
## Rules
- Prefer editing existing modules over new files
- All API handlers return `[[Strict JSON Schema Outputs|schema-validated]]` payloads
```

Layer it with `[[CLAUDE.local.md]]` for un-committed personal overrides, `[[Global CLAUDE.md (User-Level)]]` for cross-project defaults, and `[[Path-Specific Claude Rules]]` via a `[[.claude rules directory]]` for directory-scoped behavior. The `[[Claude Memory Command]]` and `[[Claude Auto Memory]]` let the agent append learned facts back into the file, closing a self-updating loop. Related vendor equivalents worth cross-referencing: `[[copilot-instructions.md]]` and the `[[.cursor rules directory]]`.

> [!tip]
> Keep `CLAUDE.md` under a few hundred lines and delegate depth to `@`-imported files. A bloated root file gets re-read every session and competes with actual task context — the same discipline `[[Context Compaction]]` applies at runtime, you apply at authoring time.

## Design Trade-offs
- **Additive vs. override**: the directory walk *concatenates* files, so a deeply nested repo can silently accumulate conflicting rules — audit with the memory command periodically.
- **Advisory only**: like all instruction files it is soft context; enforce hard constraints with `[[Claude Hooks]]` and `[[Tool Permission Boundaries]]`.
- **Token overhead**: every `@file` import expands inline; heavy imports inflate every-turn cost. Balance against on-demand retrieval via an `[[LLM Wiki Pattern]]`.
- **Drift**: documented commands rot; gate them in `[[CI-CD Agent Workflows]]`.

## References
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)
- [AGENTS.md standard](https://agents.md/)
- [Anthropic Claude Code hooks](https://code.claude.com/docs/en/hooks)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
