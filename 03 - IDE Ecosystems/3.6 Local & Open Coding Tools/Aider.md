---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Local & Open Coding Tools"
importance: "Good to Have"
tags:
  - ai-architecture
  - local-coding
  - git
---

# Aider

> [!abstract]
> Aider is a terminal-native pair-programming agent that treats the git repository as its primary state store: it builds a lightweight **repo-map** to give the model whole-codebase awareness cheaply, applies changes as structured **search/replace diffs**, and auto-commits every edit as a discrete, revertable git commit. Its design optimizes for token economy on large repos and for a fully auditable, rollback-friendly edit history rather than for an IDE GUI.

## Architectural Core
Aider's central abstraction is the **repo-map**: instead of stuffing entire files into context, it parses the codebase with tree-sitter to extract top-level symbols (functions, classes, signatures) and ranks them by a PageRank-style graph over symbol references. Only the most relevant map slices plus the explicitly added files enter the prompt, so a 500k-LOC repo is projected into a bounded, cache-friendly context. This is a pragmatic cousin of full `[[Codebase Knowledge Graphs]]` — a symbol graph used for *retrieval targeting*, not persisted as a queryable store.

State lives in git. Every accepted edit is committed with an LLM-authored message, making the repo itself the durable memory layer — a concrete instance of `[[Git-as-Memory]]`. Control flow is a tight request/response loop: the model returns unified or search/replace diff blocks, Aider validates them against on-disk file contents, applies them, runs optional lint/test hooks, and commits. Mismatched diffs trigger a self-correction round rather than a blind overwrite.

## Implementation & Orchestration
Aider is model-agnostic over any `[[OpenAI-Compatible Local Endpoints|OpenAI-compatible endpoint]]`, so it slots onto `[[Ollama]]`, `[[vLLM]]`, or a hosted API identically. This makes it a natural front-end for `[[Local Model Routing]]` — a strong model for architecture edits, a cheap local model for mechanical refactors.

```bash
# Point Aider at a local vLLM/Ollama OpenAI-compatible server
export OPENAI_API_BASE=http://localhost:8000/v1
aider --model openai/qwen2.5-coder-32b \
      --edit-format diff \
      --auto-commits --lint --test-cmd "pytest -q"
```

Repo-level conventions (style, constraints) load from a `CONVENTIONS.md` referenced via `.aider.conf.yml`, which functions as its `[[Repository Instructions]]` surface. Aider is scriptable headlessly (`--message`, `--yes`) for `[[Git-Integrated Coding Agents|git-integrated]]` CI loops, and can consume tools over the `[[Model Context Protocol]]`.

> [!tip]
> The repo-map is the scaling lever: it decouples context cost from repo size. On a monorepo, feeding whole directories blows the context budget and degrades attention; a ranked symbol map keeps per-call tokens roughly constant, which is what makes local/quantized models viable for large-codebase editing.

## Design Trade-offs
| Axis | Aider | GUI agent (e.g. Cline) |
| --- | --- | --- |
| Context strategy | Ranked repo-map (bounded) | Often full-file / manual |
| State | Git commits (auditable) | Session + git |
| Interface | Terminal / headless | IDE panel |
| Best for | Large repos, scripted loops | Interactive in-editor work |

- Diff-format editing fails when a weak model emits diffs that don't match on-disk text; smaller local models raise the retry rate and burn tokens.
- Auto-commit granularity is a double edge: pristine history, but noisy — squash before PR.
- Repo-map staleness after large moves needs a re-index; see `[[Cline]]` and `[[OpenHands]]` for alternative context strategies.

## References
- [Aider docs](https://aider.chat/docs/)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Ollama API](https://docs.ollama.com/api/introduction)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
