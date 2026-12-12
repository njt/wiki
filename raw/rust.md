---
url: https://shopify.engineering/rust
date_fetched: 2026-12-13
---

*Each dot marks a doubling of the specs.*

How do you rapidly rewrite a battle-tested system serving 5.5% of all websites (more than 14% of US ecommerce), and build enough confidence to replace it fully ahead of its highest traffic season?

This summer, a small group of Shopify engineers set an ambitious goal: rebuild the web application behind millions of online storefronts in time for Black Friday.

Twenty years of Liquid-powered themes and billions of daily requests depend on Shopify’s Storefront Renderer, and we saw an opportunity for large performance gains if the rewrite landed ahead of our merchants’ most important weekend. The challenge was getting there confidently.

Even with a fleet of AI agents, rewriting millions of lines of Ruby in 90 days is no task for blind chance. Every change needed fast, automatic verification that the new renderer matched the vetted behavior of the old one, and assurances that it would scale. So we built the **closed-loop software factory** first.

*A fleet of agents worked together to concurrently implement known spec requirements while continually discovering new ones.*

By Black Friday, we had merged nearly 20,000 pull requests, averaging 1.4 million lines changed per week.

Rust is now serving tens of billions of daily requests and smoothly running our largest flash sales in production at half the CPU utilization and half the median response time, with pages loading up to 3x faster for several of our largest merchants.

This post covers how we safely rewrote a large and dynamic **multi-tenant web application**: the loop that verified every change, the architecture our agents built on, and our battle-testing against production traffic.

## Why rewrite?

We had nearly run out of ways to make the Ruby renderer faster. Earlier this year, months of runtime improvements and out-of-band garbage-collector tuning had successfully cut fleetwide latency by more than 20 percent, but the returns were flattening out. The Ruby renderer was once its own hefty migration, carved out of our Rails monolith by hand over multiple years dating back to 2019, deployed globally, and subject to extensive performance optimization efforts. Liquid, the template language that every theme is written in, runs on a virtual machine, and that VM was already Rust inside the Ruby process, with roots dating to liquid-c in 2014.

However, each value that a template read from a shop object still meant a call from Rust into Ruby across a foreign function interface, the boundary between the two runtimes. Nearly half of CPU time was caught inside Ruby’s object model and lock contention: spread thin across the request lifecycle without any singular remaining smoking guns. The VM was effectively trapped like a fast car stuck between stop signs.

*In the Rust renderer, the same reads stay inside one runtime.*

Why couldn’t Ruby’s JIT make those calls cheap? YJIT could indeed compile the Ruby methods it frequently encountered, but it couldn’t reduce the overhead of frequent VM exits via generic dispatch over the C API, and Liquid’s flexibility meant a long tail of paths not encountered often enough to compile.

More threads were no help either because Ruby’s **global VM lock**, like Python’s GIL, lets only one thread run Ruby at a time. Furthermore, over a third of remaining request time was spent waiting for data, and our split-brain Ruby/Rust runtime was poorly suited for concurrent IO. Porting one more piece to native code would only have moved the boundary, so we were left with rewriting the whole renderer to achieve a unified architecture.

## Parity: the complexity of replacing Storefront

Textbook advice says never to rewrite a working system from scratch, and a brand new renderer ordinarily means a big-bang cutover. We kept ours incremental by applying the Strangler Fig pattern at the routing layer (Envoy). Both renderers ran side by side behind it while routing rules moved whole requests, path by path and shop by shop, in steps we could undo. Any buyer could be served by either renderer, so both had to return the same page.

Though they may seem highly-cacheable, storefront pages are incredibly dynamic. Page personalization includes the buyer’s market and language, who is signed in and which products are available to them, what’s in their cart, their currency at the live exchange rate, whether they’re a human or shopping agent, and many additional inputs.

The same codebase that renders Liquid pages serves about 140 endpoints in all, including the GraphQL Storefront API, endpoints available to Themes over JS, Search APIs, the Universal Commerce Protocol for agents, and numerous other features. Liquid itself has been in production at Shopify since 2006 and we still support any page untouched from that era.

