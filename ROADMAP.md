# VortiLuma Roadmap

## v2.2.1 (Current — Intel RST/VMD Guard, LHM Memory Fix & Clean-Room Hardening)
- 100% clean-room C# native hardware engine with **1,287 factual USB devices** across **40 protocol families** (**45 SHA-256 verified `registry/` packs**) and **225 ARGB component geometries** (zero third-party copyrighted plugins)
- 4-Wave protocol & resilience hardening across USB cooling hubs, motherboards, GPUs, RAM SMBus, 26 USB peripheral families, `HID LampArray` dynamic batch sizing, `SystemPowerMonitor` monotonic sleep/resume, complete Blackout isolation, USB fan sensor-TTL `100 %` thermal fail-safe, and SHA-256/RDN-hardened PawnIO bootstrapper
- Full Windows + Linux fan & AIO cooling hub control (`LibreHardwareMonitorLib` + PawnIO, Linux `hwmon`, and `UsbFanHubBackend`) with per-tick memoization, directional hysteresis, PI anti-windup, Zero-RPM gate, RPM-true calibration, and fan health monitoring
- Native Motherboard & RAM SMBus RGB (PawnIO + `GuardedSmbus`) and multi-vendor NVIDIA NVAPI + AMD ADL (`atiadlxx.dll`) GPU I2C RGB (NVIDIA Blackwell + Sapphire/PowerColor/XFX)
- Zero-dependency Serial/USB-CDC (`SerialRgbBackend`), 10 LAN Smart-Light protocols + Auto-Discovery + DDP/sACN/Art-Net, loopback `OpenRgbSdkServer` v3, `ChromaRestSdkServer`, `MacroActionEngine` + CSRF-hardened `LocalActionWebhookServer`, `WirelessBatteryService`, WinUSB/Serial `DeviceLcdBackend` telemetry with 5-layer `FoxuMarsDisplay` coexistence protection, bilingual ES/EN UI + User Guides, Intel RST/VMD BSOD guard (`iaStorVD`/`iaStorAC`), LHM `ValuesTimeWindow = TimeSpan.Zero` fix, and **266/266** verified xUnit tests

## v2.3.0 (Planned)
- Temperature-difference curves (water-air delta for custom loops and AIOs)
- DXGI Desktop Duplication & PipeWire screen/audio capture for fullscreen HDR Ambilight & Linux live audio
- CLI headless daemon mode (`vortiluma-cli`) for server/headless rigs
- Expanded Linux `hidraw` & Wayland tray integration
