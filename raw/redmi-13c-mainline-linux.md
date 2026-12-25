---
url: https://github.com/jowyiwnl/redmi-13c-mainline-linux
date_fetched: 2026-12-25
---

# Xiaomi Redmi 13C / Poco C65 (`gale` / `gust`) — Mainline Linux 7.4 Porting Kit

[![Linux Kernel](https://img.shields.io/badge/Linux-7.4_Mainline-FCC624?logo=linux&logoColor=black)](https://www.kernel.org/)
[![SoC](https://img.shields.io/badge/SoC-MT6768%20%2F%20Helio%20G85-0071C5)](#hardware-support-matrix)
[![Display](https://img.shields.io/badge/Display-90.00_Hz_NT36528-00C853)](#hardware-support-matrix)
[![Docker](https://img.shields.io/badge/Docker-overlay2_+_WireGuard-2496ED?logo=docker&logoColor=white)](#kernel-configuration--building)
[![License: GPL v2](https://img.shields.io/badge/License-GPL_v2-blue.svg)](LICENSE)

Complete community porting kit to run **native Debian 13 (Trixie) ARM64 on Mainline Linux 7.4** on the **Xiaomi Redmi 13C / Poco C65** (`gale` / `gust`, MediaTek MT6768 / Helio G85), turning a budget smartphone into a **90 Hz Wayland desk kiosk and 24/7 ARM64 Docker homelab node** with real battery and eMMC longevity protection.

> **Companion Dashboard:** Looking for the 90 Hz Home Assistant / Homelab touch UI running on this device? Check out **[`gale-desk-panel`](https://github.com/jowyiwnl/gale-desk-panel)**.

---

## Highlights

- **Mainline Linux 7.4 on MediaTek Helio G85 (`MT6768` / `MT6769Z`)** — no Android container, no Halium, no vendor 4.19 kernel.
- **90.00 Hz Hardware-Accelerated Wayland** — custom `panel-novatek-nt36528.c` MIPI-DSI DRM driver + SPI touchscreen (`novatek-nvt-ts-spi`) + **Panfrost** Mali-G52 GPU acceleration (`cage` + Chromium).
- **Full Docker & WireGuard Ready** — tested `.config` with `overlay2`, `nftables`, `vxlan`, `cgroups v2`, and native WireGuard (runs Portainer Agent, AdGuard Home, Uptime Kuma, Wyoming OpenWakeWord, RustFS S3, and Ollama ARM64 simultaneously on 8 GB RAM).
- **Real 24/7 Hardware Longevity** — SC89890H **Power-Path Battery Bypass** (holds battery at 50%–58% with 0 mA charge current while powered over USB so the cell never swells) + volatile RAM `journald`, 2 GB `zstd` `zram0`, `noatime,commit=60`, and `tmpfs` browser cache to protect the internal eMMC.
- **Bonus: Standalone Xiaomi `ir-spi` HTTP Hub (`redmi-9t-ir-hub/`)** — zero-dependency static ARM64 C daemon implementing the bit-exact 1.92 MHz SPI carrier modulator (`ioctl 0x40046911` on `/dev/lirc0`) reverse-engineered from `consumerir.bengal.so` (Philips RC-5, RCA, NEC, Samsung32, Sony SIRC-12).

---

## Hardware Support Matrix

| Subsystem | Status | Notes |
| :--- | :---: | :--- |
| **CPU (Octa-core Helio G85)** | Working | SMP, frequency scaling (`mtk-dvfsrc`) |
| **Display (720×1600 MIPI-DSI)** | Working | **90.00 Hz** via `panel-novatek-nt36528.c` + smooth sysfs backlight |
| **Touchscreen (Novatek NT36528 SPI)** | Working | Multi-touch via `novatek-nvt-ts-spi` |
| **GPU (Mali-G52 MC2)** | Working | **Panfrost** (Mesa OpenGL ES / Wayland) |
| **Internal Storage (256 GB eMMC)** | Working | Native rootfs directly on `userdata` partition |
| **USB Gadget / Power Delivery** | Working | USB networking + 24/7 USB power |
| **Battery & Charger (`SC89890H`)** | Working | Hardware **Power-Path Bypass** (`50%–58%`) via `gale-battery-guard.sh` |
| **Wi-Fi** | Working | Stable 24/7 LAN connectivity |
| **Docker (`overlay2`) & WireGuard** | Working | Full namespaces, `cgroups v2`, `nftables`, `vxlan`, Tailscale |
| **Cameras / Modem / Cellular** | Untested | Not needed for homelab / desk-panel use case |

---

## Repository Layout

```text
.
├── kernel/
│   ├── dts/
│   │   └── mt6768-xiaomi-gale.dts               # Device Tree for Redmi 13C / Poco C65 (gale/gust)
│   ├── panel/
│   │   └── panel-novatek-nt36528.c              # 90.00 Hz Novatek NT36528 MIPI-DSI DRM driver
│   ├── patches/
│   │   └── mt6768-gale-7.4-mainline.patch       # Patchset on top of mt6768-mainline/linux
│   └── defconfig-gale-7.4-docker-wireguard      # Tested Linux 7.4 .config (Docker + WireGuard)
├── scripts/
│   ├── gale-battery-guard.sh                    # SC89890H Power-Path Bypass daemon (50%–58%)
│   ├── gale-zram-setup.sh                       # 2 GB zstd zram0 swap setup
│   ├── 99-gale-emmc.conf                        # sysctl VM writeback tuning for eMMC longevity
│   └── 99-volatile-emmc.conf                    # journald RAM-only volatile logging
└── redmi-9t-ir-hub/
    └── ir_httpd.c                               # Static ARM64 C HTTP IR Blaster for Xiaomi ir-spi
```

---

## Kernel Configuration & Building

### 1. Clone base tree & apply patches
```bash
git clone https://github.com/mt6768-mainline/linux.git -b mt6768-mainline
cd linux

# Apply the gale patchset, DTS, panel driver, and defconfig
git apply /path/to/redmi-13c-mainline-linux/kernel/patches/mt6768-gale-7.4-mainline.patch
cp /path/to/redmi-13c-mainline-linux/kernel/dts/mt6768-xiaomi-gale.dts arch/arm64/boot/dts/mediatek/
cp /path/to/redmi-13c-mainline-linux/kernel/panel/panel-novatek-nt36528.c drivers/gpu/drm/panel/
cp /path/to/redmi-13c-mainline-linux/kernel/defconfig-gale-7.4-docker-wireguard .config
```

### 2. Cross-compile kernel, DTB, and modules
```bash
export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-gnu-

make olddefconfig
make -j$(nproc) Image.gz dtbs modules
make INSTALL_MOD_PATH=./out-modules modules_install
```

### 3. Important note for Debian 13 (Trixie) — `kmod 34` `-ZLIB`
Debian 13's `kmod` (`34.2`) is compiled without zlib decompression (`-ZLIB`). If your modules are built as `.ko.gz`, decompress them **before** running `depmod -a` on the device:
```bash
find ./out-modules/lib/modules -name '*.ko.gz' -exec gunzip {} +
```

### 4. Pack & flash `boot.img`
Concatenate `Image.gz` + `mt6768-xiaomi-gale.dtb` (or pass `--dtb` depending on your `boot.img` header version) with `mkbootimg` and flash via `fastboot` (or `mtkclient` with a signed DA for `gale`):
```bash
cat arch/arm64/boot/Image.gz arch/arm64/boot/dts/mediatek/mt6768-xiaomi-gale.dtb > Image.gz-dtb
# Pack with your device's boot header / cmdline / initramfs, then:
fastboot flash boot_a boot-gale-7.4.img
fastboot reboot
```

---

## 24/7 Longevity Setup (Battery + eMMC)

Running a smartphone plugged in 24/7 without precautions will swell the battery within months and wear out the eMMC with constant log writes. Install the included guards on your Debian rootfs:

```bash
# 1. Volatile RAM journald + VM writeback tuning
sudo cp scripts/99-volatile-emmc.conf /etc/systemd/journald.conf.d/
sudo cp scripts/99-gale-emmc.conf /etc/sysctl.d/
sudo sysctl --system && sudo systemctl restart systemd-journald

# 2. 2 GB zstd zram swap
sudo install -m 755 scripts/gale-zram-setup.sh /usr/local/sbin/
sudo /usr/local/sbin/gale-zram-setup.sh

# 3. SC89890H Power-Path Battery Bypass (holds 50%-58% on USB power)
sudo install -m 755 scripts/gale-battery-guard.sh /usr/local/sbin/
```

Also mount `/` with `noatime,commit=60` in `/etc/fstab` and put Chromium/kiosk caches on `tmpfs`.

---

## Bonus: Redmi 9T (`ir-spi`) Static C HTTP IR Hub

Many Qualcomm/Xiaomi phones (such as the Redmi 9T / `lemon`) expose `/dev/lirc0` backed by `ir-spi` rather than a standard pulse/space LIRC driver, returning `EINVAL` to normal LIRC tools.

`redmi-9t-ir-hub/ir_httpd.c` implements the exact 1.92 MHz SPI carrier bit-packing and `ioctl(fd, 0x40046911, &freq)` sequence used by Xiaomi's HAL, exposing a tiny HTTP API on port `8772` (restricted to RFC1918 private LANs and localhost):

```bash
aarch64-linux-gnu-gcc -O2 -static -Wall -o ir_httpd redmi-9t-ir-hub/ir_httpd.c
adb push ir_httpd /data/local/tmp/ir_httpd
adb shell su -c "chmod +x /data/local/tmp/ir_httpd && /data/local/tmp/ir_httpd &"
```

---

## Credits & Disclaimer

- Built on top of the incredible work of the **`mt6768-mainline`** and **postmarketOS** communities.
- Hardware-tested and brought up by [@jowyiwnl](https://github.com/jowyiwnl), co-developed with **Antigravity (Google DeepMind)** for kernel debugging, `ir-spi` reverse engineering, and documentation.
- Flashing custom kernels/bootloaders carries inherent risk — always back up your `boot`, `vbmeta`, `nvram`, and `nvdata` partitions before modifying your device.

## License

Kernel DTS, drivers, and patches are licensed under **GPL-2.0** (see [LICENSE](LICENSE)) to remain fully compatible with upstream Linux and postmarketOS.
