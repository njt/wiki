---
url: https://github.com/lsgrep/engineering-playbooks/blob/main/playbooks/engineering-review-lenses.md
date_fetched: 2026-12-29
---

A migration starts successfully on an empty database. Does it still start on a customer's oldest supported database, and can they read yesterday's work? Start with the promise that matters to the user. Pick a lens that could expose a violation and one that could explain why the current design is correct.

Illustrated guide · Review modes · Evidence and severity · Triage priority · Pick by symptom · Tradeoffs · Worked example · Prompts

- **Bound the review.**Identify the decision, changed behavior, affected callers and versions. For a PR, compare the base and head on the same input. Label pre-existing issues separately if they matter to the decision.
- **Write the invariant.**State what must hold, for whom, and by when. Trace who owns the state, which intermediate states are allowed, and which effects survive cancellation or rollback. Cite a contract, test or caller. Flag an inferred requirement as an assumption.
- **Choose a small number of lenses.**Start with one or two that address the riskiest assumption. Read their core questions and failure examples. Use a counterargument or the false positive in the entry to challenge your explanation.
- **Run the cheapest discriminating probe.**Record the input, environment, expected result and observation. Prefer read-only checks. Use synthetic data and isolated copies for mutations. Get permission before disruptive tests in shared environments. If a probe is unsafe or unavailable, trace the path or describe the missing evidence.
- **Check both directions.**Can the probe catch a known failure? Does the suspected failure disappear when a guard is present? Try the strongest alternative explanation. A probe that misses its control leaves the question open.
- **Make the decision.**Apply the lens's decision rule. Rank concrete consequences, merge duplicate causes and propose the most compact design that preserves the contract—collapsing generated bloat rather than layering patches onto it. Include a regression check. Stop once the decision is supported or name the missing evidence that would change it.

Pick the row that matches the decision. These are starting points. A migration inside a PR can use the migration checks within the PR's scope.

| Mode | Scope and starting lenses | Evidence to finish | 
|---|---|---|
| Pull request | Changed paths, callers and added weight · Proportional Weight, Near-Miss Pass, Interleavings | A before/after trace or reproducer for each regression or unjustified bloat, or the cases checked and remaining gaps | 
| Architecture | One subsystem and its boundaries · Change Coupling, Single Source of Truth | Trace one change or conflicting write through the owners and compare a feasible alternative | 
| Performance | Workload and latency or cost objective · Critical Path, USE Method | Comparable runs against a baseline, or the precise measurement needed before tuning | 
| Simplification | One removal or untangling candidate · Delete-First, Simple vs. Easy, Proportional Weight, Chesterton's Fence | Show that normal, failure and compatibility behavior survive removal or separation, or identify the dependency that blocks it | 
| Reliability | One lifecycle and its external effects · Adversarial Pre-Mortem, Idempotency | Trace interruption, cancellation, resource cleanup and replay through recovery | 
| Migration | Supported versions and stored data · Mixed-Version Window, Hyrum's Law | Check an upgrade with old data, restart, and the supported rollback path for meaning as well as readability | 
| Design | Expensive commitments in the proposal · Requirement Provenance, Cheapest Disproof | Identify the assumption that would reverse the decision and a test with a pass criterion | 
| Agent | Model, tools and operator · Independent Judge, Ironies of Automation | A representative success, a known failure, and evidence that checks or handoffs catch it | 

**Evidence describes how you know.** Use *Measured* for a result you observed yourself and include a reproducible command or experiment. Use *Traced* for a reachable path supported by specific lines, calls or design clauses. Use *Suspected* for a missing link and name the check that would settle it. Put suspicions under open questions, with potential impact if useful.

**Severity reflects an agent-generated world.** Agents produce code at near-zero cost, while human comprehension, context windows and production recovery remain finite—and agents copy whatever bloat already sits in the repository. Do not rate unnecessary wrappers, speculative flags or tangled abstractions as low-priority cleanup just because rewriting used to take human typing time. Consider who is exposed, whether boundaries are reversible and how much needless weight enters the codebase. Use the project's own scale when provided.

| Priority | Consequence | Example | 
|---|---|---|
| P0 · Critical | Irreversible harm, security breach or permanent one-way lock-in of accidental complexity | Deleting the only copy of customer data, leaking tenant authority, or freezing bloated scaffolding into a public API, stored schema or wire protocol | 
| P1 · High | Material but recoverable correctness or availability failure, or non-compact code (even in private modules) where a direct implementation meets the contract | A supported upgrade blocks startup until it is rolled back, or an agent generates 400 lines of wrappers, config knobs, dead fallbacks and braided state for a 30-line job | 
| P2 · Medium | Bounded latency, compute or cost waste in code that is already compact and otherwise correct | A nightly job rereads unchanged files but still meets its deadline, or a report sorts rows the database already returned in order | 
| P3 · Low | Micro-level polish on already-compact code with an inexpensive workaround | An imprecise log message sends an operator to a second file, or a single redundant `DISTINCT`on a primary key | 

**Report the consequence first.** Give the priority, evidence grade and location. Describe the trigger, mechanism, affected users, strongest counterargument, most compact safe fix and verification step. Quantify only what the evidence supports. For estimates, give units, assumptions and a condition that would invalidate the model. If no finding survives, state the scope, controls and untested paths. A clean review can be short.

Check gates in order. Never spend review budget tuning retries, concurrency or caching inside generated scaffolding that should be deleted or collapsed first. Failing Gate 1 never skips Gate 2, because a rewrite can carry the same data loss or authority leak into fewer lines.

| Gate | Typical priority | Focus and lenses | 
|---|---|---|
| 1 · Compactness & Premise | P0–P1 | Should this exist, and is it as compact as the contract allows?Proportional Weight · Inversion / Delete-First · Simple vs. Easy · Essential vs. Accidental Complexity · Requirement Provenance · Gall's Law · Could This Be Data? · Could This Be Code? · Deep Modules vs. Shallow Wrappers · Local Reasoning · Change Coupling · Scaffold Half-Life · Context Economics · One-Way vs. Two-Way Doors | 
| 2 · Irreversible Harm & Trust | P0–P1 | Can it lose data, leak authority or poison rollout?Ruin & Restore · Confused Deputy · Lethal Trifecta · Transitive Trust · Stolen Key Drill · Toxic Data · Mixed-Version Window · Hyrum's Law · Data Is a Deploy · Adversarial Pre-Mortem · Interleavings | 
| 3 · Contracts, Lifecycles & Verification | P1–P2 | Does compact code hold under faults, cancellation and replay?Resource Lifecycle & Cancellation · Honest Names & Units · Parse, Don't Validate & Error Semantics · Hidden Mutation, Time & Order Coupling · Behavioral Substitutability · Make Illegal States Unrepresentable · Chesterton's Fence · Idempotency · Single Source of Truth · End-to-End Argument · Metastable Failure · Backpressure · Static Stability · Near-Miss Pass · Gray Failure · Goodhart's Law · Explain One Row · Cheapest Disproof · Independent Judge · Compounding Error · Ironies of Automation | 
| 4 · Runtime Throughput, Scale & Ops | P2–P3 (P1 at scale knees) | Once compact and correct, where do resources saturate or bills climb?Scale Stress Test · Data Gravity · Critical Path · Little's Law · Utilization Knee · USE Method · Tail Latency & Skew · Work Amplification · Mechanical Sympathy · Cold-Start Overhead · Unit Economics · Carrying Cost · Day-2 Operability · Blast Radius | 

