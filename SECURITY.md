# Security Policy

## Hardware & Kernel Driver Safety
- **Zero Custom Unsigned Kernel Drivers**: VortiLuma never ships or installs unsigned `.sys` kernel drivers.
- **Signed Ring-0 Access**: On Windows, hardware monitoring, motherboard PWM fan control, and SMBus RAM/Motherboard lighting rely exclusively on `LibreHardwareMonitorLib` and signed **PawnIO** modules (`namazso/PawnIO.Setup`). On Linux, VortiLuma uses standard kernel `/sys/class/hwmon` sysfs nodes.
- **Guarded SMBus & GPU I2C**: `GuardedSmbus` blocks SPD EEPROM writes (`0x50..0x57`), DDR4 SPD write-protect commands (`0x30..0x35`), and persistent flash-save registers (`0x80A0 = 0xAA`, ASUS `0x0E`, MSI `0x3F`) across both NVIDIA (`NvApiI2cTransport`) and AMD (`AmdAdlI2cTransport`), with per-address circuit-breaker backoff. `NativeMotherboardSmbusBackend` verifies ASUS PCI SubVendor (`0x1043`) / baseboard manufacturer and performs a read-only presence probe before issuing any SMBus write.
- **User-Space USB HID & Display Coexistence**: All USB RGB and cooling hub controllers operate strictly in user space via `HidSharp`. `ProtectedDevices` blocks protected chassis displays (`MARS GAMING`, `0x345F`, `258A:003A`), isolates dedicated display VID:PIDs/COM ports, and yields `DeviceLcdBackend` telemetry whenever `FoxuMarsDisplay` is running.
- **Safe Read-Only Mode & BIOS Failsafe**: VortiLuma supports 1-click **Monitor (Read-Only)** mode (`CanWrite == false`), automatic **Thermal Emergency** 100% override, and returns every controlled PWM channel (motherboard, GPU, and USB cooling hubs) to BIOS/Auto defaults on exit or unhandled exception.

## Local SDK, Webhook & Input Privacy
- **Loopback-Only Servers**: `OpenRgbSdkServer` (`127.0.0.1:6742`), `ChromaRestSdkServer` (`127.0.0.1:54235`), `GameStateIntegration` (`127.0.0.1:9088`), and `LocalActionWebhookServer` (`127.0.0.1:9089`) bind strictly to loopback (`127.0.0.1`).
- **Webhook CSRF & Token Auth**: `LocalActionWebhookServer` enforces `X-VortiLuma-Token` (auto-generating a 32-hex cryptographic token if unset, verified in constant time), rejects non-localhost `Origin` headers (`403`), and requires `application/json` (`415`).
- **Privacy-Safe Keystroke Ripple**: `KeystrokeInputMonitor` maps only coarse virtual-key coordinates `(u, v)` to canvas ripples — never recording characters, text, or keystroke logs.

## Release & Device Registry Integrity Verification
All official release archives include `SHA256SUMS.txt`. VortiLuma's built-in updater enforces strict SHA-256 verification before staging or applying any update package, and `HardwarePluginSyncService` verifies `index.json` and every device pack in `registry/` against `SHA256SUMS.txt` over HTTPS before loading.

## Reporting a Vulnerability
Please report security issues privately via GitHub Security Advisories at `https://github.com/oscarlosu-lab/VortiLuma/security/advisories`.
