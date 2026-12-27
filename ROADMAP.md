# VortiLuma Roadmap

## v2.2.4 (Current — Win32 `READ_CONTROL` ACL Hardening Fix, PawnIO Win32 5 Diagnostics & Full Stability)
- 100% clean-room C# native hardware engine with **1,287 factual USB devices** across **40 protocol families** (**45 SHA-256 verified `registry/` packs**) and **225 ARGB component geometries** (zero third-party copyrighted plugins)
- 4-Wave protocol & resilience hardening across USB cooling hubs, motherboards, GPUs, RAM SMBus, 26 USB peripheral families (incl. strict Logitech HID++ 20B interface selection), `HID LampArray` dynamic batch sizing, `SystemPowerMonitor` (`KernelBase.dll` monotonic interrupt-time sleep/resume + display-off pause), off-UI hardware rescans, clean bounded LED blackout on shutdown/suspend, USB fan sensor-TTL `100 %` thermal fail-safe, and `PathTrustGuard` ACL/SHA-256 hardening (`--harden-install-dir` + 1-click Repair Permissions + pinned PawnIO SMBus module digests)
- Full Windows + Linux fan & AIO cooling hub control (`LibreHardwareMonitorLib` + PawnIO, Linux `hwmon`, and `UsbFanHubBackend`) with per-tick memoization, directional hysteresis, PI anti-windup, Zero-RPM gate, RPM-true calibration, fan health monitoring, per-node fault backoff, and session-only transient error silencing
- Native Motherboard & RAM SMBus RGB (PawnIO + `GuardedSmbus`) and multi-vendor NVIDIA NVAPI + AMD ADL (`atiadlxx.dll`) GPU I2C RGB (NVIDIA Blackwell + Sapphire/PowerColor/XFX)
- Zero-dependency Serial/USB-CDC (`SerialRgbBackend`), 10 LAN Smart-Light protocols + Auto-Discovery + DDP/sACN/Art-Net, loopback `OpenRgbSdkServer` v3, `ChromaRestSdkServer`, `MacroActionEngine` + CSRF-hardened `LocalActionWebhookServer`, live 3-band musical palette (`audio-multiband-zones`), out-of-process `ffmpeg` MP4/WebM canvas video (`video-canvas`), managed VRAM release on minimize/hide, disk-flushed `DebugLog`, Wireless Battery telemetry, WinUSB/Serial `DeviceLcdBackend` telemetry with OLED pixel-shift/dimmer protection and 5-layer `FoxuMarsDisplay` coexistence, bilingual ES/EN UI + User Guides, Intel RST/VMD BSOD guard (`iaStorVD`/`iaStorAC`), LHM `ValuesTimeWindow = TimeSpan.Zero` fix, and **294/294** verified xUnit tests

## v2.3.0 (Planned)
- Temperature-difference curves (water-air delta for custom loops and AIOs)
- DXGI Desktop Duplication & PipeWire screen/audio capture for fullscreen HDR Ambilight & Linux live audio
- CLI headless daemon mode (`vortiluma-cli`) for server/headless rigs
- Expanded Linux `hidraw` & Wayland tray integration
