# Changelog

All notable changes to **VortiLuma** are documented in this file.

## [2.3.0] - 2026-12-28
### Added
- **Temperature-Difference (`Delta`) Fan Curve (`FanCurveType.Delta`, 8th curve type)**: Differential primary-minus-reference curve with configurable ambient fallback (`25 °C`), 10 s lost-sensor fail-safe, interactive `0..40°Δ` curve editor, and live delta readout.
- **Hardware-Accelerated Capture (`WindowsDxgiScreenSource`, `PipeWireCaptureSources`, `CaptureSourceFactory`)**: Windows DXGI Desktop Duplication (`IDXGIOutput5::DuplicateOutput1` / `IDXGIOutput1::DuplicateOutput`) with HDR (`R16G16B16A16_Float` / `R10G10B10A2_UNorm`) tone-mapping, 3 s retry cooldown, and automatic GDI fallback; Linux PipeWire audio (`pw-record`) + Wayland `grim` screen capture; Advanced capture mode selectors in Settings (`SchemaVersion 9 → 10`).
- **Headless CLI Daemon (`VortiLuma.Cli` / `vortiluma-cli`)**: Zero-UI-dependency CLI (`--profile`, `--config`, `--live`, `--monitor-only` safe default, `--once`, `--list-devices`, `--diagnose`, `--diagnose-json`, `--export-udev`, `--version`, `--help`) with graceful `SIGTERM`/`SIGINT` blackout + BIOS fan restore, plus documented `packaging/linux/vortiluma-cli.service`.
- **Linux `hidraw` / `udev` Automation (`LinuxUdevRuleGenerator`)**: Deterministic `packaging/linux/99-vortiluma.rules` generated from `HardwareCatalog` (strictly excluding `ProtectedDevices` and `NeverTouch`), Linux `hidraw` readiness check in `SetupHealthService`, and 1-click **Export udev Rules** action in **Devices & Drivers**.
- **1-Click Zero-Leak Diagnostics (`DiagnosticReportService`)**: Read-only Markdown/JSON diagnostic generator masking serials and omitting paths, usernames, private IPs, and tokens, with clipboard copy and pre-filled GitHub Issue link in **Devices & Drivers** and **Settings**.
- **Global 15-Language i18n (`UiStrings`, `Localization/Locales/*.json`)**: Embedded dictionaries for `en`, `es`, `zh-CN`, `ja`, `ko`, `de`, `fr`, `pt`, `hi`, `ar` (full RTL `FlowDirection`), `ru`, `it`, `id`, `tr`, `pl` with system auto-detection and an always-visible `EN ↔ System` quick toggle button.
- **Average CPU Clock Telemetry (`LibreHardwareMonitorBackend`, `FanControlEngine`)**: Added `cpu:avg_clock` average clock telemetry sensor.
### Fixed
- **Post-Resume Outlier Filter (`LibreHardwareMonitorBackend`)**: Added a 5 s post-resume power wake-spike filter rejecting single-tick `>= 450 W` transients without clamping real sustained loads, using atomic tick reads (`Volatile.Read`/`Write`).
- **Zero-Ghost-Window Tray Startup (`StartupWindowPolicy`, `App`, `MainWindow`)**: Lazy `MainWindow` creation on `--minimized` with `ShutdownMode.OnExplicitShutdown` eliminating the Win32 `160×28` floating minimized titlebar above the taskbar, `Hide()` before `ShowInTaskbar = false` on tray minimize, and Linux trayless/Wayland fallback (`IsLinuxTrayLikelyAvailable` + `CanMinimizeToTrayOnClose`) so the app stays reachable in the taskbar when no tray host is present (**312/312** verified xUnit tests).
### Credits
- **FanControl (`Rem0o`)**: concept inspiration for `Delta` temperature-difference fan curves.
- **OpenRGB**: Linux `udev` `hidraw`/`uaccess` rule format conventions.

## [2.2.4] - 2026-12-27
### Fixed
- **Win32 `SetSecurityInfo` `READ_CONTROL` ACL Hardening (`PathTrustGuard`)**: Added `READ_CONTROL (0x00020000)` and `FILE_READ_ATTRIBUTES (0x00000080)` to handle creation in `ApplySecurityOnVerifiedHandle` (required by Windows when computing `PROTECTED_DACL` / `UNPROTECTED_DACL` inheritance), enabled `SeBackupPrivilege` alongside `SeTakeOwnershipPrivilege`/`SeRestorePrivilege`, and extracted `ApplyHardenedDaclTree` + `TryReadWindowsAces` without relaxing any ACL or ownership validation rules. Added a real Windows integration test clearing explicit non-admin `Modify` ACEs on both the root and inheritance-protected children.
- **PawnIO Non-Elevated Diagnostics (`PawnIoSmbusTransport`)**: Captured the Win32 error code when opening `\Device\PawnIO` so `Win32 5` reports `PawnIO access denied (requires Administrator privileges): no SMBus (Win32 5)` instead of `driver not present`.
- **Installer Hardening Diagnostics (`Program`)**: Wrote the exact failure reason to `stderr` when `--harden-install-dir` returns exit code `1`.
- **CI Stability (`Wave1HubProtocolContractTests`)**: Replaced `Task.Run(...).Wait(2s)` with a dedicated background `Thread` + `ManualResetEventSlim` (`5s` timeout) to avoid ThreadPool starvation false negatives on 2-core Windows CI runners (**294/294** verified xUnit tests).

## [2.2.3] - 2026-12-27
### Security
- **Strict Install-Directory ACL Hardening (`PathTrustGuard`, `Program`, `VortiLuma.iss`, `SetupHealthService`, `HardwareView`)**:
  - Kept all `PathTrustGuard` ACL and ownership validation rules intact with zero user-SID exceptions.
  - Added `--harden-install-dir` executed in Inno Setup `ssPostInstall` (before `--register-tasks` and `--install-pawnio`), guarded by `CanAttemptInstallHardening` (Windows, elevated, under `Program Files`, non-reparse root, and `VortiLuma.exe` marker check).
  - Hardened handle verification with `GetFinalPathNameByHandleW` (`MatchesExpectedFinalPath`) against intermediate junction swaps, two-phase `SeTakeOwnershipPrivilege`/`SeRestorePrivilege` reclaim on `ERROR_ACCESS_DENIED`, explicit fail-closed reporting when skipping reparse points or multi-hardlink files, protected DACL reset to `SYSTEM` / `Administrators` Full Control and `Users` / `All Application Packages` Read & Execute, and re-verification via `IsTrustedAdminOnlyPath`.
  - Surfaced unsafe install-folder ACLs in **Devices & Drivers** with a 1-click **Repair Permissions** button when running elevated under `Program Files`.
