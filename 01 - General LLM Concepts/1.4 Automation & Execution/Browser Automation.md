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

# Browser Automation

> [!abstract]
> Browser automation gives an agent a controllable web surface — a headless or headful Chromium driven
> via CDP/Playwright — so it can navigate, read the DOM/accessibility tree, fill forms, and click through
> flows that have no API. It is the pragmatic bridge between LLM reasoning and the long tail of web apps
> that expose no machine interface.

## Architectural Core
The core loop is **perceive → decide → act → observe** over a live page. Perception can be
*structured* (serialized DOM or the accessibility tree, cheap and token-efficient) or *visual*
(screenshots for a vision model, the mechanism `[[Computer Use]]` generalizes). The agent emits actions
against selectors or coordinates — `click`, `type`, `navigate`, `waitForSelector` — and the observation
is the updated page state. Unlike a raw `[[Code Execution Sandboxes|sandbox]]`, the environment is
inherently stateful (cookies, session, SPA client state) and adversarial (dynamic DOMs, anti-bot
challenges, non-determinism), which pushes robust designs toward the accessibility tree plus explicit
wait conditions rather than pixel-matching.

## Implementation & Orchestration
Expose the browser as a tool namespace, usually over `[[Model Context Protocol|MCP]]`, so any host can
drive it. Run the browser inside a `[[Code Execution Sandboxes|sandbox]]` with egress controls, and
snapshot the accessibility tree instead of the full DOM to keep observations within
`[[Context Window Budgeting]]`.

```python
page.goto(url, wait_until="networkidle")
tree = page.accessibility.snapshot()      # compact, role-labeled → cheap tokens
agent.observe(tree); action = agent.decide()
page.get_by_role(action.role, name=action.name).click()
```

Prefer role/name locators over brittle XPath; add ret/backoff on `waitForSelector`; and treat any page
content as untrusted input under `[[Prompt Injection Defense]]` — a webpage can inject instructions the
model will otherwise follow.

> [!tip]
> For data-engineering pipelines, browser agents shine at *self-healing scrapers*: instead of hardcoded
> selectors that break on redesign, the agent re-derives the path from the accessibility tree each run.
> Cache the derived selectors and only fall back to the LLM on failure — you get resilience without
> paying model latency on every extraction.

## Design Trade-offs
- **Latency & cost**: a vision-driven click loop is slow and token-heavy; DOM/AX-tree loops are 5–20×
  cheaper — prefer them unless the target is canvas-rendered.
- **Flakiness**: dynamic SPAs and anti-bot walls make runs non-deterministic; budget retries and
  `[[Human-in-the-Loop Escalation]]` for CAPTCHAs.
- **Security**: an authenticated browser session is a powerful credential; scope it with
  `[[Tool Permission Boundaries]]` and `[[Secrets Isolation]]`.
- **Maintenance**: still more brittle than an API — use only where no API exists.

Related surfaces: `[[Computer Use]]` (full-desktop generalization), `[[Web Search Tool]]`, and
`[[Claude Computer Use]]`.

## References
- [Playwright documentation](https://playwright.dev/docs/intro)
- [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/)
- [Anthropic Computer Use](https://docs.claude.com/en/docs/build-with-claude/computer-use)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
