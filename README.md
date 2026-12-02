<p align="center">
  <img src="docs/images/hero-banner.png" alt="VortiLuma — 100% Standalone 2D Spatial RGB & Fan Curve Control Studio" width="100%">
</p>

# VortiLuma — Standalone 2D Spatial RGB & Fan Curve Control Studio

🌐 **Language:** **English** | [Español](README_ES.md)

[![Release](https://img.shields.io/github/v/release/oscarlosu-lab/VortiLuma?color=00F0FF&label=release)](https://github.com/oscarlosu-lab/VortiLuma/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/oscarlosu-lab/VortiLuma/total?color=A855F7)](https://github.com/oscarlosu-lab/VortiLuma/releases)
[![License: Non-Commercial](https://img.shields.io/badge/license-Non--Commercial-FFB820)](LICENSE)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4)](#download--install)
[![Linux](https://img.shields.io/badge/Linux-x64-FCC624)](#download--install)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4)](#key-features)
[![Devices](https://img.shields.io/badge/Catalog-269%2B%20Devices-3EE08F)](#verified-device-registry)
[![Tests](https://img.shields.io/badge/xUnit%20Tests-138%2F138%20PASS-22C55E)](#verification)
[![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/oscarlosu)

> **VortiLuma v2.0.0 Universal** is a clean-room, free for personal use, cross-platform (Windows & Linux) unified **2D Spatial RGB + Fan Curve Control Studio** built on **.NET 10** and **Avalonia UI 11**. It replaces separate RGB and fan utilities in a single standalone app with **zero third-party copyrighted plugin packs**, **zero unsigned custom kernel drivers**, **269+ built-in USB devices**, **SHA-256 verified fingerprint-driven registry sync**, **PawnIO SMBus RAM**, **NVAPI GPU I2C**, and **USB Cooling Hub PWM control**.

---

## Download & Install

1. Go to the **[Latest Release](https://github.com/oscarlosu-lab/VortiLuma/releases/latest)** and download **`VortiLuma-Setup-2.0.0-win-x64.exe`** (or **`VortiLuma-2.0.0-portable-win-x64.zip`**).
2. Verify integrity against **`SHA256SUMS.txt`** (optional, also enforced automatically by the built-in 1-click updater):
   ```powershell
   Get-FileHash .\VortiLuma-Setup-2.0.0-win-x64.exe -Algorithm SHA256
   ```
3. Run the installer — it sets up VortiLuma in `C:\Program Files\VortiLuma`, registers a zero-UAC autostart scheduled task, and guides you through installing the signed **PawnIO** driver (`namazso/PawnIO.Setup`) if needed for motherboard sensors and SMBus RAM RGB.

**Requirements:** Windows 10/11 x64 or Linux x64 (self-contained runtime bundled — no extra `.NET` install required).

---

## Why VortiLuma?

| | Separate RGB + Fan Apps | **VortiLuma v2.0.0** |
|---|---|---|
| Unified 2D RGB Canvas + Fan Curves | No | **Yes (60 FPS Avalonia Studio)** |
| Personal Use | Paid tiers / locked FX | **100% Free (Non-Commercial)** |
| USB Hub Fans + RGB on Same Handle | Often split or broken | **Yes (`UsbFanHubBackend` + `HidSharp`)** |
| Native RAM SMBus & GPU I2C | Varies | **Yes (Signed PawnIO + NVAPI + `GuardedSmbus`)** |
| Automatic BIOS Failsafe on Exit | Not always | **Yes (100% BIOS/Auto restore)** |
| Copyright-Clean Hardware Catalog | Proprietary bundles | **269+ Clean-Room Factual Entries + `registry/`** |
| Automated Verification | — | **138/138 xUnit Tests + SHA-256 Releases** |

---

## Key Features

- **2D Spatial Canvas & Pulse Identify**: place, rotate, scale, split ARGB headers into individual components, and locate physical hardware instantly with `Pulse ID` or `LED Chase` at 60 FPS.
- **Universal Clean-Room USB RGB + Cooling Hubs (`HidSharp 2.6.4`)**: native user-space drivers for **ASUS Aura USB** (config table auto-discovery), **MSI Mystic Light**, **Gigabyte RGB Fusion 2.0**, **ASRock Polychrome**, **Corsair Bragi / Commander CORE / CORE XT / DUO / iCUE LINK**, **Corsair Legacy / Commander PRO / Lighting Node**, **Lian Li Uni Hub**, **NZXT Hue 2 / Smart Device V2 / Kraken**, **Razer Chroma**, **Logitech HID++ 2.0**, **SteelSeries**, **HyperX**, **INSTANT**, and **Windows Dynamic Lighting (`HID LampArray`)**.
- **Native RAM SMBus & GPU I2C RGB**:
  - **RAM (`NativeRamRgbBackend`)**: signed **PawnIO** SMBus modules (`SmbusI801`, `SmbusIntelSkylakeIMC`, `SmbusPIIX4`, `SmbusNCT6793`) with `GuardedSmbus` (SPD EEPROM writes, DDR4 WP, and flash saves blocked) for **Corsair Vengeance Pro/SL/Dominator**, **ENE Aura (G.Skill/TeamGroup/XPG)**, **Kingston Fury**, **Crucial Ballistix**, and **Patriot Viper**.
  - **GPU (`NativeGpuRgbBackend`)**: official `nvapi64.dll` I2C with per-address circuit-breaker backoff for **ASUS, MSI, Gigabyte, EVGA, Zotac, PNY, Palit, and Gainward**.
- **Full Fan Control (Motherboard + GPU + USB Hubs)**: `LibreHardwareMonitorLib 0.9.6` (PawnIO, `IsMemoryEnabled = false`) on Windows + `hwmon` on Linux + **USB Cooling Hub bridge (`UsbFanHubBackend`)**, 7 curve types, FanControl config import, auto-calibration, `PANIC 100%`, and automatic BIOS/Auto failsafe on exit.
- **Free Pro Effects, Game State Integration & Room RGB**: **Screen Ambience**, **Audio FFT Visualizer & Bass Pulse**, CS2/Dota 2 Game State Integration (`127.0.0.1:9088`), custom JSON effects, **WLED**, **Govee LAN**, and **DDP / E1.31 sACN**.

---

## Verified Device Registry

- **`registry/` (`index.json` + `SHA256SUMS.txt` + `packs/*.json`)**: VortiLuma fingerprints connected USB Vendor IDs on startup and downloads only the matching SHA-256-verified JSON packs from `oscarlosu-lab/VortiLuma`, keeping an offline cache automatically.
- **Local User Overrides**: drop custom `.json` descriptors into `%AppData%\VortiLuma\devices\` to override or add any device immediately without waiting for an app release.
- **Request Support for New Hardware (1-Click)**: click **Export Hardware Fingerprint (JSON)** in the **Hardware** tab (privacy-safe: only VID:PID, HID usage pages, PCI IDs, and board/RAM models — zero serials or usernames) and open a [Hardware Fingerprint Issue](https://github.com/oscarlosu-lab/VortiLuma/issues/new?template=hardware-fingerprint.yml).

---

## Verification

- **138/138** automated xUnit tests passing (`dotnet test -c Release`).
- Release archives and every `registry/` pack are verified via **SHA-256** (`SHA256SUMS.txt`).
- Hardware safety policies documented in [SECURITY.md](SECURITY.md).

## Special Dedication

> Dedicated to my friend and brother **Blaserd**, who inspired the original idea that brought **VortiLuma** to life.

## License & Support

- Licensed under the **Non-Commercial Source-Available License with Mandatory Attribution** ([LICENSE](LICENSE)) — free for personal, educational, and non-commercial open-source use; commercial use is prohibited without written permission from **oscarlosu-lab**.
- Third-party attributions: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) · Roadmap: [ROADMAP.md](ROADMAP.md) · Changelog: [CHANGELOG.md](CHANGELOG.md).
- Support development on [Ko-fi](https://ko-fi.com/oscarlosu).
