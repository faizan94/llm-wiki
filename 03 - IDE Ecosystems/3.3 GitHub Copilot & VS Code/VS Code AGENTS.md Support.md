---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "GitHub Copilot & VS Code"
importance: "Less Important"
tags:
  - ai-architecture
  - copilot
  - agents-md
---

# VS Code AGENTS.md Support

> [!abstract]
> VS Code's Copilot agent honors `[[AGENTS.md]]`, the cross-tool open standard for repository agent instructions, treating a root or nested `AGENTS.md` as a first-class instruction source alongside its native `[[copilot-instructions.md]]`. This lets a single canonical file drive Copilot, Codex, Cursor, and other conformant agents from one place, eliminating per-tool instruction forks.

## Architectural Core
When resolving context, the editor discovers `AGENTS.md` via the same directory-walk mechanism used for `[[Directory-Scoped Instruction Loading]]`: the nearest file up the tree from the active path, with nested files layering additively over the root. The body is injected as plain guidance into the system context; there is no bespoke schema beyond the `[[AGENTS.md]]` convention itself. Functionally it occupies the same slot as `[[Repository Instructions]]`, so an architect treats it as interchangeable with `[[copilot-instructions.md]]` for portability, reserving Copilot-specific frontmatter for the `.github` `[[File-Pattern Instructions]]`.

## Implementation & Orchestration
Keep one root `AGENTS.md` as the source of truth and let tool-specific files reference or defer to it:

```markdown
# AGENTS.md
- Build: `pnpm build`. Test: `pnpm test`. Lint gate is mandatory before commit.
- Never touch `generated/`; it is produced by codegen.
```

Because the same file is read by `[[VS Code CLAUDE.md Support|CLAUDE.md-aware]]` tooling only through its own `[[CLAUDE.md]]` path, an architect standardizing on `AGENTS.md` gets Copilot, `[[Copilot Custom Agents]]`, and CI-driven `[[CI-CD Agent Workflows]]` aligned without duplication. Layer `[[Copilot Prompt Files]]` and `[[Model Context Protocol]]` on top for task recipes and tool access.

> [!tip]
> For multi-vendor shops, `AGENTS.md` is the lowest-friction way to keep `[[Cursor Rules]]`, Copilot, and Codex reading the *same* operational contract — one PR updates everyone's agent behavior at once.

## Design Trade-offs
- Portability vs. Copilot-specific power: `AGENTS.md` is deliberately schema-light, so per-glob targeting still requires `[[Copilot .instructions.md Files]]`.
- Precedence ambiguity when both `AGENTS.md` and `[[copilot-instructions.md]]` exist — decide which is authoritative to avoid contradictory guidance.
- Support parity across tools evolves; verify the installed VS Code build actually reads it before relying on it in `[[CI-CD Agent Workflows]]`.

## References
- [AGENTS.md standard](https://agents.md/)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
