# Política de Seguridad

## Seguridad de Hardware y Drivers Kernel
- **Cero Drivers Kernel Propios sin Firmar**: VortiLuma no distribuye ni instala drivers `.sys` sin firmar.
- **Acceso Ring-0 Firmado**: En Windows, la telemetría, el control PWM de placa base y el RGB de RAM por SMBus usan exclusivamente `LibreHardwareMonitorLib` y módulos oficiales firmados de **PawnIO** (`namazso/PawnIO.Setup`). En Linux se utiliza la interfaz estándar `/sys/class/hwmon` del kernel.
- **SMBus y GPU I2C Protegidos**: `GuardedSmbus` bloquea escrituras al SPD EEPROM (`0x50..0x57`), comandos DDR4 write-protect (`0x30..0x35`) y registros de guardado en flash (`0x80A0 = 0xAA`, ASUS `0x0E`, MSI `0x3F`). `NvApiI2cTransport` incluye *circuit-breaker/backoff* ante errores I2C.
- **USB HID en Espacio de Usuario**: Todos los controladores USB RGB y hubs de refrigeración operan en espacio de usuario mediante `HidSharp`. Las pantallas de chasis protegidas (`ProtectedDevices`) nunca se abren.
- **Modo Seguro de Solo Lectura y Failsafe BIOS**: VortiLuma ofrece modo **Monitor (Solo Lectura)** en 1 clic y devuelve cada canal PWM controlado (placa, GPU y hubs USB) a BIOS/Auto al salir o ante cualquier excepción.

## Verificación de Integridad en Releases y Catálogo
Cada release oficial publica `SHA256SUMS.txt`. El actualizador integrado exige coincidencia exacta SHA-256 antes de preparar cualquier actualización, y `HardwarePluginSyncService` verifica `index.json` y cada paquete de dispositivos en `registry/` contra `SHA256SUMS.txt` sobre HTTPS antes de cargarlo.

## Reporte de Vulnerabilidades
Comunica cualquier vulnerabilidad de forma privada mediante GitHub Security Advisories en `https://github.com/oscarlosu-lab/VortiLuma/security/advisories`.
