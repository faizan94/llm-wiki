# 🧠 LLM & Agentic Engineering Wiki

A production-grade knowledge base on LLM development, agent architecture, retrieval/memory systems, and the major tooling ecosystems — Claude, IDE-native agents, OpenAI, and local/open-weight models.

Built as an [Obsidian](https://obsidian.md) vault. Every concept is an **atomic note** cross-linked throughout the vault. Shared concepts (e.g. `AGENTS.md`, `Model Context Protocol`, `Ollama`) have a single canonical note linked from every ecosystem that references them.

---

## 📖 How to Use

1. [Download Obsidian](https://obsidian.md/download) (free)
2. Clone or download this repository
3. Open Obsidian → **Open folder as vault** → select the repo folder
4. Start at [LLM Wiki Home.md](LLM%20Wiki%20Home.md) — the master Map of Content (MOC)

> The vault works as plain Markdown too. All notes are readable in any editor or on GitHub.

---

## 🗂️ Structure

### 01 · General LLM Concepts

Core concepts applicable across all ecosystems.

| Section | Topics |
| --- | --- |
| **1.1 Context & Instructions** | `AGENTS.md`, `CLAUDE.md`, `copilot-instructions.md`, Cursor rules, `llms.txt`, Prompt Files, Reusable Skills, Context Compaction/Budgeting |
| **1.2 Knowledge, Retrieval & Memory** | RAG, Vector DBs, Embeddings, Semantic/Hybrid Search, Knowledge Graphs, GraphRAG, Episodic/Semantic/Procedural/Working Memory |
| **1.3 Agent Design Patterns** | ReAct Loop, Plan-and-Execute, Reflection, Multi-Agent, Specialist Subagents, Critic Loop, Human-in-the-Loop, Checkpoint/Rollback |
| **1.4 Automation & Execution** | MCP, Code Execution Sandboxes, Browser Automation, CI/CD Agents, Git-as-Memory, AutoResearch, Test-Driven AI Loops |
| **1.5 Reliability, Validation & Safety** | Evals, JSON Schema Outputs, Pydantic/Zod, Prompt Injection Defense, Sandboxed Execution, Agent Tracing, Approval Policies |
| **1.6 Model & Infrastructure** | Model Routing/Fallback, Prompt Caching, Quantization, vLLM, Ollama, OpenAI-Compatible APIs, Cost/Latency/Quality |

### 02 · Claude Ecosystem

Deep-dive on Anthropic's Claude and Claude Code.

- **2.1 Claude Project Context** — `CLAUDE.md` hierarchy, `.claude` rules, Auto Memory, Context Compaction, Permission Modes
- **2.2 Claude Automation** — Claude Code CLI, Headless Usage, Subagents, Hooks, Skills, MCP Servers, Computer Use

### 03 · IDE Ecosystems

Agent capabilities inside coding environments.

- **3.1 Shared IDE Concepts** — common patterns across IDEs
- **3.2 Cursor** — Cursor rules, Agent mode, MCP integration
- **3.3 GitHub Copilot & VS Code** — Copilot instructions, agent skills, prompt files, coding agent
- **3.4 Windsurf, Devin & Cascade** — Cascade memory, Devin tasks, deep-code agents
- **3.5 JetBrains** — AI Assistant, JetBrains AI features
- **3.6 Local & Open Coding Tools** — Aider, Continue.dev, local-model coding agents

### 04 · OpenAI Ecosystem

- **4.1 Coding & Agent Surfaces** — Codex CLI, ChatGPT Canvas, coding agents
- **4.2 APIs & Agent Architecture** — Assistants API, Responses API, OpenAI Agents SDK, function calling
- **4.3 ChatGPT Product Extensions** — Custom GPTs, memory, plugins, operator/user tiers

### 05 · GLM & Local Open-Weight

- **5.2 Local Model Execution** — Ollama, LM Studio, llama.cpp, llama-server
- **5.3 Open-Source Agent Frameworks** — LangChain, LangGraph, AutoGen, CrewAI, smolagents, PydanticAI

---

## Priority Legend

> 🔴 **Very Important** — core architecture, learn/deploy first  
> 🟡 **Good to Have** — high-leverage specialization  
> ⚪ **Less Important** — surface-specific or niche

---

## 📄 License

This work is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).

You are free to share and adapt this material for any purpose, including commercially, as long as you give appropriate credit.

**Author:** Faizan Khan
