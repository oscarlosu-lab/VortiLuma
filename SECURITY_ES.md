# Política de Seguridad

## Seguridad de Hardware y Drivers Kernel
- **Cero Drivers Kernel Propios Sin Firmar**: VortiLuma nunca incluye ni instala drivers `.sys` sin firmar.
- **Acceso Ring-0 Firmado**: En Windows, la monitorización hardware, el control PWM de placa y la iluminación SMBus de RAM/placa utilizan exclusivamente `LibreHardwareMonitorLib` y módulos firmados **PawnIO** (`namazso/PawnIO.Setup`). En Linux se utilizan los nodos estándar `/sys/class/hwmon`.
- **SMBus e I2C GPU Protegidos**: `GuardedSmbus` bloquea escrituras en EEPROM SPD (`0x50..0x57`), comandos DDR4 SPD write-protect (`0x30..0x35`) y registros flash persistentes (`0x80A0 = 0xAA`, ASUS `0x0E`, MSI `0x3F`) tanto en NVIDIA (`NvApiI2cTransport`) como en AMD (`AmdAdlI2cTransport`), con backoff tipo *circuit-breaker* por dirección. `NativeMotherboardSmbusBackend` valida el SubVendor PCI ASUS (`0x1043`) / fabricante de placa y realiza una sonda en solo lectura antes de escribir.
- **USB HID en Espacio de Usuario y Coexistencia de Pantallas**: Todos los controladores USB RGB y de hubs de refrigeración operan en espacio de usuario mediante `HidSharp`. `ProtectedDevices` bloquea pantallas propietarias del chasis (`MARS GAMING`, `0x345F`, `258A:003A`), aísla VID:PIDs/puertos COM dedicados y cede la telemetría de `DeviceLcdBackend` siempre que `FoxuMarsDisplay` esté activo.
- **Modo Solo Lectura y Restauración BIOS**: Incluye modo **Monitor (Solo lectura)** en 1 clic (`CanWrite == false`), emergencia térmica automática al 100 % y restauración automática a BIOS/Auto de todos los canales PWM al salir o ante excepción.

## Servidores SDK, Webhook y Privacidad de Entrada
- **Solo Loopback**: `OpenRgbSdkServer` (`127.0.0.1:6742`), `ChromaRestSdkServer` (`127.0.0.1:54235`), `GameStateIntegration` (`127.0.0.1:9088`) y `LocalActionWebhookServer` (`127.0.0.1:9089`) escuchan exclusivamente en `127.0.0.1`.
- **Protección CSRF y Token del Webhook**: `LocalActionWebhookServer` exige `X-VortiLuma-Token` (autogenerando un token criptográfico de 32 hex si está vacío, comparado en tiempo constante), rechaza cabeceras `Origin` externas (`403`) y exige `application/json` (`415`).
- **Keystroke Ripple Seguro**: `KeystrokeInputMonitor` proyecta únicamente coordenadas `(u, v)` aproximadas en el lienzo sin registrar caracteres, texto ni logs de teclado.

## Verificación de Integridad (Releases y Registro)
Todas las releases oficiales incluyen `SHA256SUMS.txt`. El actualizador integrado exige verificación SHA-256 antes de preparar o aplicar cualquier paquete, y `HardwarePluginSyncService` verifica `index.json` y cada pack de `registry/` frente a `SHA256SUMS.txt` por HTTPS.

## Reporte de Vulnerabilidades
Comunica cualquier problema de seguridad de forma privada mediante GitHub Security Advisories en `https://github.com/oscarlosu-lab/VortiLuma/security/advisories`.
