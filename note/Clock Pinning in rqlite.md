# Clock Pinning in rqlite

Philip Otoole explains how rqlite v10.9.0 makes every node in a Raft-replicated SQLite cluster agree on `CURRENT_TIMESTAMP` — not by rewriting SQL, but by hijacking the two VFS functions SQLite uses to ask what time it is, and pinning the clock to the value recorded in the log when the statement was committed.

---

Statement-based replication is beautifully simple: store the SQL in the Raft log, replay it everywhere. Its weakness is any function whose answer changes — `datetime('now')`, `random()`, `DEFAULT CURRENT_TIMESTAMP`. rqlite's first fix was to parse incoming SQL and rewrite time functions into literals, which worked but never fully covered SQLite syntax, missed bound parameters, and structurally couldn't touch column defaults. The new fix goes one level down: a "Clock VFS" that passes every call through to the default VFS except `xCurrentTime` and `xCurrentTimeInt64`, which return a time recorded in the Raft entry itself. The pin lasts only for that statement, only on the write connection — reads are never pinned.

---

## Key quotes

> "The beauty of this approach is that we set out to solve the brittle parsing problem, and realised we could solve the `CURRENT_TIMESTAMP` problem along the way."

The tell of a level-shift fix: the new mechanism subsumes the old problem rather than patching its symptoms. Patch-at-the-text-layer chases syntax coverage forever; control-the-environment layer covers defaults, triggers, and bound parameters in one move.

> "These are the functions which SQLite calls to learn what time it is **now**. This looks like a way we might control what time SQLite thinks it is!"

The insight was already sitting in a public interface — SQLite's portability abstraction exposes its clock as two function pointers. Good systems work is often just reading the layer below you carefully.

> "When a new design not only solves the original problem, but also solves a second problem, you know you've got a better approach."

Worth quoting because it's a falsifiable heuristic, not just satisfaction: if the fix only helps the case you aimed at, suspect you patched a symptom.

## Themes

#concept #pattern #tool

- **Determinism as the invariant**: replication correctness here reduces to "same statement, same environment, same result." Everything else is engineering.
- **Fix the layer, not the text**: rewriting SQL is a syntax-layer patch; the VFS is a semantics-layer patch. The second dominates the first.
- **Honest limits**: `localtime` across time zones, extensions that bypass the VFS, and skewed node clocks remain — the author names them rather than hand-waving.

## Take

This is a small, exemplary piece of systems writing: a real bug, a failed first fix, and a second fix that generalises. The opinionated part is that the "signs of a good solution" section is the actual payload — the clock pinning is almost a footnote to the lesson that you should look for fixes that dissolve adjacent problems. It also quietly validates rqlite's founding bet that statement-based replication plus cleverness beats shipping a heavier engine; the remaining holes (`random()`, clock skew) are acknowledged debts, not hidden ones. The follow-up on random-number pinning will be the test of whether the VFS trick generalises or was a clock-specific gift.

## Related

- Strengthens [[Distributed Systems]] with a concrete, well-scoped case of the classic problem that non-determinism breaks replicated state machines — the same terrain as [[21 Years and Counting of Eight Fallacies of Distributed Computing]], where "the network is reliable" gets a sibling: "the clock is consistent."
- Nuances [[State-Oriented Consistency]]: that framework asks what each piece of state actually requires; here the answer for timestamps is "identical across replicas," and the mechanism is pinning the environment, not the data.
- Complicates [[Event-Driven vs Polling Architectures]]'s trigger-architecture framing in a different register — the cost surface here is determinism of replayed events, showing that what an event must carry depends on what replays it.

---
*Sources: [[raw/teaching-distributed-sqlite-to-agree-on-what-time-it-is]], [[summary/teaching-distributed-sqlite-to-agree-on-what-time-it-is]]*
*Last updated: 2026-12-23*
