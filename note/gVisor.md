# gVisor — A Linux Kernel in Userspace as a Sandbox

gVisor is Google's open-source (CNCF) userspace application kernel: a ~600K-line Go re-implementation of the Linux system-call surface that runs untrusted workloads without letting them touch the host kernel. Shipped as the `runsc` OCI runtime, it slots into Docker and Kubernetes so sandboxed containers look like ordinary containers. Its niche is deliberate — "not a syscall filter, not a VM" — offering VM-grade kernel isolation with container-grade startup speed and footprint.

---

## Architecture

Three components, cleanly separated (per the repo's own AGENTS.md):

- **The Sentry** (`pkg/sentry`) — the kernel itself. `kernel/` holds the core emulation (tasks, thread groups, signals, the documented lock hierarchy in `kernel.go`); `syscalls/linux/` has per-syscall implementations (`sys_futex.go`, `sys_epoll.go`, …) over a redefined Linux ABI in `pkg/abi`; `vfs/` and `fsimpl/` implement a VFS layer with dozens of filesystems (`tmpfs`, `gofer`, `overlay`, `proc`, `fuse`, `erofs`…); `mm/` and `pgalloc/` do memory management.
- **Gofers** (`runsc/fsgofer`, served via `pkg/lisafs`) — separate trusted processes acting as I/O proxies. The sandbox never holds file descriptors to the host filesystem directly; it RPCs a Gofer over the lisafs protocol ("LInux SAndbox FileSystem"), whose own doc string defines the client/server lock order.
- **runsc** (`runsc/`) — the OCI runtime that boots a sandbox (`boot/loader.go` loads the kernel and runs a container), talks containerd via a shim (`shim/`), and adds checkpoint/restore, seccomp filters for the Sentry itself, and a Kubernetes webhook for pod injection.

The deepest design move is the **platform** abstraction (`pkg/sentry/platform/platform.go`): how application syscalls get trapped and routed to the Sentry. Backends: **KVM** (Sentry acts as guest "kernel" on real VT-x/AMD-V rings, with hand-written `bluepill_*.s` assembly for ring transitions), **Systrap** (the default — user threads trap via seccomp filters and fault-based signals into the Sentry, with "stub threads" synchronised through shared `sysmsg` structures), plus ptrace.

Networking is **Netstack** (`pkg/tcpip`): a full userspace TCP/IP stack (adapters, transport, link, nftables), also usable standalone — hence the synthetic `go` branch so external projects can `go get` it.

## Key techniques

- **safecopy** (`pkg/safecopy`): hand-written assembly memcpy/memclr that survives SIGSEGV/SIGBUS mid-copy and returns the faulting address — the kernel emulates copy-from-user semantics in Go, which the runtime normally forbids.
- **Signal-driven syscall interception** (Systrap): each stub thread installs a shared signal stack and handlers for SYS/BUS/FPE/SEGV; a fake SIGSEGV parks it, and `sysmsg->stage` + futex wake synchronises with the Sentry. Syscall handling without hypervisors or ptrace overhead.
- **Generated marshalling** (`tools/go_marshal`): a compiler that emits safe struct-marshalling code, since Go reflection is too slow and `unsafe` is too dangerous for kernel ABI conversion at syscall rates.
- **Defence in depth on itself**: the Sentry runs its own seccomp filter (`runsc/boot/seccomp.go`, `pkg/seccomp`), so compromising the sandbox still hits a filtered host surface.
- **Bazel-only builds with nogo** static analysis and a battery of custom vet checkers (`tools/checklocks`, `checkescape`, `checkunsafe` — the lock-order discipline in `kernel.go` is machine-enforced).

## Design decisions

The trade is **performance and complexity for isolation**: every syscall crosses a trust boundary (trap → Sentry → possibly Gofer RPC → host syscall), so gVisor is slower than runc and the codebase carries enormous reimplemented surface (an entire TCP stack, filesystems, signal semantics) that must track Linux. The payoff is a host attack surface of "a Go process with a seccomp filter" rather than the whole kernel. Optimisation bets: Systrap made the trap path cheap enough that a hypervisor isn't needed; Gofer processes trade one more hop for keeping the sandbox FD-free; assembly is confined to the few places Go cannot go (safecopy, bluepill, stubs).

A candid weakness: the ABI-treadmill. Every new Linux syscall, every filesystem quirk an application expects, must be re-implemented and kept bug-for-bug compatible — that's why `syscalls/linux/` is enormous and why incompatibilities, not escapes, are the usual failure mode.

## Comparison notes

gVisor is the heavyweight, kernel-reimplementation end of the same problem the agent-sandboxing sources in this wiki attack with lighter tools: [[Agent Safehouse (eugene1g)]] and [[SandVault — Sandboxed Agent User Accounts]] stay on macOS sandbox-exec profiles — cheap, one-machine, OS-borrowed containment where gVisor builds its own kernel. [[SPACE — Perplexity's Firecracker Sandbox Platform]] and [[MXC — Microsoft eXecution Container]] pick the micro-VM/one-of-many-backends route gVisor explicitly rejected as "a VM in the everyday sense"; MXC's AppContainer/Seatbelt fallbacks and gVisor's platform layer are the same "containment behind an interface" idea at different depths. And [[Figma's Nimbus — Sandboxes as a Platform Contract]] treats sandboxes as a declarative control-plane product — a layer gVisor deliberately leaves to Kubernetes and runsc integration. For agent infrastructure, gVisor is what you reach for when prompt-level and profile-level sandboxing isn't enough and startup latency matters more than VM density.

---
*Sources: [[raw/gvisor]], [[summary/gvisor]]*
*Last updated: 2026-12-08*
