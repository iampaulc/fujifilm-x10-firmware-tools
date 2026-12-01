# fujifilm-x10-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X10** (`FPUPDATE.DAT`, v2.01).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X10** |
| **Processor** | Unknown |
| **Firmware File** | `FPUPDATE.DAT` (v2.01, 25.89 MB) |
| **Container Type** | Type 4 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `bfa394d40b7e9cdda2fd78ac1e5ebe21dbe1e41dbb1d6cc615b88d6c10295897` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0xcc25c.bin` | `0xcc25c` | 32-bit | `0x5a4400` | `0x5e0db8` | 1 | `decompiled/stream_00_0xcc25c.c.gz` |
| `stream_01_0x1c025c.bin` | `0x1c025c` | 32-bit | `0xde0000` | `0xf04e58` | 1 | `decompiled/stream_01_0x1c025c.c.gz` |

## Usage

Inspect or unpack your own official `FPUPDATE.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FPUPDATE.DAT
node open-camera-firmware.mjs unpack FPUPDATE.DAT unpacked/
```