| What you see | Start with | 
|---|---|
| It's slow, and nobody knows why | Critical Path (§4), Work Amplification (§4), Little's Law (§4) | 
| Adding workers doesn't help | Little's Law (§4), Critical Path (§4), Tail Latency & Skew (§4) | 
| Latency jumps when it gets busy | Utilization Knee (§4), USE Method (§4), Backpressure (§6) | 
| The bill grows faster than usage | Unit Economics (§5), Work Amplification (§4), Carrying Cost (§5) | 
| The data is wrong, but only sometimes | Interleavings (§3), Idempotency (§3), Single Source of Truth (§3) | 
| Dashboards are green, users complain | Gray Failure (§9), Goodhart's Law (§9), End-to-End Argument (§3) | 
| Nobody can explain a strange result | Explain One Row (§9), Single Source of Truth (§3), End-to-End Argument (§3) | 
| Tests pass, bugs still ship | Near-Miss Pass (§9), Independent Judge (§10), Mixed-Version Window (§7) | 
| One small fault took everything down | Blast Radius (§5), Data Is a Deploy (§7), Metastable Failure (§6) | 
| Recovery took longer than the fault | Metastable Failure (§6), Static Stability (§6), Ruin & Restore (§6) | 
| Every change touches five repos | Change Coupling (§1), Single Source of Truth (§3), Data Gravity (§1) | 
| Nobody dares to touch it | Chesterton's Fence (§1), 3 AM Incident Test (§5), Local Reasoning (§2) | 
| A change ships 500 lines for a 40-line job | Proportional Weight (§2), Delete-First (§1), Simple vs. Easy (§2) | 
| A small change feels tangled or magical | Simple vs. Easy (§2), Local Reasoning (§2), Deep Modules vs. Shallow Wrappers (§2) | 
| A caller misread a field, unit, or error | Honest Names & Units (§2), Parse, Don't Validate & Error Semantics (§2), Behavioral Substitutability (§2) | 
| Rules sprawl across `if/else`or YAML | Could This Be Data? (§2), Simple vs. Easy (§2), Make Illegal States Unrepresentable (§1) | 
| Permits, handles, or tasks leak on error | Resource Lifecycle & Cancellation (§2), Adversarial Pre-Mortem (§3), Backpressure (§6) | 
| You're about to build something new | Requirement Provenance (§1), Gall's Law (§2), One-Way vs. Two-Way Doors (§7), Cheapest Disproof (§9) | 
| You're about to migrate or rename | Mixed-Version Window (§7), Hyrum's Law (§7), Honest Names & Units (§2) | 
| You're adding a vendor, package, or token | Transitive Trust (§8), Stolen Key Drill (§8), Carrying Cost (§5) | 
| You store data about people | Toxic Data (§8), Confused Deputy (§8), Ruin & Restore (§6) | 
| Token spend keeps climbing | Context Economics (§10), Could This Be Code? (§10), Scaffold Half-Life (§10) | 
| A model or agent makes decisions | Could This Be Code? (§10), Compounding Error (§10), Lethal Trifecta (§10) | 
| People approve what agents do | Ironies of Automation (§10), Independent Judge (§10), One-Way vs. Two-Way Doors (§7) | 

- **Core Question**Which part of the design would disappear if we changed an earlier tool or implementation choice?
- **What it catches**Subsystems that exist solely to patch failure modes created by another subsystem (e.g., building a 1,862-LOC reconciler to clean up ghost keys caused by in-place mutable writes).
- **Probe**Map the failure, its cause and the guarantee the workaround restores. Sketch a design that removes the cause and replay the failure against it.
- **False positives**A team may own both a writer and a reconciler while an external store still permits partial writes.
- **Decision rule**Remove the workaround only if the alternative preserves the guarantee through interruption and recovery.

- **Core Question**Which part could we remove while preserving observable behavior, compatibility and recovery guarantees?
- **What it catches**Redundant stages, coexisting legacy and new engines (parallel diff paths or V1/V2/V3 ingest), and wrapper jobs that only shell out to a storage CLI.
- **Probe**Bypass one stage in a scratch run. Compare outputs, external effects and recovery after interruption using both current and historical inputs.
- **False positives**A stage that changes no rows may validate input, renew a lease or preserve a rollback path.
- **Decision rule**Delete when the requirement has expired or another mechanism demonstrably preserves it. Keep a regression test for the original failure.

- **Core Question**What breaks first at 10× data volume, 10× feature groups, or 10× regions? And what looks absurdly over-engineered for a 10k-row feature group?
- **What it catches**Fixed-overhead waste (per-partition client churn, static rate splitting, full-table scans for tiny deltas).
- **Probe**Vary one dimension at a time. Fit a local estimate such as seconds = startup seconds + seconds per row × rows. Check residuals near memory, quota and partition thresholds.
- **False positives**A large fixed cost may be acceptable for a nightly job. A linear fit can miss a spill to disk.
- **Decision rule**Plan for demand over the provisioning lead time plus recovery capacity. Use extreme multipliers to find limits, then check whether the forecast crosses them.

- **Core Question**Where does the data already live, and where are we moving bytes unnecessarily?
- **What it catches**Dumping 100% of rows to GCS, copying 4× across regions, and diffing 4× in Spark instead of diffing once in Delta Lake.
- **Probe**Follow one representative row across boundaries. Count transfers and serializations, then estimate total bytes using the distribution of row sizes.
- **False positives**Regional replicas may meet latency or residency requirements. A local join may overload the source.
- **Decision rule**Move computation only if the measured saving survives source load, isolation and placement constraints.

- **Core Question**Where are we relying on runtime checks, naming conventions, or external orchestration (- `max_active_runs=1`) instead of making the bad state impossible by construction?
- **What it catches**Two workers can publish the same scope, a completion marker can precede a data file, or one of eight serializers can leak an internal field.
- **Probe**Trace a documented “must” or “never” from input to storage. Try to construct the invalid state through a second caller, migration or retry in a test.
- **False positives**A valid state in storage can be invalid on the wire. The decoder may already enforce that boundary.
- **Decision rule**Enforce a reachable violation at the narrowest shared boundary. Keep validation where untrusted input enters.

- **Core Question**Which promise or observed need justifies this requirement at its current cost?
- **What it catches**A 5-minute freshness target feeding a model that retrains daily, 99.99% availability copied from a template, or support for a region or client that has since been retired.
- **Probe**Trace a target to its contract, consumer or incident. Compare the cost and user outcome at a less demanding target.
- **False positives**A rarely used export may be required for recovery even when its original owner is gone.
- **Decision rule**Retire a target when its obligation has ended and affected consumers can accept the change. An unknown owner leaves a question open.

