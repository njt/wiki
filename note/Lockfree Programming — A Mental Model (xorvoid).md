# Lockfree Programming: A Mental Model (xorvoid)

Chris Wellons argues that lockfree programming scares people only because nobody teaches the right framing. His framing: a modern many-core CPU is not one big machine with shared RAM but a supercomputer of independent nodes networked over an interconnect, where every load is a `msg_recv` and every store a `msg_send` whose packet is a cache line. Once you accept that, staleness, propagation delay, and reordering stop being esoteric memory-model pathology and become ordinary network behavior — and fences become a priced menu for buying back causality.

---

## The Great Lie

> "It means that you're not programming a single computer. It means that you're programming many individual computers that are tightly networked-together. In other words, you're programming a supercomputer."

The whole article pivots on this sentence. The "one big machine" model is a legacy of small core counts, where pretending shared RAM exists was a tolerable approximation. At 64–256 threads it isn't, but the programming model never updated. This is a claim about how abstractions decay: the abstraction wasn't wrong, it just stopped being cheap.

The mapping table is the article's real payload: cluster node → core, interconnect fabric → NOC/QPI/Infinity Fabric, packet frame → cache line, MTU → cache line size. A pointer dereference is a cross-network message. "Normally one doesn't think of a pointer dereference as triggering some cross-network operation, but this is effectively what is happening."

## Reasonable Behaviors

> "From the moment the load completes, you should assume it's already stale."

Two receives from a network are two packets; nobody assumes they're identical. Once loads are reframed as receives, the beginner mistake of reading shared state twice and expecting agreement looks naive rather than mysterious.

> "Asynchrony is The Way."

His answer to "why not make everything synchronous?" is the sharpest engineering point in the piece: full synchrony is a global lock, and there's no point owning 64 cores if they sit waiting their turn. Asynchrony isn't an unfortunate hardware quirk; it's the entire reason multicore exists. Reordering is just packets taking different paths with independent delays.

## Fences Buy Causality

> "By trading some asynchrony for synchrony, we can buy something *very important*: Causality!"

Fences are presented as inventions before names: `msg_send_fence` ⇒ `store_release`, `msg_recv_fence` ⇒ `load_acquire`. The asymmetric semantics (loads hoisted, stores deferred) fall straight out of CPU economics — start loads sooner, finish stores later — and explain why x86-64 can pretend acquire/release is everywhere while ARM and PowerPC cannot. The store-load reordering counterexample that defeats acquire/release and requires a full `MEM_FENCE` is worked through honestly rather than hand-waved.

---

## Take

This is the best short introduction to memory ordering I know of, precisely because it refuses to start with jargon. The literature's "reference manual problem" is real: atomics documentation tells you what `memory_order_acquire` does but never gives you a picture in which the behavior is *obvious*. Wellons supplies the picture. The pedagogical trick — invent the mechanism, then reveal the standard name — is exactly how good teaching usually works and almost never how systems documentation does.

It's also an argument about the sociology of hard topics. "It's complex and scary so you should just stay away" is a learned helplessness that persists for a generation or two until someone finds the cognitive framing. Every field has territories like this; the interesting question is why CS accumulates so many.

The limitation is that this is only the mental model, not the practice — he explicitly defers the practical guidelines to a hypothetical follow-up post. A reader leaves able to *reason* about reordering but not yet to *build* a lockfree structure, and the gap between those two is where the actual ABA problems, torn reads, and progress guarantees live.

## Relations

- [[21 Years and Counting of Eight Fallacies of Distributed Computing]] — this article is essentially the Eight Fallacies applied one level down: "the network is reliable / latency is zero" are exactly the lies the one-big-machine model tells about the on-chip interconnect. It strengthens that page by showing the fallacies are fractal — they reappear at cache-line granularity.
- [[Your Distributed System Is Slower Than a Laptop]] — complicates it in reverse: Wellons shows your *laptop already is* a distributed system, so the COST argument's single machine is itself a message-passing cluster. Both pieces attack the same intuition failure — that "one machine" is a coherent category.
- [[Multi-Agent Systems Have a Distributed Systems Problem]] — the same diagnosis in a new substrate: agents sharing state through files and message queues face stale reads, propagation delay, and reordering just as cores sharing a cache line do. Wellons's fence menu is a vocabulary the agent-orchestration world hasn't yet adopted.

---
*Sources: [[raw/lockfree-programming-a-mental-model-html]], [[summary/lockfree-programming-a-mental-model-html]]*
*Last updated: 2026-12-29*