Five layers interact in rendering any Liquid page: more than 300 domain-specific Shopify objects, filters and tags, the merchant’s theme, the shop’s data and settings, the dynamic request, and of course raw Liquid semantics itself. In the theme layer alone, Shopify’s flagship theme Horizon has 555 drop-down settings in the Admin.

Twenty years of themes also bring **Hyrum’s Law** to bear: with enough users, every observable behavior, here every possible byte of the HTML, is one that somebody depends on, whether the docs declare it or not. This may include even commonly misunderstood behaviors, like `{% if a and b or c %}` being read right to left, as `a and (b or c)`, or `{% if cart.item_count %}` passing on an empty cart since only `nil` and `false` count as false.

*Twenty years of themes depend on many arbitrary quirks of Liquid behavior.*

What, then, do you check a rewritten application against? Had we attempted to design a specification in advance, it would have described the renderer we *believed* we had, rather than behavior as it existed in the real world. So we knew that `correctness` would mean rendering **the same bytes as the Ruby renderer** for the same request against the same state.

We already had checks for parts of this. Extensive prior effort had specified open-source Liquid through conformance tests, with fuzzing to reach interpreter inputs that no test named. A service we call the Verifier also checked Storefront Renderer deployments by replaying shadowed requests out-of-band, but we had no fast local verification loop covering all five layers involved in rendering themes.

In fact, we had already tried a slower loop through the Verifier alone: on each turn, we generated code, deployed it, replayed recorded requests, and analyzed the HTML that differed. Every guess cost us a deploy of more than 40 minutes, and we had to cluster a spiderweb of HTML diffs into grouped root causes for LLMs to further investigate. We also still had most of our 140 endpoints to cover.

*Running the Verifier is a slow loop. We needed one that could run locally.*

### The specs: a shared JSON contract for rendering Storefronts

The last weeks of the summer went to the part that would judge the renderer: a format for local-first specs, a runner for them, and the first saved examples. Each spec is a language-agnostic, declarative JSON description of an end-to-end request and its response. A spec runs against a fixed **baseline** of database rows, and carries only the rows it adds or changes as a patch.

The spec below began as a Ruby test about money, in which a buyer in Sweden opens a product page (`?country=SE`) on a shop that sells in Canadian dollars.

*Trimmed from 10 recorded headers and 11 checks: a field the runner doesn’t know fails the load, so a misspelled check can’t be silently skipped.*

The specs take the form of Given-When-Then to specify behaviors by example. *Given* the rows in the spec’s patch, *when* its `steps` send the request, *then* each of its `checks` must hold on the response.

The example provided, for instance, covers conversion to `714,00 SEK` (note the comma) for a price that would typically display as 100.00 Canadian dollars. Specs can also list side `effects` such as the timing metric in this case. Many other specs test tracking events, expected log lines, outbound service calls, and writes to the cache and the database.

Our first task was to import a large volume of Ruby’s existing integration tests into this shared format. We parsed the syntax tree of every test with Prism, turned each assertion into a check with auditable provenance, ran each test against an unchanged Ruby renderer to record its full request and state requirements, then had agents help to reduce our tests (and fold-in white-box assertions) to the smallest possible set with comparable coverage. About half of our spec library was imported this way.

*Each check keeps the Ruby file and line of its assertion, and the same JSON file can judge Ruby, Rust, or any implementation behind an adapter.*

For every spec file, our build pipeline generates a Rust test that installs the spec’s rows in a local database and sends the request through the same service layers as production. A guess that had cost us a deploy of more than 40 minutes could now be checked on a laptop, against a spec that runs in a fraction of a second. The runner treats each known failure the way pytest treats a **strict expected failure**. A spec that the Rust renderer can’t pass yet carries a `known_failure` mark, and a marked spec that starts to pass fails the run. Marked failures therefore had to come off in the same change that made a spec pass.

*The excerpt is a pagination spec imported from a Ruby test.*

