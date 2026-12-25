---
url: https://developforperformance.com/IntuitiveWildcardQueries_GuideForDataArchitects.html
title: "Intuitive wildcard-driven queries for scalable semistructured data — A data architect's guide"
author: Kirk J. Krauss
date_fetched: 2026-12-25
date_published: 2026-12-23
topics:
  - databases-and-data
  - software-engineering-craft
---

Kirk J. Krauss (long-time lead developer of PurifyPlus runtime components, Dr. Dobb's contributor) presents wildcard-driven methods for searching and querying semistructured data — JSON, XML, CSV, natural-language citations — implemented in a C++ class, `FastUtf8::Uniseries`, downloadable from his GitHub. The piece is half technical guide, half grievance essay: it opens with a long claim that data-science publications, Stack Overflow (owned by "machine learning investors"), and newsletters have all refused to carry it, framing this as structural censorship of non-ML innovation.

The technical core is a family of declarative text-query primitives. **Targeted wildcard search** finds a match on a `*`/`?` pattern and returns the locations of the text matched by the pattern's zeroth and last `*` wildcards, so slices can be extracted without loop logic. **Vectorized wildcard search** populates a `MatchVector` with begin/end code-point locations for *every* `*` in the pattern — fields of interest are left literal in the pattern (not wildcarded out) so their values land in the vector; the demos extract ages and street names from flat records and author names from MLA citations. **Wild select** wraps a vectorized search in a depth-first traversal of hierarchical data and behaves like a basic SQL SELECT with FROM/WHERE/JOIN/ORDER BY: an integer level parameter says at which hierarchy depth tags associate with values, results land in a `std::set` of MatchVectors ordered by a comparator, and a query like `<generation>*<silent>*<entry>*<surname>*</surname>*<dob>*</dob>*<state>nj</state>*</entry>*</silent>*</generation>` selects New Jersey-born silent-generation authors. The same code runs over Russian XML and JSON with only the pattern and nesting level changed. **Tokenset search** tokenizes mixed-language content (English period + Japanese kuten) on any of a set of delimiters in a single pass, and basic content search emphasizes as-needed UTF-8 case folding over up-front conversion.

The scalability story is the data-architecture payoff: `Uniseries` objects can wrap buffers left in place (no copy, no destructor-freeing a slice of a large mapped file), letting queries narrow onto "leave-in-place slices" of a file mapped view-by-view from disk — pushing usable performance toward "virtual address space scale," beaten only by a structured schema. The article closes with a roadmap (multi-path JOINs, range queries, a SQL-SELECT translation layer, ports beyond C++) and a note that recursive regex can approximate wild select but loses on comprehensibility, ORDER BY, and performance.
