# Finding Bugs in DuckDB with Property-Based Testing

Waseem Younas found five real, promptly-fixed bugs in DuckDB using two hand-written Hypothesis properties: one fuzzing `COPY ... TO` option syntax with deliberately malformed values, one asserting a float literal round-trips through a `DOUBLE` column unchanged. It is a compact, concrete demonstration that even exhaustively-tested databases hide bugs a few dozen lines of property code can surface.

---

The piece isRefreshingly small in scope. Four of the five bugs came from one property: generate `COPY (SELECT 1 AS a) TO 'out.json' (FORMAT JSON, <opt> <val>)` with odd values, and require that DuckDB either succeed or raise a *normal* error. `use_tmp_file NULL` instead raised `INTERNAL Error: Calling GetValueInternal on a value that is NULL` — an invariant violation leaking internals rather than a user-facing failure. Bugs #22866 through #22869 fell out of this one generator.

The float round-trip property is the more interesting one. Insert `0.41000000000000003` as a literal into a `DOUBLE` column and you get back `0.40999999999999998` — not a storage bug, but DuckDB interpreting the literal as DECIMAL and rounding wrongly on conversion to DOUBLE, while `CAST('0.41000000000000003' AS DOUBLE)` gives the correctly rounded answer. The generator seeds a short list of known-hard cases alongside random floats:

> The `floats` strategy basically generates floats. The `sampled_from` strategy selects from our list of values, and `one_of` allows each element to come from either strategy.

That's a quietly important craft point: pure random generation rarely hits exactly `0.41000000000000003`; the author *curated* the adversarial inputs and let Hypothesis do the combinatorial work around them.

## Key quotes

> Invalid inputs should produce a normal error, but one caused an internal error instead.

The property is beautifully mundane — "the database should not crash internally." Most valuable PBT invariants are this boring, which is exactly why they keep finding bugs.

> DuckDB's testing coverage is wide. It uses fuzzing and checks invariants too. Even with all this testing, property-based tests in Hypothesis helped and found a few issues.

The honest control condition. DuckDB is one of the best-tested databases in the field; PBT still found five bugs. That is the strongest possible argument for the technique, and the author doesn't oversell it.

> With some guidance, AI can also help make progress towards this goal.

A single closing sentence, but it ties this directly to the agentic-PBT line of work already in the wiki.

## Key themes

- **#pattern Property-based testing as two components** — a generator (Hypothesis `@composite` strategies) and a "manager" that runs generated inputs and adjudicates against an invariant. The same generator/adjudicator split appears throughout the PBT literature.
- **#pattern Seeded hard cases** — randomly generated floats plus a hand-picked list of adversarial values. The lesson for anyone writing properties: don't rely on randomness to stumble onto your known-nasty edge cases.
- **#concept Internal errors as property violations** — "INTERNAL Error" is a category of bug ideally suited to PBT because the oracle (success vs. normal error) is trivially checkable.
- **#tool Hypothesis** — Python PBT framework; the author has used it for a couple of years and now coaches teams on it.

## Opinionated take

This is the *counterexample-shaped* companion to the grand agentic-PBT results: no LLM, no harness, just a developer who knew the `COPY` option grammar well enough to suspect it, plus ~50 lines of Hypothesis. That it still yields five bugs in DuckDB 1.5.3 is the cleanest possible evidence for the technique's leverage — and it sharpens the point in [[Finding Bugs with Property-Based Testing]] that the value is in *property choice*, which is where the LLM agent helps. The DECIMAL-rounding bug is also a nice case study in why round-trip properties are the workhorse oracle for data systems: you don't need to know the correct answer, only that insert-then-select must be the identity function. My only quibble is the thin postmortem — the article doesn't dig into *why* DuckDB's existing fuzzers missed the DECIMAL literal path, which is the most interesting question in the whole piece.

## Relations

- [[Finding Bugs with Property-Based Testing]] — Anthropic's agentic-PBT paper found bugs in Python packages with an LLM writing the properties; this source is the same technique applied manually to a database, and shows the human-curated hard-case seeding that an agent would need to emulate.
- [[How SQLite Tests Software]] — another best-in-class-tested database; DuckDB's "we already fuzz" experience with bugs still slipping through nuances Hipp's confidence in harness scale, suggesting property *kinds* matter as much as volume.
- [[Trail of Bits Property-Based Testing Skill]] — practical guidance for writing property tests in Hypothesis; this source is a worked example of the generator-plus-oracle structure that skill teaches, applied to SQL surface syntax.
- [[Computers Are Bad, Actually (Kyle Kingsbury, Jepsen)]] — same theme at larger scale: disciplined, adversarial testing of databases finds real bugs that ordinary coverage misses.

---
*Sources: [[raw/finding-bugs-in-duckdb-with-property-based-testing]], [[summary/finding-bugs-in-duckdb-with-property-based-testing]]*
*Last updated: 2026-12-01*
