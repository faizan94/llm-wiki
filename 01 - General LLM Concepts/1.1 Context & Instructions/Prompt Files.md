---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Context, Instructions & Project Knowledge"
importance: "Good to Have"
tags:
  - ai-architecture
  - prompt-engineering
  - context-engineering
---

# Prompt Files

> [!abstract]
> Prompt Files are reusable, version-controlled prompt templates — typically `*.prompt.md` — that package a repeatable task (generate a migration, scaffold a test, review a PR) into an invocable, parameterized unit. They are to prompts what functions are to code: named, committed, composable, and shareable across a team, distinct from always-on instruction files like `[[copilot-instructions.md]]`.

## Architectural Core
A prompt file separates *task templates* from *ambient context*. Instruction files (`[[AGENTS.md]]`, `[[CLAUDE.md]]`, `[[.instructions.md]]`) shape how the agent behaves at all times; a prompt file is invoked on demand to run a specific workflow. Structurally it is Markdown with optional frontmatter (mode, model, tools) and a body that can reference variables and other files. At invocation, the harness expands the template — substituting parameters, transcluding referenced context — and submits it as the turn's prompt. This is parameterized context assembly: the reusable skeleton is fixed, the specifics are injected per call.

It sits alongside `[[Reusable Agent Skills]]` (which bundle instructions *plus* tools/scripts) and vendor implementations like `[[Copilot Prompt Files]]` and `[[Claude Slash Commands]]`. The unifying idea is treating prompts as first-class, reviewable artifacts.

## Implementation & Orchestration
```markdown
---
mode: agent
description: Scaffold a REST endpoint
---
Create a `${input:resource}` endpoint under `src/api/`.
Validate input with [[Pydantic & Zod Validation|Zod]], return
[[Strict JSON Schema Outputs|schema-typed]] responses, add a Vitest.
```

Store prompt files in the repo so they version with the code they generate against. Invoke them via slash-command surfaces (`[[Claude Slash Commands]]`, Copilot's prompt picker) or from `[[CI-CD Agent Workflows]]` for autonomous runs. Compose them with instruction files: the prompt file carries the *task*, the instruction files carry the *conventions*, and the model sees both. For multi-step workflows, escalate to `[[Reusable Agent Skills]]`.

> [!tip]
> Committing prompt files turns tribal prompt-craft into a reviewable, diffable asset. When a "generate migration" prompt is a repo file, a bad edit shows up in code review instead of living in one engineer's clipboard — the same governance win that `[[Spec-Driven AI Development]]` brings to requirements.

## Design Trade-offs
- **Template rot**: prompts drift from the code conventions they assume; test them in CI like any other generator.
- **Parameterization limits**: complex branching logic outgrows a template — escalate to a `[[Reusable Agent Skills|skill]]` or code-driven orchestration.
- **Surface fragmentation**: each tool has its own prompt-file dialect; a `[[Prompt Files|prompt]]` written for Copilot may need porting to Claude.
- **Advisory context still applies**: the expanded prompt is soft; enforce outputs with `[[Evals]]` and `[[Lint & Typecheck Gates]]`.

## References
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
