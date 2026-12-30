# VortiLuma Roadmap

## v2.3.0 (Current — Universal Delta Curves, DXGI/PipeWire Capture, Headless CLI, 15 Languages & 1-Click Diagnostics)
- 100% clean-room C# native hardware engine with **1,287 factual USB devices** across **40 protocol families** (**45 SHA-256 verified `registry/` packs**) and **225 ARGB component geometries** (zero third-party copyrighted plugins)
- **8 fan curve types** including temperature-difference **`Delta`** curves (water-air delta with ambient fallback and 10 s lost-sensor fail-safe), `LibreHardwareMonitorLib` + PawnIO, Linux `hwmon`, and `UsbFanHubBackend`, plus 5 s post-resume power-spike filtering and `cpu:avg_clock` telemetry
- Hardware-accelerated **Windows DXGI Desktop Duplication** (HDR tone-mapping + automatic GDI fallback) and **Linux PipeWire / `grim`** screen & audio capture (`SchemaVersion 10`)
- Standalone headless CLI daemon **`VortiLuma.Cli` (`vortiluma-cli`)** with zero UI dependencies, graceful `SIGTERM`/`SIGINT` blackout + BIOS fan restore, `packaging/linux/vortiluma-cli.service`, deterministic `packaging/linux/99-vortiluma.rules`, and 1-click **Export udev Rules**
- **Zero-ghost-window tray startup** (`StartupWindowPolicy`) eliminating the floating minimized titlebar above the Windows taskbar, plus Wayland tray resilience
- **Global 15-language i18n** (incl. Arabic RTL + `EN ↔ System` quick toggle), **1-click Zero-Leak Diagnostics** (Markdown/JSON + GitHub Issue link), and **312/312** verified xUnit tests

## v2.4.0 (Planned)
- Community hardware fingerprint packs and expanded Linux `hidraw` / Wayland integration
- Optional remote CLI status & profile switching over authenticated loopback/local IPC
- Expanded per-device calibration presets and custom effect marketplace curation
