# Third-Party Notices & Interoperability

VortiLuma uses strictly clean-room user-space protocols and signed/standard system interfaces rather than shipping custom unsigned kernel drivers or third-party proprietary plugin packs. Below are the licenses and attributions for third-party components and interoperability layers used by VortiLuma:

## 1. NuGet & Managed Libraries
- **Avalonia UI** (`Avalonia`, `Avalonia.Desktop`, `Avalonia.Themes.Fluent`, `Avalonia.Fonts.Inter`, `Avalonia.Controls.ColorPicker`)
  - License: MIT License
  - Website: https://avaloniaui.net
- **CommunityToolkit.Mvvm**
  - License: MIT License
  - Website: https://github.com/CommunityToolkit/dotnet
- **LibreHardwareMonitorLib** (`0.9.6`)
  - License: Mozilla Public License 2.0 (MPL-2.0)
  - Website: https://github.com/LibreHardwareMonitor/LibreHardwareMonitor
- **HidSharp** (`2.6.4`)
  - License: Apache-2.0
  - Website: https://www.zer7.com/software/hidsharp
- **NAudio.Wasapi** (`3.3.0`)
  - License: MIT License
  - Website: https://github.com/naudio/NAudio

## 2. System & Protocol Interoperability
- **PawnIO & PawnIO.Modules (Signed External Ring-0 Driver for Windows)**
  - `LibreHardwareMonitorLib` and `PawnIoSmbusTransport` rely on the signed PawnIO driver and signed SMBus modules (`SmbusI801.bin`, `SmbusIntelSkylakeIMC.bin`, `SmbusPIIX4.bin`, `SmbusNCT6793.bin`) from `namazso/PawnIO.Setup` (https://pawnio.eu).
  - Bundled module release: **PawnIO.Modules v0.2.12** (2026-11-17) — exact source tag: https://github.com/namazso/PawnIO.Modules/releases/tag/0.2.12 (LGPL-2.1 / GPL-2.0).
  - Security & Anti-Cheat Note: Compatible with Windows HVCI (Memory Integrity) and UEFI Secure Boot; some third-party kernel anti-cheats (e.g., FACEIT / Vanguard) may restrict or flag ring-0 I/O drivers depending on system policy.
- **NVIDIA NVAPI (`nvapi64.dll` I2C Interface)**
  - Official user-mode NVIDIA display driver library loaded dynamically on Windows for native GPU I2C RGB control across board partners.
- **Linux `hwmon` Sysfs Interface (`/sys/class/hwmon`)**
  - Native Linux kernel sysfs thermal and PWM interface (no external driver required).
- **HID LampArray (USB HID Usage Page `0x59`)**
  - Standard USB-IF / Microsoft Windows Dynamic Lighting HID specification.
- **WLED, Govee LAN, DDP & ANSI E1.31 sACN**
  - Standard open UDP room/matrix lighting protocols.
