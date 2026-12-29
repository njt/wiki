---
url: https://chord.xerus.ai/docs
title: "Chord Documentation"
author: Xerus Labs (Chord team)
date_fetched: 2026-12-29
date_published: unknown (current docs)
topics:
  - coding-agents-and-frameworks
  - agent-orchestration
---

Chord is a desktop app (macOS Apple silicon, Windows x64, Linux x64) that wraps the coding agent CLIs you already use — Claude Code, Codex, Qwen Code, OpenCode, GitHub Copilot, Goose as native chat; twenty-plus others in embedded terminals — and organises the work around them. The organising object is the **work item**: one piece of work that binds a Git branch, agent sessions, documents, linked tickets and the pull request together. Agents work in **lanes**, each a Git worktree on its own branch, so parallel sessions never overwrite each other's files.

The orchestration layer is the interesting part. Lanes get per-worktree setup/run/test/teardown scripts with per-lane port blocks (`CHORD_PORT`, `CHORD_LANE_ID`), or a **Solo** mode where one lane at a time runs in the repo's real folder with others queueing behind it — a pragmatic answer to the fact that some stacks (fixed ports, Docker Compose) can't be parallelised. Conversations can be **forked at any turn** (to a new tab, or to a new worktree capturing the files as they were), reset, or imported from sessions started outside Chord. Run scripts live in a committed `.chord.json` team file, and scripts from the repo ask before they run.

The team layer is where Chord differs from solo harnesses. Work items and documents sync so teammates can watch chat, diffs and agent sessions live (though only the author's machine holds the checkout). Teammates with **Can edit** can drive your agent — prompt it, interrupt it, approve its permission requests — with their answers reaching your machine as if you had clicked. Documents support multiplayer co-editing with the agent itself, and track **drift**: when an agent writes a doc from repo files, changes to those source files mark it **Out of date**. A **Needs you** queue aggregates permission requests, plans, review requests and mentions; **Team Pulse** generates AI summaries of what each teammate is working on, billed to your own OpenRouter key.

Notably privacy-split: repos, agent runtimes, credentials and session history stay local; work items, documents and shared git state sync to Chord's servers. Agent providers bill the user directly — Chord's seats (free to 5, Pro to 50, Custom above) are charged separately.