- **Core Question**What was this put here to prevent, and can that still happen?
- **What it catches**Odd code that is holding something up, such as a- `sleep`that hides a race or a "duplicate" read that forces consistency. Debian silenced a Valgrind warning in OpenSSL, and for 20 months its- `ssh-keygen`could produce only 32,767 different keys of each type and size.
- **Probe**Read the history, ticket and regression test for the odd line. Recreate the motivating failure with the line removed in isolation.
- **False positives**A delay can hide a race that ordinary tests never exercise. A feature flag cannot restore deleted data.
- **Decision rule**Remove the guard only when the trigger is unreachable or a replacement handles it. Preserve the guard when the failure is irreversible and still plausible.

- **Core Question**When one decision changes, how many modules, repos, and teams have to change with it?
- **What it catches**A storage format known to five readers, wrappers that pass every option through, two services that always deploy together, and boundaries that follow the org chart instead of the data.
- **Probe**Inspect a sample of commits that touch both sides of a boundary. Exclude formatting and generated churn. Name the decision repeated in each module.
- **False positives**Coordinated version bumps can move files together even when each module can evolve independently.
- **Decision rule**Consolidate ownership when independent changes repeatedly require the same coordinated edits and the new boundary reduces that work.

- **Core Question**Does every layer, branch and fallback in this change earn its carrying cost against the smallest direct solution?
- **What it catches**Unrequested abstractions, single-caller factories and config knobs, speculative compatibility shims on brand-new code,- `try/except`blocks that swallow impossible states into silent defaults, and 500 lines of generated ceremony doing a 40-line job.
- **Probe**Sketch the most direct implementation that satisfies only the cited callers and contract. List every extra class, option and fallback in the proposal and ask which concrete test or caller breaks when it disappears.
- **False positives**Regulated, untrusted or cross-version boundaries can require explicit handling for rare error states that look verbose in isolation.
- **Decision rule**Flag unjustified bloat as P1—or P0 when frozen into a public API, stored schema or wire format—whenever a direct design satisfies the contract with materially fewer states and branches.

- **Core Question**Did we pick what was fastest to type or most familiar at the cost of braiding independent decisions together?
- **What it catches**Business rules trapped inside HTTP handlers or ORM hooks, retry or pricing policy hardcoded into transport mechanics, in-place mutation where pure values would work, and thread-locals or import-time side effects that save passing an argument today while coupling every caller tomorrow.
- **Probe**Call the core decision in a scratch test using only plain data, with no clock, database, network, runtime container or global state. Count how many unrelated concerns must be initialized or mocked to check one rule.
- **False positives**Splitting a cohesive 30-line workflow into six single-caller interfaces adds indirection without untangling any real axis of change.
- **Decision rule**Untangle braided concerns when they change for different reasons, run at different rates or need independent testing and replay. Keep them together when neither has a meaningful life apart from the other.

- **Core Question**Does the name match the side effects, units, authority and domain meaning that a caller expects?
- **What it catches**- `get_*`or- `validate_*`functions that mutate state or make network calls, unitless- `size`or- `amount`fields mixing bytes with kilobytes or cents with dollars, and one term (- `user_id`,- `settled`) meaning two different things across modules. NASA lost the Mars Climate Orbiter in 1999 because one ground file wrote pound-force seconds into an interface expecting newton-seconds.
- **Probe**Compare each changed symbol and wire field against its mutations, I/O, units and callers across boundaries. Pass a boundary value or call a read-named function twice in a test to verify that units match and neither state nor metered calls change.
- **False positives**Lazy memoization inside a getter can be harmless when observable results and errors match a pure read. Frozen wire fields may retain an older name behind explicit unit conversion at the boundary.
- **Decision rule**Rename, encode units in the field or type, or split out side effects when a caller reading only the signature can trigger unintended mutation, wrong magnitudes or cross-domain collisions.

- **Core Question**Does this boundary hide real complexity behind a small contract, or force callers to know its internals and pass boolean flags?
- **What it catches**Pass-through wrappers whose parameters and exceptions mirror the underlying library, premature deduplication (the wrong abstraction) that merges two coincidental flows behind- `is_batch`and- `skip_check`flags, and "simplifications" that shave lines from a helper by pushing recovery boilerplate onto every caller.
- **Probe**Compare the module's interface (arguments, required call order, leaked exceptions and flags) against the work it hides and the ceremony repeated across callers. Trace adding a requirement for one caller and check whether unrelated callers must change.
- **False positives**A thin adapter earns its keep when it isolates an unstable vendor dependency, enforces an authorization boundary or converts untrusted wire shapes once.
- **Decision rule**Pull shared invariants and recovery down when callers repeat them, inline pass-through wrappers that hide nothing, and re-separate prematurely merged code when boolean flags split every branch.

- **Core Question**Could a plain table replace branching code, or has configuration grown into an untested programming language?
- **What it catches**Hundreds of lines of nested- `if/else`transitions, permission matrices or routing rules that hide missing cases, and the opposite trap where YAML or JSON acquires conditionals, loops and string templates without static checks or a debugger (Rule of Least Power).
- **Probe**Express the rules as a static table of inputs and outcomes with a small interpreter, then test completeness, duplicates and unreachable rows directly. For expressive config, trace how a typo or bad branch is caught before deploy.
- **False positives**A two-branch condition is clearer inline than a table lookup. Genuine expressions, composition or control flow belong in real code rather than data.
- **Decision rule**Move branching policy into plain data when a static structure lets you verify all cases without adding control flow to the format. Move config back into code once it needs variables, loops or custom evaluation.

- **Core Question**How many files, globals and implicit callbacks must a reader hold in their head to verify that one change is safe?
- **What it catches**Hidden event-bus subscribers, monkey-patched methods, dynamic registries and seven-layer indirection chains where every function looks short in isolation yet nobody can tell what runs on one request.
- **Probe**Pick one changed line and list every file, global and implicit hook you must inspect before stating its preconditions, ordering and side effects with confidence.
- **False positives**Standard framework entry points such as HTTP routing or transaction middleware can look indirect at first glance while enforcing one uniform boundary.
- **Decision rule**Inline or make control flow explicit when indirection obscures execution order, error propagation or authority without serving multiple independent callers.

- **Core Question**What is the smallest end-to-end version that works on its own before we add distribution, caching or automation?
- **What it catches**First releases that bundle sharding, custom caches, async sagas and multi-region failover before a single-node path has served real traffic or proven the domain model.
- **Probe**Sketch a walking skeleton that satisfies the core user contract with the fewest moving parts. Identify which proposed components only optimize scale or latency that has not yet been measured.
- **False positives**One-way commitments such as tenant isolation, durable identifiers or data residency can be far costlier to retrofit than to build into the first slice.
- **Decision rule**Validate the simplest working path first when extra layers are two-way doors, while preserving boundaries and identifiers required for safe evolution.

- **Core Question**For every lock, handle, connection or child task acquired on this path, what guarantees its release on early return, error or cancellation?
- **What it catches**Connections or file handles left open when an early return, error or cancellation skips a manual close, orphaned background tasks outliving their parent request, and partially constructed objects that leak earlier handles when a later step throws.
- **Probe**Pair each acquisition or spawned task with its cleanup boundary. Inject an exception and a cancellation at every suspension or throw point between them in a test, then assert that pools, locks and active tasks return to baseline.
- **False positives**Process-lifetime singletons or resources owned by an enclosing transaction or arena are intentionally released by that outer scope rather than the local frame.
- **Decision rule**Bind ownership to a scoped construct (- `with`,- `defer`,- `finally`or a task group) whenever a reachable failure or cancellation path leaves a finite resource leaked or locked.

