---
url: https://philipotoole.com/teaching-distributed-sqlite-to-agree-on-what-time-it-is/
date_fetched: 2026-12-23
---

rqlite is a lightweight, open-source, fault-tolerant relational database built on SQLite and the Raft consensus protocol.

v10.9.0 is out now, and for the first time every node in a cluster agrees on what `CURRENT_TIMESTAMP` means. The fix was not to rewrite the SQL, but to take control of SQLite’s clock.


## Understanding the problem

Since its very first release rqlite has performed *statement-based replication*. This means that SQL statements are usually stored in the Raft log exactly in the form they were received. Each rqlite node then reads the Raft log and applies the SQL statements it finds there to its own local copy of SQLite.

But if a SQL statement contains a non-deterministic function, this type of replication can result in different SQLite data on each node – which is not meant to happen. For example, the following statement could result in different data on each node:

`INSERT INTO foo (n) VALUES(datetime('now'))`This is because `datetime()` is evaluated by each node independently, and `datetime()` will almost certainly return a slightly different value on each node. And if a node joins the cluster at a later point, and receives a copy of the Raft log, it will almost certainly get a different value for `datetime()`.

## How rqlite used to solve the problem

Up until this release rqlite solved the problem as follows: every SQL statement was parsed by the node that received the request. If the SQL contained a non-deterministic time-related function, the node rewrote the SQL statement, replacing the non-deterministic time value with the current time in literal form.

Below is a logical representation of how this was done — note that the Raft log is actually present on every node, and the “receiving node” is actually one of node 1, node 2, or node 3.

### But it wasn’t bulletproof

Unfortunately this approach suffered from a few shortcomings. All were documented, but they made working with rqlite less convenient.

The first problem was that the SQL parsing coverage wasn’t complete — there were occasional bug reports of valid SQLite statements failing to be parsed. While these were easy to fix, it remained difficult to ensure complete SQLite syntax coverage. Secondly, rqlite didn’t support rewriting time-related functions when the SQL statement was parameterized and *now* was a **bound** parameter.

But the client could avoid each of these issues with certainty by setting literal timestamps in the SQL they sent — in other words avoid non-deterministic statements completely. But a third issue was impossible to avoid – tables with columns that default to the current time.

Take the following CREATE TABLE statement:

```
CREATE TABLE notes (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
)
```
This is a very common pattern, so not supporting it correctly was a significant shortcoming. Any time a client inserted a record without explicitly setting `created_at`, each node could set a slightly different value for that column. And worse, a node replaying Raft log entries at a later time would get an even later timestamp in that column.

## Enter the SQLite VFS

The SQLite VFS is the abstraction layer which makes SQLite portable across operating systems. If you examine it, you see these two functions:

int (*xCurrentTime)(sqlite3_vfs*, double*);

int (*xCurrentTimeInt64)(sqlite3_vfs*, sqlite3_int64*);

Isn’t that interesting? These are the functions which SQLite calls to learn what time it is **now**. This looks like a way we might control what time SQLite thinks it is! And indeed that is exactly what we can do. But do we need to write an entire VFS just to control these two functions? No — we simply pass through all other VFS calls to the default VFS, leaving these two time functions up to us to handle with what we call the *Clock VFS*.

So how does all this work? Let’s go back to the start. Similar to the *rewriting* solution, the node that receives the request checks the current timestamp. However, instead of rewriting any non-deterministic statement, it simply records that timestamp along with the SQL statement, and packages it all up in an entry for the Raft log.

Next — and this is the key part — when each node processes that Raft entry, the node first configures the Clock VFS so it returns the recorded time to SQLite any time SQLite asks for the current time. We call this *clock pinning*, and it also applies when a node replays its log after a restart. Two important details to note: this pinning is only in place for the duration of the statement execution, and it only takes effect on the write connection to SQLite. The read-only connections are never pinned.

Below is a logical representation of this new design, showing how we end up with the same timestamps on every node in the cluster.

### Signs of a good solution

The fix moved from the SQL text to the environment SQLite runs in, so it covers everything that reads the clock: defaults, triggers, bound ‘now’ and statements the parser can’t handle. The beauty of this approach is that we set out to solve the brittle parsing problem, and realised we could solve the `CURRENT_TIMESTAMP` problem along the way.

When a new design not only solves the original problem, but also solves a second problem, you know you’ve got a better approach.

## Almost bulletproof

While this is a much better solution, but it doesn’t yet cover every single case. A few limits still remain. None are new — they were present in prior releases — but they are interesting.

Using the `localtime` modifier may still product different results, if nodes are in different time zones. Secondly, SQLite extensions may read the clock directly, bypassing the VFS. Finally, if node clocks are skewed, that will also cause problems, but that is an operator issue. The solution there is documentation.

## Next steps

The other major category of non-deterministic functions are random-related. A basic example demonstrates the issue:

`INSERT INTO foo (n) VALUES(random())`This will almost certainly result in different data on each node, unless rqlite handles it. Today rqlite rewrites random-related SQLite functions, but many of the same shortcomings apply. So random is next, and we may need a somewhat different approach.

**Update:** Part two of this series has been published explaining how we fixed random number generation. See Loading the dice in SQLite.
