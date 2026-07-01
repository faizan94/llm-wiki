---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Context, Instructions & Project Knowledge"
importance: "Very Important"
tags:
  - ai-architecture
  - context-engineering
  - agent-patterns
---

# AGENTS.md

> [!abstract]
> `AGENTS.md` is the emerging cross-tool convention for a single, tool-agnostic Markdown file that ships persistent operating instructions to any coding agent that reads the repository. It decouples "how to work in this codebase" from any one vendor's config format, so the same build commands, conventions, and guardrails feed Codex, Cursor, Copilot, and others without duplication. Think of it as a `README` written for machines rather than humans.

## Architectural Core
At the data layer, `AGENTS.md` is a plain Markdown document placed at the repository root (and optionally in subdirectories) that an agent harness discovers and injects into the model's context window at session start. It is *not* executable and carries no schema enforcement — it is prose plus fenced code blocks that the agent treats as high-priority system-adjacent context. The control-flow contract is discovery-by-convention: the harness walks up from the working directory, collects the nearest `AGENTS.md`, and prepends it to the prompt. This makes it the static, version-controlled counterpart to ephemeral chat instructions — the same role `[[CLAUDE.md]]` plays for Claude Code and `[[copilot-instructions.md]]` plays for GitHub Copilot, but standardized across vendors.

Nested files enable `[[Directory-Scoped Instruction Loading]]`: a monorepo can carry a root `AGENTS.md` with global conventions and per-package files that override or extend it, resolved nearest-wins.

## Implementation & Orchestration
An architect treats `AGENTS.md` as the canonical source and lets tool-specific files re-export or symlink to it. The typical content surface:

```markdown
# AGENTS.md
## Build & test
- Install: `uv sync`
- Test: `pytest -q` — never mark a task done with failing tests
## Conventions
- Type-check with `mypy --strict`; all public fns need Pydantic models
## Boundaries
- Never touch `infra/prod/**` without an explicit approval gate
```

Wire it into agent loops so the harness reloads it on each session; pair it with `[[Global User-Level Instructions]]` (personal, machine-level) and `[[Organization-Level Instructions]]` (policy, org-level) so precedence flows org → project → user. In CI, lint the file's referenced commands to prevent drift between documented and actual build steps. Vendors converging on the standard include `[[Codex]]`, Cursor via its `[[.cursor rules directory]]`, and VS Code's `[[VS Code AGENTS.md Support]]`.

> [!important]
> For fleets of heterogeneous agents, `AGENTS.md` is the single-writer, many-reader contract that keeps behavior consistent across tools. Without it you re-encode the same build/lint/boundary rules in four vendor formats and they silently diverge — the classic failure mode where Cursor passes CI but Codex ships a broken migration. One canonical file collapses that maintenance surface.

## Design Trade-offs
| Axis | AGENTS.md | Per-vendor config |
| --- | --- | --- |
| Portability across tools | High | None |
| Enforcement / schema | None (advisory prose) | Sometimes typed |
| Precedence control | Nearest-wins directory walk | Vendor-specific |

- No hard enforcement: instructions are *suggestions* the model can ignore under context pressure — pair with `[[Deterministic Guardrails]]` and `[[Hooks]]` for anything load-bearing.
- Token cost: a fat root file is re-injected every session; keep it lean and push detail into `[[LLM Wiki Pattern]]` docs referenced on demand.
- Duplication risk if teams also maintain `[[CLAUDE.md]]` by hand instead of importing — mitigate with a symlink or generation step.

## References
- [AGENTS.md standard](https://agents.md/)
- [OpenAI AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
