# Feedback (obra)

Jesse Vincent's Feedback is a single-user Docker appliance that converts your authenticated X, Threads, and LinkedIn timelines back into rich Atom/JSON Feed/OPML. Its core move: instead of scraping with a headless browser or a fragile unofficial API client, it runs **real headed desktop Chrome** in a container, you log in once by hand through a noVNC view, and a Go daemon passively reads the JSON API responses Chrome already receives over CDP. It matters to this wiki as an exemplar of a human-in-the-loop automation appliance — every risky behavior (bot detection, login expiry, scraping) is handled by pausing and asking the human, never by retrying harder — and as a repo whose own build was driven by a machine-readable spec and plan.

---

## Architecture

A single ~19K-line pure-Go binary (`CGO_ENABLED=0`, `modernc.org/sqlite`, `gorilla/websocket`) supervises the whole desktop and serves everything on one port:

- **`internal/supervisor/supervisor.go`** (~980 lines) launches and babysits `Xvfb :99`, `fluxbox`, `x11vnc`, `websockify`, and `google-chrome-stable` (chromium on arm64). It's a small process-supervision framework: a `ProcessSpec`/`Process` interface makes child management injectable, with exponential backoff (1s→30s), a 10s stop grace, and an 18-hour idle Chrome recycle to bound memory. A `busyFn` hook lets the scheduler defer recycles while you're using the browser.
- **`internal/cdp/client.go`** (~960 lines) is a hand-rolled CDP client — no chromedp. A `Browser` interface exposes `OpenCaptureTab`, and `TabSession` wraps Navigate / `WaitNetworkQuiet` / scroll-wheel / `EvalString` / `CapturedResponses`. Responses are intercepted passively via CDP network events (4 MiB body cap), with DOM extraction only as fallback.
- **`internal/capture/scheduler.go`** (~880 lines) serializes "gentle" visits: randomized per-source intervals, 2–5s scroll pauses, network-quiet waits, and an atomic VNC-aware pause (opening `/browser` suppresses capture, with a 30s grace window and wake channel).
- **`internal/adapters/`** — one self-contained package per platform behind a 12-method `Adapter` interface (`MatchResponse`, `ParseResponse`, `ParseSSRBlob`, `DetectChallenge`, `DOMFallbackJS`…). X, Threads, and LinkedIn ship in v1; each has offline JSON fixtures in `testdata/`.
- **`internal/feeds/exporter.go`** (~1,300 lines) renders Atom 1.0 and JSON Feed 1.1 by hand-built XML structs — thread unrolling, quoted posts, `rel=related` links, `ETag`/304.
- **`internal/server/server.go`** (~1,740 lines): admin UI, feed/media routes gated by a constant-time path token, and `vnc_proxy.go` proxying websockify over an auth+same-origin-checked WebSocket.

## Key techniques

- **Passive CDP response capture as the scraping primitive.** The scheduler navigates, waits for network quiet, then calls `CapturedResponses` and lets per-platform matchers pick out GraphQL/JSON payloads the page already fetched. This is far more stable than DOM scraping; DOM extraction is only a fallback when a payload shape shifts (each adapter carries a `dom_fallback.json` test fixture).
- **Anti-bot by humanity, not evasion.** Chrome runs headed with a persistent profile and zero automation flags; the container runs as non-root and strips stale `SingletonLock`. Polling intervals are randomized per source.
- **Circuit breakers over retries.** A `ChallengeKind` (`needs_login` / `rate_limited`) is returned by every parse; any 401/403/login-redirect/checkpoint immediately trips a per-platform breaker with cooldown, stops retries, and writes a deduplicated alert entry into `status.atom` that links to `/browser`.
- **SSRF paranoia in the enrichment path.** `internal/enrich/ssrf.go` validates every resolved IP against loopback, RFC1918, CGNAT (100.64/10), link-local, ULA, NAT64, and even IPv4-compatible/nat64-embedded IPv6 forms; the media cache (`internal/media/cache.go`) caps at 10 MiB, allowlists image MIME/extensions, content-addresses by SHA-256, and LRU-prunes.
- **Deterministic offline testing.** All adapters, thread unrollers, unshorteners, and feed renderers are tested against sanitized real-shape JSON fixtures; `go test -race ./...` must run with zero network.

## Design decisions

- **Go + SQLite over Node/Playwright.** The spec (`docs/superpowers/specs/2026-12-09-feedback-design.md`) explicitly rejects a Playwright stack: ~30 MB daemon next to Chrome instead of a Node runtime, matching the operational style of Vincent's Edition appliance.
- **Human-in-the-loop as the recovery path, not a bug path.** Auto-pause on VNC open and breakers on challenges are first-class scheduler state — the design treats "the account is locked, go log in" as the normal lifecycle, not an error to paper over.
- **Security surface minimized to one port.** CDP, VNC, and websockify bind to container loopback only; feeds use a rotatable bearer path token so plain feed readers work without OAuth.
- **The spec is a build artifact.** The repo ships the full approved design doc plus a plan whose header instructs "agentic workers" to run superpowers subagent-driven development, task by task, with strict TDD and even a lint rule ("zero emdashes in user-facing copy"). The code reads like the faithful output of that plan: layered, dependency-injected, and fixture-tested.

## Comparison notes

- It is the ingest *source* for [[Edition (obra)]] — the same author's reader — and the two share a philosophy: single Go binary + SQLite, one appliance, AI/automation nowhere near the write path. Edition curates what you see; Feedback recovers what platforms took away.
- Compared with [[Obscura]] and [[Lightpanda Browser]], which build *agent-facing* browsers exposing CDP for automation, Feedback uses CDP for the opposite goal: making an automation-resistant human browser legible to a feed reader. One wants machines to drive the browser; this wants the machine to merely listen while the human drives.
- Against [[surf-cli]], which automates a local browser via an extension and needed CDP fallbacks for agent-hostile pages, Feedback sidesteps hostile-page detection entirely by never automating beyond gentle tab navigation and scrolling.
- Its spec/plan-in-repo practice is a concrete instance of [[Specifications as the Product]] and pairs with [[ADRs4AI (Deliberative Programming)]]: the durable artifact here is the approved design doc the agents executed, not the code's git history.

#tool #project #personal-agents #scraping #feeds

---
*Sources: [[raw/feedback]], [[summary/feedback]]*
*Last updated: 2026-12-13*