- **Pinned Official PawnIO SMBus Module Hashes (`PawnIoSmbusTransport`)**: Added `IsTrustedShippedModuleHash` pinning exact SHA-256 digests (`FixedTimeEquals`) for `SmbusI801.bin`, `SmbusIntelSkylakeIMC.bin`, `SmbusPIIX4.bin`, and `SmbusNCT6793.bin` alongside existing reparse, hardlink, size, and ACL checks.
### Fixed
- **False Resume Loop Eliminated (`SystemPowerMonitor`)**: Moved `QueryInterruptTime` and `QueryUnbiasedInterruptTime` P/Invokes from `kernel32.dll` to `KernelBase.dll`, corrected `QueryInterruptTime` return signature to `void`, and added `IsInterruptTimeAvailable`.
- **Off-UI Hardware Rescan (`MainViewModel`)**: Moved backend connection calls off the UI thread inside `Task.Run` in `RescanNativeHardwareAsync`, applied RGB access flags under `_rescanGate`, and guarded semaphore/cancellation edge cases during shutdown and concurrent rescans.
- **On-Disk Debug Log Flushing (`DebugLog`, `MainViewModel`)**: Added `FlushToDisk()` (after header writes and at least every 2 s), `Close()`, `EmergencyShutdownCleanup()` flush, `DisposeAsync()` close, and pre-assignment `candidatePath` validation so logs never stay `0 bytes` on disk while open.
- **Logitech HID++ Long Interface Selection (`PeripheralUsbControllers`)**: Added strict `IsLogitechHidppLongInterface` matching `(0xFF00, 0x0002, 20)` and `(0xFF43, 0x0202, 20)` while rejecting `out 32` / `out 7` interfaces (eliminating `Función incorrecta` open failures on `046D:C539` Lightspeed receivers; **292/292** verified xUnit tests).

## [2.2.2] - 2026-12-26
### Security
- **Elevated Path & ACL Hardening (`PathTrustGuard`, `DownloadDirectory`, `StartupService`, `PawnIoBootstrapper`, `GitHubUpdateService`, `PawnIoSmbusTransport`)**:
  - Added `PathTrustGuard` validating privileged Windows owners (`SYSTEM` / `Administrators` / `TrustedInstaller`), rejecting null DACLs, non-admin write/control ACEs (skipping `INHERIT_ONLY_ACE`), reparse points/symlinks, and multiple hard links; added atomic UTF-8 no-BOM file writers (`WriteAllTextAtomicSafe` / `WriteAllBytesAtomicSafeAsync`) for settings, logs, synced registry packs, and hardware fingerprint exports.
  - Added `DownloadDirectory.CreateTrustedForExecution()` so elevated Windows execution paths create admin-only CSPRNG staging folders and never fall back to user-writable `%TEMP%`.
  - Hardened `StartupService` with exact `<Command>` XML parsing (`MatchesTaskExecutableXml`) plus `IsTrustedAdminOnlyPath` checks, and CSPRNG `FileMode.CreateNew` task XML creation.
  - Hardened `GitHubUpdateService` with strict HTTPS `github.com` release URL allowlist, 256 MiB package cap, `IncrementalHash` + `CryptographicOperations.FixedTimeEquals`, and elevated ACL verification prior to launching updates.
  - Hardened `PawnIoModule.Load` (reparse/hardlink/2 MiB size/Program Files ACL checks) and bounded the global SMBus mutex wait to `500 ms` to prevent deadlocks from hung third-party monitors.
  - Hardened `CustomEffectLoader` with `SHA256SUMS.txt` manifest verification (`LoadFromDirectoryVerified`, `WriteSha256Manifest`), symlink/reparse rejection, and a `256 KiB` file-size cap.
### Added
- **Live 3-Band Musical Palette (`audio-multiband-zones`)**: Added `SimpleFft.ComputeThreeBandEnergies` (Bass/Mids/Treble) and `MidEnergy` / `TrebleEnergy` default properties on `IAudioSpectrumProvider`, mapping palette colors 1/2/3 to three live spatial zones.
- **MP4 / WebM Video Mapped onto 2D LED Canvas (`video-canvas`, `SystemVideoFrameSource`)**: Added out-of-process system `ffmpeg` decoding using `ArgumentList` (zero shell interpolation), strict format/path validation, shared bilinear sampling (`SampleFrameBilinear`), automatic suspension on blackout/display-off/suspend/exit, per-profile `VideoEffectFilePath` persistence, and file picker controls in `RgbCanvasView`.
- **OLED Burn-In Protection (`DeviceLcdBackend`, `LcdScreenConfig`)**: Added deterministic periodic pixel shift (`ComputePixelShift`) plus multiplicative brightness dimmer and RGB tint (`ApplyDimAndTint`) for secondary OLED/LCD telemetry frames.
- **Display-Off Pause & Clean LED Blackout (`SystemPowerMonitor`, `RgbDeviceHub`, `CanvasEngine`, `App`)**: Added Windows `GUID_CONSOLE_DISPLAY_STATE` and Linux DRM DPMS detection to pause RGB/capture/background polling when monitors turn off (keeping fans untouched), bounded parallel `FlushBlackoutAllAsync` on shutdown/suspend (`TransientBlackout` preserves saved user Blackout state), POSIX `SIGTERM`/`SIGINT` handling on Linux, and `TaskScheduler.UnobservedTaskException` safety.
- **Session-Only Transient Sensor Error Silencing (`FanControlEngine`)**: Added `SilenceTransientErrorsUntilRestart` (never persisted to disk) to suppress transient error banners until restart while always keeping `ResetToAuto` and `100 %` thermal emergency overrides active.
- **Non-Clipping Update Notice**: Added compact top-bar update pill (`NavigateToUpdatesCommand`), `MinWidth="120"` action buttons, and scrollable release notes (`MaxHeight="150"`).
### Fixed
- **VRAM & Background Timer Release (`SignalCanvasControl`, `DashboardView`, `RgbCanvasView`, `MainWindow`)**: Dispose `_backdropBitmap` and stop UI preview timers immediately when minimized, hidden to tray, or launched with `--minimized` (without global working-set trimmers).
- **LHM Node Fault Backoff & Linux CI Guard (`LibreHardwareMonitorBackend`)**: Added explicit `ShouldEnableMemorySensors() => false` invariant, per-node exponential fault backoff (`5s -> 15s -> 30s`), and isolated the Windows-only `LibreHardwareMonitorBackend` constructor in Linux CI tests (**287/287** verified xUnit tests).

## [2.2.1] - 2026-12-08
### Fixed
- **Intel RST/VMD Storage-Probe BSOD Guard (`LibreHardwareMonitorBackend`)**: Added automatic detection of `iaStorVD` / `iaStorAC` storage drivers (`IsIntelRstVmdPresent()`) to keep `Computer.IsStorageEnabled = false` even when storage monitoring is opted in, preventing `KERNEL_SECURITY_CHECK_FAILURE` / BSODs on Intel VMD/RST systems.
- **Unbounded Sensor History Memory Leak (`LibreHardwareMonitorBackend`)**: Explicitly set `ValuesTimeWindow = TimeSpan.Zero` across LibreHardwareMonitor sensor ring buffers, keeping long-running daemon RAM flat (**266/266** verified xUnit tests).