At the start of week 1, all we had in Rust was the skeleton to load data and render basic JSON, and our Black Friday goal was twelve weeks out. On the first day of that week, the Rust renderer passed its first 20 specs.

### The factory: a fleet of agents shipping the rewrite

Given a backlog of known failing specs, our agents could quickly proceed to implement missing requirements. A spec like the Swedish buyer’s entered the queue marked as a known failure. An agent would write the missing behavior until the spec passed locally, remove its `known_failure` mark, and open a pull request on which every already-passing spec also ran in CI. Each change was also independently agent-reviewed.

Discovery of new specs ran through the Verifier, just as in the **differential testing** pipeline from earlier in the year. This started as part of the implementation loop before we moved it out of band. Agents would gather and distill any differences discovered on deployed builds of the Rust renderer directly into our shared spec format. We kept only the candidates that passed locally in Ruby and failed in Rust. The other half of our library arrived this way and, together, this formed our **closed-loop**.

The loop already provided the work and judged every change. With many agents working at once, each only needed to know what the others had in hand. In week 3, we gave them a plain **message board**, shared across machines, named Usenet after the newsgroups that inspired it. Each task took the shape of a post naming the specs it would close and the paths it expected to change. Before editing anything, agents would read the board and check which live tasks touched the same paths, then claim the task if available. Eventually, each claim would lapse unless its agent kept posting.

The specs could also be green on a change that was wrong: for instance, our agents would often re-implement small Ruby routines that already existed in shared utilities.

So we also set up a multi-phase **code checker**. It runs deterministic lints over each diff and puts a list of yes-or-no questions to a small classifier model when judgement calls were needed such as whether or not to use shared utilities.

Human engineering attention gradually shifted toward improving those guardrails, owning tradeoffs on the riskiest changes, and deciding the architecture, infrastructure, and resiliency of the application. By week 5, we were merging hundreds of pull requests daily and, despite a merge queue, the median pull request would successfully merge within about an hour after it was opened.

Guardrails, however, run only after the code is written. Our architecture gave agents a **pit of success** to fall into in advance.

## LiquidVM: Liquid and its objects in one runtime

Liquid objects, such as a `cart` or `product`, are how a template reads a shop’s data. Historically, since the majority of these objects were in Ruby, we had tried migrating them piecemeal to Rust but the effort was considerable and we were seeing diminishing returns. After our rewrite, each object moved behind a `trait` in Rust so now, rather than dispatching to Ruby, each was a simple state lookup within the VM.

Before the VM runs, its compiler lowers each parsed template to **static single assignment** form, a graph of basic blocks in which every value is assigned exactly once, and six optimization passes rewrite the graph. Consider a loop where the `if` condition never holds:

```
{% for product in products %}
  {% if 3 > 5 %}SALE {% endif %}
  <li>{{ product.title | downcase }}</li>
{% endfor %}
```
Normally, without **loop vectorization** to batch across iterations, this would be an **N+1** of database lookups making one read per product. Now, without any exits from the VM, we could finally also run that batch alongside any other lookups for the same handle.

## Data-oriented request architecture

### Request flow

To ensure data-oriented design, an early principle of the rewrite was to pass data unidirectionally through typed stages (**parse, don’t validate**) rather than as a global bag of untyped values. Code that asks for the shop before a stage has resolved it now fails to compile.

Each endpoint names the inputs it needs as a struct and receives nothing else. In Ruby, with one shared request object, an endpoint could read any header, so the inputs that decided whether a rendered page could be reused were listed by hand.

### IO and data loading

In Rust, database reads leave the renderer through one **IO client**, which batches under every call site, akin to **GraphQL’s approach**. The first read opens a batch and yields to the scheduler; reads from the same request to the same replica are coalesced, and each batch goes out as a multi-statement call.

*Six statements here are coalesced into two round trips in place of six, without mixing between requests.*

Asynchronously, our data loader preemptively reuses a **plan** recorded from similar page renders, batch-loaded early in the request whenever it can. Pages often are assembled from sections that know little of each other, so we also are careful to share values reused across different parts of the same template.

