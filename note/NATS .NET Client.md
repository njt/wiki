# NATS .NET — Anatomy of the Official .NET Messaging Client

The official .NET client for NATS (~34k lines of C# across 13 projects), built by the NATS org on the bones of Cysharp's AlterNats performance rewrite. What makes it worth studying is not the feature list but the discipline: an async-only API, an allocation-hostile hot path, and a formal contract separating a stable protocol-level core from an experimental upper layer.

---

## Architecture

The repo is a multi-project .NET solution where each NuGet package is a directory under `src/`:

- **NATS.Client.Core** — the heart. `NatsConnection.cs` (1,508 lines, split across partials like `NatsConnection.Subscribe.cs` and `NatsConnection.Reconnect.cs`) is the central object; everything else hangs off it. It owns a `CommandWriter` for outbound frames, a `NatsReadProtocolProcessor` read-loop for inbound, a `SubscriptionManager`, a `ReplyTaskFactory` for request/reply inbox tracking, and an `ObjectPool`.
- **NATS.Client.JetStream** — persistence layer, the largest subsystem. `NatsJSConsume.cs` implements pull-based consumption as a self-managing loop: a channel of `PullRequest`s, a background pull task, threshold-based re-pull (msgs and bytes), idle-heartbeat timeouts, and bounded 503-retry logic — essentially a client-side flow-control state machine layered over server pull requests.
- **NATS.Client.KeyValueStore / ObjectStore / Services** — thin domains over JetStream; `NatsKVStore.cs` (913 lines) is a watch-driven KV abstraction, `NatsSvcServer.cs` turns request/reply into declarative microservice endpoints.
- **NATS.Client.Abstractions / Serializers.Json / Hosting / OpenTelemetry** — the seams: serializer interfaces with minimal deps, DI integration (two flavors, one AOT-safe), and OTel instrumentation living in its own optional package so the core stays lean.

Subscriptions (`NatsSubBase.cs`, 783 lines) are channel-backed: each sub gets a `BoundedChannelOptions`-configured channel whose FullMode is user-selectable, so slow-consumer policy is per-subscription, not global.

## Key techniques

- **Zero-allocation wire path.** `CommandWriter.cs` (1,025 lines) is explicit about it in comments: writes go through `ProtocolWriter`/`HeaderWriter` into a `Pipe`, with a hand-picked 8,520-byte consolidation buffer sized to "fit into 6 packets on 1500 MTU TLS or 1 packet on 9000 MTU" — a comment citing a specific PR review thread. Framing decisions are MTU math, not vibes.
- **Inverted ping accounting.** `CommandWriter` enqueues `PingCommand` objects; the read loop (`NatsReadProtocolProcessor`) pops them off a `ConcurrentQueue` as PONGs arrive, pairing request and response across two independent loops without locks on the hot path. A `Detach()` protocol prevents a stale reader's buffered INFO from polluting the next connection's server list after TLS upgrade or reconnect.
- **Lock-free-ish object pool.** `ObjectPool.cs` is a Treiber-style intrusive stack (`IObjectPoolNode<T>` with a `Next` pointer), type-indexed inside one root pool, with `Interlocked` CAS on push/pop. Small, typed, and reused for command objects and buffers.
- **Serializer chain of responsibility.** `NatsSerialize.cs` (1,048 lines): `NatsUtf8PrimitivesSerializer<T>` handles strings/primitives, falls through to `NatsRawSerializer<T>`/JSON; `CombineWith(next)` composes them, so user serializers wrap defaults rather than replace them.
- **Dual-state-machine reconnect.** Connection state is an atomic `int` (`NatsConnectionState`), reconnect is driven by disposing the `SocketConnectionWrapper` (which tears down and rebuilds transport + both protocol loops), with backoff and auth-error tracking (`_backoff`, `_lastAuthError`) in `NatsConnection`.
- **AOT and netstandard as first-class.** `#if NET9_0_OR_GREATER` switches to `System.Threading.Lock`; `Internal/netstandard.cs` (435 lines) backfills APIs. Source-generated JSON contexts (`JsonContext.cs`) avoid reflection for AOT.

## Design decisions

- **Async-only, no compromise.** The stated goal list has exactly two items: async I/O only, and netstandard 2.0/2.1 + two recent LTS targets. Every sync convenience is deliberately absent; that's a simplification bet, not an omission.
- **Parity vs. velocity, split by repo.** Rather than one library straddling both, the core keeps cross-client API parity with the Rust/Go/Java/JS/Python/C clients and conservative semver, while Orbit (separate `synadia-io/orbit.net`) absorbs opinionated, .NET-idiomatic, fast-churning helpers with per-package versioning. The README's rule of thumb: "a thin mapping of something nats-server already speaks" goes in core; "a pattern layered on top" goes to Orbit. This is the same stability/velocity tension every SDK faces, resolved structurally instead of by flag.
- **Client-side flow control over server push.** JetStream consume re-pulls on thresholds rather than relying on server-driven push pacing — more round trips, but simpler server contract and better resilience across reconnects.
- **What they gave up:** the sync API, and (in core) convenience sugar. The `NATS.Client` legacy package exists but is deprecated, showing they chose a clean break over back-compat.

## Comparison notes

- Against [[Event-Driven Does Not Mean Decoupled]]: NATS is literally the message broker that post argues lulls architects into fake decoupling — but the client design here (bounded per-sub channels with explicit FullMode, slow-consumer events) is honest about backpressure rather than hiding it.
- Against [[Durable Task .NET SDK]]: both are .NET distributed-systems SDKs, but Durable Task pushes replay-based orchestration while NATS deliberately keeps semantics thin — persistence lives in the server (JetStream), and the client is a protocol mapper. Opposite ends of the smart-client/dumb-client spectrum.
- Against [[Double Buffering with Cloudflare Queues]] and [[The Architecture Behind Cadenya's SSE Streams]]: those are application-level event plumbing built atop managed queues; NATS .NET is the substrate layer such pipelines could sit on, with KV/Object/Services as ready-made patterns for exactly the fanout and request/reply shapes those architectures hand-roll.
- A useful negative-space observation for [[Distributed Systems]]: this client treats reconnect, TLS upgrade, and server discovery (INFO `connect_urls`) as first-class protocol concerns with dedicated state and detachment logic — the mess most client libraries bury in "retry logic."

#tool #project #messaging #dotnet #distributed-systems

---
*Sources: [[raw/nats-net]], [[summary/nats-net]]*
*Last updated: 2026-12-14*
