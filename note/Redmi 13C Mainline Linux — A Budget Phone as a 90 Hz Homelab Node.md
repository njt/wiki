# Redmi 13C Mainline Linux — A Budget Phone as a 90 Hz Homelab Node

jowyiwnl's porting kit turns a US$130 Xiaomi Redmi 13C / Poco C65 (MediaTek Helio G85, MT6768) into a native Debian 13 machine on mainline Linux 7.4 — no Android container, no Halium, no vendor 4.19 kernel — with the explicit goal of a 90 Hz Wayland desk kiosk and 24/7 ARM64 Docker homelab node. What makes it worth reading is not the "Linux on old phone" genre but the two problems most such projects skip: keeping a lithium cell healthy when it's plugged in forever, and keeping eMMC alive when journald wants to write constantly.

---

## Architecture

The repo is deliberately shallow — four artefacts, ~9.8K lines total, applied onto the shared `mt6768-mainline/linux` community tree rather than forking it:

- `kernel/dts/mt6768-xiaomi-gale.dts` (582 lines) — the device tree: panel regulators (±5.5 V LCD bias on GPIO 165/169), the battery as a `simple-battery` node with a complete 101-entry open-circuit-voltage→capacity table and a Murata NCP15XH103 thermistor on the PMIC AUXADC, touch as `novatek,nt36528-ts` on SPI0.
- `kernel/panel/panel-novatek-nt36528.c` (363 lines) — a standard DRM MIPI-DSI panel driver: 4-lane RGB888, video mode with sync pulses, sleep-in/init sequences dumped register-by-register, and two display modes.
- `kernel/patches/mt6768-gale-7.4-mainline.patch` (190 lines) — three upstream changes: DTS Makefile entry, a Kconfig/Makefile row for the new panel, and the DVFSRC patch (below).
- `kernel/defconfig-gale-7.4-docker-wireguard` (8,182 lines, ~7.7K set) — a tested `.config` with `CGROUPS`/`CGROUP_BPF`, `NF_TABLES` (v4+v6+inet), `ZRAM` with zstd backend, `WIREGUARD=y`, and MediaTek DRM/thermal built in — i.e. a container-ready kernel, not a minimal one.
- `scripts/` — userspace longevity: zram setup, journald `Storage=volatile` (48 MB cap, rate-limited, `MaxLevelStore=warning`), sysctl writeback tuning (`dirty_writeback_centisecs=6000`, swappiness 100, vfs_cache_pressure 50).
- `redmi-9t-ir-hub/ir_httpd.c` — an independent bonus project, not coupled to the kernel work.

## Key techniques

- **DVFSRC passthrough mode.** The cleverest code in the repo. MediaTek's Dynamic Voltage and Frequency Scaling Resource Controller is driven via an ATF secure-monitor (SMC) call; on gale the firmware rejects it (`ares.a0 == -1`). Rather than faking it, the patch adds a `smc_unsupported` flag: `mtk_dvfsrc.c` then *caches* requested VCORE/VSCP levels in software, returns them on query, and reports the highest gear — a graceful degradation that lets the cpufreq stack work on a SoC whose power firmware is closed. This is the classic mainline-porting move: replace a hardware service with an honest software stub.
- **Touch firmware boot-status tolerance.** One-character-class fix in `novatek-nvt-ts-spi.c`: the boot-ready poll accepts `0xa0–0xa5` instead of exactly `0xa0`, because the NT36528's bootloader reports a range of ready statuses. Also a full new `nvt_nt36528_memory_map` (event buffer at 0x22d00, ILM/DLM registers around 0x3f1xx).
- **Backlight as DCS, not PWM pin.** `nt36528_bl_update_status` writes 11-bit brightness over `MIPI_DCS_SET_DISPLAY_BRIGHTNESS` on *HS mode* (LPM cleared), clamps minimum brightness to 8 and scales by 77/100 — smooth sysfs backlight on a TDDI panel that has no physical PWM line exposed.
- **Battery bypass by charge-controller register.** The SC89890H power-path IC can hold the battery at 50–58% with zero charge current while the system runs off USB. That single userspace daemon is what makes "phone plugged in for a year" survivable; the DTS's `constant-charge-voltage-max-microvolt = <4400000>` and the OCV table do the kernel-side half.
- **Bit-exact IR reverse engineering.** `ir_httpd.c` reproduces `consumerir.bengal.so`: cumulative-microsecond timeline → bits at 1,920/s → 40% duty-cycle 1.92 MHz carrier packed MSB-first into 32-bit SPI words, sent via the undocumented `ioctl(fd, 0x40046911, &len)` plus a raw `write()` to `/dev/lirc0`. Hand-rolled encoders for RC-5 (Manchester, 889 µs half-bits, with the leading-space suppression trick and an odd-length pulse trim), RCA 24-bit, NEC, Samsung32, SIRC-12. Note the honest quirk: the byte length is rounded up to a 1024-byte boundary and the ioctl takes *bytes*, not bits.
- **Security posture in 30 lines.** The HTTP daemon accepts only `10.*`, `172.*`, `192.168.*`, `127.0.0.1`, has 2-second socket timeouts, and ignores SIGPIPE. Crude but correct for its threat model (home LAN).

## Design decisions

The whole kit optimises for **one device's reliability over generality**. There is no build system, no CI, no tests, no packaging — you copy four files into a kernel tree and run `make`. The patchset targets a moving community branch (`mt6768-mainline`), so it will bit-rot; the README even documents a distro-specific landmine (Debian 13's `kmod` without zlib means you must gunzip `.ko.gz` before `depmod`). The IR hub is compiled statically (`-O2 -static`) and pushed via `adb` — zero dependencies on-device, at the cost of shipping your own HTTP server in C.

Weak spots worth naming: `scripts/gale-battery-guard.sh` is present in the README's layout but is **empty in the repo** (0 bytes) — the headline longevity feature ships as documentation, not code. The IR daemon is single-threaded, blocking, and trusts a peer-IP string prefix; fine on a LAN, not beyond it. And "Linux 7.4 mainline" is a fork-tracking project: every upstream rebase re-rolls the dice on the panel and touch init sequences.

## Comparison notes

- Unlike [[USB-LiDAR-VL53L9 — A dToF Node Done Properly]]'s sensor node, which wraps vendor silicon with a protocol of its own, this project strips vendor silicon away entirely — the shared mainlining ethic (postmarketOS, `mt6768-mainline`) is upstream-first rather than adapter-first.
- Compared to [[Tesla V2L Discharger]]'s adversarial-compatibility stance, this is the opposite strategy: cooperative reverse engineering documented for upstreaming (GPL-2.0 explicitly for postmarketOS compatibility).
- The battery-bypass and eMMC-writeback work is a genuinely under-documented domain — [[Resident — ESP32 Lua Sandbox with Agent Skills]] ships agents to microcontrollers but says nothing about power-path health; this repo is the missing chapter on making consumer hardware survive 24/7 service.
- [[Tmux Resurrect]] and this repo share the same philosophy from opposite ends: minimal, idempotent shell files as the durable interface to complex system state.

---
*Sources: [[raw/redmi-13c-mainline-linux]], [[summary/redmi-13c-mainline-linux]]*
*Last updated: 2026-12-25*
