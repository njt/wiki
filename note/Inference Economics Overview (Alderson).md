# Inference Economics Overview (Alderson)

Martin Alderson's consolidated primer on what a served token actually costs: hardware (bandwidth over FLOPs), active parameter count, batching, and above all utilisation. The punchline is structural, not technical — inference has the economics of the electricity industry, and the provider who solves the 3am idle-capacity problem first wins a durable cost advantage.

---

## What it says

Alderson has written about inference costs all year; this is his attempt at the single reference. The cost of a token decomposes into three things: the hardware, how much memory bandwidth you have, and how well you keep it busy.

The hardware table tells a story in itself. From Hopper (H100) to Blackwell (B200) to Vera Rubin (VR200), memory grows 80→180→288 GB while FP8 compute grows 2→4.5→17.5 PFLOP/s — compute is racing ahead of memory, and memory growth itself has slowed (shortage and cost pressure). Yet the rental market prices a four-year-old H100 at roughly half a B200, matching its roughly-half compute. His lesson: don't trust the depreciation panic. Chip manufacturing is the hard part; real process-efficiency gains are ~20% per generation now, with the rest coming from bigger dies, more power, and lower precision.

The model side reduces to one number: active parameters per token (A16B). Prefill is compute-bound, decode is memory-bound — the GPU reads the weights for every token, so with one user a B200 can feed ~1,000 tok/s against ~281,000 its compute could handle. Over 99% idle. Batching fixes that by amortising the weight read across concurrent users, though MoE models need bigger batches (each token activates different experts) and each user's KV cache eats the memory that would hold more users.

The worked example lands the business point. A fully utilised B200 produces ~9M output tokens/hour: $0.77 per million on-demand ($7/hr), $0.41 on a 3-year deal, $0.19 owned at hyperscaler scale. At DeepSeek's prices, that means break-even utilisation of 41% on-demand, 22% on a deal, 10% owned — and a startup renting at the cheapest prices needs over 80% just to survive at half DeepSeek's price point. Same chip, same model, completely different business. Agentic traffic complicates it further: 142,000 input tokens per 1,000 output, ~96% of it cached, so revenue is mostly input.

## Key quotes

> "With one user, it does all that reading to produce a single token, then does it all again for the next one."

The single clearest statement of why inference is bandwidth-bound and why batching is everything. The whole industry's unit economics hinge on one physical fact: weights must be re-read from HBM unless someone else needs them at the same instant.

> "I'd be wary of the depreciation warnings a lot of the financial press and commentators keep hammering."

An opinionated counter to the AI-capex-bubble narrative. If a four-year-old H100 still earns nearly as much per unit compute as a B200, the "your datacenter is worthless in 18 months" story is wrong — because silicon itself has stopped improving fast, not because the chips are good.

> "It's the same chip and the same model, but a completely different business."

The essay's sharpest line. The $0.77 vs $0.19 per million token spread isn't technology — it's balance-sheet structure. Ownership and utilisation, not hardware, decide who makes money on tokens.

> "Honestly I don't know who solves that first, but I think whoever does will have a serious cost advantage over everyone else."

The 3am problem stated as an open prize. Peak-valley utilisation is the last unoptimised term in the cost equation, and it's a market-design problem (electricity-style dynamic pricing, off-peak scheduling) rather than a kernel-optimisation one.

## Key themes

#concept #economics #infrastructure #pricing

## Analysis

This is the best single-map entry point into the wiki's inference-economics cluster, precisely because it refuses to be clever. Everything here is back-of-envelope and labelled as such, but the envelope is honest: ceilings flagged as rough, prices flagged as not-like-for-like, the benchmark flagged as highly tuned.

The electricity-industry analogy is the load-bearing idea and it's genuinely well-chosen, because it identifies *which* problem is hard. Compute per dollar keeps improving; bandwidth keeps improving; batching is solved engineering. What nobody has solved is that demand is diurnal and the product can't be stored — a constraint the electricity industry has lived with for a century and has only partially managed to arbitrage away. Off-peak and batch tiers are the tariff structure; fast-tier premiums (2–3x at Anthropic and OpenAI) are the capacity market. The prediction that pricing will become dynamic and load-sensitive like electricity markets is the most falsifiable claim in the piece, and probably the right one.

The agentic-workload observation deserves more emphasis than Alderson gives it. 142:1 input-to-output with 96% cached input means agent traffic is nearly free at the margin *if* the cache holds — which ties serving economics directly to context engineering. A coding agent's harness design now determines the provider's gross margin. That inverts who pays for whose inefficiency: a sloppily-agent-context-heavy customer is subsidised by cache pricing; a well-compacted one is nearly pure profit.

Where it's weakest: the utilisation guess ("most providers doing well to get to 50%") is explicitly a guess resting on a four-year-old BurstGPT trace, and the cost table assumes the GPU is full — the exact thing the essay says never happens. The numbers are a floor, not a forecast.

## Relations

- [[Inference Cost Napkin Math]] — the same memory-bandwidth-bound analysis at finer grain (KV-cache hit rate as margin, duty cycle as the unmeasured multiplier); Alderson's overview strengthens its 98%-idle claim with a full hardware-generation table and rental-market cross-check.
- [[The Tokens You Can't Wait For]] — that source treats batching-impossible latency-bound workloads as the diffusion-model opportunity; Alderson's fast-tier premium (2–3x for less batching) is the pricing-side confirmation of the same structural mismatch.
- [[Inference Is the Most Important Market in Software]] — Tunguz's market-sizing thesis about margin compression in inference-reselling businesses gets its cost-side foundation here: the break-even utilisation table explains *why* gross margins compress, chip ownership being the difference between 10% and 41%.
- [[Tokens Too Cheap to Meter]] — jyn's per-task-cost collapse and Alderson's per-token floor are complementary: hardware and software gains push the floor down, but neither touches the 3am utilisation problem, which caps how much of the gain reaches the price.

---
*Sources: [[raw/inference-economics-overview]], [[summary/inference-economics-overview]]*
*Last updated: 2026-12-25*
