---
aliases:
  - ".claude rules directory"
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Context, Instructions & Project Knowledge"
importance: "Less Important"
tags:
  - ai-architecture
  - claude-code
  - context-engineering
---

# .claude rules directory

> [!abstract]
> The `.claude/` directory is Claude Code's project-scoped configuration root — it houses rule and context fragments, settings, subagent definitions, and slash commands that shape agent behavior beyond the root `[[CLAUDE.md]]`. It is the structured, multi-file counterpart to the single memory file, enabling `[[Path-Specific Claude Rules]]` and reusable automation to be version-controlled alongside code.

## Architectural Core
Where `[[CLAUDE.md]]` is a single injected document, the `.claude/` directory is a namespace for modular configuration that Claude Code loads according to file-type conventions: `settings.json` for `[[Claude Permission Modes]]` and `[[Claude Hooks|hooks]]`, `agents/` for `[[Claude Subagents]]`, `commands/` for `[[Claude Slash Commands]]`, and rule/context fragments referenced via `[[Claude Imports with @file|@file imports]]`. It sits at the same level as the root `CLAUDE.md` and participates in the `[[Additive Directory-Walk Context Loading|additive directory walk]]` — a nested `.claude/` in a subpackage layers onto the root, implementing `[[Directory-Scoped Instruction Loading]]`.

The distinction from Cursor's `[[.cursor rules directory]]` is scope: Cursor's directory is purely context-selection metadata, whereas `.claude/` also carries executable configuration (hooks, permissions) that crosses from advisory context into enforced control flow.

## Implementation & Orchestration
Typical committed layout:

```text
.claude/
  settings.json        # permission modes, hooks, allowed tools
  agents/reviewer.md   # [[Reviewer & Implementer Split|reviewer]] subagent
  commands/deploy.md   # slash command wiring
  rules/api.md         # @file-imported into CLAUDE.md
```

Wire `rules/*.md` into the root file with `@.claude/rules/api.md` so context stays modular and the root `[[CLAUDE.md]]` stays lean. Use `settings.json` to bind `[[Claude Hooks]]` for `[[Lint & Typecheck Gates|typecheck gates]]` and to set `[[Tool Permission Boundaries]]`. Keep the portable `[[AGENTS.md]]` as the cross-tool contract and treat `.claude/` as Claude-specific enrichment.

> [!tip]
> The real payoff of `.claude/` over a monolithic `CLAUDE.md` is that it version-controls *behavior*, not just prose: hooks and permission modes committed here make agent guardrails reproducible across every engineer's checkout, turning ad-hoc trust into `[[Deterministic Guardrails]]` that ride in the repo.

## Design Trade-offs
- **Two sources of truth**: rules split between `CLAUDE.md` and `.claude/rules/` can drift — pick one convention (prefer imports) and enforce it.
- **Enforcement scope**: only the `settings.json` hooks/permissions are truly enforced; rule prose remains advisory.
- **Claude lock-in**: the directory format is Anthropic-specific; mirror non-negotiables into `[[AGENTS.md]]`.
- **Review burden**: committed hooks execute agent-side — treat changes as security-sensitive (`[[Approval Policies]]`).

## References
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)
- [Anthropic Claude Code hooks](https://code.claude.com/docs/en/hooks)
- [Anthropic Claude Code subagents](https://code.claude.com/docs/en/sub-agents)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
