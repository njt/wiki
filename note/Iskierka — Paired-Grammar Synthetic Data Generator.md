# Iskierka — Paired-Grammar Synthetic Data Generator

Iskierka is a declarative DSL for defining correlated pairs of grammars — one over English, one over a programming language — and an engine that turns each grammar into an infinite, seed-deterministic stream of (natural language, code) training pairs. Written by WojFil Games to generate teaching data for its Perun2 scripting language, it is the anti-LLM answer to synthetic data generation: no model in the loop, just a stochastic two-channel rewriting system in ~1,300 lines of header-only C++.

---

IskierkaGen is, formally, a stochastic Lindenmayer system that produces two strings at once. Every rule is written as three or more lines in an `.iski` file:

```
#output
give me _ticketsNumber normal tickets
issueTickets(_ticketsNumber, TicketType.Normal);
```

Variables are "inseparable pairs of strings": evaluating a variable yields both an English fragment and a code fragment, so correlation is structural, not learned. `#output` is the fixed root; `__nothing` is the only built-in, representing the empty string so a variable can contribute to one channel and not the other (the tutorial's `optionaryPlease` idiom).

## Architecture

- **`src/iskierka.hpp`** — the entire engine, header-only, compile-anywhere C++ with hand-rolled Win32 (`FindFirstFileA`) and POSIX (`opendir`/`readdir`) directory enumeration behind `#ifdef`, plus a custom `WrappedFile` ifstream wrapper that normalises `\r\n`, `\n`, and `\r` (a dedicated regression test exists just for line endings).
- **Two-pass compile.** `firstPass()` scans all `*.iski` files in sorted order only to build the variable name→file map and catch duplicate variable definitions across files ("For security reasons, all rules of a variable must appear inside one file"); `secondPass()` actually parses rules into `Variable` objects holding weighted `Rule` vectors. Rules are parsed with a four-state `LineParsingMode` state machine (FirstLine/SecondLine/ThirdLine/FollowingLine) — no regex, no parser library.
- **`Unit`/`Rule`/`Variable`** are the three core structs. A `Unit` is a constant string, a `Variable*`, or nothing, and carries its own trailing-whitespace string so spacing survives concatenation. `Rule` precomputes `m_uniqueIdents`, the deduplicated list of variables it references — this is what makes shared randomisation work.
- **`src/bindings.cpp`** — a 34-line pybind11 wrapper exposing `compile(seed, path)`, `next()` (returning a Python tuple), and the two exception types; shipped to PyPI via scikit-build-core/cibuildwheel.

## Key techniques

- **Local-once randomisation.** When the same variable appears multiple times in one rule (the "Clone" pattern: `add _int to _int2`), `evaluateRule` evaluates each unique variable exactly once into per-variable `naturals`/`programmings` maps, then substitutes all instances — so both occurrences agree, producing `print(str(_int + _int2))` rather than two unrelated numbers.
- **Splitmix64 with rejection sampling.** `DeterministicRandom` uses the classic splitmix64 state machine with Lemire-style modulo rejection (`threshold = -max % max`), making weighted rule selection uniform *and* reproducible across platforms. The seed is the entire reproducibility story: same seed, same data stream, "even between operating systems."
- **Weighted selection via cumulative weights.** `Variable::getRandomRule` draws once against `m_totalWeight` and linear-scans the cumulative `m_weights` vector — O(n) per pick, fine because rule counts are small, and weights are `int64`-overflow-checked at compile time (`weightIntegerOverflow`).
- **Failure-and-retry instead of guaranteeing termination.** `evaluateVariable` returns `false` when a variable has zero total weight or the depth-first recursion hits `m_levelLimit` (default 1,024); `next()` just tries again, up to `DEFAULT_ALLOWED_FAILURES_IN_ROW` = 16,384. The comment defends this with a cryptographic analogy: at a 99% failure rate, 16,384 consecutive failures is less likely than breaking AES-192 in one try. It's a refreshingly honest admission that stochastic grammars can generate dead ends.
- **Cross-OS determinism as a first-class constraint.** ASCII-only file names, case-insensitive uniqueness checks on file names ("can cause trouble when the project is exported between operating systems"), and newline normalisation all serve one goal: the same codebase+seed produces the same dataset everywhere.

## Design decisions

The trade-off is expressiveness for provability. There is no context-sensitivity, no constraints between channels (nothing stops an English fragment and its code fragment from drifting apart if the author is careless — the grammar only *encourages* correlation by co-locating the lines), and no semantic validation of generated code. What you get in exchange is a generator with zero model dependence, zero GPU cost, bit-exact reproducibility, and compile-time-checked well-formedness (undefined variable references, negative weights, and duplicate definitions are all `CompilationError`s). The named design patterns in `TERMINOLOGY.md` — Flag (skippable pair), Mixer (all permutations of flags via self-referential variables), Fractal (recursion, flagged as "unstable and dangerous") — are the documentation of what the minimal formalism can express.

## Comparison notes

- [[Data Engineering for Large Models]] walks the LLM data pipeline end to end, including synthetic data; Iskierka is the radically pre-LLM pole of that chapter — synthetic data authored as a grammar rather than generated by a model, with determinism instead of diversity as the selling point.
- [[Gambit]] and [[Woodshed]] generate synthetic evaluation scenarios for agents; Iskierka generates synthetic *training* pairs, and does it with a 1970s formalism (L-systems) rather than an LLM judge — a reminder that the cheapest ground truth is a grammar you wrote yourself.
- [[Lean Software Scaling Laws]] argues data quality and curation dominate scale; Iskierka is the extreme version of curation: every training pair is by construction a valid command/code pairing, but the diversity ceiling is exactly the grammar's size — a hand-written corpus that never surprises its author.
- It also sits oddly next to the agentic-coding sources here: Perun2 is a language built *for* AI to write, and Iskierka is the bridge that generates the supervised pairs — a folk-RLHF-era precursor to the model-distillation loops in [[Poolside Laguna S 2.1]].

#tool #project #synthetic-data #grammar #training-data

---
*Sources: [[raw/iskierka]], [[summary/iskierka]]*
*Last updated: 2026-12-24*
