---
url: https://github.com/McFredward/TableTop-Beamer
title: "TableTop Beamer"
author: McFredward
date_fetched: 2026-12-13
date_published: 2026-12 (v2.2.1)
topics:
  - personal-agents
  - agent-architecture
---

TableTop Beamer is a GPL-licensed, self-hosted "atmospheric projection mapping" system for tabletop board games. A ceiling short-throw projector (driven by a Raspberry Pi) beams animations onto the physical board — alarms, fires, snow, intruders — triggered in real time from a phone dashboard. Rooms are hand-painted polygons grouped into clusters; boards ship pre-built for Nemesis, Nemesis: Lockdown, and Frostpunk.

The project's most interesting layer is the optional **board camera**: a 4K USB camera watches the table, an auto-calibration routine aligns projection to the printed board via projected test patterns, and a local 24-class detector (EdgeCrafter ONNX) reads miniatures, tokens, damage cubes, and the round/time tracks so game state can fire effects automatically. A movable physical object (the Lockdown Elevator) can even be tracked live.

On top sits an optional **AI Xeno Player** for Nemesis: a stateful turn engine that combines camera detections, authentic card decks, and a persistent CLI session with an LLM (`claude`, `codex`, or `gemini` — subscription CLIs or API keys) to play the official Xeno Player variant, projecting its chosen cards and highlighting Intruder moves directly on the board. Decisions pass strict rules validation with automatic self-correction retries; physical Event cards laid on projected slots are camera-scanned to resolve choices.

Architecturally it is a Node 22 server (`server.mjs`, ~7.4k lines) serving two synced browser clients: a mobile-first control dashboard and a `/output` kiosk view rendered as a WebRTC stream (mediasoup, per-board H.264/VP9 codec choice, adaptive 480p proxy under frame-drop pressure). The ~118 frontend modules are a deliberately bundler-free IIFE/`window.TT_BEAMER_*` namespace architecture wired through a 95-key `ctx` bag, with a 60+ phase decision history under `.planning/phases/`. The author notes AI was used heavily during development.
