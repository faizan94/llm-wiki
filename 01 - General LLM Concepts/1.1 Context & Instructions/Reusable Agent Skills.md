---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Context, Instructions & Project Knowledge"
importance: "Good to Have"
tags:
  - ai-architecture
  - agent-patterns
  - context-engineering
---

# Reusable Agent Skills

> [!abstract]
> Reusable Agent Skills package a capability — instructions, supporting scripts, and metadata — into a self-contained, model-invocable unit that an agent loads on demand when a task matches the skill's description. Unlike a static `[[Prompt Files|prompt file]]`, a skill can carry executable tooling and is *discovered* by the model rather than manually invoked, making it the building block for progressively-disclosed agent capabilities.

## Architectural Core
A skill is a directory: a Markdown definition (name, description, trigger conditions, body) plus optional bundled scripts, resources, or references. Its defining property is *progressive disclosure* — the harness advertises only the skill's name and description in the base context; the full instructions and tooling load into `[[Working Memory]]` only when the model decides the skill is relevant. This keeps the always-on `[[Context Window Budgeting|context budget]]` tiny while making a large library of capabilities available. It is the model-directed analog of `[[Agent-Requested Rules]]` in the `[[.cursor rules directory]]`: metadata-gated context selection, but bundling *behavior*, not just prose.

Skills sit above `[[Prompt Files]]` in capability (they can run code and chain steps) and complement `[[Model Context Protocol|MCP]]` tools — where MCP exposes external systems, a skill packages a repeatable *workflow* over whatever tools are present.

## Implementation & Orchestration
```text
skills/generate-openapi/
  SKILL.md          # name, description (the trigger surface), steps
  scripts/emit.py   # bundled executable the skill invokes
  templates/…
```

Author descriptions carefully — they are the *only* thing the model sees until invocation, so they must be discriminative enough to trigger correctly and not over-trigger. Version skills in the repo, gate any side-effecting scripts behind `[[Tool Permission Boundaries]]` and `[[Approval Policies]]`, and wire high-value ones into `[[CI-CD Agent Workflows]]`. Compose skills with instruction files (`[[AGENTS.md]]`, `[[CLAUDE.md]]`) that establish conventions the skill assumes. See `[[Claude Skills]]` and `[[Codex Skills]]` for concrete implementations.

> [!important]
> Progressive disclosure is what makes skills scale where a monolithic instruction file cannot: 50 skills cost ~50 lines of descriptions in base context, versus 50 × full-body tokens if inlined. This inverts the usual `[[Context Window Budgeting]]` tension — you get breadth of capability without paying for it until the moment of use.

## Design Trade-offs
- **Trigger reliability**: a vague `description` causes the model to miss the skill or fire it wrongly — the central failure mode. Test triggering with `[[Evals]]`.
- **Security surface**: bundled scripts execute agent-side; treat every skill as reviewable, permission-gated code (`[[Sandboxed Execution]]`, `[[Secrets Isolation]]`).
- **Discovery cost**: many descriptions crowd base context; prune unused skills.
- **Vendor formats differ**: `[[Claude Skills]]` vs. `[[Codex Skills]]` are not yet interchangeable.

## References
- [Anthropic Claude Code subagents](https://code.claude.com/docs/en/sub-agents)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
