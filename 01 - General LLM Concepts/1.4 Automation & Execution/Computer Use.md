---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Automation & Execution"
importance: "Less Important"
tags:
  - ai-architecture
  - automation
  - agent-patterns
---

# Computer Use

> [!abstract]
> Computer Use is the generic pattern of giving a vision-capable model control of a full desktop through
> screenshots plus synthetic mouse/keyboard events, so it can operate *any* GUI application — not just a
> browser — the way a human would. It is the maximally general fallback for automation: where no API and
> no DOM exist, pixels and clicks still do.

## Architectural Core
The loop is a closed perception-action cycle over raw screen state: **screenshot → model reasons about
pixels → emits an action** (`mouse_move`, `left_click`, `type`, `key`, `scroll`) → the OS executes it →
new screenshot. The model must ground abstract intent ("submit the form") into precise screen
coordinates, which is the hard part — it demands accurate spatial reasoning and is why computer use is
slower and more error-prone than the structured `[[Browser Automation]]` it generalizes. State lives in
the OS itself (open windows, focus, clipboard), making the environment fully stateful and only partially
observable through the current frame.

## Implementation & Orchestration
Computer use is exposed as a small, fixed tool schema plus a display of known resolution; the host runs
a loop that screenshots, sends the image to the model, and executes the returned action.

```python
while not done:
    img = display.screenshot()
    action = model.act(goal, image=img)          # returns e.g. {"type":"left_click","x":812,"y":344}
    display.dispatch(action)                       # OS injects the event
```

Always run the controlled desktop inside a disposable VM / `[[Code Execution Sandboxes|sandbox]]` — a
model with unrestricted mouse control is a broad attack surface. Downscale screenshots to a fixed grid
to keep `[[Context Window Budgeting|token cost]]` bounded, gate irreversible actions behind
`[[Approval Policies]]`, and treat on-screen text as untrusted per `[[Prompt Injection Defense]]`.

> [!warning]
> A screen-driving agent can be hijacked by adversarial content *rendered on screen* (a crafted email,
> a webpage) into taking destructive actions. Isolate the environment, restrict it to non-sensitive
> accounts, and keep `[[Human-in-the-Loop Escalation]]` on high-impact steps.

## Design Trade-offs
- **Generality vs. reliability**: works on anything, but coordinate grounding fails often — expect
  retries and verification loops.
- **Latency & cost**: every step is a full vision inference on an image; among the most expensive
  automation modes per action.
- **Prefer cheaper tiers first**: reach for an API, then `[[Browser Automation]]`, then Computer Use
  only when nothing structured is available.

Concrete implementations: `[[Claude Computer Use]]` and OpenAI's `[[Computer Use|computer-use]]` tool
surfaced in the `[[Agents SDK]]`.

## References
- [Anthropic Computer Use](https://docs.claude.com/en/docs/build-with-claude/computer-use)
- [OpenAI computer use tool](https://platform.openai.com/docs/guides/tools-computer-use)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
