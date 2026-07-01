---
aliases:
  - ".aiassistant rules directory"
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "JetBrains"
importance: "Less Important"
tags:
  - ai-architecture
  - jetbrains
  - context-engineering
---

# .aiassistant rules directory

> [!abstract]
> The `.aiassistant/rules/` directory is JetBrains AI Assistant's project-scoped instruction store — a checked-in folder of Markdown rule files that steer the assistant and its Junie agent across IntelliJ, PyCharm, GoLand, and the rest of the IDE family. It is the JetBrains-native counterpart to the `[[.cursor rules directory]]` and `[[.windsurf rules directory]]`, giving the assistant a version-controlled, per-project context contract.

## Architectural Core
The directory lives at the project root and is discovered by the IDE's context assembler, which merges its rules into the model's system context alongside `[[Workspace Indexing|editor index]]` retrieval and open-file state. Each file is a `[[JetBrains Project Rules|project rule]]` — a Markdown body plus metadata declaring an activation mode: `[[Always Rules|always]]`, `[[JetBrains Manual Rules|manual]]`, `[[Model-Decision Rules|model-decision]]`, or `[[File-Pattern Rules|file-pattern]]`. That metadata-gated inclusion is the same selection discipline behind `[[Context Window Budgeting]]`, applied at the rule granularity.

Because rules are files in the repo, they are shared and reviewed like code — distinct from ephemeral chat context and durable as `[[Procedural Memory]]` across sessions.

## Implementation & Orchestration
Author small, single-purpose rules and organize by activation mode and subsystem:

```text
.aiassistant/
  rules/
    style.md          # always: language, formatting, security posture
    api.md            # file-pattern: src/api/** -> validation contract
    perf.md           # model-decision: attached when relevant
```

Keep the portable cross-tool baseline in `[[AGENTS.md]]` and let JetBrains-specific nuance live here. Extend the assistant's tool boundary through `[[JetBrains MCP Integration]]` so it can reach `[[Model Context Protocol]]` servers for CI, ticketing, or a `[[Codebase Knowledge Graphs|knowledge graph]]`, and pair rules with `[[Lint & Typecheck Gates]]` for enforcement.

> [!tip]
> Co-locating rules with the repo makes them reviewable in PRs — a governance win over private, per-developer settings. A rule change goes through the same scrutiny as a code change, so drift and rogue conventions surface at review time rather than in production behavior.

## Design Trade-offs
| Axis | `.aiassistant/rules/` | IDE settings prompt |
| --- | --- | --- |
| Sharing | Version-controlled, team-wide | Per-machine |
| Precision | Activation-mode gated | Global |
| Portability | JetBrains-only | `[[AGENTS.md]]` portable |

- Advisory only — soft context the model can deprioritize; back non-negotiables with `[[Deterministic Guardrails]]`.
- Rule sprawl and vague `[[Model-Decision Rules|model-decision]]` descriptions cause missed attachments.
- Overlaps `[[AGENTS.md]]`; keep one source of truth to avoid conflicting guidance.

## References
- [Cursor rules](https://cursor.com/docs/rules)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
