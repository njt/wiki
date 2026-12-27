# Mast — A Clean-Room Windows Runtime for Apple Silicon

Mast runs Windows programs on Apple silicon Macs without Wine: it loads PE binaries as they are, JIT-translates x86-64 to arm64 with its own translator, and reimplements the Windows API from Microsoft's public documentation in a custom language called Rattle. Early but startlingly complete — 10,873 API functions, 16k lines of translator, a Lean proof of the translator's register arithmetic — and, unusually, the entire core was written by language models under a documented clean-room regime. It matters to this wiki as both a heavyweight systems artifact and a full-scale experiment in agent-written low-level software.

---

## Architecture

- **`cpu/` — the translator and interpreter (Rattle, ~16.5k lines).** `translate.rt` (5,375 lines) turns x86 blocks into arm64 templates; `jit.rt` (2,588 lines) is the shared code cache; `x87.rt`, `float_stack.rt`, `vector.rt`, `vex.rt` cover the ugly corners (x87 "exact to the last bit"). Blocks are translated once up to the next jump, chained to each other (`bl` exits get rewritten to direct `b` once the target exists), cached across runs up to 1 GB, and invalidated per-page when self-modifying code writes.
- **`runtime/src/` — the Windows API (372 Rattle files, ~215k lines).** Everything from `nt_NtCreateFile` to WinRT, GDI, the CRT, and a D3D shader compiler. Files like `api.rt` are generated: one thunk wrapper per function, dispatching into the hand-shaped implementation modules.
- **`signatures/` — the contract (157 `.sig` files).** One row per exported function: name, result, typed arguments, status (`implemented`/`partial`/`stub`). `tools/signatures.py build` generates the stub PE DLL images, thunks, wrappers, a JSON database, and **fails the build if a row and its implementation disagree on arguments**.
- **`host/` — the Mac side (C/Obj-C/asm).** `mast-host` maps and binds the program; `confine.c` applies macOS seatbelt sandbox profiles and network-off knobs *before* any guest code runs; `intel/` holds the Rosetta-2 build path; `voice.m` bridges VoiceOver.
- **`bridges/` — graphics/audio/input/net engines** facing Metal, Core Audio, Game Controller. Graphics has a plug-in ladder: Mullion (own D3D→Metal) by default, DXVK/VKD3D/D7VK, MetalVulkan, WineMetalGL, MetalCL, optional Apple D3DMetal — with automatic fallback to the next engine for the same DLL.
- **`cpu/model/` — the oracle (Lean).** `Oracle.lean` runs single x86 instructions in a formal model; over two million randomised states are compared against the interpreter, and the register-arithmetic subset (4,672 emitted instruction forms) carries an actual proof.

## Key techniques

- **Registers in registers.** x86 registers live in arm64 registers 1:1 — no shadow state, which is why integer code measures at 0.88–1.0× native on an M6. The cost concentrates at memory (1.6–1.7×) and indirect calls (2.8×).
- **Generation-based code cache.** 512 MB budget in 16 MB generations; the oldest is collected at a safepoint where all threads are held out of guest code, and per-generation exit tables let stale chains be unlinked cheaply.
- **Machine-checked API surface.** The signature table is the single source of truth for stubs, thunks, wrappers, provenance rows, and the `mast check` import-coverage report — the same shape as a schema-first protocol, applied to a 10,873-function API.
- **Agent-first developer surface.** `tools/dev` (a 2k-line Python harness) offers `status/check/build quick/test --changed`, `--json` on every command, exit code 0 only on success, an AFTER table mapping each changed file path to exactly the suites it dirties, and hard "never touches your containers, clipboard or settings" guarantees.

## Design decisions

- **Clean-room as engineering, not lawyers' prose.** CLEANROOM.md binds humans and language models identically, forbids Wine/ReactOS/SDK header text, and every function carries a provenance row naming the doc page it came from. Honest caveat in PROVENANCE.md: the human review and the Wine-diff scan are explicitly *not done yet*.
- **Windows is read-only data.** Windows itself ships as signed read-only files inside the framework; containers hold only what the program wrote. No prefix setup, no version picker — double-click a `.exe`.
- **Prove a kernel, fuzz the rest.** Formal proof where it's tractable (register arithmetic), model-based randomised testing where it isn't. A pragmatic split most "verified" projects skip.
- **Trade-off: speed of reach over completeness.** 2,089 stubs that "fail as documented" is an honest posture, but early — the project admits games that ran last week may not next week.

## Comparison notes

- Where [[Building low-level software with only coding agents]] proved agents can write a 38k-line Rust library, Mast is the scale-up: ~215k lines of agent-written core in a memory-unsafe problem domain, disciplined by machine-checked tables rather than test coverage alone.
- [[And the Proof Is Checked in Lean (Buzzard)]] cautions that Lean-checked claims are conditional on statement fidelity; Mast's proof is the healthy counterexample — narrow (register arithmetic only), with the unproven remainder fuzzed against an oracle instead of overclaimed.
- Like the [[AWS Emulator (Repository Anatomy)]], Mast turns a giant API surface into generated artifacts driven by a declarative table, but its table also carries provenance and legal posture — fidelity as a compliance regime, not just a score.
- Against [[Windows in Docker]] and VM approaches, Mast refuses virtualisation entirely: everything the guest touches is answered by arm64 code, and the Rosetta-2 build exists mainly so contributors on macOS 15 can work with a free toolchain.

#tool #project #agents #systems #verification #cleanroom

---
*Sources: [[raw/mast]], [[summary/mast]]*
*Last updated: 2026-12-27*
