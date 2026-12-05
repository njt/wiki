# tinybrowser — A Headless Browser for AI Agents in One Rust Binary

tinybrowser (tinybrowser-dev, v0.0.16, MIT) is a browser engine written from scratch in Rust whose stated goal is "maximize web spec conformance per byte" for AI agents. It is a single small binary that implements the Chrome DevTools Protocol and W3C WebDriver (Classic and BiDi), so unmodified Playwright and Selenium clients drive it; it also compiles to WebAssembly, which is how the live demo runs inside a browser tab. It matters because agent tooling currently depends on shipping all of Chromium, and tinybrowser is a serious attempt at the smallest thing that still passes Web Platform Tests — with sandboxing as a first-class design constraint, not an afterthought.

---

## Architecture

A Cargo workspace of ~166k lines of Rust across fifteen crates plus test tooling:

- **`crates/browser`** — the coordinator. `actor.rs` (2,762 lines) models each tab as an actor with typed events (`Navigated`, `DomContentLoaded`, `NavigationFailed(...)`) and bounded channels; `manager.rs` owns a renderer process pool with a spawn budget; `child/mod.rs` is the renderer side: a fixed-capacity inbox/outbox frame channel over a pipe, running a single-threaded tokio runtime.
- **`crates/cdp` and `crates/webdriver`** — automation cores. Notably, both are *transport-free*: `Core::handle(message)`, `take_outbound()`, `next_deadline()`, with thin native socket servers and Node servers (for wasm) wrapped around them. This is what lets the same CDP/WebDriver implementation serve a daemon over HTTP and a wasm component.
- **`crates/renderer`** — the engine core: DOM-to-JS bindings (`js/bindings/`), canvas, events, workers, timers, rendering via vendored Blitz. Largest files: `document/mod.rs` (4,938 lines), `engine/mod.rs` (4,751), `js/world.rs` (4,204).
- **`crates/net`** — a spec-literal Fetch implementation (`// https://fetch.spec.whatwg.org/` is the first line): CORS, CSP, ORB, referrer, cookie jar with public-suffix site calculation, pluggable `Transport`.
- **`crates/wasm`** — a thin WIT layer (`wit_bindgen`) over the *same* browser manager; keeps no state of its own.
- **`third_party/`** — forks of html5ever, Blitz, rquickjs (QuickJS-ng bindings), plus a `blink-cdp` reference checkout.

The design is written up in six ADRs under `docs/adr/`, which are unusually good — each one is the actual rationale, not ceremony.

## Key techniques

- **One protocol, two carriers (ADR 0006).** A single `exchange` message plane (`Command`, `Reply`, `ServiceCall`, `HostNotice`, ...) is encoded as Postcard over a pipe natively and passed through in-memory channels in wasm. The renderer session core is "steppable" (`handle` a frame, `pump` ready engines, report the next deadline) so the same logic runs under tokio natively and under a FIFO ready queue drained by `step()` in wasm. `tools/check` statically rejects `tokio::spawn` and `tokio::time` in shared code — the portability is enforced, not aspirational.
- **Site-locked sandboxed renderers (ADR 0001).** Each renderer child is locked to a registrable site and sandboxed with Landlock + seccomp-bpf (Linux), Seatbelt (macOS), Job Objects (Windows) before doing any I/O; the browser process is the only trust boundary. Value-only typed IPC rather than shared memory means a compromised renderer can't read browser state directly.
- **Realm-free DOM, compile-time ownership split (ADR 0002).** `crates/dom` has no rquickjs dependency, so nothing in the DOM layer can accidentally call into JS. Rust owns the tree, parsing, layout, dispatch; embedded JS shims own pure value algorithms behind a private host bridge that page-replaced methods cannot observe — a deliberate anti-monkeypatching design for hostile pages.
- **Table-driven WebIDL codegen (ADR 0003).** `webidl-bindgen` emits static member tables and shared `#[inline(never)]` conversion/reaction/reflection funnels monomorphized per IDL *type* rather than per member — the standard trick for keeping binding code size down, applied to a browser instead of a JS runtime.
- **Abort-on-panic release (ADR 0005).** `panic = "abort"`, no unwind tables, in-tree `build-std` at opt-level "z": ~3.8 MiB saved. Consequences are designed for: a synchronous panic hook writes the crash record before abort, no `catch_unwind` anywhere, child renderers exit on channel EOF.
- **Workers with engine-owned timers (ADR 0004).** Dedicated/shared workers run on OS threads with independent QuickJS runtimes and reference-counted SharedArrayBuffer leases; each owns a timer queue reading an injected `net::Clock` — which is what makes the WPT virtual-time harness possible, and `Atomics.wait` work per spec.
- **Per-engine resource caps** in `renderer/src/js/mod.rs`: 256 MiB runtime memory (64 MiB for workers), 512 KiB stack, 20 s default script budget, 45 s turn budget — agent-hostile pages get bounded, not killed.

## Design decisions

- **Spec conformance over speed.** QuickJS-ng with no JIT means JS-heavy pages are slower than V8 — an accepted trade for a small binary. The AGENTS.md makes this a religion: every implementation cites the spec URL in a comment; a WPT timeout is a failure and the fix is profiling, never raising the budget.
- **Simplicity is not brevity.** "A naive short version that skips edge cases is simplistic, not simple." No prose comments, no lint suppression, no upstream PRs (fork patches stay local and small so upstream syncs stay trivial).
- **Honest gaps.** The README lists what's missing (Web API coverage, no out-of-process iframe isolation yet, headless screenshots only) and links a live WPT scoreboard rather than overclaiming.
- **Size discipline without packing tricks.** No UPX-style compressors; size comes from abort-on-panic, build-std, and codegen funnels — each invariant carries a measured reason.

## Comparison notes

- **[[Lightpanda Browser]]** is the closest sibling: also a from-scratch headless browser for agents with CDP/BiDi, but in Zig with a real V8 and an agent-native 28-tool text surface. tinybrowser instead bets on *protocol compatibility* (Playwright/Selenium unchanged) and *sandboxing* (site-locked OS-sandboxed renderers), with no LLM-facing surface at all — it's infrastructure for agent harnesses, not an agent itself.
- **[[Obscura]]**, the Rust CDP-replacement engine, targets drop-in headless-Chrome replacement for scraping with stealth fingerprints and an MCP server; tinybrowser targets spec conformance measured against WPT, and exposes MCP nowhere — its security story is process isolation, which Obscura largely leaves to the caller.
- **[[agweb — A Browser Built Backwards for Agents]]** approaches the same problem from the opposite end: wrap real WebKit and shape the UX around agents. tinybrowser refuses that shortcut — the whole point is not depending on a shipped browser at all.
- The ADR discipline here is a good concrete instance of the patterns in [[Agent Architecture]]: transport-free cores with `next_deadline()` steppability are exactly the "manager never names a runtime" seam that makes one codebase serve daemon, wasm, and test harnesses.

**Verdict:** the most disciplined from-scratch browser project in this space. The sandboxing-per-renderer design and the one-protocol-two-carriers seam are genuinely novel among the agent-browser projects; the risk is the obvious one — spec conformance is a decade-scale grind, and the WPT page will decide whether this is a real engine or a very good demo.

---
*Sources: [[raw/tinybrowser]], [[summary/tinybrowser]]*
*Tags: #tool #project #browser #agents #sandboxing #rust #wasm*
*Last updated: 2026-12-05*
