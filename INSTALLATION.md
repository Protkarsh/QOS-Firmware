# QOS Firmware — Installation Guide

> **Target Printer:** Anycubic Kobra 2 Neo  
> **Target Motherboard:** TriGorilla 4.0.1  
> **Firmware Version:** `v1.0.0`  
> **Installation Method:** microSD Card (`firmware.bin`)

---

## ⚠️ Important Safety & Compatibility Notice

- **Only flash this firmware on an Anycubic Kobra 2 Neo equipped with a TriGorilla 4.0.1 motherboard.** Flashing incompatible firmware can prevent the printer from booting.
- Do **not** power off the printer or remove the microSD card while the firmware update is in progress.
- Keep a copy of your stock/original Anycubic firmware `.bin` file before updating so you can restore it if needed.

---

## 📋 Installation Requirements

- A working **Anycubic Kobra 2 Neo** (`TriGorilla 4.0.1`).
- A **microSD card** and a card reader connected to your computer.
- The official `firmware.bin` release file from [QOS-Firmware Releases](https://github.com/Protkarsh/QOS-Firmware/releases).

---

## 🪜 Step-by-Step Installation

### 1. Download the Firmware
1. Open the [Releases page](https://github.com/Protkarsh/QOS-Firmware/releases) for `QOS-Firmware`.
2. Locate **QOS Firmware v1.0.0** and download `firmware.bin`.
3. Verify the SHA-256 checksum of your downloaded file against the checksum published on the release page:
   - **macOS / Linux:**
     ```bash
     shasum -a 256 firmware.bin
     ```
   - **Windows (PowerShell):**
     ```powershell
     Get-FileHash firmware.bin -Algorithm SHA256
     ```

### 2. Prepare the microSD Card
1. Insert the microSD card into your computer.
2. Back up any G-code files or data you want to keep.
3. *(Requires verification on your specific unit)* Ensure the microSD card is clean and formatted in a bootloader-compatible filesystem (commonly **FAT32** with MBR partition scheme on STM32/TriGorilla boards; verify with your stock card if unsure).

### 3. Copy the BIN File
1. Copy `firmware.bin` to the **root directory** of the microSD card (not inside a subfolder).
2. *(Requires verification on your specific unit)* Confirm whether your bootloader expects the exact filename `firmware.bin` or a unique/renamed `.bin` filename.
3. Safely eject the microSD card from your computer.

### 4. Insert the microSD Card
1. Make sure the Anycubic Kobra 2 Neo is **powered off**.
2. Insert the prepared microSD card firmly into the printer's microSD card slot.

### 5. Start the Printer
1. Power on the printer using the main power switch.
2. The bootloader will check the microSD card for the firmware binary.

### 6. Wait for Installation
1. Wait patiently while the firmware flashes. The screen may remain blank or show a boot/progress indicator during flashing *(exact bootloader visual behaviour varies by board revision and requires verification)*.
2. Do **not** turn off the printer or remove the card during this step.

### 7. Restart the Printer
1. Once the QOS boot screen / main interface appears, power off the printer.
2. Remove the microSD card (and optionally delete or move `firmware.bin` off the card so it does not re-trigger on future boots).
3. Power the printer back on normally.

### 8. Verify Firmware Installation
1. On the printer display, navigate to **Menu → About** (or the system information screen).
2. Confirm that **QOS** is running and check the displayed firmware details.
3. Test basic navigation with the rotary encoder, verify temperature readings, and home the axes before starting a print.

---

## 🛡️ Recovery Precautions

- **Keep your stock firmware:** Store a known-working stock `.bin` file in a safe folder on your computer.
- **If the printer does not boot after flashing:**
  1. Power off the printer completely.
  2. Re-format a known-good microSD card, copy a verified `.bin` file (`firmware.bin` or stock firmware) to the root directory, and retry booting.
  3. See [TROUBLESHOOTING.md](./TROUBLESHOOTING.md) for additional recovery steps.
