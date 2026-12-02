# VortiLuma Roadmap

## v2.1.0 (Current — Clean-Room Universal Full Ecosystem)
- 100% clean-room C# native hardware engine with **1,277 factual USB devices** across **40 protocol families** (**45 SHA-256 verified `registry/` packs**) and **225 ARGB component geometries** (zero third-party copyrighted plugins)
- Full Windows + Linux fan & AIO cooling hub control (`LibreHardwareMonitorLib` + PawnIO, Linux `hwmon`, and `UsbFanHubBackend` for Corsair Bragi/Legacy/iCUE LINK, Lian Li Uni Hub/Galahad, NZXT Hue 2/Kraken, Thermaltake, Aqua Computer, Arctic 10-port, ASUS Ryujin, Gigabyte Waterforce) with per-tick memoization, directional hysteresis, PI anti-windup, and 2-tick stall-glitch debounce
- Native Motherboard & RAM SMBus RGB (PawnIO + `GuardedSmbus`) and multi-vendor NVIDIA NVAPI + AMD ADL (`atiadlxx.dll`) GPU I2C RGB (NVIDIA Blackwell + Sapphire/PowerColor/XFX)
- Zero-dependency Serial/USB-CDC (`SerialRgbBackend`), 10 LAN Smart-Light protocols + Auto-Discovery + DDP/sACN/Art-Net, loopback `OpenRgbSdkServer` v3, `ChromaRestSdkServer`, `MacroActionEngine` + CSRF-hardened `LocalActionWebhookServer`, `WirelessBatteryService`, WinUSB/Serial `DeviceLcdBackend` telemetry with 5-layer `FoxuMarsDisplay` coexistence protection, bilingual ES/EN UI + User Guides, and **192/192** verified xUnit tests

## v2.2.0 (Planned)
- DXGI Desktop Duplication & PipeWire screen/audio capture for fullscreen HDR Ambilight & Linux live audio
- CLI headless daemon mode (`vortiluma-cli`) for server/headless rigs
- Expanded Linux `hidraw` & Wayland tray integration
