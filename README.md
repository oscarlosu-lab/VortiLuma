<p align="center">
  <img src="docs/images/hero-banner.png" alt="VortiLuma — 100% Standalone 2D Spatial RGB & Fan Curve Control Studio" width="100%">
</p>

# VortiLuma — Standalone 2D Spatial RGB & Fan Curve Control Studio

🌐 **Language:** **English** | [Español](README_ES.md) · 📖 **[User Guide (EN)](docs/USER_GUIDE_EN.md)** | **[Manual de Uso (ES)](docs/USER_GUIDE_ES.md)**

[![Release](https://img.shields.io/github/v/release/oscarlosu-lab/VortiLuma?color=00F0FF&label=release)](https://github.com/oscarlosu-lab/VortiLuma/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/oscarlosu-lab/VortiLuma/total?style=flat-square&logo=github&color=A855F7&label=Downloads)](https://github.com/oscarlosu-lab/VortiLuma/releases)
[![License: Non-Commercial](https://img.shields.io/badge/license-Non--Commercial-FFB820)](LICENSE)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4)](#download--install)
[![Linux](https://img.shields.io/badge/Linux-x64-FCC624)](#download--install)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4)](#key-features)
[![Devices](https://img.shields.io/badge/Catalog-1287%20Devices-3EE08F)](#verified-device-registry)
[![Tests](https://img.shields.io/badge/xUnit%20Tests-312%2F312%20PASS-22C55E)](#verification)
[![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/oscarlosu)

> **VortiLuma v2.3.0 Universal** is a clean-room, free for personal use, cross-platform (Windows & Linux) unified **2D Spatial RGB + Fan Curve Control Studio** built on **.NET 10** and **Avalonia UI 11**. It replaces separate RGB and fan utilities in a single standalone app with **zero third-party copyrighted plugin packs**, **zero unsigned custom kernel drivers**, **1,287 built-in USB devices across 40 protocol families**, **45 SHA-256 verified `registry/` packs**, **225 ARGB component geometries**, **DXGI HDR & PipeWire capture**, **headless `vortiluma-cli` daemon + Linux `udev` rules**, **15 languages (incl. Arabic RTL)**, **1-click Zero-Leak Diagnostics**, **Serial/CDC + 10 LAN Smart-Light protocols + Art-Net + Auto-Discovery**, **OpenRGB v3 & Razer Chroma REST SDK servers**, **PawnIO SMBus Motherboard & RAM**, **NVIDIA NVAPI (incl. Blackwell) + AMD ADL GPU I2C**, **WinUSB/Serial LCD telemetry with OLED protection**, **MP4/WebM Video Canvas & Multiband Audio**, **Wireless Battery telemetry**, and **USB Cooling Hub PWM control**.

---

## Screenshots

| Studio Dashboard | 2D Spatial RGB Canvas |
|---|---|
| ![Dashboard](docs/images/screenshot-dashboard.png) | ![RGB Canvas](docs/images/screenshot-canvas.png) |

| Fan Curve Studio | Devices, Drivers & Registry |
|---|---|
| ![Fan Control](docs/images/screenshot-fans.png) | ![Hardware](docs/images/screenshot-hardware.png) |

---

## Download & Install

1. Go to the **[Latest Release](https://github.com/oscarlosu-lab/VortiLuma/releases/latest)** and download **`VortiLuma-Setup-2.3.0-win-x64.exe`** (or **`VortiLuma-2.3.0-portable-win-x64.zip`**).
2. Verify integrity against **`SHA256SUMS.txt`** (also enforced automatically by the built-in 1-click updater):
   ```powershell
   Get-FileHash .\VortiLuma-Setup-2.3.0-win-x64.exe -Algorithm SHA256
   ```
3. Run the installer — it sets up VortiLuma in `C:\Program Files\VortiLuma`, registers a zero-UAC autostart scheduled task, and guides you through installing the signed **PawnIO** driver (`namazso/PawnIO.Setup`) if needed for motherboard sensors and SMBus RAM/Motherboard RGB.

**Requirements:** Windows 10/11 x64 or Linux x64 (self-contained runtime bundled — no extra `.NET` install required). For full walkthroughs see the **[User Guide (EN)](docs/USER_GUIDE_EN.md)** or **[Manual de Uso (ES)](docs/USER_GUIDE_ES.md)**.

---

## Why VortiLuma?

| | Separate RGB + Fan Apps | **VortiLuma v2.3.0** |
|---|---|---|
| Unified 2D RGB Canvas + Fan Curves | No | **Yes (60 FPS Avalonia Studio + 225 Component Geometries)** |
| Personal Use | Paid tiers / locked FX | **100% Free (Non-Commercial)** |
| USB Hub Fans + RGB on Same Handle | Often split or broken | **Yes (`UsbFanHubBackend` + `HidSharp` + AIO Hubs)** |
| Native RAM/MB SMBus & GPU I2C | Varies | **Yes (Signed PawnIO + NVIDIA NVAPI Blackwell + AMD ADL I2C)** |
| LAN, Serial/CDC, & Game SDK Servers | Limited | **Yes (10 LAN + Art-Net/DDP/sACN + OpenRGB v3/Chroma/Webhook)** |
| Copyright-Clean Hardware Catalog | Proprietary bundles | **1,287 Clean-Room Factual Entries (40 Families / 45 `registry/` Packs)** |
| Automated Verification | — | **312/312 xUnit Tests + SHA-256 Releases** |

---

## Key Features

- **2D Spatial Canvas & Pulse Identify**: place, rotate, scale, split ARGB headers into individual components using **225 exact 2D LED geometries**, and locate physical hardware instantly with `Pulse ID` or `LED Chase` at 60 FPS.
- **Universal Clean-Room USB RGB + Cooling Hubs (`HidSharp 2.6.4`)**: native user-space drivers for **ASUS Aura USB**, **MSI Mystic Light**, **Gigabyte RGB Fusion 2.0**, **ASRock Polychrome**, **Corsair Bragi / Commander CORE / CORE XT / DUO / iCUE LINK**, **Corsair Legacy / Commander PRO / Lighting Node**, **Lian Li Uni Hub / Galahad II**, **NZXT Hue 2 / Smart Device V2 / Kraken**, **Razer Chroma**, **Logitech HID++ 2.0**, **SteelSeries**, **HyperX**, **Wooting**, **QMK Raw HID**, **Roccat**, **Cooler Master**, **Thermaltake**, **Aqua Computer**, **Nollie**, **Elgato Stream Deck** (BMP key tiles), and **Windows Dynamic Lighting (`HID LampArray 0x59`)**.
- **Native Motherboard, RAM SMBus & GPU I2C RGB**:
  - **RAM & Motherboard (`NativeRamRgbBackend` & `NativeMotherboardSmbusBackend`)**: signed **PawnIO** SMBus modules with `GuardedSmbus` (blocking SPD EEPROM, DDR4 WP, and flash saves; ASUS SubVendor + read-only presence guard) for **Corsair Vengeance Pro/SL/Dominator/Titanium (35-byte chunked)**, **ENE Aura (G.Skill/TeamGroup/XPG)**, **Kingston Fury**, **Crucial Ballistix**, **Patriot Viper**, and ASUS SMBus motherboards.
  - **GPU (`NativeGpuRgbBackend`)**: NVIDIA `nvapi64.dll` I2C (incl. Blackwell `0x2B00..0x2FFF`) + AMD `atiadlxx.dll` ADL I2C (`AmdAdlI2cTransport` with ref-counted context & circuit-breaker backoff) across **ASUS, MSI, Gigabyte, EVGA, Zotac, PNY, Palit, Gainward, Colorful, ASRock, Lenovo, Sapphire, PowerColor, and XFX**.
- **Hardened Fan Curve Studio**: `LibreHardwareMonitorLib 0.9.6` (PawnIO, `IsMemoryEnabled = false`) on Windows + `hwmon` on Linux + **USB Cooling Hub bridge (`UsbFanHubBackend`)**, 8 curve types (including **`Delta`** water-air temperature-difference curves), per-tick curve memoization, directional asymmetric hysteresis, `AutoTarget` PI anti-windup, 2-tick stall-glitch debounce, post-resume power-spike filtering, FanControl import, `PANIC 100%`, and automatic BIOS/Auto failsafe on exit.
- **Pro Effects, Capture, Headless CLI, 15 Languages & Diagnostics**: **Windows DXGI Desktop Duplication (HDR)** & **Linux PipeWire / `grim`** capture, **Audio FFT & Bass Pulse**, **Keystroke Ripple** (privacy-safe), **Neon Shift**, **Side to Side**, **`vortiluma-cli` headless daemon** + Linux `99-vortiluma.rules` / `systemd`, **15 languages** (incl. Arabic RTL + `EN ↔ System` toggle), **1-click Zero-Leak Diagnostics**, CS2/Dota 2 GSI (`127.0.0.1:9088`), **OpenRGB SDK v3 (`:6742`)**, **Razer Chroma REST SDK (`:54235`)**, **Local Action Webhook (`:9089`, CSRF & token hardened)**, **Wireless Battery telemetry**, **WinUSB/Serial LCD telemetry** (with 5-layer `FoxuMarsDisplay` coexistence), **Serial/CDC**, **10 LAN Smart-Light protocols + Auto-Discovery**, and **WLED / DDP / E1.31 sACN / Art-Net 4**.

---

## Verified Device Registry

- **`registry/` (`index.json` + `SHA256SUMS.txt` + `45 packs/*.json`)**: VortiLuma fingerprints connected USB Vendor IDs on startup and downloads only the matching SHA-256-verified JSON packs from `oscarlosu-lab/VortiLuma`, keeping an offline cache automatically.
- **Local User Overrides**: drop custom `.json` descriptors into `%AppData%\VortiLuma\devices\` to override or add any device immediately without waiting for an app release.
- **Request Support for New Hardware (1-Click)**: click **Export Hardware Fingerprint (JSON)** in **Devices & Drivers** (privacy-safe: only VID:PID, HID usage pages, PCI IDs, and board/RAM models — zero serials or usernames) and open a [Hardware Fingerprint Issue](https://github.com/oscarlosu-lab/VortiLuma/issues/new?template=hardware-fingerprint.yml).

---

## Verification

- **312/312** automated xUnit tests passing (`dotnet test -c Release`).
- Release archives and every `registry/` pack are verified via **SHA-256** (`SHA256SUMS.txt`).
- Hardware safety policies documented in [SECURITY.md](SECURITY.md).

## 🙏 Credits

- **[FanControl](https://github.com/Rem0o/FanControl.Releases)** (`Rem0o`) — concept inspiration for temperature-difference (`Delta`) fan curves and FanControl curve import compatibility.
- **[OpenRGB](https://gitlab.com/CalcProgrammer1/OpenRGB)** — Linux `udev` `hidraw`/`uaccess` rule format conventions and open hardware documentation.
- **[PawnIO](https://github.com/namazso/PawnIO.Setup)** (`namazso`) — official signed Ring-0 driver and SMBus modules (`PawnIO.Modules`).
- **[LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor)** and **[HidSharp](https://www.zer7.com/software/hidsharp)** — cross-platform telemetry and HID transport foundations.

## Special Dedication

> Dedicated to my friend and brother **Blaserd**, who inspired the original idea that brought **VortiLuma** to life.

## License & Support

- Licensed under the **Non-Commercial Source-Available License with Mandatory Attribution** ([LICENSE](LICENSE)) — free for personal, educational, and non-commercial open-source use; commercial use is prohibited without written permission from **oscarlosu-lab**.
- Third-party attributions: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) · Roadmap: [ROADMAP.md](ROADMAP.md) · Changelog: [CHANGELOG.md](CHANGELOG.md).
- Support development on [Ko-fi](https://ko-fi.com/oscarlosu).
