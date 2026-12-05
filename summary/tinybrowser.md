---
url: https://github.com/tinybrowser-dev/tinybrowser
title: "tinybrowser — a headless browser for AI agents in one small Rust binary"
author: Erick Christian (tinybrowser-dev)
date_fetched: 2026-12-05
date_published: unknown (repo, v0.0.16)
topics:
  - coding-agents-and-frameworks
  - security-and-sandboxing
---

tinybrowser is an experimental headless browser written from scratch in Rust, aimed at AI agents: a single small binary that speaks the Chrome DevTools Protocol and W3C WebDriver (Classic and BiDi), so existing Playwright and Selenium clients can drive it with no changes. JavaScript runs on QuickJS-ng (no JIT), HTML/CSS build on forks of html5ever and Dioxus Labs' Blitz, and the whole thing also compiles to WebAssembly — the live demo runs the browser inside a browser.

The architecture is documented in six ADRs and is unusual in several ways. One binary contains everything: the browser coordinator, the CDP and WebDriver servers, and child `--renderer` processes that are site-locked and dropped into an OS sandbox (Landlock + seccomp-bpf on Linux, Seatbelt on macOS, Job Objects on Windows) before they touch the network. Renderer IPC is a length-prefixed Postcard channel carrying typed values, not JSON or shared memory, with the browser process as the sole trust and I/O boundary.

The same browser manager runs natively and in wasm: only the "carrier" between manager and engine differs (Postcard over a pipe natively, in-memory channels in wasm), so the codebase is one product with two deployment shapes. Other ADRs cover a realm-free DOM crate with no JS dependency (compile-time state-ownership split between Rust and embedded JS shims), table-driven WebIDL codegen with shared conversion funnels, OS-thread workers with engine-owned timers, release builds that abort on panic with no unwind tables (~3.8 MiB saved), and a strict AGENTS.md that mandates spec citations in comments and forbids prose comments, lint suppression, and unsafe code without proof.

Coverage is honest about gaps: not all Web APIs are implemented (a live WPT page shows the score), rendering is headless screenshots only, and there is no out-of-process iframe isolation yet. It sits in the same emerging category as [[Lightpanda Browser]] and [[Obscura]]: engines built for agent traffic rather than human browsing.