## [2.2.0] - 2026-12-08
### Added
- **Zero-RPM gate (per channel, opt-in)**: below its stop point a fan rests at 0 %, restarts only once the request reaches its start point, and holds its state in between. Never applies to pumps, graphics cards (their driver owns zero-RPM) or channels with a safe floor.
- **RPM-true output (per channel, opt-in)**: with a calibration response map, the requested percentage is a share of the fan's maximum RPM (50 % = half its measured top speed), translated to the duty that gives it.
- **Calibration response map**: calibration records the settled RPM for every duty it measures and saves it with the thresholds; the stop point is refined in 1 % steps.
- **Fan health**: a fan turning below 70 % of its calibrated speed for 30 s raises a "degraded" warning (bearing, dust or intake), cleared after 10 s back above 80 %; it never changes thresholds or curves.
- **4-Wave Clean-Room Universal Protocol Hardening Campaign**:
  - **Wave 1 (USB Cooling & RGB Hubs)**: hardened protocol contracts across Corsair Bragi / iCUE LINK, Corsair Legacy, Lian Li Uni Hub, NZXT Hue 2 / Kraken, Thermaltake, Aqua Computer, Arctic Fan Hub, Nollie ARGB, Cooler Master, and AIO Cooling Hubs.
  - **Wave 2 (Motherboards, GPUs, RAM & SMBus/I2C)**: `GuardedSmbus` thread safety + ENE `0x80A0=0xAA` / EVGA `0x90` / Gigabyte `0xAA` write-protect blocks; `AmdAdlI2cTransport` locking & `ReadByte`/`ReadRaw`; ASUS Aura USB `0xFF72` + `EC B0`/`EC 3B`; MSI Mystic Light (`185`/`162`/`112`/`761`B); Gigabyte Fusion 2 USB; ASRock Polychrome; ENE / Corsair Vengeance Pro SL / Kingston Fury / Crucial Ballistix / Patriot Viper RAM SMBus; NVIDIA NVAPI (incl. Gigabyte RTX 5070 Blackwell `0x75` cmd `0x16`) + AMD ADL GPU I2C.
  - **Wave 3 (26 USB Peripheral Protocols & Catalog)**: hardened Razer (91B CRC), Logitech HID++ 2.0 (20B `0x11` + flash-save disable), INSTANT (8B), HyperX, SteelSeries, OpenRGB QMK Rev D + VialRGB (protecting VIA keymap EEPROM), Wooting RGB565, Roccat Burst, Alienware hardcoded `0x27` (`SET_COLOR` — eliminates `0xFF` flash-erase hazard), Sony DualSense/DS4, Zalman, Creative G6, Turtle Beach, Fnatic, Mountain, DRGB, HYTE, LG UltraGear, Anne Pro 2, and X56 HOTAS; refused unsafe Glorious/Sinowealth & GenericPeripheralHid probes; catalog expanded to **1,287 devices across 40 protocol families (45 `registry/` packs)**.
  - **Wave 4 (Resilience, Sleep/Resume, Blackout, Thermal Fail-Safe, LampArray & PawnIO Security)**:
    - `SystemPowerMonitor` monotonic interrupt-time sleep detection + native PowrProf callback exception guard + `PBT_APMRESUMEAUTOMATIC (0x0012)` + isolated per-subscriber invocation.
    - `MainViewModel` serialized `_rescanGate`, `WriteBlockReason` gating during power transitions, epoch-coalesced resume, and bounded `DisposeAsync` shutdown.
    - `RgbDeviceHub` & `CanvasEngine` `_stepGate` frame serialization, per-device dispatch fault isolation + exponential backoff, complete Blackout on all devices, and cache-generation protection.
    - `HidLampArrayController` & `HidReportPort` dynamic `0x21` (`LampId`) MultiUpdate batch sizing, `LevelCount` scaling, `Intensity=0` Blackout (including intensity-only lamps), `250 ms` HID timeouts, and thread-safe `Dispose`.
    - `HidPluginBackend` `NeverTouch` blocking on custom JSON plugins, fail-closed `IsProtectedHid`, `_lock` synchronization, and fault eviction; SMBus/GPU backend locking & empty-frame Blackout fixes.
    - `UsbFanHubBackend` + `FanControlEngine` sensor/RPM TTL eviction, `100 %` `ThermalEmergency` fail-safe for USB cooling channels on sensor loss, `15 s` post-resume learning pause, `NaN`/finite threshold guards, `LibreHardwareMonitorBackend` `"Intel Arc"` & null-reading safety, and `LinuxHwmonBackend` `255` PWM fail-safe.
    - `AuthenticodeVerifier` exact OID `2.5.4.10 == "namazso"` RDN + chain revocation checks, and `PawnIoBootstrapper` HTTPS GitHub allowlist, 64 MiB cap, and SHA-256 read-only handle verification (**261/261** verified xUnit tests).

### Fixed
- **Runaway stall learning**: graphics cards are kicked but never taught thresholds, a fan kicked from rest gets 6 s to report RPM, learned stop points are capped at 60 % and a fan stopped on purpose is not taken for a stall when it restarts. Settings schema 9 drops learned graphics-card thresholds and runaway stop points.
- **Curve smoothing** keeps its averaging window at the first/last curve point instead of restarting from a single reading.
- **Calibration** waits for 3 steady readings (2 % or 20 RPM) and for a fan to really rest before measuring its start point, and keeps start ≥ stop + 5 %.

## [2.1.2] - 2026-12-04
### Fixed
- **Audio Interference Prevention (`WasapiAudioSpectrumProvider`, `CanvasEngine`, `WirelessBatteryService`)**:
  - Made Windows WASAPI Loopback capture strictly lazy/on-demand (`SetActive(bool)`), starting capture only when an `audio-*` effect or overlay is active (and not in Blackout or suspended), eliminating background Spotify/desktop audio interference.
  - Hardened `WirelessBatteryService.IsSafeWirelessBatteryCandidate` to reject audio headsets/USB audio (`046D:0ACB` G435, `0B05:1A16`), non-`0xFF00` Logitech HID interfaces, ASUS Aura controllers, and wired Corsair cooling/lighting hubs (`1B1C:0C00..0CFF`).
- **Windows Sleep / Resume Recovery (`SystemPowerMonitor`, `MainViewModel`, `FanControlEngine`, `CorsairBragiHubController`)**:
  - Added `SystemPowerMonitor` (`PowrProf.dll` `PowerRegisterSuspendResumeNotification` + cross-platform wall-clock jump fallback with 8 s debounce) to suspend capture before sleep and automatically reopen fan hardware (`FanControlEngine.ReopenHardware`), rescan RGB backends, and force-flush lighting on wake (with a second 4.5 s retry for slow-enumerating USB hubs).
  - Hardened `CorsairBragiHubController` with automatic HID stream reconnection (`TryReconnectAndReinitLocked`), 4 s RGB keepalive, clean endpoint `0x22` open/close, expanded iCUE LINK AIO/LCD revision detection, and per-channel fan release (`ReleaseFanChannel`) that preserves RGB software mode.
- **Reliable RGB Blackout (`RgbDeviceHub`, `CanvasEngine`, `NativeGpuRgbBackend`, `MainViewModel`)**:
  - Added `RgbDeviceHub.InvalidateFrameCache()` and 5 s `KeepaliveInterval` (updating cached frames only after successful writes), ensured `CanvasEngine` dispatches Blackout frames to hidden and unplaced devices too, zeroed the Gigabyte GPU I2C brightness byte (`0x00`) on Blackout, and added visual checked styling + status banner feedback on the Blackout toggle.
