---
url: https://github.com/charmbracelet/crush
title: "Crush — Charmbracelet's terminal coding agent"
author: Charmbracelet
date_fetched: 2026-12-13
date_published: 2026-12-13
topics:
  - coding-agents-and-frameworks
  - agent-architecture
---

Charmbracelet's Crush is an open-source (FSL-1.1-MIT) terminal-based coding agent written in Go — "your tools, your code, and your workflows, wired into your LLM of choice." It runs any OpenAI-, Anthropic-, Bedrock-, Vertex-, or OpenRouter-compatible model, lets you switch models mid-session while preserving context, and runs multiple sessions per project. Model listings are community-maintained in a separate repo (Catwalk), and Charm sells its own provider, Hyper, built on open-weight models.

Feature surface: LSP integration for code intelligence (definitions, references, call hierarchy, rename, diagnostics as tools), MCP support over http/stdio/sse including Claude Channels-style push events into a live session, plugins via Bash scripts, skills, and hooks. It ships everywhere — macOS, Linux, Windows, the BSDs, even Android — and has a client/server mode with an HTTP API so the TUI is just one frontend.

Under the hood (155k+ lines of Go): a `coordinator` in `internal/agent` orchestrates turns over Charm's own `fantasy` LLM SDK; a rich fixed toolset in `internal/agent/tools` (bash, edit/multiedit, grep/rg, LSP tools, fetch, background jobs); read-only vs write subagent variants gated by plan mode; a careful compaction subsystem (`internal/compaction`) that keeps a verbatim recent tail and summarises the rest; loop detection over tool-call signatures; hook-based permission pre-approval; and a sqlc-generated SQLite persistence layer for sessions, messages, and files.
