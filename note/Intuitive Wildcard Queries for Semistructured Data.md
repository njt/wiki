# Intuitive Wildcard Queries for Semistructured Data

Kirk J. Krauss argues that wildcard-driven query methods — targeted search returning wildcard-match locations, a vectorized search tracking every `*`'s match, a "wild select" that behaves like a SQL SELECT over JSON/XML hierarchies, and tokenset search for mixed-language delimiters — form a coherent, declarative, regex-free toolkit for semistructured data that scales to mapped-view ("virtual address space") size, all implemented in his open-source `FastUtf8::Uniseries` C++ class. The article is wrapped in a bitter claim that ML-invested publications and Stack Overflow have censored the work, which is both the essay's frame and its biggest credibility problem.

---

## What it argues

The technical thesis: loop-based parsing and regular expressions are the wrong tools for querying semistructured content. Regex is declarative but "require[s] relatively complex internal processing"; a wildcard query is easier to read, cheaper to execute, and — because patterns carry positional information about which `*` matched what — doubles as a field extractor. Wild select extends this up a hierarchy: wildcards map to nesting levels, a level integer says where tags bind to values, and the result set supports ORDER BY via a comparator. The performance ceiling, Krauss admits, is "beatable only with a structured schema" — the honest framing of the whole piece.

## Key quotes

> "A wildcard-based query can be far more understandable to more people than an equivalent regular expression, and it can operate more efficiently too."

The comprehensibility claim is the most defensible part. Anyone who has debugged a recursive regex over XML knows the syntax "challenges the limits of human comprehensibility," as Krauss puts it later. A pattern like `<generation>*<silent>*<entry>*<state>nj</state>*` is readable at a glance by a non-specialist — closer to how SQL won over query algebras than to how regex won over parsers.

> "It's not as though there's no room left for innovation, or for improvement generally, in the larger fields of data architecture or software development."

This is the essay's real thesis, and it's worth taking seriously even if the censorship narrative is overwrought. The idea that the ML funding monoculture starves non-ML tooling of attention has a true core: deterministic, repeatable text-query methods genuinely are unfashionable, and [[Text-to-SQL in the Real World]] shows the ML alternative failing at exactly the kind of messy, idiosyncratic data this toolkit targets.

> "Classic string functions tend to operate on a string as a whole, ending either at a terminating null or at a limit associated with the string's full length."

The scalability section is the sleeper contribution. The insight is that standard string APIs assume the buffer *is* the object, which makes slices of a large mmap'd file dangerous — a slice object with a destructor would free live memory. `Uniseries`'s wrap-without-owning construction mode is the enabling trick, the same leave-in-place discipline visible in [[Luxir — Full-Spectrum Search Engine]]'s mmap'd immutable segments.

## Key themes

- #concept — wildcard queries as declarative field extraction; the MatchVector as a positional result set
- #pattern — slices-not-copies: wrapping mapped memory rather than owning it, for data that outgrows RAM
- #tool — FastUtf8/Uniseries, C++, downloadable with demos (MLA citations, XML/JSON author data, regex-vs-wild-select performance)

## Critical take

The engineering is real but the rhetoric oversells. Two caveats: first, every benchmark in the piece is against "smallish data sets" or PCRE2 in one demo — "performance beatable only with a structured schema" is asserted more than measured, and no comparison appears against mature alternatives (jq, GIN/trigram indexes, columnar scans). Second, the censorship framing does the work a disservice: gatekeeping at Stack Overflow and trade press is a real, documented dynamic, but "I submitted it and got no response" is also the universal experience of every crank with a pet technique, and the essay can't distinguish which case it's in. The strongest version of the argument is the one the article half-states: ML-everywhere discourse has crowded out funding and attention for boring, verifiable data plumbing — a claim better supported elsewhere than by this submission history. The code being on GitHub with demos means the argument can be settled empirically, which is the right way.

Where it fits the wiki: this is the deterministic end of the retrieval spectrum — no embeddings, no index, just readable patterns over raw text — which is exactly the philosophy [[Mnemo]] defends when it ships `LIKE %text%` over an unused embedding column, and [[SQLite Is All You Need]] defends more broadly. It also nuances [[Luxir — Full-Spectrum Search Engine]]: where Luxir builds a native-code index engine, Krauss argues you can sometimes skip the index entirely and scan declaratively over mapped slices — the trade-off between index maintenance cost and scan simplicity, at a smaller scale.

---
*Sources: [[raw/intuitivewildcardqueries-guidefordataarchitects-html]], [[summary/intuitivewildcardqueries-guidefordataarchitects-html]]*
*Last updated: 2026-12-25*
