---
url: https://philipotoole.com/teaching-distributed-sqlite-to-agree-on-what-time-it-is/
title: "Teaching distributed SQLite to agree on what time it is"
author: Philip Otoole
date_fetched: 2026-12-23
date_published: unknown (v10.9.0 release, ~2026)
topics:
  - databases-and-data
  - distributed-systems
---

rqlite, the fault-tolerant distributed database built on SQLite and Raft, has always replicated by storing SQL statements verbatim in the Raft log and replaying them on each node. That breaks for non-deterministic functions: `datetime('now')` evaluates independently on every node, so replicas diverge, and late-joining or restarting nodes replaying the log get even later values. The old fix — parsing each statement and rewriting time functions into literals — never covered full SQLite syntax, missed bound `now` parameters, and crucially couldn't handle `DEFAULT CURRENT_TIMESTAMP` columns at all.

v10.9.0 replaces rewriting with a **Clock VFS**: a thin SQLite VFS layer that passes all calls through to the default OS backend except `xCurrentTime`/`xCurrentTimeInt64`. The receiving node records the current timestamp alongside the SQL in the Raft entry; when any node applies that entry, it pins the clock to the recorded time for the duration of the statement on the write connection only. Every node evaluates the same statement against the same clock — "clock pinning." This also fixes restart replay for free.

The author flags the design smell of a good solution: fixing the brittle parsing problem turned out to also fix `CURRENT_TIMESTAMP`, because the fix moved from SQL text to the environment SQLite runs in. Remaining gaps: the `localtime` modifier (cross-timezone clusters), extensions that read the OS clock directly, and skewed node clocks (an operator problem, solved by docs). Next target: `random()` and other non-deterministic functions, which still use the rewriting approach and may need a different trick.
