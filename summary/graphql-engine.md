---
url: https://github.com/hasura/graphql-engine
title: "Hasura GraphQL Engine"
author: Hasura (hasura)
date_fetched: 2026-12-08
date_published: 2018 (ongoing)
topics:
  - databases-and-data
  - developer-tools
---

Hasura's open-source GraphQL Engine turns existing databases into a typed, permission-aware GraphQL API without writing backend code. The mono-repo contains two generations: **V2**, a ~140K-line Haskell server (`server/src-lib/Hasura/`) that compiles database schemas into GraphQL schemas at runtime, and **V3**, a ~115K-line Rust rewrite (`v3/crates/`) built on the Open Data Domain Specification (OpenDDS) and the Native Data Connector (NDC) spec that powers Hasura's DDN.

The defining architectural move of V3 is that the engine no longer executes queries at all. It resolves OpenDD metadata into an internal plan, then ships an abstracted IR over HTTP to an external *data connector* agent (Postgres, MongoDB, ClickHouse, MS SQL Server, or a custom connector via TS/Python/Go SDKs) that does the actual execution and returns row sets. The engine keeps GraphQL parsing, authorization predicates, remote joins, and response assembly; every source-specific concern is pushed across a protocol boundary.

Also notable for agent-era hygiene: the repo ships a root `AGENTS.md` (commit/PR/build conventions, dependency-table maintenance duties) and `v3/CLAUDE.md`, an unusually detailed "Agent Setup Guide" that tells a coding agent exactly which test suite validates which behavior — including explicitly flagging the known coverage gap in the HTTP route handlers.
