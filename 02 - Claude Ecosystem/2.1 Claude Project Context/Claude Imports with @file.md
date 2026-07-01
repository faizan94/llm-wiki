---
author: Faizan Khan
ecosystem: "Claude Ecosystem"
category: "Claude Project Context"
importance: "Less Important"
tags:
  - ai-architecture
  - claude-code
  - context-engineering
---

# Claude Imports with @file

> [!abstract]
> `@file` imports are `[[Claude Code]]`'s transclusion mechanism: a line like `@docs/architecture.md` inside a `[[CLAUDE.md]]` inlines that file's contents at load time. They let an architect compose a lean root memory file from modular, reusable fragments — the feature that most distinguishes Claude's memory model from a flat `[[AGENTS.md]]`.

## Architectural Core
At session start, when Claude Code assembles memory via the `[[Additive Directory-Walk Context Loading|directory walk]]`, it expands each `@path` reference by splicing the referenced file's text directly into the context stream. Imports are recursive up to a bounded depth, so a fragment can import further fragments, forming a small include-graph that resolves to one flattened block of durable context. Paths may be relative to the file, absolute, or home-anchored (`@~/.claude/...`), which lets a `[[Global CLAUDE.md (User-Level)]]` and a project file share the same snippet.

Because expansion happens at load, every `@`-imported byte occupies the same persistent context as if inlined — the mechanism is composition-time modularity, not runtime lazy-loading.

## Implementation & Orchestration
Keep the root file a thin manifest and delegate depth to imports:

```markdown
# CLAUDE.md
## Commands
@.claude/fragments/commands.md
## Architecture
@docs/service-map.md
## Review checklist
@~/.claude/snippets/review.md   # shared with global memory
```

This pairs naturally with `[[Path-Specific Claude Rules]]` (each scoped file imports shared fragments) and with a `[[Project .claude CLAUDE.md]]` that curates the fragment set. For content the agent should fetch *on demand* rather than always-load, prefer an `[[LLM Wiki Pattern]]` — imports are for durable context; retrieval is for the long tail.

> [!important]
> `@file` imports are the primary lever for `[[Context Window Budgeting]]`: they let you refactor a 600-line memory file into a 40-line manifest plus fragments you can prune independently. But each import still expands inline every session — moving a heavy doc behind an `@` does not reduce its token cost, only its authoring locality. Budget the *expanded* size, not the manifest.

## Design Trade-offs
- **Modularity vs. hidden weight**: a clean manifest can conceal a large expanded footprint — the token cost is the sum of the include-graph, not the visible file.
- **Fragility**: a moved or deleted import path breaks memory assembly; keep fragments version-controlled beside the file they serve.
- **Recursion limits**: deep import chains hit a bounded depth and can silently truncate — keep the graph shallow.
- **Not lazy**: unlike on-demand retrieval, `@` content is always paid for; reserve it for genuinely durable context and delegate the rest to `[[Standard RAG|retrieval]]`.

## References
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)
- [AGENTS.md standard](https://agents.md/)
- [llms.txt](https://llmstxt.org/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
