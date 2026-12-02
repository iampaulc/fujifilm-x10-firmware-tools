# Fujifilm X10 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm X10** (Unknown, Type 4) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)**
- **Firmware Tested**: `FPUPDATE.DAT` (v2.01, 25.89 MB)
- **SHA-256**: `bfa394d40b7e9cdda2fd78ac1e5ebe21dbe1e41dbb1d6cc615b88d6c10295897`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0xcc25c.bin` | `0xcc25c` | 32-bit | `0x5a4400` | `0x5e0db8` | 1 | `decompiled/stream_00_0xcc25c.c.gz` |
| `stream_01_0x1c025c.bin` | `0x1c025c` | 32-bit | `0xde0000` | `0xf04e58` | 1 | `decompiled/stream_01_0x1c025c.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FPUPDATE.DAT
node open-camera-firmware.mjs unpack FPUPDATE.DAT unpacked/
```
