---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Shared IDE Concepts"
importance: "Less Important"
tags:
  - ai-architecture
  - ide-agents
  - editor-context
---

# Editor-State Synchronization

> [!abstract]
> Editor-State Synchronization is the mechanism that keeps the model's view of the workspace consistent with the live editor: open tabs, cursor position, current selection, unsaved buffer contents, active terminal, and language-server diagnostics. It is the ambient, real-time context channel — distinct from the static `[[Repository Instructions]]` layer — that makes `[[Inline Chat]]` and `[[Agent Mode]]` operate on what the developer is *actually* looking at.

## Architectural Core
The IDE host maintains a live snapshot of editor state and injects a filtered slice of it into each AI turn. The subtlety is *dirty state*: an agent must reason over the unsaved buffer, not the on-disk file, or its edits will conflict. So the sync layer arbitrates between buffer and filesystem, tracks which files the agent has already read this turn (to avoid re-injecting), and reconciles concurrent human edits during a long `[[Agent Mode]]` run. It feeds three consumers: the prompt (as context), the tool layer (as read targets), and `[[AI Diagnostics]]` (mapping model output back to line ranges). This is the plumbing beneath `[[Workspace Indexing]]` freshness — save events flow through here to trigger re-index.

## Implementation & Orchestration
Architects rarely configure this directly, but they must understand its guarantees when building on `[[MCP Tools Inside IDEs]]` or a `[[Custom Agents|custom agent]]`: an MCP tool that writes a file bypasses the buffer and can desync the editor.

```text
turn context = {
  activeFile, selection, cursor,
  openTabs[], dirtyBuffers{path: content},
  diagnostics[], activeTerminal
}
```

The correct pattern is to route agent edits through the host's edit API (which updates the buffer) rather than raw filesystem writes, keeping the human's view and the model's view coherent.

> [!tip]
> For scaling long-running agents, sync integrity is a correctness property, not a nicety: a `[[Multi-File Refactoring]]` that reads stale buffers while a human types will produce merge conflicts or clobber unsaved work. Treat the buffer as the source of truth mid-session and reconcile to disk at `[[Checkpoint, Rollback & Resume|checkpoints]]`.

## Design Trade-offs
- Benefit: the model reasons over live intent, not a stale snapshot; edits land cleanly.
- Cost: continuous state marshalling adds overhead; large open-tab sets inflate `[[Context Window Budgeting|context]]`.
- Failure mode: filesystem-level tool writes desync the buffer, silently discarding unsaved edits — prefer host edit APIs.
- Concurrency hazard: human + agent editing the same buffer needs conflict arbitration.

## References
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
