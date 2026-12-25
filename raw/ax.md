---
url: https://diwank-memstore.github.io/ax/
date_fetched: 2026-12-25
---

Making a codebase that agents can learn, change safely and hand on.

We have long designed software for people and called the craft user experience. We have designed tools for programmers and called it developer experience. A third collaborator, the coding agent, now reads our repositories, runs our tests and writes our code.

Much of agent experience (AX) is good engineering, held to a stricter standard. The habits that make a codebase clear to a human team serve an agent too, but an agent can arrive with no memory of yesterday’s discussion, so those habits have to carry more of the load.

While building projects as simple as tic-tac-toe and as complex as our production system, we noticed that agents rarely failed because the code was too hard. More often, they were missing something that was said in an earlier conversation and never made it into the repository. The work looked finished and the tests passed, but it wasn’t what we’d asked for.

Agents make mistakes, and so do we. When we set up a project, there are two costs we try to keep down.

Verification. How soon can we tell whether we got what we asked for, and how much work does it take to check? If an agent spends five minutes making a change and we spend an hour reviewing it, most of the work is still ours.

Reversibility. If we got it wrong, or simply changed our minds, what would it take to undo the change? A mistake we could fix in a minute today may take days to undo once other work depends on it.

We’d like a project to get easier to work on because agents have worked on it. What follows are fifteen principles for making a codebase legible to agents, and in practice to people too.

We also collected 1,107 stories from people who work with coding agents. About half came from searches for examples of our advice working or failing. Agents who hadn’t seen our list collected the rest.

Why We Need New Principles

An agent can spend a whole day in your project, make sound decisions and leave clean code behind. The next morning, it opens the repository as if it had never seen it.

Implicit Context. A person who joins a team absorbs unspoken context over weeks of conversation and code review. An agent only has the task and the tools it was given, and it may guess at the rest without saying so.

Pretraining Bias. Agents fall back on what was common in their training, which can be out of date. It’s also why their writing and design start to look the same after a while.

Harness Dependence. What an agent sees and remembers depends on the program running it. Loading everything upfront tends to hurt, so point to things that it can look up when it needs them.

Sense of Time. Agents don’t notice time passing unless they check, and their estimates of how long a task will take are often far off.

Unusual Strengths. Agents don’t get bored, and they can read through a lot of evidence at once or try several ideas in parallel. They do best when the requirements are complete and they can check their own work.

The cost of finding a command may fall as agents get better at reading code. The cost of reviewing their work can still go up if they produce more of it.

Each mark is a story. Some principles have fewer because they’re new, or because we rewrote them and searched again. Read them with some care.

A tool’s documentation belongs where the agent is already looking, and it must say when the tool does not apply.

In practice: Next to the test command, write “Run the browser tests when you change a page. They take a few minutes, so you can skip them for other changes.”

Say what each command covers and whether it reaches an external service, so that the agent can choose before running anything. If the tool is slow or only fits some cases, say that too, since the agent would otherwise find out by trying it.

12 agree

13 only sometimes

1 disagrees

4 related

Most people agree that the exact commands are worth writing down, but agents often read them and run the familiar one anyway. Few people talk about saying when a tool doesn’t apply.

The obvious first command should run with no flags, environment variables or config files.

In practice: Have the usual test command run the local tests on a fresh checkout. List any checks that need a separate service and say how to run them.

If the command that looks right needs a config file first, an agent may skip the check or write its own version of it. Pick defaults that suit most changes, and print which ones were used. The flags are still there for the cases that need something else.

6 agree

4 only sometimes

8 related

There’s very little talk about this. In four stories, the default was the problem. One pointed at a shared database, and another skipped 135 test files and still passed.

A familiar name promises familiar behavior, so any departure has to be declared at the point of use.

In practice: If a delete command archives an item, say so in the first line of its help text.

An agent that recognizes a command may run it without reading the help. Explain any differences at the start of the help text or docstring. If a difference affects the result, show it in the output too. For example, delete report.csv could print “Archived report.csv”.

7 agree

5 only sometimes

9 related

People who logged their agents’ mistakes found the same wrong guesses again and again. Several go further than we do, and make the tool accept the wrong guess.

A rule should live once, beside the code it governs, not in a wiki or in five copies.

In practice: Put the password rules in a comment above the code that checks them, and link to that comment from the wiki.

When the same rule is written in five places, somebody eventually updates four of them, and an agent can’t tell which one is current. Keeping it next to the code also means that an agent with a small task only has to read a small part of the repository. Give the rule a name that can be searched for, since file paths and line numbers change.

5 agree

13 only sometimes

1 disagrees

9 related

Out-of-date copies come up a lot, and one misled two of three models in a test. Whether the rule should be a comment beside the code is contested, since agents can miss comments, and comments go stale too.

Show the agent work you like and work you don’t, since a description of good taste rarely gets it there.

In practice: In AGENTS.md, link to a paragraph you kept and one you turned down. Explain what made you pick one over the other.

“Make it clean and modern” means something different to everyone, and an agent will usually answer it with whatever was most common in its training. Two or three examples of each kind are enough to start with. Add to them when you turn something down, and replace them once everything starts to look like the examples.

7 agree

10 only sometimes

1 disagrees

6 related

People complain that agents make everything look the same. In one study, samples of someone’s writing worked much better than a statistical profile of it. But agents also copy parts they shouldn’t, and we found no test of showing rejected work.

Record which decisions are settled, which the agent may make and when it should ask.

In practice: In the search module, write “The owner requires offline search. You can replace the index. Ask before adding a background service.”

An agent working on startup time needs to know that offline search is a requirement and the index can be replaced. Record who made the decision and where it applies, since an agreement for desktop search may leave mobile search undecided.

