---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "GitHub Copilot & VS Code"
importance: "Less Important"
tags:
  - ai-architecture
  - copilot
  - prompt-files
---

# Copilot Prompt Files

> [!abstract]
> Copilot Prompt Files (`*.prompt.md` under `.github/prompts/`) package a reusable, parameterizable task recipe — a complete instruction plus optional tool and mode metadata — that a developer invokes on demand rather than having it load on every request. They are Copilot's implementation of the generic `[[Prompt Files]]` pattern and the on-demand counterpart to always-on `[[VS Code Custom Instructions]]`.

## Architectural Core
Where `[[copilot-instructions.md]]` and `[[Copilot .instructions.md Files]]` are *ambient* context injected automatically, a prompt file is *invoked*: it is a stored, versioned prompt the user calls by name (e.g. `/generate-migration`), at which point its body becomes the turn's primary instruction. Frontmatter can pin a `mode` (chat vs. agent), a target model, and a tool set. Architecturally it decouples the reusable procedure from the ambient guardrails — the guardrails constrain *how*, the prompt file specifies *what to do now* — making it the editor-native unit of `[[Procedural Memory]]`.

## Implementation & Orchestration
Author one file per recurring task and parameterize the variable parts:

```markdown
---
mode: agent
tools: ["search", "editFiles"]
---
Generate a new append-only migration for ${input:tableName}.
Follow the DB rules in the repository instructions. Never edit shipped migrations.
```

Invoke it from Agent Mode so it runs against a `[[Copilot Custom Agents|custom agent]]` with the right tool allowlist, and let it inherit subsystem rules from matching `[[File-Pattern Instructions]]`. Prompt files pair naturally with `[[Test-Driven AI Loops]]` — one prompt writes the test, another implements against it.

> [!tip]
> For scaling, prompt files turn tribal "here's the incantation" knowledge into version-controlled, reviewable assets. Treating them as code — PR'd, linted, referenced from `[[AGENTS.md]]` — is what keeps agent behavior reproducible across a team instead of living in individuals' chat history.

## Design Trade-offs
- On-demand precision vs. discoverability: a prompt file no one remembers to invoke has zero effect, unlike ambient `[[Repository Instructions]]`.
- Parameter surfaces add power but also failure modes when required inputs are omitted.
- Overlap with `[[Copilot Custom Agents]]`: decide whether a workflow is a *persona* (agent) or a *procedure* (prompt) to avoid duplicating logic.

## References
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
