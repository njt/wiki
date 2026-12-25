---
url: https://github.com/jowyiwnl/redmi-13c-mainline-linux
title: "Xiaomi Redmi 13C / Poco C65 (gale/gust) — Mainline Linux 7.4 Porting Kit"
author: jowyiwnl
date_fetched: 2026-12-25
date_published: 2026
topics:
  - developer-tools
  - personal-agents
---

A community porting kit that runs native Debian 13 ARM64 on mainline Linux 7.4 on the Xiaomi Redmi 13C / Poco C65 (MediaTek Helio G85 / MT6768), with no Android, no Halium, no vendor 4.19 kernel. The goal is not "phone running Linux" but a specific repurposing: a 90 Hz Wayland desk kiosk and 24/7 ARM64 Docker homelab node on an 8 GB budget phone.

The kit is four artefacts rather than an app: a device tree (`kernel/dts/mt6768-xiaomi-gale.dts`, 582 lines including a full 101-point OCV battery capacity table), a new DRM panel driver (`panel-novatek-nt36528.c`, 363 lines, 90 Hz and 60 Hz modes with an 11-bit PWM DCS backlight path), a patchset on top of the `mt6768-mainline/linux` tree (most interestingly a "passthrough mode" for the DVFSRC voltage-scaling unit when the vendor ATF firmware doesn't support the SMC call), and a Docker/WireGuard-ready defconfig with cgroups v2, nftables and overlay2. Panfrost drives the Mali-G52; the touchscreen is a Novatek NT36528 over SPI.

The second half is longevity engineering for 24/7 operation: `gale-battery-guard.sh` implements a SC89890H power-path bypass that holds the cell at 50–58% with 0 mA charge current while USB-powered (so the battery never swells), plus volatile-only journald, 2 GB zstd zram, `noatime,commit=60` and eMMC writeback tuning to spare the internal storage.

A standalone bonus (`redmi-9t-ir-hub/ir_httpd.c`, ~400 lines of dependency-free C) reverse-engineers Xiaomi's `ir-spi` IR blaster HAL: a 1.92 MHz SPI carrier modulator driven through a private LIRC ioctl (`0x40046911` on `/dev/lirc0`), wrapped in a tiny HTTP API on port 8772 with hand-written RC-5, RCA, NEC, Samsung32 and Sony SIRC-12 encoders and an RFC1918-only access check.
