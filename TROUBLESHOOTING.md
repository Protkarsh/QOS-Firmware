# QOS Firmware — Troubleshooting Guide

This guide covers common issues when installing or using **QOS Firmware (`v1.0.0`)** on the **Anycubic Kobra 2 Neo** (`TriGorilla 4.0.1`).

---

## 1. Printer Does Not Flash From microSD Card

**Symptoms:** Printer boots directly into the previous firmware, or ignores `firmware.bin`.

**Checks:**
- Confirm `firmware.bin` is placed in the **root directory** of the microSD card, not inside a folder.
- Confirm the file is not corrupted by comparing its **SHA-256 checksum** with the value on the [Releases page](https://github.com/Protkarsh/QOS-Firmware/releases).
- *(Requires verification)* Try a smaller-capacity microSD card formatted as **FAT32** (MBR), and confirm whether your bootloader requires `firmware.bin` or a different filename.
- Ensure the card is fully seated in the microSD slot before powering on.

---

## 2. Screen Stays Blank After Power-On

**Checks:**
- Wait at least 30–60 seconds on the first boot after flashing in case the bootloader is still writing flash memory.
- If the screen remains blank:
  1. Power off the printer.
  2. Remove the microSD card and inspect it on a computer.
  3. Re-download `firmware.bin`, verify its SHA-256 checksum, and re-flash using a clean microSD card.
  4. If needed, restore your backed-up stock firmware `.bin` file.

---

## 3. 3D Print Preview Thumbnail Not Showing

**Symptoms:** The print preview viewport shows a wireframe fallback box (e.g., `NO 3D PREVIEW` or `UNSUPPORTED IMG`) instead of a 3D model thumbnail.

**Checks:**
- Ensure your slicer is configured to embed a **JPEG or PNG** thumbnail in the `.gcode` header.
- Very large or unsupported thumbnail formats will gracefully fall back to the wireframe box while printing continues normally.

---

## 4. Reporting an Issue

If you encounter a bug that is not listed here, please open an issue on [GitHub Issues](https://github.com/Protkarsh/QOS-Firmware/issues) with:
- Your printer model and motherboard revision (`Anycubic Kobra 2 Neo` / `TriGorilla 4.0.1`)
- QOS firmware version (`v1.0.0`)
- Exact steps to reproduce the issue
- Photos or short videos of the screen if applicable
