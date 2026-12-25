---
url: https://blog.greenflagged.dev/posts/2026-12-22-decoupling-software-experts-from-domain-experts/
date_fetched: 2026-12-25
---

# Decoupling software experts from domain experts

Domain experts can build and iterate on prototypes now. Experienced developers still have to productionize and operate them.

One of the more difficult realizations I had in my career was the fact that no one was paying me to “write code.”1
I was being paid to solve business problems, which required me to understand the domain in which the business operated.
Software development has had a high barrier of entry for years. The base of knowledge required to productively
work on production systems ranges from local development setup, database design, frontend design and development, backend
development, to hosting, DevOps, architecture, and beyond. Specific vendors also require specific knowledge, and cloud computing
and distributed systems knowledge is a whole extra curriculum.

And then after learning all of those things about how to successfully build and operate software, you need an actual problem to solve. This is where the second domain enters the picture. I want an app (software) to track my bowling scores (domain). Do you know off the top of your head how bowling scoring works? Do you know what a clean game is? A makeable spare? No-tap? Brooklyn? Greek Church? Big 4? PAP? Axis tilt?

Unless you’re a pretty avid bowler, even keeping score can be confusing. It would be very difficult, dare I say impossible, for someone to write a bowling scoring algorithm without understanding entirely how bowling scoring works. For my entire career I have been required to not only understand how to build and operate software, but to also understand the intricacies of multiple different domains, often at the same time.

I worked in digital gift cards for 6 years. During my time there, I not only had to learn about how gift cards are issued and how the money flows between parties, I also had to understand how to design a database that could do proper bookkeeping. These accounting rules are well-defined and known by accountants, but I had to learn them to make our database work as expected. I never even expected the domain of gift cards to be that interesting, but I find that the more you look at any domain the more complex it starts to appear. This isn’t even including legal considerations of the industry, which are best left to a lawyer, but may require your system to comply.

Software development and operation remains difficult. Claude and AI tools can certainly help, but are most useful in the hands of experts. We have already turned over into a new era of development with agents and LLMs. I believe we’ve also enabled the ability to decouple the software expert from the domain expert in a way that has never been possible before.

## So what has changed?

Bowling has been around long enough that LLMs and coding agents can likely write a “bowling scoring algorithm” in a moment. Ultimately, the game of bowling is relatively simple to implement. Anyone that already knows about containers, compilers, HTTP, or other development tools will be able to understand and write a bowling scoring algorithm with relative ease. A complete test suite would check the work.

But what about approaching the problem from the other direction? Can a bowling expert with no experience writing code work with an agent to get a working bowling scoring app?

This is a trick question, and we don’t have enough information to answer it. We should start by working backwards from what we want to deliver. When you’ve been in the software industry for a while, you learn that focus tends to be one of the most important things. When customers get their hands on that first version of software, their eyes grow big, and they start to see just how useful custom software can be. They will inundate the product owner with requests, who must then exercise judgment about where development efforts will be focused.

Traditional advice is to throw away the first prototype, which has never really been an economical decision to make. Often it just gets refined, borrowed from, and subtly changed as the requirements morph. Agentic coding has made rapid iteration an extremely viable and productive workflow. For the first time, domain experts with very few computer usage skills can make computers do what they need. They can get real-time feedback in a tight loop, rather than waiting hours or days for a developer to make changes and ship them.

I’ve written before that “Software only needs to be as good as its use requires,” which is where the challenge comes from.

Are you writing a scoring program for your kid who set up a toy bowling lane in the basement with plastic pins? Are you a bowling chain that owns 20+ buildings and needs to sync/archive/query the scores from any given game? Does the complexity live somewhere in between?

Anyone with an LLM would be able to produce something that works for a child. It takes a bit more planning and experience to build and run an app that scales to multiple bowling centers and hundreds of bowlers/games per day. Even though the domain of bowling hasn’t changed, the challenges that you face as you scale do change. The stakes are small for a basement project, not so much for a large business.

## Software complexity does not equal value

Bowling is a pretty well understood and limited example. There are 10 pins on the lane, and gravity is pretty hard to change.
Any bowling expert would be able to produce the rules for scoring, feed them to an LLM and build a useful app for *personal* use.
Anyone using the app to track/log/archive their scores would be getting a great amount of value out of the app, and it would
(in terms of code) be a very simple app to build.

When the solution graduates to being more than a personal app, the complexity starts to increase. Syncing data across the internet, race conditions, dealing with timezones, and storing hundreds of games per day are more complex still. More users and data means more complexity, but doesn’t necessarily add more value to each individual’s experience.

Software tooling has long been expensive, and relatively generic. A software startup would necessarily need to sell software to many slightly different users in order to make a profit. Development was expensive because developers needed to become experts in the domain they were writing software for. Today, expert-produced prototypes can drive development forward. Agents shorten feedback loops and agile iteration works much faster. Working software (as verified by the domain expert) is the measurement of success.

Simple2 software can produce enormous value for your business. Distributing that software to your entire company can be
a force multiplier, but increases the complexity of running the software itself. An experienced software operator or two can operate
many simple applications for a medium-to-large business without much difficulty. It starts to become a problem when the applications
themselves start to get complex (from an operational perspective).

The future of working together with domain experts is bright. LLMs greatly reduce the communication barrier and feedback loops for both parties. A working prototype becomes a software specification that can be planned, architected, and made to last by an experienced developer. Change requests can be specified from production software and validated by the experts even before the system is modified.

Is there some software solution that your business needs? Go ahead and whip up a prototype with Claude. See how much value it could provide. Then, I suggest working with an experienced developer to see what it would take to safely bring that prototype into production. There may still be a few things developers need to learn about the domain to make it fit into a computer system, but the cost to start and iterate has been greatly reduced.