Two independent reads can't share a batch if the code waits for the first to finish before starting the second, so a rule in the code checker blocks that pattern. Many specs also assert the count of IO round trips to prevent unexpected regressions.

## Scale and resiliency: rebuilding the safety that came free with Ruby’s workers

While our agents closed the parity gap spec by spec, we worked in parallel on infrastructure, scale, and resiliency so that the new renderer would hold under a flash sale.

*Infrastructure work took off in the week that parity work peaked.*

Each Kubernetes pod of the Ruby renderer runs many worker processes, the **pre-fork** model, and each worker renders one page at a time. Our Rust renderer is one multi-threaded process per Kubernetes pod serving many requests at once, so none of the rules tuned to a worker still applied.

### Circuit breakers: a binomial test in place of a window tracker

Copying **circuit breaker** rules from Ruby quickly proved ineffective on Rust. A breaker stops sending requests to a dependency that keeps failing. Every Ruby worker keeps one for each database shard, through Semian, our open-source resiliency library, and opens it after a fixed count of errors. Our first Rust breaker copied that window tracking rule verbatim, but overlooked that our Rust process now carried the traffic of many former Ruby workers.

*A breaker guards each database shard from inside the process. A memory watchdog also ensures that we rotate pods as needed.*

We needed a rule about the share of failures, at any volume so we replaced the shard reads count with a one-sided **binomial test** for how surprising the recent failures would be on a healthy shard. The breaker opens when the *k* failures among its *n* most recent requests would be improbable, at confidence *γ*, if the shard’s true failure share sat at or under a ceiling *c*:

∑i=kn binom(n, i) ci (1 − c)n − i ≤ 1 − γ

Before it gated a request, we ran the new rule in **shadow mode** beside the old one in production until we were confident that it would suffice at scale.

*Each database shard has one breaker, shared by every request in the process.*

### Admission Control: per-shop concurrency limits and a pressure signal for the autoscaler

Previously, in Ruby, the number of workers limited connection concurrency by capping how many renders could acquire connections at once. A Rust process serving many requests needed an alternative mechanism to avoid exhausting connection pools.

A fixed number of slots governed admission to Rust behind a short queue. The queue size itself was our upper-bound of requests before, in only a worst-case scenario, **load shedding** with a 503. To limit noisy neighbors: individual shops are permitted, at most, a fixed share of occupied slots and queue positions.

Eventually, rather than bulkhead each shard as we had done in Ruby, we opted instead for a bounded connection pool where any wait that times out counts toward the shard’s binomial circuit breaker.

For autoscaling, we used a new `pressure` signal reporting how much work a process is asked to do as a multiple of what it could feasibly do.

*Requests turned away by admission still count toward pressure.*

`pressure = max(CPU, (λ · S) / C)`

Drawn from Little’s law, *λ* is the rate at which renders arrive, *S* the mean time one holds a slot, and *C* the number of slots. Alternatively,

`(λ · S) / C = (busy slots / C) × (arrivals / admissions)`

When every arrival is admitted, the second ratio is 1. Once arrivals are refused, pressure grows proportionately and the autoscaler quickly resizes each pool of Kubernetes pods on the pool’s average pressure.

### Mirroring and simulation: battle-testing infra under production bursts

We had to move beyond specs in building our breakers and admission control. Here, we had used load tests and **request mirroring** in Envoy.

*With mirroring, Ruby answered the buyer as usual while the routing layer fired copies of read-only requests at Rust.*

In all, more than 50 million mirrored requests caught gaps that we would otherwise have missed: from breakers that opened too early or late to autoscaling that ramped too slow or fast, to retries we were missing, among other guardrails we needed under load.

Load tests began in week 7 and our first company-wide scale test ran in week 8, both before the first shops moved. For rarer failures we built a **fault-injection** suite, checked TLA+ models of our key concurrent designs across up to nine million states, and ran a Game Day of recovery protocols with our SREs.

### The ramp: every traffic move as a routing rule

