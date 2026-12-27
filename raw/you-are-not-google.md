---
url: https://thiesen.dev/posts/you-are-not-google/
date_fetched: 2026-12-27
---

# You are not Google

A lot of the agent advice going around comes from people who work at AI labs. Some of it is great. But a lot of the workflows they show off only make sense if you have their token budget, and almost nobody does. Most developers have one $200 subscription if they're lucky, and a manager who says no to more.

We've been here before. Ten years ago the gurus worked at Google, and the advice was about infrastructure instead of agents. Now Google is an AI lab too.

## How many tokens are we talking about

Lauren Tan (poteto) is one of the most followed people in this space. She worked on React at Meta, then at Cursor, and now works on Grok Bot. She shares a lot of her setup, and a lot of it is thoughtful. She's also unusually open about her usage. In August she said she probably averages about 15 billion tokens a day. In her November AI Engineer talk she said she personally shipped about 3,000 pull requests to production in a month.

Here's a rough price on that, at list prices:

| Per day | |
|---|---|
| 15 billion tokens at $0.50 per million (a cheap cached-input rate) | $7,500 | 
| A $200 a month subscription | $6.67 | 

That's over a thousand times the budget, and the real number is higher because output tokens cost far more. She doesn't pay that bill. Neither do most people at labs. You would.

Meanwhile companies are going the other way. Uber spent its whole 2026 AI coding budget by April and capped engineers at $1,500 a month per tool. Walmart, AT&T and Meta have pulled back too.

## The workouts in question

These are the patterns that look great on a timeline and fall apart on a budget:

- **Swarms and software factories.**Dozens of agents planning, coding, reviewing and merging. I already wrote about why I don't build software factories, and cost was the smaller reason.
- **Best of N.**Run the same task ten times, keep the best one, throw away nine. It works. It's also ten times the bill for one result.
- **A committee of reviewers on every change.**Several agents arguing about each PR. In November Lauren wrote that she now considers "adversarial reviews mostly a waste of tokens." Good on her for changing her mind, but anyone who copied the earlier advice paid for the experiment.
- **Prompts that assume the budget.**She shared a prompt that audits every agent-facing doc in a repo, replaces what it can with code, then proves empirically which text earns its place. A reply summed up what a lot of people thought: "poteto just assumes we all have unlimited tokens to burn."

To be fair to her, she has warned that using multiple frontier agents burns a lot of expensive tokens if you're price conscious. The caveats exist. They just don't travel as far as the screenshots of a thousand merged PRs.

Then there are the incentives. Jensen Huang, whose company sells the GPUs that make tokens, suggested engineers should get tokens worth about half their salary again. Labs make more money when you use more tokens. That doesn't make the advice wrong. It does mean nobody giving it has a reason to tell you to use less.

## You are not Google, the first time

In 2017 Oz Nova wrote You Are Not Google. The argument was simple. Engineers kept picking tools because Google, Amazon or LinkedIn used them, not because they had the same problem.

The examples hold up:

- **MapReduce.**Built for processing the whole web. Joe Hellerstein told his database class: "there's like 5 companies in the world that run jobs that big." Everyone else did all that I/O for fault tolerance they didn't need.
- **Kafka.**Built at LinkedIn for about a trillion events a day. Startups with a few hundred transactions a day adopted it anyway, about ten orders of magnitude smaller.
- **Cassandra.**Descended from Amazon's Dynamo, which was built for write availability at Amazon's scale. One team Nova describes considered it for a read-heavy table small enough to read off an SSD in about five seconds.

Meanwhile, in 2016, Stack Exchange was serving 200 million requests a day on four SQL servers.

None of those tools were bad. Google really did need MapReduce. The advice was right for the people giving it and wrong for most people taking it. Nova's fix was a checklist called UNPHAT, and the first step is the one that matters: understand your own problem before you look at solutions.

The same thing is happening again, with tokens instead of servers.

| 2017 | Now | |
|---|---|---|
| The guru works at | Google, Amazon, LinkedIn | An AI lab | 
| What they have that you don't | Planet-scale traffic | Near-unlimited tokens | 
| What gets copied | MapReduce, Kafka, Cassandra | Swarms, best of N, review committees | 
| What you get | Complexity without the scale | Rate limits and a bill | 

And this time Google is one of the labs.

## Xerox PARC was right, just early

The more generous parallel is Xerox PARC. In 1973 PARC built the Alto: a mouse, windows, a bitmapped screen and Ethernet, at about $32,000 each (about $140,000 today). They built around 2,000 of them and put one on every researcher's desk. Butler Lampson's 1972 memo bet that memory would get cheap enough to make that sensible later. PARC was living in the future on Xerox's budget.

They were right about the future. But in 1981 Xerox tried to sell it as the Star: $16,595 a workstation, and $50,000 to $100,000 to set up an office. It sold about 25,000 units. The ideas reached normal people in 1984 with the Macintosh, at $2,495.

That's the fair read on lab advice. A lot of it is probably a preview of how everyone will work once tokens are cheap. Following it at full scale today is buying a Star in 1981. You can wait for the Mac, and take the parts that already fit.

## Then xQc tried it

This month the streamer xQc started building games live with coding agents. He doesn't code. He ran swarms of agents, yelled at them, and had spent around $10,000 within a week. OpenAI's Thibault Sottiaux raised his token allowance. Lauren called him a "generational prompter" and joined his stream to give him advice.

It's close to a natural experiment: a lab-sized token budget with none of the experience. As of this week his Roblox game technically works. He deleted a snowboarding prototype after calling its files "basically a virus." It's still going, and it might turn into something fun. But the tokens clearly weren't the bottleneck.

The best part is what the experts told him on that call. One tip was to show the agent reference images instead of describing what you want. That advice is cheap. It works on a $20 plan.

## What to take from the gurus

*A quick filter for agent advice.*

The parts that scale down are usually the best parts anyway:

- **Verification over volume.**Tests, types, lint rules and deterministic checks. Lauren pushes this hard, and it saves tokens.
- **Write it down once.**Turn repeated corrections into rules or skills so agents stop making the same mistake.
- **Start with one agent you trust.**Add a second only when the first is reliable.
- **Decide what you want first.**A clear spec beats ten drafts you throw away.

The rest is MapReduce for a startup. It's real, and it works at their scale. You are not Google. These days that includes Google's AI lab.

In Software is cheap. Taste isn't. I wrote that the part worth paying for is the decisions. Tokens make code cheap. They don't make it good, and buying more of them doesn't buy judgment.
