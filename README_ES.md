<p align="center">
  <img src="docs/images/hero-banner.png" alt="VortiLuma — Estudio 100% Independiente de RGB Espacial 2D y Control de Ventiladores" width="100%">
</p>

# VortiLuma — Estudio Independiente de RGB Espacial 2D y Control de Ventiladores

🌐 **Idioma:** [English](README.md) | **Español** · 📖 **[User Guide (EN)](docs/USER_GUIDE_EN.md)** | **[Manual de Uso (ES)](docs/USER_GUIDE_ES.md)**

[![Release](https://img.shields.io/github/v/release/oscarlosu-lab/VortiLuma?color=00F0FF&label=release)](https://github.com/oscarlosu-lab/VortiLuma/releases/latest)
[![Descargas](https://img.shields.io/github/downloads/oscarlosu-lab/VortiLuma/total?style=flat-square&logo=github&color=A855F7&label=Descargas)](https://github.com/oscarlosu-lab/VortiLuma/releases)
[![Licencia: No Comercial](https://img.shields.io/badge/licencia-No--Comercial-FFB820)](LICENSE)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4)](#descarga-e-instalación)
[![Linux](https://img.shields.io/badge/Linux-x64-FCC624)](#descarga-e-instalación)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4)](#características-principales)
[![Dispositivos](https://img.shields.io/badge/Cat%C3%A1logo-1287%20Dispositivos-3EE08F)](#registro-de-dispositivos-verificado)
[![Tests](https://img.shields.io/badge/Tests%20xUnit-312%2F312%20PASS-22C55E)](#verificación)
[![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/oscarlosu)

> **VortiLuma v2.3.0 Universal** es un estudio unificado multiplataforma (Windows y Linux), gratuito para uso personal y *clean-room*, de **Iluminación RGB Espacial 2D y Control de Ventiladores** desarrollado en **.NET 10** y **Avalonia UI 11**. Reemplaza utilidades separadas en una sola app independiente, **sin plugins con copyright de terceros**, **sin drivers kernel propios sin firmar**, con **1.287 dispositivos USB integrados en 40 familias**, **45 packs `registry/` verificados con SHA-256**, **225 geometrías ARGB**, **captura DXGI HDR y PipeWire**, **demonio headless `vortiluma-cli` + reglas `udev`**, **15 idiomas (incl. árabe RTL)**, **diagnóstico 1-clic Zero-Leak**, **Serial/CDC + 10 protocolos LAN + Art-Net + Auto-Descubrimiento**, **servidores OpenRGB SDK v3 y Razer Chroma REST SDK**, **Placa/RAM SMBus con PawnIO**, **GPU I2C NVIDIA NVAPI (incl. Blackwell) + AMD ADL**, **telemetría LCD WinUSB/Serie con protección OLED**, **vídeo MP4/WebM en canvas y audio multibanda**, **batería inalámbrica** y **control PWM de hubs USB/AIO**.

---

## Capturas de pantalla

| Panel Principal | Lienzo RGB Espacial 2D |
|---|---|
| ![Dashboard](docs/images/screenshot-dashboard.png) | ![Lienzo RGB](docs/images/screenshot-canvas.png) |

| Estudio de Ventiladores | Dispositivos, Drivers y Registro |
|---|---|
| ![Ventiladores](docs/images/screenshot-fans.png) | ![Hardware](docs/images/screenshot-hardware.png) |

---

## Descarga e Instalación

1. Ve a la **[Última Release](https://github.com/oscarlosu-lab/VortiLuma/releases/latest)** y descarga **`VortiLuma-Setup-2.3.0-win-x64.exe`** (o **`VortiLuma-2.3.0-portable-win-x64.zip`**).
2. Verifica la integridad con **`SHA256SUMS.txt`** (también comprobado automáticamente por el actualizador en 1 clic):
   ```powershell
   Get-FileHash .\VortiLuma-Setup-2.3.0-win-x64.exe -Algorithm SHA256
   ```
3. Ejecuta el instalador — instala VortiLuma en `C:\Program Files\VortiLuma`, registra el inicio automático sin avisos UAC y te guía para instalar el driver firmado **PawnIO** (`namazso/PawnIO.Setup`) si hace falta para sensores de placa y RAM/placa SMBus.

**Requisitos:** Windows 10/11 x64 o Linux x64 (runtime autocontenido incluido — no requiere instalar `.NET`). Consulta el **[Manual de Uso (ES)](docs/USER_GUIDE_ES.md)** o la **[User Guide (EN)](docs/USER_GUIDE_EN.md)**.

---

## ¿Por qué VortiLuma?

| | Apps separadas de RGB + Fans | **VortiLuma v2.3.0** |
|---|---|---|
| Lienzo RGB 2D + Curvas de Fans unificados | No | **Sí (Estudio Avalonia 60 FPS + 225 Geometrías)** |
| Uso personal | Planes de pago / efectos bloqueados | **100 % Gratis (Uso No Comercial)** |
| Fans + RGB de Hubs USB en el mismo controlador | A menudo rotos o divididos | **Sí (`UsbFanHubBackend` + `HidSharp` + Hubs AIO)** |
| RAM/Placa SMBus y GPU I2C nativos | Variable | **Sí (PawnIO firmado + NVIDIA Blackwell + AMD ADL I2C)** |
| LAN, Serie/CDC y Servidores SDK de juegos | Limitado | **Sí (10 LAN + Art-Net/DDP/sACN + OpenRGB v3/Chroma/Webhook)** |
| Catálogo hardware limpio de copyright | Packs propietarios | **1.287 entradas *clean-room* (40 familias / 45 packs `registry/`)** |
| Verificación automatizada | — | **312/312 Tests xUnit + Releases SHA-256** |

---

## Características Principales

- **Lienzo Espacial 2D y Pulse Identify**: coloca, rota, escala y divide cabeceras ARGB en componentes individuales con **225 geometrías LED 2D exactas**, y localiza hardware físico al instante con `Pulse ID` o `LED Chase` a 60 FPS.
- **RGB USB Universal y Hubs de Refrigeración (`HidSharp 2.6.4`)**: controladores nativos en espacio de usuario para **ASUS Aura USB**, **MSI Mystic Light**, **Gigabyte RGB Fusion 2.0**, **ASRock Polychrome**, **Corsair Bragi / Commander CORE / CORE XT / DUO / iCUE LINK**, **Corsair Legacy / Commander PRO / Lighting Node**, **Lian Li Uni Hub / Galahad II**, **NZXT Hue 2 / Smart Device V2 / Kraken**, **Razer Chroma**, **Logitech HID++ 2.0**, **SteelSeries**, **HyperX**, **Wooting**, **QMK Raw HID**, **Roccat**, **Cooler Master**, **Thermaltake**, **Aqua Computer**, **Nollie**, **Elgato Stream Deck** (teclas BMP) y **Windows Dynamic Lighting (`HID LampArray 0x59`)**.
- **Placa, RAM SMBus y GPU I2C Nativos**:
  - **RAM y Placa (`NativeRamRgbBackend` y `NativeMotherboardSmbusBackend`)**: módulos **PawnIO** firmados con `GuardedSmbus` (escrituras SPD EEPROM, DDR4 WP y guardado flash bloqueados; guardia SubVendor ASUS + presencia en solo lectura) para **Corsair Vengeance Pro/SL/Dominator/Titanium (bloques de 35 bytes)**, **ENE Aura (G.Skill/TeamGroup/XPG)**, **Kingston Fury**, **Crucial Ballistix**, **Patriot Viper** y placas ASUS SMBus.
  - **GPU (`NativeGpuRgbBackend`)**: NVIDIA `nvapi64.dll` I2C (incl. Blackwell `0x2B00..0x2FFF`) + AMD `atiadlxx.dll` ADL I2C (`AmdAdlI2cTransport` con contexto compartido seguro y backoff por dirección) para **ASUS, MSI, Gigabyte, EVGA, Zotac, PNY, Palit, Gainward, Colorful, ASRock, Lenovo, Sapphire, PowerColor y XFX**.
- **Estudio de Curvas de Ventiladores Endurecido**: `LibreHardwareMonitorLib 0.9.6` (PawnIO, `IsMemoryEnabled = false`) en Windows + `hwmon` en Linux + **puente USB (`UsbFanHubBackend`)**, 8 tipos de curva (incluida **`Delta`** de diferencia agua-aire), caché por tick, histéresis direccional asimétrica, anti-windup PI en `AutoTarget`, debounce de 2 ticks ante calado, filtro anti-picos tras reanudación, importación de FanControl, `PÁNICO 100%` y restauración automática a BIOS al salir.
- **Efectos Pro, Captura, CLI Headless, 15 Idiomas y Diagnóstico**: captura **Windows DXGI Desktop Duplication (HDR)** y **Linux PipeWire / `grim`**, **Audio FFT y Bass Pulse**, **Keystroke Ripple** (seguro y privado), **Neon Shift**, **Side to Side**, **demonio `vortiluma-cli`** + `99-vortiluma.rules` / `systemd`, **15 idiomas** (incl. árabe RTL + botón `EN ↔ Sistema`), **diagnóstico 1-clic Zero-Leak**, CS2/Dota 2 GSI (`127.0.0.1:9088`), **OpenRGB SDK v3 (`:6742`)**, **Razer Chroma REST SDK (`:54235`)**, **Webhook de Acciones (`:9089`, protegido con token y anti-CSRF)**, **batería inalámbrica**, **telemetría LCD WinUSB/Serie** (con coexistencia en 5 capas para `FoxuMarsDisplay`), **Serie/CDC**, **10 protocolos LAN + Auto-Descubrimiento** y **WLED / DDP / E1.31 sACN / Art-Net 4**.

---

## Registro de Dispositivos Verificado

- **`registry/` (`index.json` + `SHA256SUMS.txt` + `45 packs/*.json`)**: VortiLuma detecta los Vendor IDs USB conectados al arrancar y descarga únicamente los packs JSON verificados con SHA-256 desde `oscarlosu-lab/VortiLuma`, manteniendo caché offline automática.
- **Overrides Locales**: coloca archivos `.json` propios en `%AppData%\VortiLuma\devices\` para añadir o sobrescribir cualquier dispositivo al instante sin esperar a una nueva versión.
- **Solicitar Soporte para Nuevo Hardware (1 Clic)**: pulsa **Exportar huella de hardware (JSON)** en **Dispositivos y Drivers** (sin datos privados: solo VID:PID, Usage Pages HID, IDs PCI y modelo de placa/RAM — cero números de serie ni usuarios) y abre un [Hardware Fingerprint Issue](https://github.com/oscarlosu-lab/VortiLuma/issues/new?template=hardware-fingerprint.yml).

---

## Verificación

- **312/312** pruebas unitarias xUnit superadas (`dotnet test -c Release`).
- Archivos de release y cada pack de `registry/` verificados mediante **SHA-256** (`SHA256SUMS.txt`).
- Políticas de seguridad hardware documentadas en [SECURITY_ES.md](SECURITY_ES.md).

## 🙏 Credits

- **[FanControl](https://github.com/Rem0o/FanControl.Releases)** (`Rem0o`) — inspiración conceptual para curvas de diferencia térmica (`Delta`) y compatibilidad de importación de curvas FanControl.
- **[OpenRGB](https://gitlab.com/CalcProgrammer1/OpenRGB)** — convenciones del formato de reglas Linux `udev` (`hidraw`/`uaccess`) y documentación abierta de hardware.
- **[PawnIO](https://github.com/namazso/PawnIO.Setup)** (`namazso`) — driver Ring-0 oficial firmado y módulos SMBus (`PawnIO.Modules`).
- **[LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor)** y **[HidSharp](https://www.zer7.com/software/hidsharp)** — bases multiplataforma de telemetría y transporte HID.

## Mención Especial

> Dedicado a mi amigo y hermano **Blaserd**, quien inspiró la idea original que dio vida a **VortiLuma**.

## Licencia y Soporte

- Publicado bajo la **Licencia No Comercial con Código Disponible y Atribución Obligatoria** ([LICENSE](LICENSE)) — gratuita para uso personal, educativo y proyectos abiertos no comerciales; prohibido el uso comercial sin permiso escrito de **oscarlosu-lab**.
- Atribuciones de terceros: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) · Hoja de ruta: [ROADMAP.md](ROADMAP.md) · Historial: [CHANGELOG.md](CHANGELOG.md).
- Apoya el desarrollo en [Ko-fi](https://ko-fi.com/oscarlosu).
