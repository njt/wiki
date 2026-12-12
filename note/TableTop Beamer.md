# TableTop Beamer

TableTop Beamer (McFredward, v2.2.1, GPLv3) is a self-hosted system that turns a ceiling-mounted short-throw projector into a reactive atmosphere layer for board games: hand-painted room polygons on the physical board receive real-time animations, triggered from a phone and — on Nemesis boards — automatically from a camera that reads the actual game state. Its optional AI Xeno Player goes further and lets an LLM, fed by that same camera, play a full cooperative-game role across an entire session. It matters to this wiki as a rare, fully-documented example of a personal physical-world agent: a hobby project where computer vision, WebRTC streaming, and a stateful LLM CLI session all serve one person's game table.

---

## Architecture

A Node 22 server (`server.mjs`, ~7,400 lines) plus ~118 browser modules in two tiers (`src/app/runtime/`, `src/app/lib/`):

- **Two synced clients, one server.** The control dashboard (`/`, phone-first) and the projector output (`/output`, fullscreen kiosk on a Raspberry Pi) stay in sync over a WebSocket live-sync protocol (`live-sync/runtime-live-sync-core.js`) with just seven wire message types (`trigger-room`, `edit-room`, `stop-animation`, …).
- **Server-side rendering.** The projector Pi doesn't run the effects; a headless Chromium on the PC renders them and streams the result over WebRTC (mediasoup) to the Pi. Codec is chosen *per board* (`ssr-server-rendering-config.mjs`) because the trade-off is measured: software VP9 sustains only ~15 fps at 1080p vs ~30 for H.264.
- **No bundler.** `index.html` loads 109 `<script defer>` tags; document order *is* the dependency graph. Each file is an IIFE exposing a `window.TT_BEAMER_*` namespace; `runtime-orchestration.js` destructures all of them and fans out `init({ ctx })` with a 95-key context bag.
- **Camera subsystem** (`src/server/camera-receiver.mjs`, `managed-vision.mjs`, `camera-vision.mjs`): the Pi uploads 4K JPEG frames; a managed 24-class EdgeCrafter ONNX worker runs detection server-side with strict staleness windows (annotations ≤6s, inference ≤8s) and model heartbeat phases.
- **Calibration** (`src/app/runtime/calibration/`): projected test patterns + OpenCV-JS match the projection to the printed board outlines automatically.

## Key techniques

- **Playback-phase state machine.** Every animation instance carries `playbackMode`/`onRetrigger`/`playbackDirection`; the draw loop drives `forward → frozen-last → reverse → frozen-first` through `maybeTransitionPlaybackPhase` (mp4) and a GIF-equivalent with timeline-mirrored reverse — no server transcoding for reverse playback of GIFs.
- **Snapshot-merge live sync with absence grace.** Snapshots never wholesale-replace running state; an animation is removed only by explicit mutation, board mismatch, or 2s sustained absence (`absentSinceMsById`), and client-derived frozen phases never expire. A re-trigger is detected by an incoming `startedAtEpochMs` >250ms newer than the locally-known epoch.
- **Strict-validation agent loop.** The Xeno engine (`xeno-ai-engine.mjs`) runs a turn lifecycle (standby → scanning → thinking → card_scan → active_play), validates each AI decision against the official rules engine (`domain/xeno-ai.js`), and retries up to `MAX_VALIDATION_RETRIES = 2` on failure — deterministic rules as the verifier around a probabilistic model.
- **Bring-your-own-agent CLI.** `xeno-ai-providers.mjs` (1,759 lines) runs everything through *official stateful CLI sessions* — subscription `claude`, `codex`, `agy`, or API-key CLIs — so the full game history lives in the CLI session rather than in prompts. Credentials are loopback-gated and fingerprinted.
- **Encoder-aware effect design.** The coded snow effect's minimum flake footprint and alpha floor were tuned so flakes survive H.264 quantization — a "stick-then-jump" stutter diagnosed as an encoder-QP artifact, not a render-cost bug.
- **Adaptive quality controller** (`render/runtime-perf.js`): hysteresis-tiered downswitch to a 480p ffmpeg proxy under sustained frame-drop pressure, with position-preserving mid-play src swaps.

## Design decisions

- **Server-side rendering over Pi-local rendering.** Sacrifices network bandwidth and CPU (a GPU is recommended) for the freedom to run heavy WebGL effects on a dumb kiosk client — and buys per-board codec tuning and one-click Pi management over SSH.
- **Namespace globals over ES modules.** A deliberate anachronism that breaks `madge` and forces grep-based module-graph analysis (Tarjan-over-grep), accepted to keep the no-build pipeline; the cost is documented in `docs/ARCHITECTURE.md`.
- **120 locked contracts.** Phase 24 froze 100 namespaces, 7 wire types, and 13 storage keys as immutable, then refactored everything else — the discipline that makes a 60-phase solo refactor survivable.
- **Local vision over cloud vision.** Detection runs on the author's own trained EdgeCrafter model with a Hugging Face dataset and a contribution path for other people's tables — an honest acknowledgment that one person's lighting will not generalize.
- The AI module is off by default and hideable; the classic tabletop experience is the primary product, the agent an opt-in garnish.

## Comparison notes

- [[Giving Your Agent Eyes with Game Boy Hacking]] shares the "camera watches a physical game, agent plays it" loop, but TableTop Beamer's vision layer is far more ambitious — 24 calibrated classes, projected-pattern auto-calibration, and rules-validated decisions — because the game state, not just the screen, is the input.
- [[Feedback (obra)]] is the same genre of single-author, self-hosted appliance built *with* coding agents, but where Feedback's spec lives in one approved design document, Beamer's decision history is a 60-phase `.planning/phases/` tree — a more extreme version of [[Planning with Files]].
- [[Architectural Blueprints for AI Agents (Nokia Networks)]] describes structured-output-enforced LLM agents with a toolbox; Beamer's Xeno engine is that pattern made concrete and physical: JSON schemas for turn decisions, a deterministic rules engine as gate, and physical cards as the I/O surface.
- Unlike the server-fleet systems in [[Offload the Commands, Not the Agents (Chavda)]], this is a one-machine LAN appliance — the agent runs *in the room*, bound to a projector, a camera, and a game board.

#tool #project #agents #vision #hardware

---
*Sources: [[raw/tabletop-beamer]], [[summary/tabletop-beamer]]*
*Last updated: 2026-12-13*
