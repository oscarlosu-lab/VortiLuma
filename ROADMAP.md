# VortiLuma Roadmap

## v2.0.0 (Current — Clean-Room Universal Native Suite)
- 100% clean-room C# native hardware engine with factual `devices/catalog.json` (zero third-party copyrighted plugins)
- Full Windows + Linux fan & thermal control (`LibreHardwareMonitorLib` + PawnIO, Linux `hwmon`, and `UsbFanHubBackend` for Corsair Commander CORE/XT/PRO, iCUE LINK, Lian Li Uni Hub, and NZXT)
- Native RAM SMBus RGB (PawnIO + `GuardedSmbus`) and multi-vendor NVAPI GPU I2C RGB with circuit-breaker backoff
- Windows Dynamic Lighting (`HID LampArray`), bilingual ES/EN UI, CS2/Dota 2 Game State Integration, and Inno Setup + portable ZIP packaging

## v2.1.0 (Planned)
- DXGI Desktop Duplication & PipeWire screen/audio capture for fullscreen HDR Ambilight & Linux live audio
- AMD ADLX GPU I2C lighting adapter
- CLI headless daemon mode (`vortiluma-cli`) for server/headless rigs