- **PawnIO Orphaned-Service Fix, Gigabyte Blackwell I2C (`0x75`), & Truthful CPU/Calibration Guards**:
  - Updated `PawnIoBootstrapper.IsInstalled()` and `installer/VortiLuma.iss` to require a live `\Device\PawnIO` kernel handle and `Uninstall\PawnIO` registration so an orphaned stopped `Services\PawnIO` key never skips installation or breaks CPU sensors / SMBus RAM RGB; `InstallPawnIoDriverAsync` now also triggers hardware reopen + rescan immediately.
  - Added `NativeGpuRgbBackend.BuildGigabyteBlackwellBlockPayload` (`0x75`, `cmd 0x16`, 63-byte block) for Gigabyte RTX 50-series GPUs, eliminating NvAPI I2C circuit-breaker trips.
  - Added Commander CORE XT (`1B1C:0C2A`) LED port power-enable (`0x14`), port type configuration (`0x1E`), and LED power reset (`0x15 0x01`) sequence so connected RGB fan ports illuminate immediately.
  - Prevented `MainViewModel` from mirroring GPU temperature onto the `CPU` badge when no CPU sensor exists (`CPU --`), added a clear PawnIO/CPU-sensor message before calibration starts, and verified **206/206** xUnit tests.

## [2.1.1] - 2026-12-03
### Fixed
- **Corsair DRAM SMBus RGB (`NativeRamRgbBackend`)**:
  - Replaced XOR frame checksum with standard **CRC-8/SMBUS** (`0x07`) and exact LED-count direct frame headers (`0x0A` for 10-LED Vengeance Pro / Pro SL, `0x0C` for 12-LED Dominator Platinum / Titanium, `0x06` for 6-LED RS).
  - Implemented `0x43`/`0x44` signature + `ReadDeviceInfo` (`0x61`/`0x21`/`0x40`/`0x42`) probing across `0x58..0x5F` and `0x18..0x1F`, multi-block `0x31`/`0x32` writes, and automatic `0x90`/`0xA0` SMBus word-write fallback when block writes fail.
- **Corsair Bragi Hubs (`CorsairBragiHubController`)**:
  - Implemented full clean-room protocol for **iCUE LINK System Hub (`0x1B1C:0x0C3F`, 513B)** and **Commander CORE / CORE XT (`0x1B1C:0x0C2A`, 385B)** — child/port enumeration (`0x36`/`0x20`/`0x1A`), concatenated multi-chunk RGB streaming (`0x06 0x00`/`0x07 0x00`, `12 00`, 10 s keepalive for Blackout/Static), live fan RPM (`0x17`) & coolant/probe temperature (`0x21`) polling, and `SetSpeed (0x18)` PWM control with automatic pump protection.
- **Fan & USB Hub Sync / Hygiene**:
  - Added `UsbFanHubBackend.RegisterHubPoller` + `TopologyVersion`, channel-ID sequence synchronization in `FanControlEngine` and `MainViewModel`, combined backend status reporting, non-RGB `0x1A2C` wireless dongle inference guard, Linux CI guard on Windows-only LHM test, and **196/196** verified xUnit tests.

## [2.1.0] - 2026-12-02
### Added
- **Full Clean-Room Ecosystem Expansion (40 USB Families & 1,280+ Devices)**:
  - Expanded `devices/catalog.json` (`HardwareCatalog`) to **1,280+** factual USB devices across **40** clean-room `UsbProtocolFamily` implementations (adding QMK Raw HID, Cooler Master, Roccat, Wooting RGB565, Nollie ARGB, OpenRGB Pico, Thermaltake Riing/Toughfan, Aqua Computer Farbwerk/D5 Next, Arctic 10-port Fan Hub, EVGA HID, Glorious, Sony DualSense lightbar-only, Alienware, Turtle Beach, Elgato Stream Deck, Fnatic, Mountain, DRGB/Airgoo, HYTE, LG UltraGear, Creative Sound BlasterX, Anne Pro 2, Zalman Z-SYNC, Logitech X56 HOTAS, AIO Cooling Hubs for Corsair iCUE LINK / Lian Li Galahad II / NZXT Kraken Elite / ASUS Ryujin / Gigabyte Waterforce, and GenericPeripheralHid).
  - Added `devices/components.json` and `ComponentCatalog` with **225** ARGB component geometries and exact 2D `LedCoordinates` sampling in `CanvasDevicePlacement`.
  - Added `SerialRgbBackend` (zero-dependency Win32 `kernel32.dll` P/Invoke for Nollie CDC, HYTE CNVS, Adalight/Skydimo, PCDOCK).
  - Added `SmartLightLanBackend` (10 LAN protocols: Yeelight, Nanoleaf + extControl v2 handshake, Twinkly + HTTP pairing, Cololight, MagicHome, Philips Hue REST v2/Entertainment, Lian Li LAN, MSI LAN, LeetDesk, LIFX), `LanDeviceDiscoveryService` (SSDP/UDP auto-discovery with Govee routing), and **Art-Net 4 (`:6454`)** in `DdpE131Backend`.
  - Added `NativeMotherboardSmbusBackend` (ASUS SMBus ENE + Biostar via `GuardedSmbus`), NVIDIA Blackwell GPU RGB (`0x2B00..0x2FFF` for MSI/PNY/Gigabyte Gen4), GPU sub-vendors Colorful/ASRock/Lenovo, and SMBus probing for Corsair Dominator Titanium & Patriot Viper Steel RGB.
  - Added loopback-only `OpenRgbSdkServer` (`127.0.0.1:6742`) and `ChromaRestSdkServer` (`127.0.0.1:54235`), `DeviceLcdBackend` (WinUSB/Serial telemetry rendering with strict `MARS GAMING` / `0x345F` and 5-layer `FoxuMarsDisplay` coexistence protection), and Canvas effects `NeonShiftEffect`, `SideToSideEffect`, and `KeystrokeRippleEffect` (backed by privacy-safe `KeystrokeInputMonitor`).
  - Added `AmdAdlI2cTransport` (`atiadlxx.dll` AMD GPU I2C for Sapphire, PowerColor, XFX with `GuardedSmbus` flash protection), `MacroActionEngine` + `LocalActionWebhookServer` (`127.0.0.1:9089`), and `WirelessBatteryService` (Logitech HID++, Corsair Bragi, Razer, SteelSeries, ASUS ROG).
  - Added bilingual User Guides (`docs/USER_GUIDE_EN.md` and `docs/USER_GUIDE_ES.md`) and live UI screenshots (`docs/images/screenshot-*.png`).
