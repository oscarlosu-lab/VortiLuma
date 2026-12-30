# VortiLuma v2.3.0 Universal — User Guide (EN)

🌐 **Language:** **English** | [Español](USER_GUIDE_ES.md)

---

## 1. Overview & Architecture
**VortiLuma v2.3.0 Universal** is a 100% standalone, clean-room **2D Spatial RGB + Fan Curve Control Studio** for Windows 10/11 (x64) and Linux (x64). It runs in **.NET 10 + Avalonia UI 11** with zero third-party copyrighted plugin packs and zero unsigned custom kernel drivers.

- **1,287 built-in USB devices** across **40 clean-room protocol families** + **45 SHA-256 verified `registry/` packs**
- **225 ARGB component geometries** with exact 2D LED coordinate mapping
- **Unified Fan Control**: Motherboard & GPU (`LibreHardwareMonitorLib` + signed **PawnIO** on Windows, `/sys/class/hwmon` on Linux) + **USB Cooling Hubs** (`UsbFanHubBackend`)

---

## 2. Installation & First Launch

### Windows Installer (Recommended)
1. Download `VortiLuma-Setup-2.3.0-win-x64.exe` and `SHA256SUMS.txt` from [GitHub Releases](https://github.com/oscarlosu-lab/VortiLuma/releases/latest).
2. Verify integrity:
   ```powershell
   Get-FileHash .\VortiLuma-Setup-2.3.0-win-x64.exe -Algorithm SHA256
   ```
3. Run the installer (`C:\Program Files\VortiLuma`):
   - Registers a **zero-UAC elevated scheduled task** (`VortiLuma_Launch`) so motherboard PWM sensors and SMBus RAM/Motherboard RGB work seamlessly without UAC prompts.
   - Guides installation of the signed **PawnIO** driver (`namazso/PawnIO.Setup`) if not already present.

### Portable ZIP & Linux
- **Windows Portable**: extract `VortiLuma-2.3.0-portable-win-x64.zip` and run `VortiLuma.exe` (elevate once if controlling motherboard PWM/SMBus).
- **Linux**: extract `VortiLuma-2.3.0-linux-x64.tar.gz`, install `packaging/linux/99-vortiluma.rules` (or click **Export udev Rules** in **Devices & Drivers**) for non-root `hidraw` access, and launch `./VortiLuma` or `./vortiluma-cli`.

---

## 3. Hardware Safety Modes (Read-Only, Full Control, PANIC & BIOS Failsafe)
- **Monitor (Read-Only)**: reads temperatures, RPMs, and battery status without writing PWM or SMBus/I2C/USB packets.
- **Full Control**: activates live RGB rendering and software fan curve control.
- **PANIC 100%** *(top bar)*: immediately forces all controlled fan channels to **100% PWM**. Also triggers automatically if CPU/GPU crosses the **Thermal Emergency** threshold (`88 °C` by default).
- **Restore BIOS Fans** *(bottom-left)*: immediately returns every controlled channel (motherboard, GPU, and USB hubs) to BIOS/driver Auto control. Also executes automatically on app exit or unhandled exception.
- **Protected Hardware & Coexistence**: `ProtectedDevices` strictly blocks proprietary chassis sensor displays (`MARS GAMING`, `0x345F`, `258A:003A`) and yields LCD telemetry automatically whenever `FoxuMarsDisplay` is running.

---

## 4. Dashboard & Profiles
- **Live 2D RGB Mini-Preview**: real-time preview of all canvas devices and ARGB zones.
- **Thermal & Airflow History (60s)**: live CPU °C, GPU °C, and average PWM % chart.
- **Built-in Profiles**:
  - *Lighting + Fans*: `Balanced Vortex`, `Silent Night`, `Gaming Thermal`, `Full Blast Benchmark`
  - *Fans Only (RGB untouched)*: `Ventiladores: Silencio`, `Ventiladores: Equilibrado`, `Ventiladores: Rendimiento`
- **Auto Profile Switching**: bind any game `.exe` to a profile in **Profiles & Settings**.

---

## 5. 2D Spatial RGB Canvas & Component Geometries
1. Open **RGB Canvas (2D)** from the left sidebar.
2. **Drag, Rotate, Scale & Snap** each controller onto your PC's physical layout.
3. **ARGB Header Splitting & 225 Geometries**:
   - Select a motherboard/hub ARGB header, choose a component from **Component Geometry Catalog (225)** (fans, strips, AIO blocks, strimer cables, reservoirs), and click **+Add Geometry** to map exact 2D LED coordinates.
4. **Hardware Location**: click **Pulse ID** or **LED Chase** to flash a physical device or walk its LEDs one by one.
5. **Effects Library**: `Solid Color`, `Rainbow Wave`, `Radial Vortex`, `Thermal Reactive`, `Audio FFT`, `Bass Pulse`, `Audio Multiband Zones` (Bass/Mids/Treble mapped to palette colors 1/2/3), `Screen Ambience`, `Video Ambience (MP4)` (requires system `ffmpeg`, plays `.mp4`/`.webm`/`.mkv`/`.mov`/`.m4v`/`.gif` mapped onto the 2D canvas), `Neon Shift`, `Side to Side`, `Keystroke Ripple` (privacy-safe QWERTY zone ripple — zero keystroke logging), `Game: Health`, `Game: Ammo`, and custom JSON effects (with optional `SHA256SUMS.txt` manifest verification and 256 KiB cap).
6. **Power & Stability Controls** *(Profiles & Settings)*: `Pause RGB & capture when display turns off`, `Blackout LEDs cleanly on exit or suspend`, and session-only `Silence transient sensor errors until restart` (never disables BIOS fan releases or thermal emergency overrides). OLED secondary screens also include configurable periodic pixel shift, brightness dimmer, and RGB tint.

---

## 6. Fan Curve Studio (8 Curve Types)
Open **Fan Control** to configure motherboard, GPU, and USB hub channels:
- **8 Curve Types**:
  1. `Graph` (multi-point with `Linear`, `Smooth`, `Stepped`, or `Curved` power strength)
  2. `Linear` (min/max temp → min/max PWM)
  3. `Mix` (`Max`, `Min`, `Average`, `Sum`, `Subtract` across multiple curves — ideal for Case Fans = `Max(CPU, GPU)`)
  4. `Trigger` (idle/load latch with separate on/off thresholds)
  5. `Sync` (follow another channel with fixed or proportional offset)
  6. `Flat` (constant % — ideal for AIO pumps)
  7. `AutoTarget` (PI controller with anti-windup holding a target temperature)
  8. `Delta` (temperature-difference `primary - reference` curve for custom loops/AIOs with configurable ambient fallback `25 °C` and 10 s lost-sensor fail-safe)
- **Signal Conditioning**:
  - **Per-Tick Memoization**: shared curves (e.g., `fans-gpu` across dual GPU fans + `Mix` case fans) evaluate strictly once per second so ramp limits stay exact.
  - **Directional Asymmetric Hysteresis**: tracks monotonic heat-up/cooldown smoothly while rejecting small temperature oscillations.
  - **2-Tick Stall Debounce**: ignores single transient `0 RPM` sensor glitches before adjusting `Start % / Stop %` thresholds.
  - **Calibrate Start/Stop** & **Pump (70% minimum)** protection.

---

## 7. Devices, Drivers, LAN, Serial & SDK Servers
Open **Devices & Drivers**:
- **Universal USB RGB + Fan Hubs (`HidSharp 2.6.4`)**: 40 families including ASUS Aura USB, MSI Mystic Light, Gigabyte Fusion 2.0, ASRock Polychrome, Corsair Bragi / Commander CORE / CORE XT / DUO / iCUE LINK / Legacy PRO, Lian Li Uni Hub / Galahad II, NZXT Hue 2 / Smart Device V2 / Kraken, Razer Chroma, Logitech HID++, SteelSeries, HyperX, Wooting, QMK Raw HID, Roccat, Cooler Master, Thermaltake, Aqua Computer, Nollie, Elgato Stream Deck, and HID `LampArray` (`0x59`).
- **Native GPU RGB**: NVIDIA `nvapi64.dll` I2C (including Blackwell `0x2B00..0x2FFF` and circuit-breaker backoff) + AMD `atiadlxx.dll` ADL I2C (`GuardedSmbus` flash writes blocked).
- **Native Motherboard & RAM SMBus**: signed PawnIO modules (`GuardedSmbus` blocks SPD EEPROM, DDR4 WP, and flash-save `0xAA`; ASUS motherboard probe validates PCI SubVendor `0x1043` / `BaseBoardManufacturer` + read-only presence before writing).
- **Smart Lights (LAN) & Discovery**: `Scan LAN` auto-discovers Yeelight, Govee LAN, MagicHome, and LIFX; also supports Nanoleaf, Twinkly, Cololight, Philips Hue REST v2, Lian Li LAN, MSI LAN, LeetDesk, plus **WLED**, **DDP**, **E1.31 sACN**, and **Art-Net 4 (`:6454`)**.
- **Serial / USB-CDC**: Nollie CDC, HYTE CNVS, Adalight/Skydimo, PCDOCK.
- **Game & Automation Servers (Loopback `127.0.0.1` Only)**:
  - **OpenRGB SDK v3 Server** (`127.0.0.1:6742`)
  - **Razer Chroma REST SDK Server** (`127.0.0.1:54235`, `CHROMA_STATIC`, `CHROMA_CUSTOM`, `CHROMA_CUSTOM2`, `CHROMA_CUSTOM_KEY`)
  - **CS2 / Dota 2 GSI** (`127.0.0.1:9088`)
  - **Local Action Webhook** (`127.0.0.1:9089`, requires `X-VortiLuma-Token` + `application/json`, rejects foreign `Origin`)

---

## 8. Verified Device Registry (`registry/`) & Requesting Hardware
1. On startup, VortiLuma inspects connected USB Vendor IDs and downloads only matching **SHA-256 verified** packs from `oscarlosu-lab/VortiLuma` (`registry/`), keeping a local offline cache.
2. **Local Overrides**: place custom `.json` descriptors into `%AppData%\VortiLuma\devices\`.
3. **1-Click Fingerprint Export**: click **Export Hardware Fingerprint (JSON)** in **Devices & Drivers** (privacy-safe: only VID:PID, HID usage pages, PCI IDs, and board/RAM models — zero serials or usernames) and submit via [Hardware Fingerprint Issue](https://github.com/oscarlosu-lab/VortiLuma/issues/new?template=hardware-fingerprint.yml).

---

## 9. Headless CLI Daemon (`vortiluma-cli`), 15 Languages & Troubleshooting
- **Headless CLI Daemon (`vortiluma-cli`)**: zero-UI-dependency daemon supporting `--profile <name>`, `--config <path>`, `--live`, `--monitor-only` (default safe mode), `--once`, `--list-devices`, `--diagnose`, `--diagnose-json`, `--export-udev <path>`, `--version`, and `--help`. On `SIGTERM`/`SIGINT`, it cleanly blacks out LEDs (if enabled) and returns all fans to BIOS/Auto. Linux `systemd` template: `packaging/linux/vortiluma-cli.service`.
- **Advanced Capture Modes (`Settings → Advanced`)**: choose `Auto`, `Dxgi` (HDR tone-mapping with automatic `Gdi` fallback), `Gdi`, or `PipeWire` (`pw-record` / `grim` on Linux) for screen and audio capture.
- **15 Languages & Quick Toggle**: VortiLuma ships embedded translations for `en`, `es`, `zh-CN`, `ja`, `ko`, `de`, `fr`, `pt`, `hi`, `ar` (full RTL), `ru`, `it`, `id`, `tr`, and `pl` with system auto-detection and an always-visible **`EN ↔ System`** quick toggle button.
- **1-Click Zero-Leak Diagnostics**: click **1-Click Diagnostics** in **Devices & Drivers** or **Settings** (or run `vortiluma-cli --diagnose` / `--diagnose-json`) to generate a read-only Markdown/JSON report with masked serials and zero local paths/IPs/tokens, copy it to clipboard, and open a pre-filled GitHub Issue.
- **Motherboard PWM or SMBus RAM not detected**: ensure **PawnIO** is installed (**Install Signed PawnIO Driver** in **Devices & Drivers**) and VortiLuma is running elevated (**Admin**).
- **Another RGB app is open**: close conflicting third-party RGB/fan suites so USB/SMBus handles do not contend.
- **Debug logs**: enable **Debug mode** in **Devices & Drivers** and click **Open log folder**.
- **1-Click Updates**: VortiLuma checks GitHub Releases and verifies `SHA256SUMS.txt` before staging any update under your confirmation.
