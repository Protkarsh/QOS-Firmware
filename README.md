<div align="center">

![QOS Firmware Banner](assets/qos-banner.svg)

<br/>

<img src="assets/qos-logo.svg" alt="QOS Logo" width="88" height="88"/>

# QOS Firmware

**Better Control. Better Printing.**

[![Release](https://img.shields.io/badge/Release-v1.0.0-FACC15?style=for-the-badge&labelColor=09090B)](https://github.com/Protkarsh/QOS-Firmware/releases)
[![Printer](https://img.shields.io/badge/Printer-Anycubic%20Kobra%202%20Neo-FACC15?style=for-the-badge&labelColor=09090B)](#hardware-compatibility)
[![Board](https://img.shields.io/badge/Board-TriGorilla%204.0.1-FACC15?style=for-the-badge&labelColor=09090B)](#hardware-compatibility)
[![License](https://img.shields.io/badge/License-MIT-FACC15?style=for-the-badge&labelColor=09090B)](LICENSE)

*Official QOS firmware releases for Anycubic Kobra 2 Neo (TriGorilla 4.0.1), featuring easy downloads, installation guides, hardware compatibility, and firmware updates.*

</div>

---

## 📑 Table of Contents

- [About QOS](#about-qos)
- [Project Objectives](#project-objectives)
- [Confirmed Firmware Features](#confirmed-firmware-features)
- [Hardware Compatibility](#hardware-compatibility)
- [Firmware Specifications](#firmware-specifications)
- [Latest Release & Download](#latest-release--download)
- [Installation Guide](#installation-guide)
- [Firmware Verification](#firmware-verification)
- [Backup & Recovery Precautions](#backup--recovery-precautions)
- [Troubleshooting & FAQ](#troubleshooting--faq)
- [Changelog](#changelog)
- [Support & Bug Reporting](#support--bug-reporting)
- [License](#license)
- [Credits & Disclaimer](#credits--disclaimer)

---

## 🧠 About QOS

**QOS** is an independently developed 3D printer firmware built specifically for the **Anycubic Kobra 2 Neo** (**TriGorilla 4.0.1**). Designed around a high-contrast black-and-yellow `320×240` interface, QOS focuses on clear visual feedback, responsive rotary-encoder navigation, and practical print-management workflows.

### Project Objectives

- Deliver a clean, readable, and responsive on-screen control experience.
- Provide reliable microSD-based firmware updates with clear verification steps.
- Maintain transparent documentation for installation, troubleshooting, and recovery.

---

## ✨ Confirmed Firmware Features

| Category | Feature |
| :--- | :--- |
| **User Interface** | High-contrast black & yellow `320×240` TFT dashboard with rotary encoder navigation |
| **Print Preview** | Live 3D print preview dashboard with embedded JPEG/PNG thumbnail decoding and wireframe fallback |
| **Bed Leveling** | Smart Bed Mesh Manager with live 5×5 probing heatmap and calibration views |
| **Filament Workflows** | Guided multi-stage Filament Change, Load, Unload, Extrude, and Retract screens |
| **Print Controls** | Pre-print readiness checks, live temperature/fan/speed monitoring, Pause, and Stop controls |

> [!NOTE]
> Screenshots of the QOS interface can be placed in `assets/` and linked here once captured from your printer.

---

## 🔧 Hardware Compatibility

| Component | Supported Specification |
| :--- | :--- |
| **Printer Model** | Anycubic Kobra 2 Neo |
| **Motherboard** | TriGorilla 4.0.1 |
| **Display** | Stock `320×240` TFT + Rotary Encoder |
| **Update Media** | microSD Card |

> [!WARNING]
> Do **not** install this firmware on any printer other than the **Anycubic Kobra 2 Neo** with a **TriGorilla 4.0.1** motherboard.

---

## 📦 Firmware Specifications

| Property | Value |
| :--- | :--- |
| **Firmware Name** | QOS |
| **Version** | `v1.0.0` |
| **Format** | `.bin` (`firmware.bin`) |
| **File Size** | `428,600 bytes` (`419 KB`) |
| **Installation Method** | microSD Card |
| **License** | MIT License |

---

## 🚀 Latest Release & Download

<div align="center">

### **QOS Firmware v1.0.0**

[**⬇️ Download `firmware.bin` from GitHub Releases**](https://github.com/Protkarsh/QOS-Firmware/releases/tag/v1.0.0)

</div>

---

## 🛠️ Installation Guide

A complete, step-by-step guide is available in [documentation/INSTALLATION.md](documentation/INSTALLATION.md).

**Quick Summary:**
1. Download `firmware.bin` from the [v1.0.0 Release](https://github.com/Protkarsh/QOS-Firmware/releases/tag/v1.0.0).
2. Verify the SHA-256 checksum.
3. Copy `firmware.bin` to the **root directory** of a clean microSD card.
4. Power off the printer, insert the microSD card, and power the printer back on.
5. Wait for the update to complete, remove the microSD card, and restart the printer.

---

## 🔐 Firmware Verification

Always verify the integrity of `firmware.bin` before flashing:

```bash
# macOS / Linux
shasum -a 256 firmware.bin
```

```powershell
# Windows (PowerShell)
Get-FileHash firmware.bin -Algorithm SHA256
```

| File | Size | SHA-256 Checksum |
| :--- | :--- | :--- |
| `firmware.bin` | `428,600 bytes` | `1ebc17f542e9527321ac689223e1b50277a85a893c73291fe4d9be7c32db96ba` |

---

## 🛡️ Backup & Recovery Precautions

- Keep a backup of your stock Anycubic firmware `.bin` file before flashing.
- Never power off the printer or eject the microSD card while flashing is in progress.
- If the printer fails to boot, power off, re-prepare a known-good microSD card with a verified `.bin` file, and consult [documentation/TROUBLESHOOTING.md](documentation/TROUBLESHOOTING.md).

---

## ❓ Troubleshooting & FAQ

- **Troubleshooting Guide:** [documentation/TROUBLESHOOTING.md](documentation/TROUBLESHOOTING.md)
- **Frequently Asked Questions:** [documentation/FAQ.md](documentation/FAQ.md)

---

## 📜 Changelog

See [CHANGELOG.md](CHANGELOG.md) for full release history.

---

## 🐛 Support & Bug Reporting

Found an issue or have feedback? Open a ticket on [GitHub Issues](https://github.com/Protkarsh/QOS-Firmware/issues) with your printer details, firmware version (`v1.0.0`), and steps to reproduce.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Credits & Disclaimer

- **Author & Maintainer:** [Protkarsh](https://github.com/Protkarsh)
- **Disclaimer:** This firmware is provided *"as is"*, without warranty of any kind. You are responsible for verifying hardware compatibility and following safe flashing procedures.

<div align="center">

---

**QOS Firmware** • `v1.0.0` • [GitHub Repository](https://github.com/Protkarsh/QOS-Firmware)

</div>