Every traffic move was a rule that we published to the routing layer’s **control plane**. Rules could match requests by route, set of shops, and share of buyer sessions. Before anything migrated, we had validated a kill-switch for our routing rules.

*A share is settled by a hash of the buyer’s session, to pin users to a given renderer.*

We began in week 9 with a **canary release** of the first shops, then shares of sessions. The condition on every step was rollback safety. Since the two renderers shared carts and sessions, a buyer moved back to Ruby kept both.

Gradually, we began moving larger cohorts of key shops until it became clear that going all-in on Rust was the safest move: a single system to manage rather than multiple modes side by side. In week 11, during our second company-wide scale test, we failed Rust’s traffic over to Ruby and back on purpose. In week 12, with that rehearsal behind us, our largest shops moved. Most of the traffic had moved before Black Friday week began.

## Black Friday week: our largest flash sales and performance

On Black Friday, our merchants sold $7.6 billion in a single day, with sales peaking at $6.8 million per minute. Across Black Friday and Cyber Monday, they sold $18.1 billion to more than 94 million shoppers. Black Friday weekend was the goal we had set in the summer, and the Rust renderer went into it with more than 34,000 passing specs and more than a billion live comparisons against Ruby behind it, serving over 60 billion requests a day. On Black Friday, it served 80 billion. That weekend, Rust crossed a million requests a second for the first time.

In the opening minute of one of the season’s largest flash sales, a single shop’s traffic to the Rust renderer spiked to 49x what it had been ten minutes earlier, and Rust handled the burst for millions of requests. Its median response time in that minute was 18 milliseconds.

*Requests the Rust renderer completed each minute for one shop, as a multiple of the level ten minutes before the sale opened.*

On server efficiency, storefront pages now rendered in **less than half the CPU** and about half the memory on Rust compared to Ruby. The median server response time fell by 48%, and on pages rendered fresh, the 90th percentile fell by about 40%.

Finally, LiquidVM’s reads were unified in a single runtime without a garbage collector or Ruby interpreter at play. Speedups reached real buyers at every step of a page load, and several of our largest merchants saw speedups up to 3x faster on browser FCP and LCP.

*Sample storefront pages in a phone-sized browser: each side plays its median of five loads.*

## Closing the loop: the three mechanisms we leaned on

When is a rewrite tested enough to run at scale? Coverage alone isn’t strongly correlated with how well a suite finds faults, so we asked how each kind of defect could ship and which instrument would stop it. Each instrument had a role in our rewrite, formal methods like TLA+ among them, but we leaned primarily on three mechanisms to land the rewrite: our **spec framework**, our **architecture**, and **production battle-testing**.

Our spec framework provided a fast local loop for parity checks. A test-mined and production-fed backlog of failing specs provided a constant queue of work for our agents, and ensured that we never regressed as development continued. Comparisons against production traffic surfaced the requirements that ported tests had missed, akin to what Anthropic’s engineers independently found in migrating their Messages API to Rust.

Our architecture provided a pit of success. It set agents on the green path quickly, and simply failed to compile when behavior was otherwise wrong.

When it was time to scale the system, our source of truth became simulation and shadowing from production. The final ramp was a footnote relative to what we had already tested at scale.

Twelve weeks after its first 20 specs passed, the Rust renderer came through Black Friday and Cyber Monday, about 350 billion requests in five days, without a single incident. It is now the largest buyer-facing application at Shopify, and its scope will continue to expand.

## Acknowledgements

This rewrite was the work of many people. Marco Rudilosso, Ian Ker-Seymer, Dominic Petrick, Guillaume Malette, and Logan Martel saw it through from inception to conclusion. Félix Descôteaux, Justin Reid, Fletcher Dares, and Samuel Williams also each owned key infrastructure in getting us ready for BFCM weekend. On the management side, Philip Tolton and Mathieu Perreault supported the project throughout. Many others contributed along the way.

Thank you to each of them, to the teams that helped scale our infrastructure, to the SREs who ran the scale tests and the Game Day with us, and to everyone whose hard work on the original Ruby renderer set the standard that this one had to match.
