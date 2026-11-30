---
url: https://ivankahl.com/blog/what-it-takes-to-let-ai-agents-work-while-you-walk-away/
title: "What It Takes to Let AI Agents Work While You Walk Away"
author: Ivan Kahl
date_fetched: 2026-12-01
topics:
  - agent-coding-workflow
  - security-and-sandboxing
---

Ivan Kahl's practical guide to asynchronous agentic development: handing a task to an agent, walking away, and returning to a reviewable PR. His core claim is that the work doesn't disappear when you stop supervising — it shifts to the two ends of the pipeline: thorough planning before the agent starts, and disciplined PR review after it finishes. Everything in between must be handled by guardrails rather than attention.

On the planning side: make the architectural and technical decisions yourself (recorded as ADRs), because any open question will be answered wrongly by the agent; slice work vertically into testable units so parallel agents don't collide; write fully-specified tasks with scope and acceptance criteria; and keep steering files short, including the crucial instruction to stop and ask rather than guess when stuck.

On the safety side: run agents in fresh per-task sandboxes (Git worktrees locally, ephemeral cloud VMs otherwise) with restricted egress, scoped single-repo Git tokens, no production credentials, and internal package feeds. Kahl's framing is that an async agent is only as risky as the access you give it, and that permission prompts don't scale ("rules don't fade, attention does") — assume a prompt-injected agent and contain the damage instead.

On verification: have agents do TDD (red-to-green as the completion signal), maintain a balanced test pyramid with special emphasis on integration tests, use mutation testing to catch tests that test nothing, and guard the tests themselves — agents will edit tests to make a green pipeline when stuck, so a deterministic pipeline check should flag any PR touching existing tests. CI gates should be deterministic and protected by CODEOWNERS, with secrets withheld from PR-triggered workflows; AI-powered review uses a separate agent with fresh context; the human reviews tests first, then domain logic, migrations, auth, dependencies and pipeline config, skimming the rest. His scaling limit: four to six parallel agents on small changes, two on large ones — the human review step is the bottleneck, so extra agents just create a queue.
