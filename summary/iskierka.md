---
url: https://github.com/wojfil/iskierka
title: "Iskierka — declarative grammar for paired natural-language/code synthetic data"
author: WojFil Games (wojfil)
date_fetched: 2026-12-24
date_published: 2024-2026 (v2.2.1)
topics:
  - ai-research-and-models
  - developer-tools
---

Iskierka is a small declarative language for defining paired grammars: one grammar over natural-language text and one over code, written side by side in the same production rule so the two outputs stay correlated by construction. Its engine, IskierkaGen, is a header-only C++ implementation (~1,300 lines in `src/iskierka.hpp`) with a pybind11 Python wrapper, distributed on PyPI as `iskierka`.

The formalism is a stochastic, two-channel Lindenmayer system. Each rule (`#variable`, natural-language line, code line) rewrites one variable into two strings simultaneously; variables are evaluated depth-first, and repeated references to the same variable within one rule are evaluated once locally so all instances agree. Rules carry nonnegative integer weights for stochastic choice, `__nothing` is the single built-in empty-string variable, and `#output` is the root every generation starts from.

The intended use is infinite deterministic synthetic data for AI: given a seed and a directory of `.iski` files, `next()` emits fresh (English command, code) pairs forever, e.g. "give me three normal tickets" ↔ `issueTickets(3, TicketType.Normal)`. The reference codebase targets Perun2, the author's file-manipulation scripting language. Failure handling is unusual: a generation attempt that hits the recursion limit (default 1,024) simply fails, and the engine retries up to 16,384 times in a row — the README notes that even at a 99% per-attempt failure rate, all 16,384 failing is less probable than breaking AES-192 on the first try. A split-coin random number generator (splitmix64 with rejection sampling) makes outputs reproducible bit-for-bit across Windows and POSIX, and the parser enforces ASCII-only file names and case-insensitive uniqueness for cross-OS portability.

The project also names its own pattern vocabulary for grammar authors — Root, Leaf, Flag, Decoration, Fractal, Synonym, Fork, Clone, Glue, Mixer — documenting how recursive flags, permutation mixers, and optionality idioms compose in practice.