### Improved & Fixed
- **Fan Curve & Thermal Engine Hardening**: added per-tick curve memoization (`tickCache` eliminating multi-evaluation rate distortion across shared/Mix curves), directional asymmetric hysteresis (`HysteresisDirection`), `AutoTarget` PI anti-windup, zero-allocation sorted `EvaluateGraph` fast path, and 2-tick stall-glitch debounce (`LearnFromStallLocked`).
- **Hardware Bus & SDK Hardening**:
  - `NativeMotherboardSmbusBackend`: added ASUS PCI SubVendor (`0x1043`) / baseboard guard + read-only presence check before probing SMBus addresses.
  - `NativeRamRgbBackend`: added `SplitSmbusChunks` so 35-byte Corsair Dominator Titanium frames (11 LEDs + XOR checksum) transmit intact across SMBus blocks.
  - `AmdAdlI2cTransport`: added reference-counted `SharedAdlContext` (safe multi-GPU `Dispose()`) and full I2C read operations (`Action = 1`).
  - `OpenRgbSdkServer` & `ChromaRestSdkServer`: full OpenRGB v3 `RGBController` binary serialization + per-zone isolation + `PktUpdateSingleLed`; HTTP/1.1 Keep-Alive, 64 KB limit, and `CHROMA_CUSTOM2`/`CHROMA_CUSTOM_KEY`.
  - `LocalActionWebhookServer`: auto-generated cryptographic token when empty, constant-time SHA-256 comparison, `Origin` check, and `application/json` enforcement.
  - `DeviceLcdBackend`, `WirelessBatteryService`, `ElgatoStreamDeck`, `SmartLightLanBackend`, and `build_device_registry.ps1`: 3 s process-probe cache, 5-inch LCD detection before clamping, WinUSB pipe writes, strict HID battery header validation, 24-bit BMP Stream Deck key tiles, Hue REST v2 throttling, TCP auto-reconnect, and canonical `0xXXXX` VID formatting (**45 packs, 1,277 devices**, **192/192** xUnit tests).

