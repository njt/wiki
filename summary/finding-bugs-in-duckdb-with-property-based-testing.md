---
url: https://wyounas.github.io/2026/10/26/finding-bugs-in-duckdb-with-property-based-testing/
title: "Finding bugs in DuckDB with property-based testing"
author: Waseem Younas
date_fetched: 2026-12-01
date_published: 2026-10-26
topics:
  - software-engineering-craft
  - databases-and-data
---

Waseem Younas describes finding five real bugs in DuckDB (all reported and promptly fixed) using property-based testing in Python's Hypothesis framework. Four bugs came from fuzzing the `COPY ... TO` command's option syntax with deliberately odd values — `use_tmp_file NULL` produced an `INTERNAL Error` instead of a normal user-facing error — and a fifth from a round-trip property: insert a float literal into a `DOUBLE` column, read it back, and compare. That found `0.41000000000000003` coming back as `0.40999999999999998`, traced to DuckDB interpreting the literal as a DECIMAL and rounding incorrectly during conversion.

The pattern is two components: a generator (`@composite` strategies sampling options and adversarial values) and a "manager" that runs the generated statements and adjudicates success or failure against a stated invariant. Hard-coded "hard cases" like `0.41000000000000003` are seeded alongside randomly generated floats. The author notes DuckDB already uses fuzzing and invariant checks, and Hypothesis still found gaps — and closes by saying he helps teams adopt property-based testing and that AI can assist in getting there.
