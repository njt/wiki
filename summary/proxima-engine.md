---
url: https://github.com/Proxima-Engine/proxima-engine
title: "Proxima Engine — open-source Rust engine for multi-database tenant isolation and security"
author: Proxima-Engine / Agata Proxima
date_fetched: 2026-12-27
date_published: 2026
topics:
  - security-and-sandboxing
  - databases-and-data
---

Proxima Engine is an open-source Rust data plane (a ~27k-line single crate) that sits between an application's existing database drivers and thirteen different database backends — PostgreSQL, MySQL, MariaDB, CockroachDB, MongoDB, Redis, SQL Server, SQLite, Oracle, DynamoDB, Cassandra, Elasticsearch and OpenSearch — and enforces provider-aware tenant identity and isolation. It is the customer-deployed half of the Agata Proxima product; a cloud control plane (not in this repo) manages targets, tenant bindings, signed configuration delivery and audit.

The core trick is a two-mode provider model. For networked wire protocols (PostgreSQL, MySQL/MariaDB, MongoDB OP_MSG, Redis RESP2, SQL Server TDS 7.4) the engine implements protocol gateways that terminate the connection, bind a signed tenant token to the session, and enforce a read/write/delete/schema-admin operation allow-list before forwarding. For cloud-native or embedded providers (DynamoDB, Cassandra, Elasticsearch, OpenSearch, SQLite, Oracle) it instead drives the provider's own authorization machinery — IAM LeadingKeys partition-key conditions, keyspace grants, tenant index namespaces, one SQLite file per tenant.

Security mechanics are unusually rigorous: HMAC-SHA-256 signed tenant tokens with revocation fingerprints and a 20-second authorization lease for revocation propagation, fail-closed SQL/CQL classification via sqlparser (unknown or compound statements are denied, not guessed), signed policy deployment with node acknowledgement, an append-only hash-chained attestation ledger, break-glass emergency tokens (≤15 min, replay-protected) and a security circuit breaker. A formal reference model (`tests/formal_isolation_model.rs`) checks common isolation invariants across all thirteen providers independently of database I/O, plus per-provider acceptance suites producing Markdown/JSON evidence.
