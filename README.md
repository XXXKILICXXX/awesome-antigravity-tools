# Awesome Antigravity Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![Validate](https://github.com/XXXKILICXXX/awesome-antigravity-tools/actions/workflows/validate.yml/badge.svg)](https://github.com/XXXKILICXXX/awesome-antigravity-tools/actions/workflows/validate.yml) [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

> A curated, high-signal directory of **MCP servers, `SKILL.md` packs, context-engineering utilities, memory systems, and lightweight CLI tools** for **Google Antigravity** and modern AI coding agents (Claude Code, Cursor, Windsurf, Codex).

**PRs welcome!** Have a useful MCP server, skill, theme, or workflow? See [CONTRIBUTING.md](CONTRIBUTING.md) and submit a PR to get listed.

---

## Contents

- [Context Engineering & Token Optimization](#context-engineering--token-optimization)
- [MCP Servers](#mcp-servers)
- [Agent Skills (`SKILL.md`) & Workflows](#agent-skills-skillmd--workflows)
- [Persistent Memory & Second Brains](#persistent-memory--second-brains)
- [Lightweight CLI Tools for AI Agents](#lightweight-cli-tools-for-ai-agents)
- [Local LLM & Inference Runners](#local-llm--inference-runners)
- [Token-Saving Playbook (Quick Reference)](#token-saving-playbook-quick-reference)

---

## Context Engineering & Token Optimization

Tools that shrink context windows, map codebases before reading files, and stop AI agents from burning quota.

- [RepoXRay](https://github.com/XXXKILICXXX/repoxray) — Zero-dependency WizTree-style token treemap, dependency flow graph, auto `.claudeignore`/`.cursorignore` generator, 75–98% compressed `--llm-map`, and built-in MCP server (`repoxray --mcp`).
- [Repomix](https://github.com/yamadashy/repomix) — Pack an entire repository into a single AI-friendly XML/Markdown file with token counts.
- [Gitingest](https://github.com/coderamp-labs/gitingest) — Turn any Git repository into a prompt-friendly text digest for LLMs.
- [Code2Prompt](https://github.com/mufeedvh/code2prompt) — Fast Rust CLI that converts codebases into structured LLM prompts with Handlebars templates.
- [Awesome Context Engineering](https://github.com/Meirtz/Awesome-Context-Engineering) — Research papers, guides, and production patterns for context engineering.

---

## MCP Servers

Model Context Protocol servers that plug directly into Antigravity, Claude Desktop, Cursor, and Windsurf.

- [Model Context Protocol Servers (Official)](https://github.com/modelcontextprotocol/servers) — Reference MCP implementations for filesystem, Git, GitHub, Postgres, Fetch, and Memory.
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) — The largest community directory of MCP servers across every category.
- [Context7](https://github.com/upstash/context7) — Up-to-date, version-specific library documentation injected straight into LLM prompts.
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) — Official Microsoft browser automation MCP using structured accessibility snapshots instead of screenshots.
- [GitHub MCP Server](https://github.com/github/github-mcp-server) — Official GitHub MCP for PR reviews, issues, Actions debugging, and repo automation.
- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) — Inspect DOM, console logs, network requests, and performance traces directly from your agent.
- [Supabase MCP](https://github.com/supabase-community/supabase-mcp) — Manage Postgres schemas, migrations, logs, and Edge Functions from AI IDEs.
- [Windows-MCP](https://github.com/CursorTouch/Windows-MCP) — Lightweight Windows desktop automation MCP built on native UI Automation.
- [Altworthy](https://github.com/robertkeus/altworthy-mcp) — Compare up to four alternatives to a Big Tech service by price, license and ownership.

---

## Agent Skills (`SKILL.md`) & Workflows

Composable Markdown skill packs and discipline frameworks that work across Antigravity, Claude Code, Cursor, and Codex.

- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code) — Curated skills, slash commands, hooks, plugins, and agent workflows.
- [Agentic Awesome Skills](https://github.com/sickn33/agentic-awesome-skills) — Thousands of reusable `SKILL.md` modules with local catalog discovery.
- [Awesome GameDev Agent Skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) — Specialized agent skills for Godot, Unity, Unreal, Phaser, and Three.js.
- [Awesome AI Plugins](https://github.com/hashgraph-online/awesome-ai-plugins) — Cross-agent plugin catalog covering Antigravity, Claude Code, Codex, and Gemini CLI.
- [Awesome Antigravity Plugins](https://github.com/biTQ-m/awesome-antigravity-plugins) — Community directory of Antigravity UI sidecars, MCP bundles, and marketplace extensions.

---

## Persistent Memory & Second Brains

Stop re-explaining your architecture and preferences every morning.

- [Mem0](https://github.com/mem0ai/mem0) — Universal persistent memory layer for AI agents with semantic retrieval.
- [Letta (formerly MemGPT)](https://github.com/letta-ai/letta) — Stateful AI agent framework with hierarchical long-term memory.
- [Graphiti](https://github.com/getzep/graphiti) — Temporally-aware knowledge graphs for dynamic AI agent memory.
- [Obsidian](https://obsidian.md) — Local-first Markdown vault widely used as a human-readable AI second brain.

---

## Lightweight CLI Tools for AI Agents

Ultra-fast, low-RAM tools that make agent shell calls 10x faster and cheaper.

- [ripgrep (`rg`)](https://github.com/BurntSushi/ripgrep) — Blazing-fast recursive regex search that respects `.gitignore`.
- [fd](https://github.com/sharkdp/fd) — Simple, fast, user-friendly alternative to `find`.
- [uv](https://github.com/astral-sh/uv) — Extremely fast Python package & project manager (`uvx` runs MCP servers with zero manual venv setup).
- [gh (GitHub CLI)](https://github.com/cli/cli) — Scriptable PRs, releases, issues, and Actions straight from the terminal.
- [jq](https://github.com/jqlang/jq) — Lightweight command-line JSON processor for trimming noisy API responses before feeding them to an LLM.
- [lazygit](https://github.com/jesseduffield/lazygit) — Fast terminal UI for Git workflows.

---

## Local LLM & Inference Runners

- [Ollama](https://github.com/ollama/ollama) — Run open-weight LLMs locally with a single command.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) — High-efficiency C/C++ inference engine for CPU and GPU environments.
- [vLLM](https://github.com/vllm-project/vllm) — High-throughput serving engine for production open-source LLMs.

---

## Token-Saving Playbook (Quick Reference)

1. **Map before reading:** Run a compressed repo map (`repoxray . --llm-map` or `repomix`) at the start of a new chat instead of reading 20 raw files.
2. **Disable idle MCP servers:** Every enabled MCP server injects its tool schemas into *every* turn. Keep `on-demand` servers off until needed.
3. **Maintain `.claudeignore` / `.cursorignore`:** Exclude lockfiles, generated HTML/bundles, `dist/`, `node_modules/`, and large JSON fixtures.
4. **Compact at phase boundaries:** Run `/compact` (or start a fresh chat backed by a persistent session handoff note) once a major milestone finishes.
5. **Prefer UI Automation / DOM snapshots over screenshots:** Structured accessibility trees use ~300 text tokens vs. ~5,000–15,000 vision tokens per step.

---

## Contributing

Contributions are welcome! Read [CONTRIBUTING.md](CONTRIBUTING.md) and open a Pull Request.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)
To the extent possible under law, all copyright and related rights to this work are waived under [CC0 1.0 Universal](LICENSE).
