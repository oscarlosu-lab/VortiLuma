# VortiLuma v2.3.0 Universal — Manual de Uso (ES)

🌐 **Idioma:** [English](USER_GUIDE_EN.md) | **Español**

---

## 1. Visión general y arquitectura
**VortiLuma v2.3.0 Universal** es un estudio unificado *clean-room* y 100 % independiente de **Iluminación RGB Espacial 2D y Control de Ventiladores** para Windows 10/11 (x64) y Linux (x64), desarrollado en **.NET 10 + Avalonia UI 11**, sin paquetes de plugins con copyright de terceros ni drivers kernel propios sin firmar.

- **1.287 dispositivos USB integrados** en **40 familias de protocolo** + **45 packs `registry/` verificados con SHA-256**
- **225 geometrías ARGB** con coordenadas LED 2D exactas
- **Control unificado de ventiladores**: placa y GPU (`LibreHardwareMonitorLib` + **PawnIO** firmado en Windows, `/sys/class/hwmon` en Linux) + **Hubs USB de refrigeración** (`UsbFanHubBackend`)

---

## 2. Instalación y primer arranque

### Instalador de Windows (Recomendado)
1. Descarga `VortiLuma-Setup-2.3.0-win-x64.exe` y `SHA256SUMS.txt` desde [GitHub Releases](https://github.com/oscarlosu-lab/VortiLuma/releases/latest).
2. Verifica la integridad:
   ```powershell
   Get-FileHash .\VortiLuma-Setup-2.3.0-win-x64.exe -Algorithm SHA256
   ```
3. Ejecuta el instalador (`C:\Program Files\VortiLuma`):
   - Registra una **tarea programada elevada sin avisos UAC** (`VortiLuma_Launch`) para que los sensores PWM de placa y el bus SMBus funcionen automáticamente.
   - Guía la instalación del driver firmado **PawnIO** (`namazso/PawnIO.Setup`) si falta en el sistema.

### Versión Portable ZIP y Linux
- **Windows Portable**: descomprime `VortiLuma-2.3.0-portable-win-x64.zip` y ejecuta `VortiLuma.exe` (iniciar como Administrador si necesitas control PWM de placa/SMBus).
- **Linux**: descomprime `VortiLuma-2.3.0-linux-x64.tar.gz`, instala `packaging/linux/99-vortiluma.rules` (o pulsa **Exportar reglas udev** en **Dispositivos y Drivers**) para acceso `hidraw` sin root y lanza `./VortiLuma` o `./vortiluma-cli`.

---

## 3. Modos de seguridad (Monitor, Control Total, PÁNICO 100 % y BIOS)
- **Monitor (Solo lectura)**: lee temperaturas, RPM y batería sin escribir PWM ni paquetes SMBus/I2C/USB.
- **Control Total**: habilita la iluminación en vivo y el control por curvas de ventiladores.
- **PÁNICO 100 %** *(barra superior)*: fuerza de inmediato todos los ventiladores al **100 % PWM**. También se activa automáticamente ante emergencia térmica (`88 °C` por defecto).
- **Restaurar BIOS** *(abajo a la izquierda)*: devuelve al instante todos los canales controlados (placa, GPU y hubs USB) al control automático del firmware/BIOS. También se ejecuta al salir o ante cualquier fallo.
- **Hardware protegido y coexistencia**: `ProtectedDevices` bloquea pantallas de chasis propietarias (`MARS GAMING`, `0x345F`, `258A:003A`) y cede automáticamente la telemetría LCD si `FoxuMarsDisplay` está abierto.

---

## 4. Panel Principal y Perfiles
- **Mini-vista RGB 2D en vivo**: previsualización en tiempo real de todos los dispositivos y zonas ARGB.
- **Historial Térmico y Flujo (60 s)**: gráfica en vivo de CPU °C, GPU °C y PWM medio %.
- **Perfiles incluidos**:
  - *Iluminación + Ventiladores*: `Balanced Vortex`, `Silent Night`, `Gaming Thermal`, `Full Blast Benchmark`
  - *Solo Ventiladores (sin tocar RGB)*: `Ventiladores: Silencio`, `Ventiladores: Equilibrado`, `Ventiladores: Rendimiento`
- **Cambio automático por juego**: asocia ejecutables `.exe` a perfiles concretos en **Perfiles y Ajustes**.

---

## 5. Lienzo RGB 2D y Catálogo de Geometrías
1. Entra en **Lienzo RGB (2D)** en la barra izquierda.
2. **Arrastra, rota, escala y ajusta a la rejilla** cada dispositivo según la disposición física de tu PC.
3. **División de cabeceras ARGB y 225 Geometrías**:
   - Selecciona una cabecera ARGB, elige un componente del **Catálogo de Geometrías ARGB (225)** (ventiladores, tiras, bloques AIO, cables strimer, depósitos) y pulsa **+Añadir Geometría** para mapear sus coordenadas LED 2D reales.
4. **Localización física**: usa **Pulse ID** o **LED Chase** para hacer parpadear un dispositivo o recorrer sus LEDs uno a uno.
5. **Biblioteca de efectos**: `Solid Color`, `Rainbow Wave`, `Radial Vortex`, `Thermal Reactive`, `Audio FFT`, `Bass Pulse`, `Audio Multiband Zones` (graves, medios y agudos mapeados a los colores 1/2/3), `Screen Ambience`, `Video Ambience (MP4)` (requiere `ffmpeg` del sistema; reproduce `.mp4`/`.webm`/`.mkv`/`.mov`/`.m4v`/`.gif` sobre el lienzo 2D), `Neon Shift`, `Side to Side`, `Keystroke Ripple` (onda reactiva por zona QWERTY sin registrar texto ni pulsaciones), `Game: Health`, `Game: Ammo` y efectos JSON propios (con verificación opcional `SHA256SUMS.txt` y límite de 256 KiB).
6. **Controles de energía y estabilidad** *(Perfiles y Ajustes)*: `Pausar RGB y captura cuando se apaga la pantalla`, `Apagar LEDs limpiamente al cerrar o suspender` y la opción de sesión `Silenciar errores transitorios de sensores hasta reiniciar` (nunca desactiva la liberación a BIOS ni la emergencia térmica al 100 %). Las pantallas OLED secundarias incluyen además desplazamiento periódico de píxeles, dimmer y tinte RGB configurables.

---

## 6. Estudio de Curvas de Ventiladores (8 tipos)
En **Ventiladores** puedes controlar canales de placa, GPU y hubs USB:
- **8 tipos de curva**:
  1. `Graph` (multipunto con interpolación `Linear`, `Smooth`, `Stepped` o `Curved`)
  2. `Linear` (temperatura mín/máx → PWM mín/máx)
  3. `Mix` (`Max`, `Min`, `Average`, `Sum`, `Subtract` — ideal para ventiladores de caja con `Max(CPU, GPU)`)
  4. `Trigger` (histéresis de activación/desactivación por umbrales)
  5. `Sync` (sigue a otro canal con offset fijo o proporcional)
  6. `Flat` (% constante — ideal para bombas AIO)
  7. `AutoTarget` (controlador PI con anti-windup hacia temperatura objetivo)
  8. `Delta` (diferencia térmica `primario - referencia` para bucles líquidos/AIO, con temperatura ambiente de respaldo `25 °C` y fail-safe de 10 s ante pérdida de sensor)
- **Motor endurecido**:
  - **Caché por tick**: las curvas compartidas se evalúan exactamente 1 vez por segundo para que las rampas y los ventiladores duales de GPU vayan sincronizados.
  - **Histéresis direccional asimétrica**: sigue subidas y bajadas continuas sin escalones, filtrando pequeñas oscilaciones.
  - **Debounce de 2 ticks ante calado**: ignora lecturas puntuales `0 RPM` de sensores antes de ajustar `Start % / Stop %`.
  - **Calibrar Start/Stop** y protección **Bomba (mínimo 70 %)**.

---

## 7. Dispositivos, Drivers, Red LAN, Serie y Servidores SDK
En **Dispositivos y Drivers**:
- **RGB USB Universal y Hubs (`HidSharp 2.6.4`)**: 40 familias (ASUS Aura USB, MSI Mystic Light, Gigabyte Fusion 2.0, ASRock Polychrome, Corsair Bragi / Commander CORE / CORE XT / DUO / iCUE LINK / Legacy PRO, Lian Li Uni Hub / Galahad II, NZXT Hue 2 / Smart Device V2 / Kraken, Razer Chroma, Logitech HID++, SteelSeries, HyperX, Wooting, QMK Raw HID, Roccat, Cooler Master, Thermaltake, Aqua Computer, Nollie, Elgato Stream Deck y HID `LampArray` `0x59`).
- **GPU RGB Nativo**: NVIDIA `nvapi64.dll` I2C (incluido Blackwell `0x2B00..0x2FFF` con backoff por dirección) + AMD `atiadlxx.dll` ADL I2C (escrituras flash bloqueadas por `GuardedSmbus`).
- **Placa y RAM SMBus Nativo**: módulos firmados **PawnIO** (`GuardedSmbus` bloquea escrituras SPD EEPROM, DDR4 WP y guardado flash `0xAA`; el sondeo ASUS comprueba PCI SubVendor `0x1043` / fabricante de placa y presencia en solo lectura antes de escribir).
- **Luces Smart (LAN) y Auto-Descubrimiento**: **Escanear LAN** detecta Yeelight, Govee LAN, MagicHome y LIFX; soporta además Nanoleaf, Twinkly, Cololight, Philips Hue REST v2, Lian Li LAN, MSI LAN, LeetDesk, **WLED**, **DDP**, **E1.31 sACN** y **Art-Net 4 (`:6454`)**.
- **Serie / USB-CDC**: Nollie CDC, HYTE CNVS, Adalight/Skydimo, PCDOCK.
- **Servidores SDK y Automatización (solo `127.0.0.1`)**:
  - **OpenRGB SDK v3** (`127.0.0.1:6742`)
  - **Razer Chroma REST SDK** (`127.0.0.1:54235`)
  - **CS2 / Dota 2 GSI** (`127.0.0.1:9088`)
  - **Webhook de Acciones** (`127.0.0.1:9089`, exige cabecera `X-VortiLuma-Token` y `application/json`)

---

## 8. Registro Verificado (`registry/`) y Solicitud de Hardware
1. Al arrancar, VortiLuma detecta los Vendor IDs USB conectados y descarga únicamente los packs **verificados con SHA-256** desde `oscarlosu-lab/VortiLuma` (`registry/`), guardando caché local offline.
2. **Overrides locales**: copia archivos `.json` propios en `%AppData%\VortiLuma\devices\`.
3. **Exportar huella en 1 clic**: pulsa **Exportar huella de hardware (JSON)** en **Dispositivos y Drivers** (sin datos personales: solo VID:PID, Usage Pages HID, IDs PCI y modelo de placa/RAM) y abre un [Hardware Fingerprint Issue](https://github.com/oscarlosu-lab/VortiLuma/issues/new?template=hardware-fingerprint.yml).

---

## 9. Demonio CLI (`vortiluma-cli`), 15 Idiomas y Solución de Problemas
- **Demonio CLI headless (`vortiluma-cli`)**: ejecutable sin dependencias de UI con `--profile <nombre>`, `--config <ruta>`, `--live`, `--monitor-only` (modo seguro por defecto), `--once`, `--list-devices`, `--diagnose`, `--diagnose-json`, `--export-udev <ruta>`, `--version` y `--help`. Ante `SIGTERM`/`SIGINT` apaga LEDs limpiamente y devuelve todos los ventiladores a BIOS/Auto. Plantilla `systemd`: `packaging/linux/vortiluma-cli.service`.
- **Modos de captura avanzados (`Ajustes → Avanzado`)**: elige `Auto`, `Dxgi` (HDR con fallback automático a `Gdi`), `Gdi` o `PipeWire` (`pw-record` / `grim` en Linux) para captura de pantalla y audio.
- **15 idiomas y botón rápido**: traducciones integradas para `en`, `es`, `zh-CN`, `ja`, `ko`, `de`, `fr`, `pt`, `hi`, `ar` (RTL completo), `ru`, `it`, `id`, `tr` y `pl` con autodetección y botón **`EN ↔ Sistema`** siempre visible.
- **Diagnóstico 1-clic Zero-Leak**: pulsa **Diagnóstico 1-clic** en **Dispositivos y Drivers** o **Ajustes** (o ejecuta `vortiluma-cli --diagnose` / `--diagnose-json`) para generar un informe Markdown/JSON de solo lectura con seriales enmascarados y sin rutas/IPs/tokens, copiarlo al portapapeles y abrir un issue pre-rellenado en GitHub.
- **No aparecen sensores PWM de placa o RAM SMBus**: instala **PawnIO** desde **Instalar driver PawnIO firmado** y ejecuta VortiLuma como **Admin**.
- **Conflictos con otro software RGB**: cierra otras suites RGB/ventiladores para evitar competencia por el mismo bus USB o SMBus.
- **Registros de depuración**: activa **Modo debug** en **Dispositivos y Drivers** y abre la carpeta de logs.
- **Actualizaciones en 1 clic**: VortiLuma consulta GitHub Releases y valida `SHA256SUMS.txt` antes de aplicar cualquier actualización bajo tu confirmación.
