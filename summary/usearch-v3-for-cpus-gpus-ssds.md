---
url: https://www.unum.cloud/blog/usearch-v3-for-cpus-gpus-ssds
title: "USearch v3: One Proximity Graph for Search, Sparse Products & Attention across RAM, VRAM & NVMe"
author: Ash Vardanian (Unum)
date_fetched: 2026-12-03
date_published: ~2026-12 (pre-release; v3 not yet in package registries)
topics:
  - databases-and-data
  - ai-infrastructure-and-hardware
---

USearch v3 is a major rewrite of Unum's vector-similarity-search library (already embedded in ClickHouse, DuckDB, YugabyteDB, TiDB and ScyllaDB). The core idea is **residencies**: the same proximity-graph index can live in RAM (sharded by NUMA domain), in VRAM (sharded per GPU, never paging to host), or on NVMe (read in place through io_uring or SPDK without loading the graph). All three residencies read and write one shared checkpoint format, SafeGraphs — "the SafeTensors of graphs" — so a graph built on GPUs serves from SSDs as the same documented bytes.

On compute, v3 unrolls not the dot product but *across independent candidates* — scoring one query against four random-location candidates per hop to saturate load ports — and compiles per-CPU-generation kernels (Haswell through Granite Rapids AMX, NEON/SVE/SME, NVIDIA SM generations) header-only so each inlines into the graph walk. Atomics are multiversioned too (Arm LSE, x86 RAO-INT/`cmpccxadd`, RISC-V `amocas`), with mutexes avoided entirely and compare-and-swap treated as expensive. Concurrency is database-grade: two-phase insertion with a publication watermark so a batch publishes whole, and the protocol is **model-checked** with Spin and GenMC — which caught two real races.

On structure, v3 adds macro-level graph operations absent from HNSW-style greedy construction: `refine` re-selects neighbors against the finished graph and audits reachability (stranded islands are a real recall bug), `absorb` merges donor indexes, and refinements can batch distance work onto matrix units (AMX/SME/tensor cores). The post also makes a conceptual claim: vector search ≈ sparse matrix multiplication ≈ FlashAttention — `attend` runs online softmax over only the keys a graph walk reaches, pointing toward UForm models attending over external memory.

Benchmarks are run at **matched recall** (99% 1-recall@10) via the RetriEval harness, where USearch beats FAISS on every workload on the same host, with the gap widening at scale. The author is upfront about methodology cost: a fair billion-vector row takes days of one machine. v3 isn't in package registries yet; the post closes by suggesting readers hand the docs (`llms.txt`) to a coding agent to explore, validate and benchmark on their own workload.