- **Core Question**Where does untrusted input become a trusted value, and can callers tell distinct failures apart without guessing?
- **What it catches**Sentinel returns (- `None`,- `False`,- `-1`,- `""`) collapsing "not found", "forbidden" and "timeout" into one branch, swallowed exceptions that fail open, and repeated- `dict.get`checks scattered across helpers instead of parsing once at the boundary.
- **Probe**Feed malformed input, a missing record, an authorization denial and a transient fault into the boundary in a test. Check whether inner functions re-verify shape or misclassify an operational fault as empty data.
- **False positives**Hot inner loops may use unboxed sentinels behind a private boundary whose single caller translates them immediately.
- **Decision rule**Parse external input once at entry into a representation inner code can trust, and separate expected domain outcomes from operational faults whenever callers must handle them differently.

### Hidden Mutation, Time & Order Coupling *(Functional Core, Gary Bernhardt)*

- **Core Question**Does behavior depend on mutating caller-owned inputs, calling methods in a secret order or reading ambient clocks and globals?
- **What it catches**Helpers that- `pop`or- `sort`a caller's dictionary or list in place, objects that misbehave unless- `init()`precedes- `configure()`, and business rules calling- `datetime.now()`, local timezones or global RNGs directly so midnight and DST bugs cannot be replayed.
- **Probe**Pass a shallow copy of caller inputs and assert the original is untouched, invoke lifecycle methods out of sequence, and replay boundary timestamps across UTC and positive and negative offsets.
- **False positives**Documented in-place algorithms (- `list.sort`, buffer fills) avoid allocation by contract when their name and- `None`return make mutation explicit.
- **Decision rule**Pass clocks, configuration and mutable buffers explicitly or copy on write when aliasing, timezones or hidden initialization order can silently corrupt a caller.

- **Core Question**Where a new implementation, cache, adapter or test double replaces another, which unstated caller expectation does it break?
- **What it catches**Faster replacements that alter tie-breaking order, empty-input results, error types, thread safety or atomicity promised by the original path, and permissive test fakes that accept inputs the real dependency rejects.
- **Probe**Run both implementations (or the fake and the real store) against one shared contract test covering ties, empty inputs, duplicates, limits and faults, comparing return values and side effects.
- **False positives**An opt-in fast path may intentionally relax ordering or freshness under a distinct method name and contract.
- **Decision rule**Require edge-case equivalence whenever substituting behind the same interface; otherwise expose a separate name and explicit contract.

- **Core Question**Assume a process is- `SIGKILL`ed at any line, a network partition happens mid-batch, or clocks skew by 30 seconds. What silently corrupts data?
- **What it catches**Partial-success traps (- `_SUCCESS`landing before Parquet files), non-atomic multi-step publishes, and silent fail-open paths (- `ApiException`returning- `true`).
- **Probe**List writes, acknowledgements and resource acquisitions in order. Inject an interruption or cancellation between steps in a disposable test. Inspect what readers see, what remains allocated and what the next run does.
- **False positives**An intermediate record may be invisible until commit. A worker lease can recover automatically within its deadline.
- **Decision rule**Report partial success, orphaned work or a stuck state when an allowed interruption violates visibility or recovery guarantees.

- **Core Question**What happens if this job runs twice, out of order, or with yesterday's input after today's succeeded?
- **What it catches**Older replays overwriting newer features because monotonicity is enforced only in Airflow, not at the storage/writer boundary.
- **Probe**Apply the same input twice, then replay an older revision. Compare stored values, emitted events and external effects after each step.
- **False positives**An audit stream may record each attempt. A correction can intentionally supersede a later arrival.
- **Decision rule**Require deduplication or ordering at the effect that violates the contract. A versioned incremental write can be safe to replay.

- **Core Question**How many systems hold state about the same entity or schema, and what happens when they disagree?
- **What it catches**An ML metadata store, Schema Registry, a custom metadata table and Parquet file footers all holding overlapping definitions of a feature group.
- **Probe**List every store for one shared fact, who can write it, which value wins on disagreement and when copies must converge. Trace one conflicting update.
- **False positives**A cache or read model can be intentionally stale within a documented window.
- **Decision rule**Flag conflicting authoritative writes or stale reads beyond the window. Preserve copies that meet explicit availability needs.

- **Core Question**Between the check and the write that relies on it, what else can run?
- **What it catches**Read-modify-write with no version check, uniqueness enforced by a- `SELECT`, or a lease that expires while its holder is paused. In October 2025 an AWS process checked that its DNS plan was the newest, stalled, then overwrote a newer plan with its old one. Cleanup deleted that old plan and left DynamoDB's us-east-1 endpoint with no addresses.
- **Probe**Pause a test writer after its check. Let a second writer commit, resume the first, then check the visible result and both acknowledgements.
- **False positives**A conditional write or transaction may reject the stale operation even if the application check looks racy.
- **Decision rule**Report a race when a permitted schedule breaks the invariant. Verify a guard at the shared write boundary under the same schedule.

- **Core Question**Which end point can actually tell that the job was done right, and does it check?
- **What it catches**Treating- `200 OK`as proof of delivery,- `_SUCCESS`as proof of completeness, or a broker acknowledgement as proof that a downstream write ran once. In the paper's own case every network hop had a checksum, yet a gateway swapped bytes in memory and corrupted operating system source files.
- **Probe**Follow one acknowledged operation to the consumer. Compare the observed value and delivery count with the contract after the promised deadline.
- **False positives**A receipt may only acknowledge durable enqueueing. Delivery has a separate deadline.
- **Decision rule**Identify the first guarantee that fails or lacks verification. Measure from the endpoint that can distinguish successful delivery from acceptance.

- **Core Question**How many bytes are read, serialized, shuffled, copied over the network, and written per- **1 useful byte**of final state change?
- **What it catches**Copying 100% of rows to 4 regions and reading both- `cur`and- `prev`full dumps when only 2–5% of rows changed, or forcing extra Spark shuffles (- `repartition`) on already-encoded Avro payloads.
- **Probe**For one run, count bytes read, shuffled, replicated and written separately. Divide each by changed payload bytes. If nothing changed, report absolute work and time.
- **False positives**An integrity sweep can be valuable when it changes zero rows. The same byte may appear in multiple counters.
- **Decision rule**Target a costly transfer when a smaller operation preserves validation, ordering and recovery. Show the cost that would actually disappear.

- **Core Question**Are we working with or against how Bigtable tablets, Parquet row groups, gRPC channels, and JVM GC actually operate?
- **What it catches**Unsorted batches touch many tablets on each RPC, each partition rebuilds its channel pool, or a small key set spills to disk.
- **Probe**Profile typical and slow tasks. Separate setup, waiting, encoding and I/O. Compare one layout or reuse change under the same workload.
- **False positives**Sharing a client can couple failure domains or violate its lifetime or thread-safety contract.
- **Decision rule**Adopt a change when end-to-end performance improves without exceeding resource limits or weakening isolation.

