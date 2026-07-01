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

# Additive Directory-Walk Context Loading

> [!abstract]
> Additive directory-walk loading is the algorithm `[[Claude Code]]` uses to assemble project memory: it reads the user-level file, then walks from the working directory up (and into scoped subfiles), *concatenating* every `[[CLAUDE.md]]` it finds rather than letting a nearer file override a farther one. The result is a layered, cumulative context contract — Claude's concrete realization of `[[Directory-Scoped Instruction Loading]]`.

## Architectural Core
The loader resolves memory in discovery order: `[[Global CLAUDE.md (User-Level)|~/.claude/CLAUDE.md]]` first, then the project root (`./CLAUDE.md` or a `[[Project .claude CLAUDE.md]]`), then any `CLAUDE.md` in ancestor directories of the file being worked on, plus `[[Path-Specific Claude Rules|path-scoped]]` rules and any `[[CLAUDE.local.md]]` overrides. Each is *appended*; none is masked. `[[Claude Imports with @file|@file imports]]` are expanded inline during this pass.

The critical property is **additive, not hierarchical-override**: unlike CSS cascade or `.gitignore` last-match-wins, a nested rule does not replace an ancestor rule — both survive in context. Precedence, where it exists, is resolved by the model reading later, more-specific text, not by the loader dropping earlier text.

## Implementation & Orchestration
Design the layer stack deliberately, because it composes end-to-end:

```text
~/.claude/CLAUDE.md          # personal defaults (every project)
  → ./CLAUDE.md              # repo conventions
    → services/api/CLAUDE.md # domain rules (loaded only inside services/api)
      → CLAUDE.local.md      # my uncommitted local tweaks
= concatenated durable context for this session
```

Keep each layer minimal and non-overlapping; use `[[Claude Imports with @file]]` to share fragments across layers instead of copy-pasting. Because the whole stack is injected every turn, it is governed by `[[Context Window Budgeting]]` and benefits from `[[Prompt Caching]]`. Audit the assembled result with the `[[Claude Memory Command]]`.

> [!warning]
> Because the walk *concatenates and never overrides*, a deeply nested monorepo can silently accumulate contradictory rules from multiple layers — the agent then follows whichever the model weights most, non-deterministically. Periodically flatten and review the effective memory; treat conflicting layers as a bug, not a feature.

## Design Trade-offs
- **Composability vs. conflict**: layering is powerful but has no built-in conflict resolution — overlaps stack silently.
- **Every-turn cost**: the full concatenation is durable context, re-sent each turn; total size, not per-file size, drives cost under `[[Context Window Budgeting]]`.
- **Order sensitivity**: since precedence is "later text wins in the model's eyes," reordering layers can subtly change behavior.
- **Enforcement gap**: the walk only assembles *advisory* text; hard limits still require `[[Claude Permission Modes]]`, `[[Approval Policies]]`, and `[[Claude Hooks]]`.

## References
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)
- [AGENTS.md standard](https://agents.md/)
- [Cursor rules](https://cursor.com/docs/rules)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
