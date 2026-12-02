# USearch v3 — One Graph Across RAM, VRAM and NVMe

Unum's USearch v3 treats the memory hierarchy itself as the index's design space: the same proximity graph lives in RAM, VRAM or NVMe as interchangeable "residencies" over one checkpoint format, with per-CPU-generation kernels, mutex-free database-grade concurrency that is model-checked, and a refreshingly honest benchmarking methodology.

---

## What it argues

USearch v2 is embedded in ClickHouse, DuckDB, YugabyteDB, TiDB and ScyllaDB and beat FAISS by 10–100×. The author calls v2 "an absolute toy" compared to v3. The organizing insight: **each tier of the memory hierarchy asks for a different program**. A DGX B300 draws ~14 kW, of which the two CPU sockets are 700 W; software that only uses RAM leaves most of the machine idle. So v3 shards the index per residency — RAM shards follow NUMA domains, VRAM shards follow GPUs (never paging to host), NVMe is read in place via `io_uring`/SPDK — and all three read the same SafeGraphs checkpoints.

## Key quotes

> "Mutexes are avoided like the plague, compare-and-swap is treated as expensive, and as much logic as possible becomes single read-modify-writes that cannot fail."

The concurrency philosophy in one sentence. v3's insertion claims capacity with one fetch-sub and publishes a whole batch by advancing a watermark — readers see all of a batch or none of it, never a half-wired node.

> "The models earned their keep by catching two races."

The most under-praised part of the post: the concurrency protocol is verified with Spin models and GenMC against the real headers. Model checking a vector index's publication protocol is database-engineering discipline, not library-engineering discipline — and the two caught races (a relaxed add posted under RAO-INT passing an executor's await; turn waiters needing to re-read the watermark after arming) are exactly the kind that survive testing.

> "We have been religiously avoiding loop unrolling, everyone's favorite first 'performance optimization' pull request."

Then v3 unrolls anyway — but *across independent candidates* rather than along the dot product's depth, scoring one query against four random-address candidates per hop with integrated prefetch. A nice illustration that "avoid micro-optimization folklore" and "saturate the load ports" are compatible when the unrolling targets memory-level parallelism instead of instruction-level.

> "USearch, FAISS, cuVS and standalone databases… compares engines only at matched recall."

The benchmarking methodology is the credibility anchor: every row reaches 99% 1-recall@10, memory (links per vector) is matched, and whole recall curves are swept — at a billion vectors each fair point is days of one machine. Most vector-DB marketing compares at matched *knob settings*; this is the honest version.

> "A search engine is a sparse matrix multiplication engine."

The conceptual unification: vector search, learned sparse retrieval, and FlashAttention are all maximum inner product search with different sparsity axes. `attend` runs online softmax over only the keys a graph walk reaches, pointing toward models attending over context held in external memory.

## Key themes

#tool #database #hardware #benchmarking

## Opinionated take

This is the rare performance post where the interesting claims are the *methodological* ones: matched-recall comparison, model-checked concurrency, and a shared exchange format (SafeGraphs, "the SafeTensors of graphs") positioned as an interchange layer between NSW, CAGRA and similar graph indexes. The hardware story — bulk indexing on GPU matrix units, irregular work in RAM, serving from NVMe — is a credible answer to the actual economics of a modern server. The "hand the docs to your coding agent" closing is more than marketing: a library whose every verb takes a struct with a fixed field order is precisely the shape agents use well. Skepticism is warranted until independent RetriEval-style replications land (v3 isn't in package registries yet), and the FlashAttention/external-memory exploration is explicitly unvalidated at scale. But as a design document for how systems should treat the memory hierarchy, this is first-rate.

## Relations

This sharpens [[RIP Vector Database]] considerably: turbopuffer demoted the ANN index to secondary and pushed truth to object storage, while USearch keeps the graph primary but extends it down the same memory hierarchy — both are responses to "RAM is neither the largest nor the fastest pool," from opposite directions (object-storage-first vs. NVMe-in-place-graph). It also nuances [[zvec]]: both are embeddable vector libraries, but zvec targets the "SQLite of vector DBs" niche in RAM, whereas v3 argues RAM itself is the wrong exclusive residency. And it complicates the embeddable-vs-server framing in [[Infino — Search Index on Object Storage]] — Infino optimizes round trips on object storage; USearch optimizes per-hop read latency on local NVMe via SPDK/io_uring, a different point on the same storage-cost curve.

---
*Sources: [[raw/usearch-v3-for-cpus-gpus-ssds]], [[summary/usearch-v3-for-cpus-gpus-ssds]]*
*Last updated: 2026-12-03*