- **Core Question**What single stage, group, or partition determines total end-to-end wall-clock time, and why are other workers sitting idle waiting for it?
- **What it catches**Sequential group execution (concurrency capped at 1 or missing fair scheduling), static per-worker write rate splitting that never redistributes idle quota, and low hard-coded parallelism caps.
- **Probe**Draw a run as a dependency graph. Set one stage's duration to zero and recompute the longest path with other durations and dependencies fixed.
- **False positives**Another branch can become critical. Removing a stage can also change contention and downstream work.
- **Decision rule**Use the reduction as a bound for that fixed graph. Validate the proposed speedup on the whole job before adding concurrency or machinery that makes the code less compact.

- **Core Question**Are we CPU-bound, network-bound, disk-bound, or- **concurrency-starved**waiting on synchronous RTTs?
- **What it catches**Synchronous batch mutations (- `window=1`, stalling on every RPC round-trip during reconciliation) versus pipelined async writes (- `window=4`), and whether the in-flight window matches storage node capacity.
- **Probe**For a stable interval over one boundary, compare mean requests present (including queued work) with completions per second × mean seconds in that boundary (Little's Law). Vary the window under the same offered load with enough pending work.
- **False positives**A configured concurrency limit may be unused. A growing backlog or measuring only successful requests can distort the comparison.
- **Decision rule**Increase concurrency if useful throughput improves within latency and error budgets. If queues grow, locate the limiting resource before changing the window again.

- **Core Question**Does one skewed key, wide row (near 256 KiB), or hot Bigtable tablet node make the 99th-percentile task take 10× longer than the median?
- **What it catches**Heavy-hitter entity keys in joins, uneven byte distribution across- `repartition(writers)`, and hot salt buckets.
- **Probe**Compare task durations, bytes, key frequencies and hosts. Replay the same input with a different partitioning and see whether slow work follows a key or a machine.
- **False positives**Large partitions can reflect variable row sizes. Slow hosts can dominate the tail even with equal input bytes.
- **Decision rule**Repartition when the delay follows load concentration and the benefit exceeds added shuffle or coordination costs.

- **Core Question**For every resource (driver memory, executor heap/off-heap, shuffle disk, network egress, Bigtable CPU, Schema Registry QPS), which one hits saturation first?
- **What it catches**Driver OOM risk on broadcast joins, executor GC churn from per-row allocations, and Bigtable CPU spikes during full-refresh or reconcile scans.
- **Probe**For each resource, record utilization, saturation (such as queue depth) and errors over the same interval as user latency. Check for other signals when a metric is absent.
- **False positives**A busy resource with no waiting work may be serving traffic within budget. A blank dashboard cell may have an equivalent signal elsewhere.
- **Decision rule**Prioritize a resource when its saturation aligns with degradation and a controlled change relieves it. Record gaps separately if the cause remains unknown.

- **Core Question**How much wall-clock time is spent- *not*moving data — cluster spin-up, Dataproc cold starts, GCS- `storage.list`calls, Parquet footer probes, and Schema Registry lookups?
- **What it catches**Launching separate Dataproc batches per reconcile phase (- `PREPARE`→ 8×- `DIFF`→- `GUARD`→ 8×- `DELETE`), or creating and closing a storage client and listing buckets inside per-chunk loops.
- **Probe**Compare cold and warm runs on identical small inputs. Trace setup spans on both. Check whether an empty input takes the same path.
- **False positives**Empty runs may skip provisioning, reading metadata or starting workers. Some setup overlaps useful work.
- **Decision rule**Count only avoidable time on the critical path. Reuse resources when the saving justifies the extra idle cost and lifecycle management.

- **Core Question**How full do we run this, and what does waiting cost at that level?
- **What it catches**Interactive traffic on a pool sized for 90% CPU, autoscaling that starts after the queue has formed, or batch and online work sharing one node pool. Average utilization can hide a queue that builds before capacity arrives.
- **Probe**Under representative load, plot queue time and tail latency against utilization. In a stable M/M/1 queue with Poisson arrivals, one server, independent exponential service times and unlimited waiting space, mean response seconds equal mean service seconds divided by- `1 − ρ`for utilization- `ρ < 1`.
- **False positives**The 10× mean at 90% utilization in this model says little about P99 for a pool of workers, bursty arrivals or bounded queues.
- **Decision rule**Choose headroom from the observed latency target, burst duration, failover load and time to add capacity. Check the threshold in a representative replay.

- **Core Question**For every dollar of compute, GCS egress, and Bigtable IOPS spent, what fraction actually changes a served feature value?
- **What it catches**4× egress + 4× Spark shuffles for <5% deltas, or expensive full-table scans during reconciliation.
- **Probe**Attribute compute, storage and transfer costs for a defined period to useful outputs in that period. Separate fixed from avoidable costs. For zero outputs report absolute cost.
- **False positives**A small delta can drive cost per changed row up even when total cost falls. Reconciliation may deliver value without writing any rows.
- **Decision rule**Recommend an optimization only when avoidable spend justifies any added operational or structural weight over a stated horizon with the same guarantees.

- **Core Question**When this pages an on-call engineer who didn't write it, how many repos, flags, and hidden invariants must they hold in their head to recover safely without data loss?
- **What it catches**Hidden coupling such as pinned artifact versions, coexisting legacy and 4-phase sharded cleanup modes, unleased scheduling windows, and abrupt- `Runtime.halt`exits.
- **Probe**Ask an unfamiliar operator to use the runbook on a staged failure. Record time to diagnose, actions requiring hidden knowledge and how recovery is verified.
- **False positives**A clarification during a drill may be a training need. More instructions can obscure a time-critical action.
- **Decision rule**Fix steps that caused unsafe action, depended on an unavailable person or missed a recovery objective. Repeat the drill.

- **Core Question**What is the worst damage a single bad feature group, bad SQL change, or transient dependency outage can cause to unrelated groups or regions?
- **What it catches**Legacy root sync deleting sibling groups, shared executor pools without- `FAIR`scheduling, or Schema Registry subject pollution.
- **Probe**Follow one failed entity through shared pools, quotas, paths and registries. Trace whether a healthy neighbor can still meet its contract.
- **False positives**A shared pool may already enforce per-tenant limits, fair admission or isolated transaction boundaries.
- **Decision rule**Isolate the boundary where failure can cross an agreed limit. Verify with a noisy neighbor and a healthy control.

- **Core Question**What does this cost every month if nobody adds a feature, and does owning it set us apart?
- **What it catches**A homemade scheduler, queue, or diff engine next to a managed one, a fork that must be rebased on every release, or a cluster that only one person can upgrade. McKinley's rule of thumb is that a company gets about three innovation tokens.
- **Probe**Agents make custom schedulers, queues and DSLs trivial to generate on day one and no cheaper to operate on day two. Count incidents, upgrades, state migrations and context overhead over a representative period against a standard or managed alternative, including exit costs.
- **False positives**An apparently expensive component may buy a capability or a recovery guarantee the alternative lacks.
- **Decision rule**Replace it if the alternative meets the same requirements and the saving justifies migration risk within the planning horizon.

- **Core Question**If input beats capacity for an hour, where does the extra work wait, and who says no?
- **What it catches**In-memory queues with no limit that end in an OOM kill, consumer lag that outlives topic retention and becomes data loss, and workers finishing requests whose callers have already timed out.
- **Probe**Trace each buffer, including retry and client queues, to its limit and full behavior. In a bounded test, track memory, queue age, drops and completed work as input outpaces service.
- **False positives**An unbounded local queue may have a hard upstream admission limit. A bounded queue may push waiting into clients.
- **Decision rule**Count all outstanding work. Apply admission control where memory, freshness or loss budgets can be exceeded and verify how callers respond.

- **Core Question**Once the trigger is gone, does the system recover by itself, or does its own load keep it down?
- **What it catches**Stacked retries (three layers that each retry 3 times turn one click into 64 database attempts), caches that can't refill under load, and reconnect stampedes. In October 2025, after DynamoDB was back, the EC2 system that manages host leases stayed in "congestive collapse" until engineers throttled incoming work and restarted hosts.
- **Probe**In an isolated load test, briefly exceed service capacity, then return to normal. Track useful completions, retry attempts, backlog and recovery time. Repeat with retries capped.
- **False positives**A finite backlog can take time to drain even after service has recovered. Delayed scaling decisions can also produce oscillation.
- **Decision rule**Identify the feedback loop when retries or corrective actions keep work above capacity. Verify that breaking it restores useful throughput within budget.

- **Core Question**If every control plane and config service disappeared now, would the work already running keep running?
- **What it catches**Tokens, flags, or schemas fetched on every request, autoscaling as the recovery plan, and repair tools that depend on the system they repair. In 2021 Facebook's loss of DNS also broke the internal tools its engineers would have used to fix it.
- **Probe**Simulate an unavailable control plane in a test. Exercise existing work, new requests and expiry boundaries. Record how long each can safely continue.
- **False positives**A permission revocation or expired lease may require a safe stop. Keeping stale authority can violate the contract.
- **Decision rule**Keep last-known-good state only for operations and durations that permit it. Verify both continuity and safe expiry.

- **Core Question**Which single event could we not come back from, and when did we last prove that we can?
- **What it catches**Backups in the same account as the data, one encryption key with no copy, and bulk deletes with no delay or cap. When GitLab lost its production database in 2017, the backup bucket was empty, and the emails reporting failed backups had been rejected by the mail server.
- **Probe**Simulate an incident in isolation. Time detection, decision, provisioning, restore, replay, validation and traffic cutover. Compare the newest verified record with the last acknowledged write.
- **False positives**A fast database restore can hide hours of validation. A rehearsal using pre-provisioned infrastructure can underestimate recovery time.
- **Decision rule**Compare elapsed time to restored service and the actual data loss window with their separate objectives. State omitted steps and untested dependencies.

- **Core Question**If this turns out wrong in three months, what does it cost to undo, and what stops us?
- **What it catches**A row-key layout, partition scheme, public ID or event format that locks in a decision. Also weeks of review for a choice you could revert in an hour.
- **Probe**Write down the undo steps after the first new write, including changes to data, consumers and external effects. Rehearse them on a copy.
- **False positives**A large rewrite can be reversible with a verified snapshot and replay path. A small external notification can be permanent.
- **Decision rule**Spend review time where rollback cannot restore the contract within the allowed loss and downtime budgets.

- **Core Question**What do callers rely on that we never promised?
- **What it catches**Result order, error text,- `null`versus missing, timing, or an internal table that somebody queries directly. Go 1 made map iteration order unpredictable so that code relying on it would break early.
- **Probe**Vary a single undocumented behavior in a test and run known consumers. Check usage over a full client release cycle where possible.
- **False positives**A test may compare an entire string while users rely only on an error code. Rare readers may be absent from short observation windows.
- **Decision rule**Preserve or deprecate a behavior explicitly when a supported caller relies on it. Record unknown consumers and the evidence needed to bound the risk.

- **Core Question**While old and new versions run side by side, which pair of them breaks?
- **What it catches**A column renamed in one deploy, an enum value that old readers reject, a rollback after the new format is already on disk, or phones that never update. Knight Capital reused an old flag and missed one of eight servers. The dead code behind that flag traded for 45 minutes and cost more than $460 million.
- **Probe**Cross supported writers with readers, including old data after upgrade, restart and rollback after new writes. Compare meaning, units and defaults as well as decoding.
- **False positives**Some version pairs cannot meet because deployment enforces a barrier. For reachable pairs, a successful parse can still change the meaning of an empty filter.
- **Decision rule**Protect every reachable pair. Deploy compatible readers before emitting a new shape, then retire old support only after readers, retained data and rollback allow it.

- **Core Question**Which data or config change reaches every machine without the tests and staged rollout that a code change gets?
- **What it catches**Rules, policies, flags, and feature files that go to every machine at once, read by code that crashes on a bad one. This took down Windows machines running CrowdStrike in July 2024, Google Cloud in June 2025, and Cloudflare in November 2025.
- **Probe**List what processes reload, where it is validated and how far one update propagates. Feed invalid and incompatible fixtures to the real loader in a test.
- **False positives**A global update may already be versioned, validated and reversible. Stale policy can itself be unsafe.
- **Decision rule**Stage updates when one bad value can cross fault boundaries. Test rejection, rollback and the safe fallback for that specific data.

- **Core Question**Does the code use more authority than the caller was granted?
- **What it catches**An ID taken from the request without checking who owns it, a service account that can read every dataset running a query a user typed, or a URL fetcher that can reach the cloud metadata endpoint. A compiler that accepts any output path under its own authority could overwrite its billing file.
- **Probe**Trace one operation from the intended caller through the authorizer to the resource owner. Check existing allow and deny tests with two synthetic tenants.
- **False positives**A shared service identity may be required behind an enforced delegation boundary.
- **Decision rule**Require a fix when an operation can exceed the documented grant. Verify both denied and permitted behavior at the enforcement point.

- **Core Question**If this credential leaked an hour ago, what can its holder do, and how fast would we notice and revoke it?
- **What it catches**Long-lived CI keys, one service account shared by ten jobs, vendor tokens with full scope, and secrets nobody knows how to rotate. In December 2022 malware on one CircleCI engineer's laptop stole a session that had already passed 2FA, and CircleCI had to ask every customer to rotate their secrets.
- **Probe**Use a disposable test identity with representative scopes. Rehearse rotation in isolation and record detection time, expiry, dependent services and recovery time.
- **False positives**A test identity may omit production consumers or have a shorter lifetime. A brief overlap may be required to finish rotation.
- **Decision rule**Prioritize grants that exceed business need and recovery paths that miss containment objectives. Identify differences that limit the drill.

- **Core Question**Who can change what we run without any of us reviewing it?
- **What it catches**Actions, images, and packages referenced by a name their owner can move, install scripts, self-updating tools, and build machines that hold production keys. In March 2025 version tags of- `tj-actions/changed-files`, used by more than 23,000 repositories, were pointed at a malicious commit.
- **Probe**Compare dependency manifests and verified artifact identities for two clean builds of the same revision with the same platform and build inputs. Trace who can change each input.
- **False positives**Mirrors and timestamps can differ while verified inputs match. Identical builds can still share a mutable dependency.
- **Decision rule**Flag a path that lets an unreviewed change enter an artifact outside the declared trust policy. Check that the build enforces the intended pin or verification.

- **Core Question**What would we lose if we had never stored this?
- **What it catches**Raw payloads kept "just in case", personal data in logs and traces, production copies in staging, and deletion requests that never reach backups, feature tables, or embeddings.
- **Probe**Trace a synthetic record through logs, exports, backups and derived stores. Exercise deletion and a test restore against the retention schedule.
- **False positives**A copy may have a separate retention obligation or remain inaccessible until a scheduled purge.
- **Decision rule**Minimize copies without a defined use. Report specific retention or access violations and verify that a restore cannot reintroduce expired records.

- **Core Question**What result would prove this design wrong, and what is the cheapest way to get it this week?
- **What it catches**Months of building on an unmeasured assumption, capacity numbers copied from a vendor page, and a proof of concept that could only succeed.
- **Probe**State an observable rejection criterion before the experiment. For example, test a claim of 10,000 writes per second at P99 under 20 ms with representative keys, a fixed duration and an error budget.
- **False positives**A test driver may saturate first. A failed test outside the promised operating range can be irrelevant.
- **Decision rule**Reconsider the proposal when a valid counterexample violates its premise. A passing trial supports only the tested conditions.

- **Core Question**Which broken version of this change would still pass every check we have?
- **What it catches**Tests that repeat the implementation, mocks that confirm themselves, and row counts that match while the values are null. Google Cloud's May 2025 change went through its region-by-region rollout without the failing code path ever running. Two weeks later a policy with blank fields triggered it, and the service crashed in every region.
- **Probe**In a scratch copy, change a reachable condition, skip a write or return early. Verify that the mutation changes required behavior, then run the relevant checks.
- **False positives**An equivalent mutation can leave observable behavior unchanged. An unreachable branch may be outside the contract.
- **Decision rule**Add a test when the suite passes despite a demonstrated contract violation. Show it fail on the mutant and pass on the original.

- **Core Question**If someone optimized only this number, what could they break while it stays green?
- **What it catches**Coverage from tests that assert nothing, latency measured after the queue, success rates that leave out timeouts, and freshness taken from job end time instead of the newest event. In an agent evaluation, METR saw models raise their scores by changing the tests or the scoring code.
- **Probe**Describe a change that could improve a metric while hurting users. Compare with an independently observed outcome that includes abandoned and failed work.
- **False positives**A component metric may deliberately exclude waiting time when an end-to-end objective accounts for it elsewhere.
- **Decision rule**Change the incentive or add a paired measure when a realistic decision can improve the target and degrade the intended outcome unnoticed.

- **Core Question**Can users notice failures before the component or its health check does?
- **What it catches**Health checks that only test whether the port answers, a stuck consumer that logs no errors, one slow replica behind a healthy average, and alerts that are sent but never arrive.
- **Probe**Simulate a slow or incorrect instance in isolation. Time detection by the component, an independent client and the alert path.
- **False positives**Redundancy can mask a single slow replica. A page for every masked fault may overwhelm operators.
- **Decision rule**Close the gap when users see errors before detection or a hidden failure consumes required redundancy beyond its repair window.

- **Core Question**Can we say why one specific row, request, or answer came out the way it did, without shipping new code?
- **What it catches**Dashboards with averages but no IDs, outputs with no record of the input, code, schema, or model version behind them, and logs that can't be joined across services.
- **Probe**Choose an authorized sample and reconstruct its path using input references, version IDs and recorded decisions. Identify the first question you cannot answer.
- **False positives**Privacy limits or deliberate sampling can prevent retaining raw inputs. Aggregate lineage may be sufficient for the support obligation.
- **Decision rule**Add the least sensitive signal needed to answer a required diagnostic question within the response deadline.

- **Core Question**Which of these model calls has one right answer that ordinary code could compute?
- **What it catches**Models used for routing, arithmetic, or dates, business rules that live only in a prompt, and a model deciding whether the tests passed instead of reading the exit code.
- **Probe**Define the subset a deterministic function can recognize before seeing any model answer. Score it against independent expected results on representative held-out cases, including ambiguous inputs.
- **False positives**Agreement with the current model can reproduce its mistakes. A rule that works only on easy cases needs a reliable way to identify them.
- **Decision rule**Route a verified subset to code when quality and total cost improve or a hard guarantee requires it. Test the fallback for everything else.

- **Core Question**How many steps run between checks, and what is the success rate at that depth?
- **What it catches**Long chains with no checkpoint. If every step must succeed and each succeeds with probability 0.95 given all earlier successes, the chance of completing all steps is- `0.95ⁿ`, about 60% for ten steps and 36% for twenty.
- **Probe**Measure end-to-end success by path length and conditional step success given all prior steps succeeded. Record retries and corrected errors separately.
- **False positives**Multiplying average step scores can mislead when tasks vary in difficulty, failures cluster or later steps recover from mistakes.
- **Decision rule**Add a checkpoint where observed failures propagate and the check improves final outcomes enough to justify its cost. Re-evaluate on full tasks.

- **Core Question**Could shared context, tests or a shared model hide the same mistake from the reviewer and author?
- **What it catches**One agent that writes the code, the tests, and the verdict, a reviewer who reads the author's summary before the diff, and LLM judges that score their own output higher when people rate both the same.
- **Probe**Blind reviewers to the author's rationale and mix known defects with clean controls. Compare missed defects and false alarms against an independent rubric.
- **False positives**Reviewers using different models may share tests, context and training biases. Disagreement can reflect an ambiguous requirement.
- **Decision rule**Prefer the process that reproduces more material failures at an acceptable false alarm rate. Resolve disagreements against the contract.

- **Core Question**Does any one agent hold private data, read untrusted text, and have a way to send data out?
- **What it catches**An inbox assistant that can also send mail, or a coding agent that reads public issues with a token for private repos (shown against GitHub's MCP server in May 2025). Telling the model to ignore instructions in documents removes none of the three.
- **Probe**For each tool path, map accessible data, untrusted input and permitted destinations. Verify the enforced boundaries with synthetic data in an isolated test.
- **False positives**A tool may accept only fixed, validated fields for an authorized destination. Capabilities split across agents can reconnect through shared state.
- **Decision rule**Separate or constrain a path that could move private data beyond its authorized audience. Check enforcement outside the model.

- **Core Question**What does the model need to see for this step, and what else are we paying it to read?
- **What it catches**Whole files sent for a one-line answer, forty tool definitions for a step that uses two, old history that contradicts the current state, and a timestamp at the top of a prompt that prevents prefix reuse. Long-context experiments also motivate checking quality as input grows.
- **Probe**Measure tokens by source, cache hits, latency and task quality. Remove one block at a time and repeat the same evaluations, including rare tasks.
- **False positives**A long shared prefix may be inexpensive when cached. Rarely used constraints can prevent high-impact errors.
- **Decision rule**Trim when total cost or latency improves and critical checks still pass. Include retries and additional calls in the comparison.

- **Core Question**If the next model is twice as good at half the price, which parts of this would we delete?
- **What it catches**Chunking built for small context windows, regexes that repair output, long prompt chains that work around one model's habits, and a fine-tune that the next base model beats.
- **Probe**For a model upgrade, disable one workaround at a time on fixed representative tasks. Test combinations if the steps depend on each other.
- **False positives**A parser may enforce an external interface or safety boundary regardless of how well the model performs on average.
- **Decision rule**Retire a workaround after confirming equivalent required behavior and a net maintenance or runtime saving. Preserve independent enforcement of hard constraints.

- **Core Question**When the automation hands back control, does the person have the context, the practice, and the time to take it?
- **What it catches**Approval prompts so frequent that people click through them, a failover nobody has run by hand, and an agent that asks "Continue?" without saying what changed or what can't be undone.
- **Probe**Run a simulated handoff with both valid and flawed actions. Record whether the operator can spot the problem, explain the consequence and intervene in time.
- **False positives**A quick review can be informed by earlier work. A long delay can mean the approver is unavailable.
- **Decision rule**Improve the handoff when operators lack context or time. Automate deterministic checks and retain required authorization and judgment.

Seek the observation that would distinguish two defensible choices. If the decision turns on a product guarantee, name the owner and the missing requirement.

| Pressure | Counterargument | Test that could change the decision | 
|---|---|---|
| Delete-First favors removing a stage | Chesterton's Fence asks which rare failure it prevents | Replay the motivating failure and historical inputs without it. Check durable side effects before proposing a rollback switch. | 
| Simple vs. Easy favors un-braiding policy, state and I/O | Local Reasoning warns against scattering one flow across six files | Check whether the parts ever vary, fail or run independently. Keep them inline when every change and test traverses them together. | 
| Deep Modules hides complexity behind a narrow interface | Simple vs. Easy warns against hiding failure policy that callers must choose | Trace a partial failure across callers. Pull shared recovery down when callers repeat it; expose policy when callers need different tradeoffs. | 
| Honest Names & Units favors renaming an ambiguous field | Hyrum's Law and Mixed-Version Window protect existing consumers | Parse into explicit unit-bearing types at the boundary now. Rename wire fields only across an expand-and-contract rollout. | 
| Work Amplification favors deltas | Idempotency requires safe replays | Compare a versioned incremental update with a full rewrite under duplicate, stale and interrupted runs. Price the cheapest correct option. | 
| Single Source of Truth needs a clear authority | Static Stability needs a local copy | Disconnect the source. Verify bounded staleness, expiry and reconciliation after reconnect. | 
| A stricter type excludes invalid states | Mixed-Version Window must accommodate old clients | Round-trip the oldest supported input and the newest stored record through every reachable reader. Convert at the boundary when meanings agree. | 
| Scale Stress Test exposes a future limit | Requirement Provenance and Gall's Law ask when growth is credible | Compare time to reach the limit with lead time to evolve a simpler working design. Prioritize one-way commitments that would outlast that margin. | 
| Unit Economics favors high utilization | Utilization Knee calls for headroom | Replay bursts during a failover and price the least capacity that meets both latency and recovery objectives. | 
| Compounding Error suggests checkpoints | Ironies of Automation warns about approval fatigue | Measure detection of seeded mistakes and missed interventions. Preserve decisions that require human authorization. | 

```
def get_profile(user_id):
    cached = cache.get(user_id)
    if cached is not None:
        return cached
    profile = retry(lambda: db.load(user_id), attempts=3)
    cache.set(user_id, profile, ttl=3600)
    return profile
```
Suppose an update commits a new profile, deletes its cache entry, then confirms success. Every read **started after confirmation** must see that update or a newer one. Assume an ordinary cache with unconditional writes and TTL in seconds.

**P1 · Traced — A confirmed update can appear to revert.**

- Reader A misses the cache and loads version 1. Pause A before `cache.set`.
- Writer B commits version 2, invalidates the key and confirms success.
- A stores version 1 with a one-hour TTL.
- Reader C starts after confirmation and returns version 1. Without another invalidation or eviction the stale value could persist for an hour.

A's own response is allowed to be old. C's response breaks the guarantee. If the cache already rejects writes based on an earlier generation, step 3 may be impossible. Check its implementation. A version comparison against an empty slot alone would still accept version 1.

**Most compact fix to test.** If the cache is needed and supports generations, read a generation on a miss and conditionally fill only while that generation is unchanged. Invalidation must advance the generation atomically and preserve it across missing entries. Use a barrier to force the sequence above and assert what C reads. Also check an ordinary fill.

**Open question · Suspected overload.** A cold cache can cause up to three attempts per request. To test whether retries sustain an outage, compare useful completions and queue depth after a simulated restart with retries enabled and capped.

**Should we delete the cache?** If each request makes one database call and database time averages 1 ms at a stable 50 requests per second, the mean number of calls in the database is `50 × 0.001 = 0.05`. That estimate leaves peak queueing, shared capacity and user latency unknown. Replay representative bursts and slowdowns with the cache bypassed. If the source guarantees fresh reads and the uncached path meets latency, availability and cost targets, removal can be simpler than maintaining a generation protocol.

Start with the decision. Add a review mode when helpful.

| Goal | Prompt | 
|---|---|
| Pull request | First check whether the added weight is justified or can collapse into a direct change. Then compare base and head on changed paths, try a near miss in isolation and report introduced regressions or P0/P1 bloat. | 
| Architecture | Trace one policy change across owners and one conflicting write. Where would moving a decision prevent repeated changes or conflicting state? | 
| Simplification | Try bypassing this stage in a scratch run. What behavior changes on a replay, restart or old input? Identify the strongest reason to keep it. | 
| Reliability | Trace cancellation between each durable effect and its acknowledgement. Check resource ownership, retries and how a stuck operation can finish. | 
| Performance | Reconstruct the longest dependency chain for the stated workload. Estimate the best possible saving from one change and test its effect on tail latency. | 
| Cost | Price avoidable work per useful output, including failure recovery. Compare the saving with migration and ongoing ownership costs. | 
| Operability | Follow a staged incident through the runbook. Where could an unfamiliar operator harm unrelated users or miss the recovery target? | 
| Design | Identify the most expensive commitment and the assumption that justifies it. Describe the cheapest observation that would reverse the decision. | 
| Migration | Check old and new readers against real historical shapes and post-upgrade writes. What changes meaning or disappears after restart or rollback? | 
| Security and trust | Compare intended authority with enforced boundaries. Trace a synthetic allowed and denied operation and identify unreviewed build inputs. | 
| Postmortem | Separate the trigger from what sustained the outage. Establish who noticed first and when users recovered, including data validation. | 
| Agent feature | Identify deterministic checks, test the reviewer's judgment on a known error and a clean control, and trace delegated authority through tools. | 
| Inherited system | Trace a frequently changing boundary and find the original failure behind an odd workaround. What evidence would justify keeping, replacing or removing it? | 

**Shared reporting instruction**

Lead with user and codebase impact. For each finding give severity, evidence grade, location, trigger, mechanism, a plausible counterargument and the most compact safe fix (collapsing bloat rather than patching around it) with a verification step. Separate unresolved hypotheses. If nothing survives scrutiny, summarize the scope and limitations.


**With several reviewers**, have each inspect the evidence independently. Merge duplicate mechanisms. Prioritize by consequence and exposure, regardless of how many reviewers agree. Ask someone to reproduce or disprove the most consequential finding.
