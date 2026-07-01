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

# Project .claude CLAUDE.md

> [!abstract]
> `.claude/CLAUDE.md` is the in-directory variant of the project memory file — living inside a repo's `.claude/` folder rather than at the bare project root — used by `[[Claude Code]]` to keep agent configuration co-located with hooks, subagents, and rules. It carries identical load semantics to a root-level `[[CLAUDE.md]]` while grouping all Claude-specific artifacts under one directory.

## Architectural Core
Claude Code resolves project memory from either the repo root (`./CLAUDE.md`) or the `.claude/` directory (`.claude/CLAUDE.md`); both participate in the same `[[Additive Directory-Walk Context Loading|additive walk]]` and are concatenated into context. The distinction is organizational, not behavioral: placing the file in `.claude/` makes it a sibling of the `[[.claude rules directory]]`, `[[Claude Hooks|hooks]]`, and `[[Claude Subagents|subagent]]` definitions, so the entire agent configuration surface lives in one auditable folder.

This co-location is the Claude analogue of how `[[Directory-Scoped Instruction Loading]]` bundles config — it turns "where is the agent behavior defined?" into a single directory answer, which matters for review and for `[[CI-CD Agent Workflows]]` that gate changes to agent config.

## Implementation & Orchestration
Structure the `.claude/` directory as the control plane for the repo:

```text
.claude/
├── CLAUDE.md            # project memory (this note)
├── settings.json        # permissions, model, tool config
├── rules/               # path-specific rules → Path-Specific Claude Rules
├── hooks/               # deterministic guardrails → Claude Hooks
└── agents/              # subagent definitions → Claude Subagents
```

The `CLAUDE.md` here can pull in modular context via `[[Claude Imports with @file]]` and defer directory-scoped behavior to `[[Path-Specific Claude Rules]]`. Personal, uncommitted overrides still go in `[[CLAUDE.local.md]]`; universal preferences in `[[Global CLAUDE.md (User-Level)]]`. Enforce, don't just advise, via `[[Claude Permission Modes]]` and `[[Approval Policies]]`.

> [!tip]
> Prefer `.claude/CLAUDE.md` over a root-level file once a repo accumulates hooks, rules, and subagents — a single configured directory is far easier to code-review as a unit and to diff in `[[CI-CD Agent Workflows]]` than agent behavior scattered across the tree.

## Design Trade-offs
| Axis | `.claude/CLAUDE.md` | Root `./CLAUDE.md` |
| --- | --- | --- |
| Discoverability at a glance | Lower (nested) | Higher (top-level) |
| Config cohesion | High (co-located with rules/hooks) | Low (scattered) |
| Tooling/convention alignment | Strong | Legacy-friendly |

- **Duplication hazard**: maintaining both a root and a `.claude/` file invites contradictory, additively-stacked rules — pick one home.
- **Visibility trade**: nesting hides the file from a casual repo scan; document its location in the README or `[[AGENTS.md]]`.
- **Still advisory**: prose here is soft context; wire hard constraints through `[[Claude Hooks]]` and `[[Tool Permission Boundaries]]`.

## References
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)
- [Anthropic Claude Code hooks](https://code.claude.com/docs/en/hooks)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
