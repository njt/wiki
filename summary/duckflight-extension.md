---
url: https://github.com/sidequery/duckflight-extension
title: "DuckFlight — a DuckDB extension that serves your database over four wire protocols"
author: Sidequery
date_fetched: 2026-12-25
date_published: 2026 (extension v0.2.7 against DuckDB 2.0.1)
topics:
  - databases-and-data
  - developer-tools
---

DuckFlight is a DuckDB extension that turns the database already open in your DuckDB process into a server. Load it, call `duckflight_serve('postgres', '127.0.0.1:5433')` from SQL, and the same live database is queryable from `psql` and PostgreSQL drivers, Arrow Flight SQL (ADBC) clients, plain HTTP with Arrow IPC, and another DuckDB via its `quack` extension. No second service, no data export: every client reads and writes the database that loaded the extension.

All four listeners can run at once. Accounts (users, passwords, bearer tokens) live in a private DuckDB-backed account store kept beside the database; the first admin is created by `duckflight_init`, which returns a one-time generated password. Roles are `reader`, `writer`, `admin`, and there is a SQL access-control layer (per-table, per-column, masked values, tenant rows) enforced on listeners only — the host DuckDB connection stays fully privileged. A non-loopback listener refuses to start without TLS.

The public repo is an open-source shim around a private core: the Rust code here implements a stable C ABI (`duckflight-extension-abi`), a dynamic loader that unpacks and executes the bundled core binary (on Linux via a sealed executable memfd), and the DuckDB table functions that surface everything as SQL. Separate from the extension, a `duckflight-idle-proxy` crate provides Kubernetes scale-to-zero for worker deployments, using an admission fence plus a core-issued permit so a sleeping worker is never resumed unsafely. MIT-licensed; core binaries are bundled under MIT but their source stays private.
