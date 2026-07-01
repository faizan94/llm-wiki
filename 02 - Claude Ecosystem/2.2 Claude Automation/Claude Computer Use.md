---
author: Faizan Khan
ecosystem: "Claude Ecosystem"
category: "Claude Automation"
importance: "Less Important"
tags:
  - ai-architecture
  - automation
  - claude-code
---

# Claude Computer Use

> [!abstract]
> Claude Computer Use is Anthropic's tool-use capability that lets a Claude model operate a graphical
> desktop — taking screenshots, moving the cursor, clicking, and typing — to drive software that exposes
> no API. It is the Anthropic implementation of `[[Computer Use]]`: a perception-action loop over pixels
> that turns any GUI into an automatable surface for agents.

## Architectural Core
Computer Use is delivered as a set of Anthropic-defined tools (`computer`, plus `text_editor` and
`bash`) rather than a separate model. The agent operates a tight `[[ReAct Loop]]`: request a
**screenshot**, the model reasons over the rendered image, emits a low-level action (`left_click` at
(x,y), `type`, `key`, `scroll`), the harness executes it, and a fresh screenshot closes the loop. State
lives entirely in the *observed pixels* — there is no DOM or accessibility contract — which is what makes
it universal across native apps and equally brittle to layout change.

This sits alongside `[[Browser Automation]]` (which uses structured DOM access where available) as the
last-resort automation tier, and pairs with `[[Code Execution Sandboxes]]` because a model driving a real
desktop must be confined.

## Implementation & Orchestration
Provision a controllable virtual display (Anthropic ships a reference Docker image), expose the computer
tools, and drive the loop:

```
loop:
  screenshot() ─► model reasons over image
        ─► action: left_click(512, 380) | type("q3 report") | key("Return")
        ─► screenshot()  # verify effect, repeat until goal met
```

Sandbox the display, restrict network egress, and gate destructive actions behind `[[Approval Policies]]`
and `[[Human-in-the-Loop Escalation]]`. Every action should stream into `[[Tool-Call Audit Logs]]` and
`[[Agent Tracing]]`, and permissions should be bounded by `[[Tool Permission Boundaries]]`.

> [!warning]
> A pixel-driven agent reading arbitrary on-screen content is a prime `[[Prompt Injection Defense|prompt
> injection]]` target — a crafted webpage or dialog can hijack the loop. Never grant it credentials or
> irreversible-action rights without a human gate, and confine it to a `[[Sandboxed Execution|sandbox]]`.

## Design Trade-offs
- **Universality vs. reliability**: works on any GUI, but screenshot-and-click is slow and fragile to UI drift.
- **Latency/cost**: every step ships a full image into context — high token and wall-clock cost per action.
- **Safety**: broad desktop control is high blast-radius; demands strict sandboxing and approval gates.
- **Prefer alternatives**: use an `[[Model Context Protocol|MCP]]` tool or API when one exists; reserve Computer Use for the API-less long tail.

## References
- [Anthropic Computer Use](https://docs.anthropic.com/en/docs/build-with-claude/computer-use)
- [Anthropic computer-use quickstart](https://github.com/anthropics/anthropic-quickstarts)
- [Claude tool use overview](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
