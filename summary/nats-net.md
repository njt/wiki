---
url: https://github.com/nats-io/nats.net
title: "NATS .NET — the official .NET client for NATS"
author: nats-io (NATS by Synadia/community)
date_fetched: 2026-12-14
date_published: active 2026 (v3.0.0 recently released)
topics:
  - distributed-systems
  - developer-tools
---

NATS .NET is the official .NET client for the NATS distributed messaging system, shipping as a meta-package (`NATS.Net`) over a dozen focused NuGet packages: Core (pub/sub and request/reply), JetStream (persistent streaming), Key/Value and Object stores, the Services API for request/reply microservices, DI hosting integrations, and OpenTelemetry instrumentation. v3 adds OpenTelemetry tracing/metrics and .NET 10 support while dropping .NET 6.

The client targets netstandard2.0/2.1 plus .NET 8/10 — so it runs on .NET Framework 4.6.2+ and Unity — and is async-only by stated goal: no sync I/O paths at all. Subscriptions surface as `await foreach` over async enumerables; serialization is pluggable with a chain-of-responsibility serializer registry (UTF-8 primitives → JSON → raw bytes) built on `System.Buffers.IBufferWriter`.

Two things in the README stand out architecturally. First, the project descends from Cysharp's AlterNats, a performance-focused rewrite, and keeps that allocation-conscious DNA (object pools, buffer writers). Second, the project draws a formal boundary between the **core client** and **Orbit** (a separate synadia-io repo): core is thin, cross-client parity-mandated, conservative-semver mapping of what `nats-server` speaks on the wire; Orbit takes opinionated, .NET-idiomatic, fast-churning abstractions with per-package versioning. A rule-of-thumb table decides which side any feature lands on.
