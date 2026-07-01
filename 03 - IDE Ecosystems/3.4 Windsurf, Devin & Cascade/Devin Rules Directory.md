---
aliases:
  - ".devin rules directory"
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Windsurf, Devin & Cascade"
importance: "Less Important"
tags:
  - ai-architecture
  - devin
  - context-engineering
---

# .devin rules directory

> [!abstract]
> The `.devin/rules/` directory is Cognition's project-scoped instruction store for the Devin autonomous engineer — a folder of Markdown rule files the agent loads into its planning context before it touches a repository. It plays the same role for Devin's long-horizon, cloud-executed sessions that `[[.cursor rules directory]]` plays for an in-editor agent: a durable, version-controlled contract that survives across the many turns of an autonomous run.

## Architectural Core
Devin is a fully autonomous `[[Headless CLI Agents|headless agent]]` that runs in its own cloud sandbox with a shell, editor, and browser, so its instruction surface is not a live editor state but a checked-in ruleset. `.devin/rules/` sits in the repo root and is discovered at session bootstrap, then merged into the system context that governs the agent's `[[Plan-and-Execute]]` loop. Because a single Devin run may span hundreds of tool calls across a `[[Long-Running Agent Environments|long-running environment]]`, these rules act as stable `[[Procedural Memory]]` — "how we build, test, and ship here" — that does not decay under `[[Context Compaction]]` the way transient turn history does.

Structurally it is directory-native and additive: rules can be organized per subsystem, realizing `[[Directory-Scoped Agent Instructions]]` so that conventions attach where the work happens rather than as one monolithic blob.

## Implementation & Orchestration
Author rules as small, single-purpose files and keep the portable cross-tool contract in `[[AGENTS.md]]`, letting Devin-specific operational nuance live here:

```text
.devin/
  rules/
    build-and-test.md      # commands the agent must run before opening a PR
    pr-conventions.md      # branch naming, reviewers, commit-message style
    forbidden-paths.md     # never edit generated/ or vendored/
```

Wire the ruleset into `[[CI-CD Agent Workflows]]`: Devin's session ends by opening a PR, so encode the same `[[Lint & Typecheck Gates]]` and `[[Unit-Test Verification Loops]]` the CI enforces, giving the agent a `[[Test-Driven AI Loops|test-driven]]` target it can self-correct against. Pair with `[[Model Context Protocol]]` servers to extend Devin's reach into ticketing and observability.

> [!important]
> For scaling autonomous fleets, the rules directory is the primary lever on *unsupervised* blast radius. Devin acts without a human in the editor, so a `forbidden-paths` rule plus `[[Tool Permission Boundaries]]` and `[[Approval Policies]]` is the difference between a bounded PR and an agent rewriting your migration history. Treat it as policy-as-code, not documentation.

## Design Trade-offs
| Axis | `.devin/rules/` | In-editor rules |
| --- | --- | --- |
| Execution context | Cloud sandbox, unsupervised | Live editor, human present |
| Failure blast radius | High (autonomous) | Lower (per-edit review) |
| Portability | Devin-only | `[[AGENTS.md]]` is portable |

- Advisory by default — Devin can still ignore a poorly-scoped rule; back non-negotiables with `[[Deterministic Guardrails]]` in CI.
- Long runs drift from rules under `[[Context Compaction]]`; restate critical constraints as machine-checkable gates.
- Duplication risk against `[[AGENTS.md]]`; keep one source of truth and let this layer add only Devin-specific operational detail.

## References
- [AGENTS.md standard](https://agents.md/)
- [Cursor rules](https://cursor.com/docs/rules)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
