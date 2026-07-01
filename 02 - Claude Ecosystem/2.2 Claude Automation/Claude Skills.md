---
author: Faizan Khan
ecosystem: "Claude Ecosystem"
category: "Claude Automation"
importance: "Good to Have"
tags:
  - ai-architecture
  - agent-patterns
  - claude-code
---

# Claude Skills

> [!abstract]
> Claude Skills are folders of instructions, scripts, and resources that `[[Claude Code]]` loads
> on-demand when a task matches the skill's description — packaging procedural know-how the model would
> otherwise lack. They are Anthropic's implementation of `[[Reusable Agent Skills]]`: composable,
> model-invoked capabilities that extend the agent without bloating the base system prompt.

## Architectural Core
A skill is a directory containing a `SKILL.md` with YAML frontmatter (`name`, `description`) plus body
instructions, alongside optional bundled scripts and reference files. The mechanism is **progressive
disclosure**: at session start only the name and description enter context; when the model judges a task
relevant, it loads the full `SKILL.md`, and only then pulls in bundled files or executes bundled scripts.
This tiered loading is a deliberate `[[Context Window Budgeting]]` strategy — a large capability library
costs only a few tokens per skill until actually invoked.

Functionally a skill is `[[Procedural Memory]]` made executable: the "how-to" for a recurring workflow
(fill a PDF form, apply a migration convention, run a release) captured once and reused across sessions
and machines. Where `[[Claude Slash Commands]]` are *user*-triggered, skills are *model*-triggered by
relevance.

## Implementation & Orchestration
Author a skill as a self-describing folder; the description is the routing contract:

```markdown
---
name: pdf-forms
description: Fill, extract, and flatten PDF form fields. Use when a .pdf with form fields is involved.
---
# PDF Forms
To fill a form: run `scripts/fill.py --in <pdf> --data <json>`...
```

Skills compose with `[[Claude Subagents]]` (a specialist can carry its own skills), `[[Claude MCP
Servers]]` (skills often orchestrate MCP tools), and `[[Claude Hooks]]`. Ship them in `.claude/skills/`
so they version with the repo and load identically in `[[Claude Code Headless Usage]]`.

> [!tip]
> Progressive disclosure decouples *capability breadth* from *context cost*: you can register dozens of
> skills and pay for only the ones a given task triggers. This is the same economy that lets
> `[[Tool Search]]` scale MCP fabrics — index cheaply, load lazily — and it is what keeps a
> capability-rich agent from drowning its own prompt.

## Design Trade-offs
- **Routing precision**: skills fire on description match, so vague descriptions cause missed or spurious loads.
- **Trust surface**: bundled scripts execute with the agent's permissions — vet them like any dependency (`[[Sandboxed Execution]]`).
- **Overlap**: skills, slash commands, and subagents can blur; reserve skills for reusable *procedures*, not one-off prompts.
- **Drift**: bundled scripts rot against changing tooling; test skills as part of CI.

## References
- [Claude Skills (Agent Skills)](https://code.claude.com/docs/en/skills)
- [Anthropic: equipping agents with skills](https://www.anthropic.com/news/skills)
- [Claude Code overview](https://code.claude.com/docs/en/overview)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
