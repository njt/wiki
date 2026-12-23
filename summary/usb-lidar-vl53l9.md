---
url: https://github.com/RemiFM/USB-LiDAR-VL53L9
title: "USB-C LiDAR Node (VL53L9)"
author: RemiFM
date_fetched: 2026-12-24
date_published: 2026-11 (repo active through 2026-12)
topics:
  - developer-tools
  - software-engineering-craft
---

A validated, open-hardware USB-C device packaging ST's VL53L9CX direct time-of-flight LiDAR (54×42 zones, 5 cm–8.8 m, ~35 fps) with an LSM6DSV16BX 6-axis IMU behind an STM32C552 Cortex-M33. The board enumerates as a USB CDC serial device and streams compact CRC-32-framed binary packets (~520 kB/s over USB Full-Speed); depth is computed on the host from raw frames using ST's processing library, compiled to WebAssembly inside a TypeScript/Three.js web app that does live point cloud, depth map and IMU visualisation plus session recording/playback over Web Serial.

The repo is a full hardware+firmware+host stack: KiCad 10 PCB project with fabrication outputs, STM32 firmware (TinyUSB, ST drivers, a bit-banged-I2C fallback for the LiDAR bus, a two-tier TX queue with zero-copy ping-pong frame buffers), a Python stream checker, and the web app with the ST transform library built to WASM. MIT licensed except ST's SLA-licensed processing library. Built for mobile robotics, micro-UAVs and SLAM research; the 34×30 mm board fits standard drone frame stacks, and community builds have paired it with an iPhone/ARKit for live 3D scanning and validated it on an Arduino UNO Q.
