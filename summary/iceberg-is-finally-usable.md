---
url: https://nicoritschel.com/writing/iceberg-is-finally-usable/
title: "Iceberg Is Finally Usable"
author: Nico Ritschel
date_fetched: 2026-12-25
date_published: 2026-12-23
topics:
  - databases-and-data
  - developer-tools
---

Ritschel's victory-lap field report: after years of committee grind, Iceberg is finally usable in production — and his team runs almost their whole analytics stack on DuckDB over AWS S3 Tables, with a Spark fallback only for compaction failures.

The path there is the story. Coming from Spark/Hive, he was pulled into the DuckDB orbit (Parquet reading, MotherDuck), but bet against a DuckDB-only ecosystem because DuckLake felt like a research project and the Quack protocol had no BI-tool adoption; he speculates AWS's DuckLabs acquisition will fold DuckLake/Quack innovations back into Iceberg and Arrow. He stood up a prototype of his largest Kinesis clickstream table on S3 Tables — and DuckDB 1.5 choked: equality delete files piled up, queries never finished, while Trino, Spark and StarRocks coped.

Unwilling to accept that, he profiled the failure — equality deletes evaluated per-row via bound expressions, churning millions of heap allocations and hash-map lookups — and replaced it with a sharded flat hash-filter probe: on a 15-billion-row table, ~5x less peak memory and 10+ minutes down to 28 seconds. He landed the fix as a PR on duckdb-iceberg (using Anthropic's Fable model to port optimizations from other engines; DuckDB's contribution policy then barred AI-written code, so he filed issues and worked on his fork), followed by Roaring Bitmap positional deletes and Iceberg views. He now runs all ingestion and transformations on DuckDB 2.x, serving it through Duckflight — his extension wrapping a DuckDB server speaking Postgres wire protocol, Arrow Flight/HTTP, and Quack — which he also wrapped in an MCP server so Claude and ChatGPT query the warehouse directly.

The closing thesis is economic as much as technical: "you can just do things," and the DIY query engine's cost profile lets him run workloads he wouldn't dare point at a managed warehouse.
