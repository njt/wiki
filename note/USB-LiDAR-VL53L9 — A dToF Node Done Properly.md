# USB-LiDAR-VL53L9 — A $50-Class Time-of-Flight Node Done Properly

An open-hardware USB-C stick that turns ST's VL53L9CX dToF LiDAR (54×42 zones) plus a 6-axis IMU into a plug-and-play serial device, with the whole stack — KiCad PCB, STM32 firmware, protocol, WASM-accelerated web viewer — in one repository. It matters less as a sensor than as a case study in disciplined embedded engineering: every failure mode (bus, calibration, USB back-pressure, disconnect) has an explicit designed answer, and the protocol is simple enough to drive from a serial terminal.

---

## Architecture

Three layers, deliberately thin:

- **Firmware** (`firmware/app/`, ~1,600 lines of C): `app.c` is a bare-metal super-loop — no RTOS — that services TinyUSB, drains a command byte queue, polls the IMU at 1 kHz, and runs `lidar_task()`. LiDAR state is a four-state machine (`LIDAR_STATE_OFF/READY/STREAMING/ERROR` in `protocol.h`); heavy operations like re-init are deferred from the USB command handler to the main loop via a one-deep request latch (`lidar_req`), so slow sensor work never blocks the CDC stack.
- **Transport** (`proto_tx.c`): a two-tier transmit path. Small packets (IMU, status, log) queue into a 4 KB byte-ring of `[type][len][t_us][payload]` records; large packets (the 14,842-byte raw LiDAR frames, 2,332-byte calibration blob) go through a two-slot zero-copy queue holding *pointers* into the ping-pong frame buffers. `proto_tx_pump()` walks a four-segment view of the current packet (header, body A, body B, CRC), writing only what `tud_cdc_write_available()` accepts and computing the CRC-32 incrementally as it streams.
- **Host** (`application/src/`): `main.ts` is explicitly wiring-only — a Web Serial transport feeds a packet parser, packets fan out to IMU stats/orientation/plots and a WASM LiDAR processor, and a Recorder captures raw bytes so sessions replay offline. `processing/lidar.ts` wraps ST's transform library compiled to WebAssembly (`wasm/l9_bridge.c`), holding pre-allocated WASM heap pointers for raw frame, calibration, xyzc, status and reflectance buffers.

`firmware/app/protocol.h` is the contract: a 20-byte little-endian header (sync 0xA5 0x5A, type, version, global sequence, µs timestamp, length), payload, zlib CRC-32 — mirrored by `application/src/protocol/binary.ts`. Host→device control is single ASCII characters (`L`/`l`, `I`/`i`, `C`, `V`, `R`), so the board is scriptable from `screen`.

## Key techniques

- **Back-pressure instead of dropping.** `lidar_task()` checks `proto_tx_in_use(buf)` before reading the sensor: if USB is still draining the previous frame, the frame is *left in the sensor* and polled again 500 µs later. Frames are dropped only if the two-slot queue is full — and that counter (`lidar_dropped`) is itself reported in the 1 Hz status packet. Most hobby streaming code just drops.
- **Bus bring-up with a ladder of fallbacks** (`lidar_bus.c`): detect the sensor over *bit-banged I2C* (cycle-timed via DWT->CYCCNT, direct BSRR register writes, `soft_i2c.c`), then attempt I3C: legacy I2C on a mixed bus → ENTDAA at 1 MHz verifying exactly one target answers → SDR reads verified 8 times at the dynamic address. Any failure falls back to soft I2C with a power-cycle (`lidar_bus_fallback()`), because a target holding an I3C dynamic address cannot be reused as I2C.
- **Measured folklore encoded as code.** The first register read after reset NACKs unless an address-only probe transaction comes first — the comment records 5/5 failures without it, 5/5 with. Streaming switches the I3C bus 1 MHz→12 MHz; a frame-ready timeout is distinguished from USB back-pressure (the trigger timestamp is refreshed so the 2 s watchdog doesn't fire while waiting for USB).
- **Self-describing protocol.** `PKT_INFO` is a `key=value` text blob (firmware, IMU WHO_AM_I, bus mode and speed, last error with a source string), the sequence number doubles as a loss detector (gap = lost packet), and a 36-byte status packet publishes dropped/error counters every second. The Python tool `stream_check.py` validates rates and CRC without any host library.
- **Bit-identical processing in the browser.** Depth is computed *on the host* from raw sensor frames using the sensor's own factory calibration fetched over the wire (`PKT_LIDAR_CALIB`), keeping the MCU cost near zero and the firmware free of ST's SLA-licensed transform code — the library lives in the WASM build instead, and the web app even requests calibration automatically once per second if frames arrive before it.

## Design decisions

- **USB Full-Speed was enough.** At 54×42 with binning 2, ~35 fps is ~520 kB/s — comfortably inside Full-Speed, so no High-Speed PHY, simpler clocking, and a cheap MCU (STM32C552, Cortex-M33 at 144 MHz). The trade is spatial resolution, which the 8.8 m/55°×42° range profile arguably compensates for.
- **No RTOS, no DMA fireworks.** The single-loop design with a cooperative `app_background()` re-entrancy guard (`static bool busy`) trades latency determinism for total simplicity; the IMU at 120 Hz is still just polled, not interrupt-driven.
- **Raw frames over the wire, not depth.** Shipping ST's raw frame format keeps the firmware sensor-version-locked only at one library seam and lets the host pick filtering (temporal smoothing, mirrors, board-frame mounting) — but it means a client must implement ~15 KB of ST processing to get anything, hence the WASM bridge.
- **Honest status reporting.** `tx_dropped`, `lidar_dropped`, `lidar_errors` and `last_error` with a function-name string are all first-class protocol fields. The LED even encodes state (1 Hz heartbeat, 4 Hz streaming, 10 Hz error).

## Comparison notes

- Like [[Tesla V2L Discharger]] it is a single-author open-hardware device with a firmware/protocol/host stack in one repo, but this one is far more defensive: where the V2L project exposes a one-way feature, this negotiates a bidirectional protocol with CRC, sequence numbers and back-pressure.
- Compared to [[Giving Your Agent Eyes with Game Boy Hacking]] and [[TableTop Beamer]], which bolt sensing onto existing devices, this is the full-stack version — schematic to gerbers to browser visualiser — and the engineering maturity of `proto_tx.c` and `lidar_bus.c` reads like production firmware, not a demo.
- It is also a good companion to [[Mistakes Claude Makes with Hardware in the Loop]]: the measured, commented hardware quirks (the address-probe-before-read rule, the MCO2 drive-strength fix) are exactly the kind of hard-won physical-world knowledge that agents do not guess, and that this README-level documentation of makes the repo unusually reproducible.

---
*Sources: [[raw/usb-lidar-vl53l9]], [[summary/usb-lidar-vl53l9]]*
*Last updated: 2026-12-24*

#tool #project #hardware #embedded #lidar
