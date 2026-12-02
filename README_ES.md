<p align="center">
  <img src="docs/images/hero-banner.png" alt="VortiLuma — Estudio 100% Independiente de RGB Espacial 2D y Curvas de Ventiladores" width="100%">
</p>

# VortiLuma — Estudio Universal de RGB Espacial 2D y Control de Ventiladores

🌐 **Idioma:** [English](README.md) | **Español**

[![Release](https://img.shields.io/github/v/release/oscarlosu-lab/VortiLuma?color=00F0FF&label=release)](https://github.com/oscarlosu-lab/VortiLuma/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/oscarlosu-lab/VortiLuma/total?color=A855F7)](https://github.com/oscarlosu-lab/VortiLuma/releases)
[![Licencia: Non-Commercial](https://img.shields.io/badge/licencia-Non--Commercial-FFB820)](LICENSE)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4)](#descarga-e-instalación)
[![Linux](https://img.shields.io/badge/Linux-x64-FCC624)](#descarga-e-instalación)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4)](#características-principales)
[![Dispositivos](https://img.shields.io/badge/Catálogo-269%2B%20Dispositivos-3EE08F)](#registro-verificado-de-dispositivos)
[![Tests](https://img.shields.io/badge/Tests%20xUnit-138%2F138%20PASS-22C55E)](#verificación)
[![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/oscarlosu)

> **VortiLuma v2.0.0 Universal** es un estudio unificado multiplataforma (Windows y Linux), gratuito para uso personal y *clean-room*, de **Iluminación RGB Espacial 2D y Control de Ventiladores** desarrollado en **.NET 10** y **Avalonia UI 11**. Reemplaza utilidades separadas en una sola app independiente, **sin plugins con copyright de terceros**, **sin drivers kernel propios sin firmar**, con **más de 269 dispositivos integrados**, **sincronización verificada con SHA-256 por huella de hardware**, **RAM SMBus con PawnIO**, **GPU I2C por NVAPI** y **control PWM de hubs USB**.

---

## Descarga e Instalación

1. Ve a la **[Última Release](https://github.com/oscarlosu-lab/VortiLuma/releases/latest)** y descarga **`VortiLuma-Setup-2.0.0-win-x64.exe`** (o **`VortiLuma-2.0.0-portable-win-x64.zip`**).
2. Comprueba la integridad contra **`SHA256SUMS.txt`** (el actualizador integrado en 1 clic también lo exige automáticamente):
   ```powershell
   Get-FileHash .\VortiLuma-Setup-2.0.0-win-x64.exe -Algorithm SHA256
   ```
3. Ejecuta el instalador — instala en `C:\Program Files\VortiLuma`, registra el inicio automático sin avisos UAC y te guía para instalar el driver firmado **PawnIO** (`namazso/PawnIO.Setup`) si hace falta para sensores de placa y RGB de RAM por SMBus.

**Requisitos:** Windows 10/11 x64 o Linux x64 (runtime autocontenido incluido — no requiere instalar `.NET` aparte).

---

## ¿Por qué VortiLuma?

| | Apps separadas de RGB + Fans | **VortiLuma v2.0.0** |
|---|---|---|
| Lienzo RGB 2D + Curvas de Ventiladores | No | **Sí (Estudio Avalonia a 60 FPS)** |
| Uso personal | Planes de pago / funciones bloqueadas | **100 % Gratis (Non-Commercial)** |
| Fans de Hubs USB + RGB en el mismo handle | Suele fallar o ir separado | **Sí (`UsbFanHubBackend` + `HidSharp`)** |
| RAM SMBus y GPU I2C nativos | Variable | **Sí (PawnIO firmado + NVAPI + `GuardedSmbus`)** |
| Restauración automática a BIOS al salir | No siempre | **Sí (Failsafe BIOS/Auto garantizado)** |
| Catálogo libre de copyright ajeno | Paquetes propietarios | **269+ entradas factuales + `registry/`** |
| Verificación automatizada | — | **138/138 tests xUnit + Releases SHA-256** |

---

## Características Principales

- **Canvas Espacial 2D + Identificador por Pulsos**: posiciona, rota, escala, divide headers ARGB en componentes individuales y localiza dispositivos físicos al instante con `Pulse ID` o `LED Chase` a 60 FPS.
- **RGB USB Universal y Hubs de Refrigeración (`HidSharp 2.6.4`)**: controladores nativos en espacio de usuario para **ASUS Aura USB** (detección por tabla de configuración), **MSI Mystic Light**, **Gigabyte RGB Fusion 2.0**, **ASRock Polychrome**, **Corsair Bragi / Commander CORE / CORE XT / DUO / iCUE LINK**, **Corsair Legacy / Commander PRO / Lighting Node**, **Lian Li Uni Hub**, **NZXT Hue 2 / Smart Device V2 / Kraken**, **Razer Chroma**, **Logitech HID++ 2.0**, **SteelSeries**, **HyperX**, **INSTANT** y **Windows Dynamic Lighting (`HID LampArray`)**.
- **RAM SMBus y GPU I2C Nativos**:
  - **RAM (`NativeRamRgbBackend`)**: módulos firmados **PawnIO** (`SmbusI801`, `SmbusIntelSkylakeIMC`, `SmbusPIIX4`, `SmbusNCT6793`) con `GuardedSmbus` (escrituras al SPD EEPROM, protección DDR4 y guardado en flash bloqueados) para **Corsair Vengeance Pro/SL/Dominator**, **ENE Aura (G.Skill/TeamGroup/XPG)**, **Kingston Fury**, **Crucial Ballistix** y **Patriot Viper**.
  - **GPU (`NativeGpuRgbBackend`)**: I2C oficial por `nvapi64.dll` con *circuit-breaker/backoff* por dirección para **ASUS, MSI, Gigabyte, EVGA, Zotac, PNY, Palit y Gainward**.
- **Control Completo de Ventiladores (Placa + GPU + Hubs USB)**: `LibreHardwareMonitorLib 0.9.6` (PawnIO, `IsMemoryEnabled = false`) en Windows + `hwmon` en Linux + **puente USB (`UsbFanHubBackend`)**, 7 tipos de curva, importador FanControl, auto-calibración, `PÁNICO 100%` y restauración automática a BIOS/Auto al salir.
- **Efectos Pro Gratis, Game State Integration y Room RGB**: **Screen Ambience**, **Audio FFT Visualizer & Bass Pulse**, integración CS2/Dota 2 (`127.0.0.1:9088`), efectos JSON propios, **WLED**, **Govee LAN** y **DDP / E1.31 sACN**.

---

## Registro Verificado de Dispositivos

- **`registry/` (`index.json` + `SHA256SUMS.txt` + `packs/*.json`)**: VortiLuma detecta los Vendor IDs USB conectados al arrancar y descarga únicamente los paquetes JSON verificados con SHA-256 desde `oscarlosu-lab/VortiLuma`, manteniendo caché offline automática.
- **Overrides locales de usuario**: suelta cualquier `.json` propio en `%AppData%\VortiLuma\devices\` para añadir o ajustar dispositivos al instante sin esperar a una nueva release.
- **Solicitar soporte para hardware nuevo (1 clic)**: pulsa **Exportar huella de hardware (JSON)** en la pestaña **Hardware** (sin datos personales: solo VID:PID, usage pages HID, IDs PCI y modelos de placa/RAM) y abre un [Issue de Huella de Hardware](https://github.com/oscarlosu-lab/VortiLuma/issues/new?template=hardware-fingerprint.yml).

---

## Verificación

- **138/138** pruebas unitarias xUnit superadas (`dotnet test -c Release`).
- Todos los instaladores y paquetes de `registry/` están verificados por **SHA-256** (`SHA256SUMS.txt`).
- Política de seguridad de hardware en [SECURITY_ES.md](SECURITY_ES.md).

## Mención Especial

> Dedicado a mi amigo y hermano **Blaserd**, quien inspiró la idea original que dio vida a **VortiLuma**.

## Licencia y Apoyo

- Licencia **Non-Commercial Source-Available con atribución obligatoria** ([LICENSE](LICENSE)) — gratis para uso personal, educativo y código abierto no comercial; prohibido su uso comercial sin autorización escrita de **oscarlosu-lab**.
- Atribuciones de terceros: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) · Hoja de ruta: [ROADMAP.md](ROADMAP.md) · Cambios: [CHANGELOG.md](CHANGELOG.md).
- Apoya el desarrollo en [Ko-fi](https://ko-fi.com/oscarlosu).