## [2.0.0] - 2026-12-02
### Added
- **Clean-Room Universal Native Hardware Engine**:
  - Expanded factual `devices/catalog.json` (`HardwareCatalog`) to 269 unique USB entries across all 14 native C# protocol families (**ASUS Aura USB**, **MSI Mystic Light**, **Gigabyte RGB Fusion 2.0**, **ASRock Polychrome**, **Corsair Bragi / Commander CORE / CORE XT / DUO / iCUE LINK**, **Corsair Legacy / Commander PRO**, **Lian Li Uni Hub**, **NZXT Hue 2 / Smart Device V2 / Kraken**, **Razer Chroma**, **Logitech HID++ 2.0**, **SteelSeries**, **HyperX**, **INSTANT**, and **HID LampArray**).
  - Added fingerprint-driven SHA-256 verified catalog sync (`HardwarePluginSyncService` targeting `oscarlosu-lab/VortiLuma/main/registry/` + `scripts/build_device_registry.ps1`), 3-layer catalog precedence (built-in -> synced cache -> `%AppData%\VortiLuma\devices\` user overrides), and 1-click privacy-safe Hardware Fingerprint JSON export (`HardwareFingerprintService`).
  - Restored Windows motherboard & GPU sensor/fan control via `LibreHardwareMonitorLib 0.9.6` (PawnIO-backed, `IsMemoryEnabled = false` to isolate DIMM SMBus) plus `UsbFanHubBackend` bridging Corsair/Lian Li/NZXT USB hub fans & temperature probes into `FanControlEngine`.
  - Added `NativeRamRgbBackend` over signed PawnIO SMBus modules (`SmbusI801`, `SmbusIntelSkylakeIMC`, `SmbusPIIX4`, `SmbusNCT6793`) with `GuardedSmbus` (blocking SPD EEPROM, DDR4 WP, and flash-save commands) for Corsair, ENE Aura, Kingston Fury, Crucial Ballistix, and Patriot Viper.
  - Added `NativeGpuRgbBackend` over `NvApiI2cTransport` with per-address circuit-breaker backoff for ASUS, MSI, Gigabyte, EVGA, Zotac, PNY, Palit, and Gainward.

### Changed
- Removed all third-party copyrighted plugin scripts and JS runtime (`Jint`), restoring VortiLuma's **Non-Commercial Source-Available License with Mandatory Attribution (`oscarlosu-lab`)**.

## [1.19.0] - 2026-11-29
### Added
- Gigabyte Gen1 Vision and Gen2 Master (per-LED) and EVGA Ampere graphics card RGB, ported from SignalRGB. Gigabyte cards must answer the plugin's 0xAB probe, read over a new register-less NvAPI I2C read. EVGA Ampere zone modes and ARGB LED count are written only when they differ from what the card reports.
- Lian Li Uni Hub fan speed control, ported from SignalRGB: with RPM readback on SL Infinity, SL V2 and AL V2 (V2 RPM layout from lian-li-linux). Behind the experimental USB switch; ports are handed back to the motherboard PWM on close.
- Corsair Commander CORE (with pump), CORE XT and DUO fans, RPM and temperature probes, ported from FanControl.CorsairLink. Behind the experimental USB switch; the fans go back to the controller's own curves on close.
- Built-in plugins: the FanControl-style plugin loader now also loads plugins compiled into VortiLuma.
- Corsair Commander CORE lighting, ported from OpenRGB, through the same connection as its fans. VortiLuma reads the LED count per port that the controller already has and never rewrites the port configuration.
- Corsair Commander PRO fans and temperature probes, Hydro Platinum / Pro XT / Elite AIOs (pump, fans, liquid temperature), iCUE LINK System Hub (every LINK fan, pump, AIO and block) and the XC7 LCD water block temperature, ported from FanControl.CorsairLink. All are behind the experimental USB switch. Commander PRO lighting and fans share one connection.
- HID LampArray devices (the standard behind Windows Dynamic Lighting), ported from OpenRGB, for any device that has no protocol of its own in VortiLuma. If Windows Dynamic Lighting is on, the conflict guard says to turn it off so it does not fight over the lamps.
- FanControl custom sensors: Mix (max, min, average, sum, subtract), Offset (fixed or %), Time average and File. They show up as temperature sources for curves and can chain.
- SignalRGB device plugins: VortiLuma runs SignalRGB's own HID device plugins (keyboards, mice, headsets, AIOs, controllers) in a built-in JavaScript host, so any HID device SignalRGB supports gets per-LED lighting. Off until you tick it in Hardware; devices VortiLuma already drives, protected devices and LCD screens are left out, and fan control in the plugins stays disabled.
- RAM RGB over SMBus through SignalRGB's RAM plugins (Patriot Viper / Viper Steel, Corsair Vengeance Pro / Dominator, Kingston Fury, Crucial Ballistix, ENE-based modules), on the signed PawnIO SMBus modules. Separate switch, off by default. VortiLuma refuses SPD EEPROM writes, DDR4 SPD write-protect commands and the ENE save-to-flash command, puts the SPD back on page 0 after each scan, and only runs the ENE scan (which remaps addresses) when some DIMM is not from a brand with its own plugin and nothing else was found on that bus.
- Game State Integration for Counter-Strike 2 and Dota 2, as in Aurora: VortiLuma listens on 127.0.0.1:9088, installs the game cfg files in one click (with a private token) and adds two effects, Game: Health (health, Dota 2 mana, flash, fire, planted bomb) and Game: Ammo. Off until you tick it in Settings.
- Eight effects from OpenRGBEffectsPlugin: Color Wheel, Spiral, Swirl Circles, Wavy, Visor, Comet, Bubbles and Rain.

### Changed
- Install and go: every driver (experimental USB RGB, SignalRGB device plugins, RAM over SMBus, GPU RGB) and Game State Integration are on by default, also for existing installs (settings schema 7). The installer installs PawnIO whenever it is missing (found by its Windows service, so it is skipped when already there; launched with "-install" as LibreHardwareMonitor does), and the game cfg files are written on start. While the SignalRGB app is open, its device plugins wait so the two programs never drive the same device.
- ASUS Aura USB motherboards are now scanned the way OpenRGB does it: the controller's config table gives the number of ARGB headers and the board's own LEDs (new "Mainboard" zone), and the firmware decides the effect channel order. The "ARGB channels" box is only used if the controller does not answer. The LEDs on a fan or strip plugged into an ARGB header cannot be counted by any program; those zones still use the default LED count.
- Debug mode (Devices and Drivers): writes logs/debug-*.log in the settings folder with a system summary (board, BIOS, CPU, DIMMs, GPUs, HID devices) and every detection step: USB controllers and the Aura config table, GPU boards tried and their first I2C writes, SMBus buses and transfers, SignalRGB plugin scans. "Rescan hardware" now also restarts the SignalRGB plugins, and their status is shown in the status line.
- Gigabyte RTX 50 single-zone cards (AERO / EAGLE) did not change colour: direct packets carried brightness 0, and blank packets for zones the card does not have overwrote the colour. Both now follow OpenRGB.
- Device engine rebuild, one source per device (plan in docs/ENGINE_AUDIT.md):
  - SMBus is a translation of OpenRGB's PawnIO bus (i2c_smbus_pawnio.cpp, i2c_smbus.cpp) with OpenRGB's signed module set (i801, PIIX4 ports 0/1, NCT6793, Skylake IMC); RAMSPDToolkit is no longer used.
  - RAM lighting uses OpenRGB's own DRAM controllers, in OpenRGB's detection order and only on the chipset SMBus OpenRGB scans: Corsair, Crucial Ballistix, ENE, Gigabyte Fusion 2 DRAM, and the SPD-based HyperX, Kingston Fury (DDR4/DDR5) and Patriot Viper / Viper Steel; SignalRGB RAM plugins are no longer used. A brand with a native controller no longer goes through SignalRGB's plugins.
  - Commander CORE XT lighting follows OpenLinkHub: LED ports initialised and re-typed from what the controller reports, colours on their own open endpoint (handle 0), no padding.
  - iCUE LINK hub rewritten from OpenLinkHub: devices, pumps (marked as pumps, 50 % minimum), fans, temperatures, liquid-cooler protection and lighting for every LINK device.
  - Removed two GPU writes that save to the card in OpenRGB: ASUS Aura 0x0E and MSI v2 0x3F.
- RAM that takes SMBus block writes (Corsair Vengeance RGB Pro / Pro SL, Dominator) stayed dark on Intel boards: RAMSPDToolkit sends block writes to PawnIO's i801 module with 5 input cells and the data one cell late, so every one was refused (0x80070057). VortiLuma now sends them itself with the 9-cell layout the module reads, under the same machine-wide SMBus mutex.
- The SMBus search retries on the next rescan when it found nothing, instead of giving up until VortiLuma restarts.
- The whole interface is now fully in Spanish or English (screens, status messages and engine messages); the first launch follows the system language and the ES / EN button still switches it.
- Lian Li SL Infinity lighting follows SignalRGB's layout: 4 fan groups of 4 fans with 8 inner and 12 outer LEDs each, committed per ring.

### Fixed
- NVIDIA GPU RGB recovers after a driver reset, TDR or sleep: NvAPI is re-initialised and the GPUs re-enumerated with a 5 s to 5 min backoff, instead of dropping the card until restart.
- INSTANT-protocol mice (30FA:1030/1040/1440): direct mode was initialised with the brightness byte at 0x0F, which the mouse treats as off; it now sends 0x08 (full), as OpenRGB does.
- RGB changes (effect, colours, brightness, canvas layout) are saved on their own every 2 s and on exit, into the lighting profile in use even while a fans-only profile is active. Before, they were saved only with the Save button and dropped while a fans-only profile was active, so they were lost on every update.
- A hardware access error (for example the NVIDIA driver restarting) no longer leaves fan control dead until VortiLuma restarts: as FanControl does, the backend hands the fans back, then reopens 5 s later.
- Reloading plugins no longer duplicated their sensors and controls.

## [1.18.0] - 2026-11-29
### Added
- Lian Li Uni Hub lighting (SL and its Redragon variant, AL / AL V2, SL Infinity, SL V2), ported from OpenRGB. Motherboard ARGB passthrough is turned off on SL Infinity and SL V2 so software colours show. Experimental.
- MSI Mystic Light lighting for the 185-byte boards OpenRGB lists as tested with per-LED direct mode (about 85 boards, including shared-ID boards read from the serial number). Experimental. The flash save flag is never set and the board's own settings are re-applied, volatile, on close.
- FanControl import now reads every curve type: linear, flat, mix curves, trigger, sync and auto (as a linear ramp), not only graph curves.
- Graphics card RGB for MSI (single zone, Lovelace and Blackwell per-LED), Gigabyte (Gen3 XTREME, Gen4 Blackwell), EVGA (Pascal, Turing), PNY / Palit / Gainward, Colorful and older ASUS cards, over NvAPI I2C, ported from SignalRGB's GPU plugins. Matched by exact PCI IDs; nothing is written to any other card. Untested on real cards.

### Fixed
- A temperature sensor that stops reporting no longer reads as 45 °C (quiet fans): the last good value is held for 10 s, then it reads as 80 °C.
- LibreHardwareMonitor's memory group is off: it probes the DIMMs' SMBus, which upstream links to boards losing standby power; fan control does not need it.
- After the PC wakes from sleep every fan output is written again instead of being skipped as unchanged.
- FanControl import: mixed-sensor functions were mapped with the wrong order (FanControl uses Average, Max, Min, Sum, Subtract for sensors and Max, Sum, Average, Min, Subtract for mix curves).
- A fan whose controller was changed outside VortiLuma (BIOS, another program, resume from sleep) kept the wrong speed because unchanged values were not re-sent. The value is now written again after 10 s of mismatch, as FanControl does.

## [1.17.0] - 2026-11-29
### Changed
- Fan writes are whole percents and an unchanged value is not sent again.
- A graphics card asked for 0 % is handed back to its driver (its own zero-RPM), instead of being written 0 %.
- A fan that does not start holds its start point for 6 s, then creeps up 3 % at a time.
- License: GPL-3.0-or-later with mandatory attribution (section 7(b)), replacing the non-commercial source-available license, so OpenRGB (GPL-2.0-or-later) code can be used.

### Added
- "Curved" graph interpolation: each segment rises as t^strength of its first point.
- Fans-only presets reshaped after the stock curves of other fan suites (floor, then curved rise to 100 %), with a fixed-speed pump curve (70 % Silent, 100 % otherwise).
- Per-channel direct control: the requested value is sent as is, without stop-point lift, kickstart or stall learning.

## [1.16.0] - 2026-11-28
### Added
- Import FanControl configurations as fans-only profiles: graph curves (points, hysteresis, response time), mixed temperature sources, per-fan curve, minimum, maximum, offset, start/stop points, tachometer pairing and names.

## [1.15.0] - 2026-11-28
### Added
- Graph curves can be Linear, Smooth (eased) or Stepped between points.
- "React at once at the curve's ends": response window and hysteresis are bypassed at or beyond the first/last temperature (on by default).
- Per-channel offset %, proportional Sync offset, and a deadband for AutoTarget curves.

## [1.14.0] - 2026-11-28
### Added
- Every fan card shows the curve value, the applied value and the reason for any difference; the curve graph shows the same for the selected curve.
- Per curve: "follow exactly" (no smoothing, hysteresis or ramp) and "stop below" a temperature (graphics cards hand over to their driver's zero-RPM; pumps never stop).

### Fixed
- Stop points learned by 1.13.2 (too high) are discarded once.
- The curve parameter panel title was empty.

## [1.13.3] - 2026-11-28
### Fixed
- Auto-map no longer takes channels that a profile or "Back to automatic" leaves on BIOS/driver control.
- Stall learning measured the kick instead of the regulated duty and set stop points too high.
- Empty headers no longer take part in stall learning nor raise a permanent "no rotation" warning.

## [1.13.2] - 2026-11-28
### Fixed
- Fans that stopped and restarted over and over: a fan asked to turn that reads 0 RPM is kicked, and its real stop and start points are learned from what happens and saved per machine. A fan that does not turn even at 100% is reported and no longer kicked.

## [1.13.1] - 2026-11-28
### Fixed
- AutoTarget values (target, gains) were cut off in the curve panel.
- Auto-map explains when nothing needed mapping.

## [1.13.0] - 2026-11-28
### Added
- INSTANT gaming mice (30FA:1030/1040/1440/1540) as experimental: documented protocol with no stored settings; updates limited to 20 per second. Rebranded mice on the same ID (GLAB Kult Nitro Core) ignore it.
- Experimental: ASRock Polychrome USB (static colour per zone, never commits to flash) and Razer Chroma peripherals (custom frame, 17 models).

## [1.12.0] - 2026-11-28
### Added
- Native USB lighting drivers written from protocol facts: Gigabyte RGB Fusion 2 (IT8297 family, volatile commands only), Corsair Lighting Node / Commander Pro (with keep-alive and release to hardware mode), NZXT Hue 2 / Smart Device V2 / RGB & Fan Controller (accessory discovery). Experimental opt-in until tested on real hardware.

### Fixed
- A fan asked to run below its measured stop point stood still; the request is now lifted to the stop point and a stalled fan is kick-started.

### Removed
- Unverified packet builders for MSI, ASRock, Lian Li and Razer.

## [1.11.0] - 2026-11-28
### Changed
- Thermal emergency only reacts to processor and graphics-core temperatures (drives, VRAM or VRM no longer force 100%).
- Balanced, Silent and the quieter fans-only presets leave graphics fans on the driver's zero-RPM curve; old settings are migrated.
- Unverified USB RGB protocols (all vendors except ASUS Aura) are a separate opt-in.

### Added
- "Back to automatic" per fan channel.

### Fixed
- RGB devices detected after a profile was saved now get a canvas position and receive colour.
- Game rules match whole process names.

## [1.10.0] - 2026-11-28
### Changed
- Calibration rebuilt: exclusive raw control, steady-speed detection, real Start from rest for stoppable fans, cancel button, thresholds saved per machine.

### Fixed
- Kickstart, channel maximum, profile changes, Identify and parallel runs no longer distort measurements.
- Calibrate All stops at the first abort; only CPU and graphics temperatures abort it.
- Channels never borrow another fan's tachometer.

## [1.9.1] - 2026-11-28
### Fixed
- Critical: reloading a profile (with the fan view loaded) cleared every curve and tachometer pairing, leaving fans on BIOS control and showing 0 or stale RPM.
- The selected curve is kept when lists refresh.

## [1.9.0] - 2026-11-28
### Added
- Auto-calibration hides empty fan headers; manual hide switch and "show hidden" view.

### Changed
- Fan averages and dashboard sensors cover real fans only.

## [1.8.1] - 2026-11-28
### Fixed
- ASUS GPU RGB: rewritten ENE protocol (valid NVAPI speed and register addressing, block writes, red-blue-green order, LED count read from the card).
- The chip is identified through reads before any write; status explains why a card is not listed.
- RGB enable boxes are saved immediately.

### Removed
- GPU I2C writes for MSI, Gigabyte, EVGA and Zotac, which had no verified protocol.

## [1.8.0] - 2026-11-28
### Added
- **Identify** button per fan channel (100% for 6 seconds).
- Custom name, device type and brand per channel; graphics cards and recognised controllers are pre-filled.

## [1.7.0] - 2026-11-28
### Added
- Fans-only profiles (Silent, Balanced, Performance) that leave lighting untouched.
- Pump detection and per-channel pump switch with a 70% floor.

### Changed
- VortiLuma always starts in Full Control.

### Fixed
- Content at the bottom of Dashboard, Devices and Settings could not be scrolled into view; fan channels now wrap.

## [1.6.0] - 2026-11-28
### Changed
- **Real hardware only**: the Virtual Simulator mode was removed. VortiLuma starts in **Monitor** and remembers **Full Control** once enabled. Old settings are migrated.
- Starter profiles now work on any machine through automatic CPU/GPU sensor selection.
- **Windows installer** (Inno Setup) into `Program Files` with elevated autostart and prompt-free launch.
- Native GPU I2C RGB is experimental and off by default.

### Fixed
- Fans no longer freeze at a stale value after a profile change, a lost sensor or a control-loop error.
- Calibration keeps a safe floor, skips pumps, aborts when hot and restores manual settings.
- Panic and thermal emergency override manual values and channel maximums.
- Fans are restored synchronously on every exit path.
- Corrupt settings are backed up; saved network RGB endpoints reconnect at startup.

### Security
- Elevated tasks only target `Program Files`; uninstall removes them.
- PawnIO installer signature verification; update file locked and re-hashed before launch.
- Monitor mode no longer writes to plugin channels. No build paths in release binaries.

## [1.5.0] - 2026-11-28
### Added
- **Universal Multi-Vendor Native USB RGB (`UniversalUsbRgbBackend`)**: pure user-space `HidSharp` support for **ASUS Aura USB**, **MSI Mystic Light**, **Gigabyte RGB Fusion 2.0**, **ASRock Polychrome**, **Corsair Lighting Node/Commander**, **NZXT Hue 2**, **Lian Li Uni Hub**, and **Razer Chroma** (with byte-88 XOR CRC).
- **Universal Multi-Vendor GPU I2C RGB (`NativeGpuRgbBackend`)**: safe pinned `GCHandle` NVAPI I2C support for **ASUS**, **MSI**, **Gigabyte**, **EVGA**, and **Zotac** NVIDIA GPUs with zero `unsafe` blocks.
- **1-Click Global Fan Auto-Calibration**: added `FanCalibrationService.CalibrateAllChannelsAsync` and **Auto-Calibrate All** button to detect physical `Start%` and `Stop%` thresholds dynamically on any motherboard or GPU.
- **All-in-One Installer Upgrade**: `install.bat` runs `setup.ps1 -CreateDesktopShortcut -InstallPawnIo -RegisterElevatedStartup`, pre-creates `devices/`, `effects/`, and `plugins/`, and generates `uninstall.bat`.
- **Special Dedication**: added About dedication to **Blaserd** in both English and Spanish.

### Removed
- Completely removed all OpenRGB SDK, process manager, and private `bin/rgb-engine/` coexistence code; VortiLuma operates 100% independently.
- Scrubbed all system-specific hardcodes (vendor/device exclusions, GPU thresholds, and sample process names) for universal end-user compatibility.

## [1.4.0] - 2026-11-28
### Added
- **Full Standalone Readiness (Zero External OpenRGB/FanControl Required)**:
  - **Self-Contained Private RGB Engine Bundler**: `setup.ps1` and **Bundle Private RGB Engine** in UI copy the runtime into `bin/rgb-engine/` with isolated config (`%APPDATA%/VortiLuma/rgb-engine`), `StartAndAwaitReadyAsync`, and automatic SDK connection.
  - **Elevation & Elevated Logon Autostart**: `ElevationService` with 1-click **Restart as Administrator** button + `StartupService` creating an elevated `VortiLuma_AutoStart` logon task (`schtasks /RL HIGHEST`, with `HKCU` fallback) so motherboard PWM works on boot without UAC prompts.
  - **Live Hardware Auto-Curve Mapping**: `FanControlEngine.AutoBindLiveHardwareCurves()` automatically creates CPU/GPU/Mix curves, pairs tachometers, and locks `MinSafePercent = 50%` (`Start = 49%`, `Stop = 46%`) on Zero-RPM GPUs.

## [1.3.0] - 2026-11-28
### Added
- **Standalone Unified Edition**: VortiLuma operates independently as a single installed application without requiring separate OpenRGB or FanControl installations.
- **Native ASUS Aura USB Driver (`AsusAuraUsbBackend`)**: pure user-space C# `HidSharp` controller (`0xEC 0x40` 20-LED chunked Direct Mode).
- **Private Embedded RGB Engine (`bin/rgb-engine/`) & Signed PawnIO 1-Click Bootstrapper**: self-contained engine launcher and 1-click signed `PawnIO_setup.exe` installer.
- **Auto-Resize 0-LED ARGB Headers & Device Exclusion Filter**: automatically resizes `0`-LED motherboard ARGB zones (`PacketResizeZone 1000`) and filters out incompatible/excluded devices (e.g. `VID:PID` or name tokens).
- **FanControl Smart Kickstart, `MinSafePercent`, and `PANIC 100%`**: 2-tick kickstart boost for stalled fans, per-channel safe minimum RPM floor, and instant top-bar `PANIC 100%` override.
- **Security Policies & Bilingual Landing Page**: added `SECURITY.md`, `SECURITY_ES.md`, and live ES/EN switcher in `docs/index.html`.

## [1.2.0] - 2026-11-28
### Added
- **Visual ColorPicker & Dashboard Live Studio**: embedded live 2D RGB mini-preview, 60-second CPU/GPU/PWM sparkline chart, and Avalonia `ColorPicker` palette selectors.
- **Complete 7-Curve FanControl UI**: visual editors for `Linear`, `Mix` (source curve picker + operation), `Sync` (target channel + offset), `AutoTarget` (PI gains), `Trigger`, `Flat`, and `Graph`, plus per-channel tachometer pairing.
- **Custom JSON Effects (`effects/*.json`)**: multi-stop gradient effects (`Wave`, `Radial`, `Pulse`, `Breathing`) hot-reloaded without recompiling.
- **Daily-Driver Polish**: `ES / EN` bilingual UI, **Run at Startup** (`HKCU` / XDG `.desktop`), OpenRGB **Auto-Reconnect** + device selector for `ResizeZone`, profile **Export/Import/Delete**, and **2-step confirmed 1-click in-place updater**.
- **Installers & Web Landing**: `install.bat`, `setup.ps1`, and `docs/index.html` GitHub Pages site.

## [1.1.0] - 2026-11-28
### Added
- **Device Identify by Light Pulses & LED Chase**: 1-click `Pulse ID` and `LED Chase` to locate physical fans/strips while dimming other devices.
- **ARGB Header & Zone Splitting + OpenRGB `ResizeZone`**: split single motherboard ARGB headers into independent virtual components on the 2D canvas with per-slice Start LED, Count, and Reverse Order.
- **User-Space USB HID Plugins (`HidSharp`)**: drop declarative `*.json` descriptors in `devices/` for zero-driver RGB hardware support.
- **Room & Network RGB**: native **Govee LAN (`UDP :4003`)**, **DDP (`UDP :4048`)**, **ANSI E1.31 sACN (`UDP :5568`)**, and **WLED `/json/info` auto-probe**.
- **Pro-Grade Free Reactive Effects**: **Screen Ambience** (Windows GDI `HALFTONE` Ambilight + virtual fallback), **Audio Visualizer & Bass Pulse** (WASAPI Loopback + Cooley-Tukey FFT), **Multi-Layer Blend Modes** (`Additive`, `Screen`, `Multiply`, `Alpha`), and **Emergency Thermal Alert** (crimson RGB flash + 100% fan failsafe override).
- **Auto-Switch by Game / App** (read-only process watcher) and **Setup Health Assistant**.

## [1.0.0] - 2026-11-28
### Added
- Cross-platform **.NET 10 + Avalonia 11.3.23** desktop studio for Windows and Linux.
- **SignalRGB-style 2D Spatial Canvas**: interactive `1200x700` layout with click-to-select, drag-to-move, wheel rotation, `Shift+Wheel` scaling, flip toggles, live LED dot preview, and 60 FPS differential frame dispatch.
- **9 Built-in Spatial & Reactive Effects**: Rainbow Wave, Radial Vortex, Plasma Nebula, Breathing Gradient, Cyber Pulse, Thermal Reactive (coupled to live Fan Engine temps), RPM Vortex Sync (coupled to live fan RPM/PWM), Static Gradient, and Solid Color.
- **OpenRGB TCP SDK Client (Protocol v4)** + optional managed headless OpenRGB process launcher + **WLED UDP DRGB** LAN backend + **7-device Virtual RGB Rig**.
- **FanControl-style Curve Engine**: all 7 curve types (`Flat`, `Linear`, `Graph`, `Mix` with cycle detection, `Trigger` latching hysteresis, `Sync`, `AutoTarget` PI controller) plus rolling response-time window, asymmetric hysteresis, and step up/down rate limiters.
- **Zero-Driver Hardware Reuse**: `LibreHardwareMonitorLib 0.9.6` (PawnIO-ready) on Windows, native `/sys/class/hwmon` on Linux, `VirtualThermalBackend` physics simulator (safe default mode), and `FanControl.Plugins`-compatible loader.
- **Fan Calibration & BIOS Failsafe**: automated 0–100% start/stop threshold calibration and automatic BIOS/Auto restoration on exit, crash, or emergency button.
- **Read-Only Conflict Guard**: non-intrusive detection of concurrent RGB/Fan utilities.
- **1-Click GitHub Releases Updater** with strict `SHA256SUMS.txt` verification and user config preservation.
