# Security Policy

## Hardware & Kernel Driver Safety
- **Zero Custom Unsigned Kernel Drivers**: VortiLuma never ships or installs unsigned `.sys` kernel drivers.
- **Signed Ring-0 Access**: On Windows, hardware monitoring, motherboard PWM fan control, and SMBus RAM lighting rely exclusively on `LibreHardwareMonitorLib` and signed **PawnIO** modules (`namazso/PawnIO.Setup`). On Linux, VortiLuma uses standard kernel `/sys/class/hwmon` sysfs nodes.
- **Guarded SMBus & GPU I2C**: `GuardedSmbus` blocks SPD EEPROM writes (`0x50..0x57`), DDR4 SPD write-protect commands (`0x30..0x35`), and persistent flash-save registers (`0x80A0 = 0xAA`, ASUS `0x0E`, MSI `0x3F`). `NvApiI2cTransport` includes per-address circuit-breaker backoff on I2C errors.
- **User-Space USB HID**: All USB RGB and cooling hub controllers operate strictly in user space via `HidSharp`. Protected chassis displays (`ProtectedDevices`) are never opened.
- **Safe Read-Only Mode & BIOS Failsafe**: VortiLuma supports 1-click **Monitor (Read-Only)** mode (`CanWrite == false`) and automatically returns every controlled PWM channel (motherboard, GPU, and USB cooling hubs) to BIOS/Auto defaults on exit or unhandled exception.

## Release & Device Registry Integrity Verification
All official release archives include `SHA256SUMS.txt`. VortiLuma's built-in updater enforces strict SHA-256 verification before staging or applying any update package, and `HardwarePluginSyncService` verifies `index.json` and every device pack in `registry/` against `SHA256SUMS.txt` over HTTPS before loading.

## Reporting a Vulnerability
Please report security issues privately via GitHub Security Advisories at `https://github.com/oscarlosu-lab/VortiLuma/security/advisories`.
