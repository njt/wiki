---
url: https://melboucierayane.com/courses/persistent-agents
title: "Persistent AI Agents: Engineering the Harness That Outlives Every Session"
author: Mel Boucierayne
date_fetched: 2026-12-27
date_published: 2026 (autumn 2026 framing)
topics:
  - agent-architecture
  - personal-agents
---

A free, code-free, eight-module course (36 lessons) on **persistent agents** — agents that keep working when their user leaves — filed as a theory-first design curriculum. Its central move is to define the problem: a language model keeps nothing between two calls, so everything that remembers, wakes, and decides to ask first lives in the *harness*, the program around the model.

The course grounds itself in the autumn 2026 wave of consumer persistent agents: Meta's Muse (works on after the app closes), OpenAI's Dots (each agent runs on its own cloud computer), and Anthropic's Claude Duet (writes to you first, asks before emailing or paying). It then builds agent architecture in eight steps, each adding one capability: durable harness state, atomic writes and file locks for the agent's single state file, cross-session context that survives model swaps and long histories, durable execution after crashes, background subagents that outlive a turn, durable approvals for human-in-the-loop across restarts, self-waking agents on standing goals, and unattended operation with remote approval.

Pedagogically it follows one invented online shop over five months of the agent's life; each lesson opens on "a day when something goes wrong" and asks you to guess why. Prerequisites are deliberately minimal (file, folder, program — no programming). Security is acknowledged as the biggest gap: "A real agent needs more than that, above all to be secure and not only efficient," with those lessons promised later.