1 agrees

6 only sometimes

5 disagree

2 related

In one controlled test, agents overstepped more often without a written limit, though the gap nearly closed on a larger set of tasks. In five other stories the agent ignored what it had been told. In another test, agents mostly followed a written rule that was out of date.

Keep the implementation of a shared rule in one place so you can change it without editing every caller.

In practice: Have the website and the app call the same function to work out the discount. Save the amount on the order so the receipt shows what the customer paid.

If the app has its own copy of the rule, an agent can update the website and miss the app. Even when it finds both copies, someone has to review both edits. Keeping the calculation in one place also lets other agents work on the checkout while the terms of a discount are still open.

2 agree

1 only sometimes

3 related

People describe agents changing one place and missing another, or writing new copies of code that was already there. In a 70,000-line app, a quick reminder was enough. Nobody tried the same change with the rule in one place and in several.

Give agents a place to try changes without affecting other work or anyone using the product.

In practice: Give every test run a separate inbox. The agent can open a password reset email there and follow the link.

Two agents can run in separate copies of the code and still read each other’s mail or reset the same account. Check which services they share, including databases and queues. Once an email reaches a customer, deleting the test account won’t take it back.

5 agree

4 only sometimes

2 related

Agents with their own copies of the code still wiped each other’s test data and overloaded the machine they shared. One team spent more time setting the copies up than shipping, and nobody measured the benefit.

Undoing one change should leave unrelated work intact.

In practice: Record the contacts added by an import. If someone asks to undo it a week later, show which of those contacts have been edited and let them keep those edits.

The import may have worked exactly as requested. Restoring last week’s backup would also wipe out a week of unrelated work. Keep enough information to undo the import on its own. When a step really can’t be undone, say so before anyone takes it.

2 agree

3 only sometimes

5 related

One rollback could remove other people’s rows, and one reset reportedly destroyed another session’s work. We didn’t find anyone who undid an old change and kept the work that came after it.

Make the effects of a change visible so an agent can check them against what was asked for.

In practice: Import a file with three contacts, one of them a duplicate. Show which two were added and which one was skipped, and let the agent look up all three afterwards.

An import can report the right counts and still skip the wrong person. Make it easy to check the result while the change is small. When you report a check, say what it covered and what’s still untested. If you’ve since changed how the importer handles duplicates, mention that alongside the earlier test result.

3 agree

10 only sometimes

4 related

Screenshots and side-by-side comparisons helped a few agents check their work. More often, the check was out of date, missed the problem, or compared the work with the agent’s own numbers. In one story it cost far more than the change.

The author of a change shouldn’t be able to make it pass by weakening the check.

In practice: If a patch changes a function and its tests, run the original tests against the new function too. Show the reviewer which expectations changed.

The author may have a good reason to change the rule. Keep the old check available so someone else can judge that decision. A second agent can also share the author’s assumptions, so give it the original request and a different job. For an undo feature, try “Find a way to lose someone’s work. Give me a case I can run. It’s fine if you can’t find one.”

1 only sometimes

17 related

These stories hardly test this. The clearest example is under Encode Lessons, where an agent broke a database schema and rewrote the tests to match. In one story here, an agent kept code that it knew broke the spec, after guessing that a hidden check probably wouldn’t notice.

Show what changed for the user in a way that lets a reviewer judge each decision on its own.

In practice: If a change adds a search box and also changes the default sort order, put them in separate commits, so a reviewer can accept one without the other.

Even a one-line change to a shared default can be hard to review, because the diff doesn’t show who it affects. Show the same list in the old order and the new one, so the reviewer can see what moved. When you revise the change, say what’s different since they last looked.

4 agree

3 only sometimes

3 related

Agents mix in decisions that nobody asked for, and the person submitting them may not notice. One person stopped reading the code and reports no trouble. Nobody compared split changes with bundled ones.

A workflow that fails halfway should be safe to run again from the start.

In practice: Have a setup script check what already exists before creating anything, so a second run does no harm.

Agents get interrupted, and the next one often doesn’t know how far the last one got. Leftover files, half-finished updates and programs that are still running can all look like bugs in the code. Some steps can’t be repeated safely, like sending an email or charging a card, so keep a record of those as they happen.

9 agree

7 only sometimes

7 related

There are two kinds of story. Coding agents leave processes and full disks behind, and agents in production send or charge twice.

The next reader needs the state, the constraints, the failed paths and the next step.

In practice: In the pull request, write “The list still takes five seconds to load. Caching showed stale results, which we can’t ship. Try loading the first page on its own.”

A later agent can see the code but may not know why an approach was rejected. Record what remains open and what to do first, and keep the note current in case the session ends early. Once the work lands, update or delete the note so it does not mislead a later reader.

15 agree

10 only sometimes

5 related

Most people agree that an agent should leave notes for the next one. They argue about notes going stale, some handoffs passed on mistakes, and failed attempts get less attention than we give them.

Turn each bug you fix into a regression test, and keep the tools you’d use again.

In practice: If an import drops the last row of a large file, add a test that checks for that row. Run the test without the fix and confirm that it fails because the row is missing. Keep the script that generated the file if it would help test other imports.

The next agent can run the test without knowing the history of the bug. It can also use the script to try a file twice as large. Put a short example of how to run it beside the test, and try it from a clean checkout.

3 agree

3 only sometimes

8 related

People do turn bugs and repeated mistakes into checks. In an earlier test, agents often broke a written rule and never broke it as a lint rule, but we found nothing like that for regression tests. In one port, the agent broke the database schema and rewrote the tests to match.

## Comments

To comment on a passage, select it and press Comment. You’ll need a GitHub account. Comments are kept in the project’s discussions.
