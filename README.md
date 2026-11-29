# FirmwarePro (HIRI)

Firmware para estación de monitoreo técnico-científico basada en ESP32, con adquisición de sensores, GNSS, registro en SD, telemetría HTTP y gestor de archivos por WiFi AP.

## Estado

- Plataforma objetivo: **ESP32 Dev Module** (`esp32:esp32:esp32`)
- Versión de referencia documentada: **Pro V0.0.35**

## Funcionalidades principales

- Lectura de **PMS5003** (PM1/PM2.5/PM10 + T/H según modelo)
- Lectura de **SDS198** (PM100)
- Lectura opcional de **SHT31**
- GNSS por módem SIM7600 (posición, altitud, velocidad, satélites, HDOP)
- Registro en **CSV diario** en tarjeta SD
- Envío HTTP de mediciones a backend
- UI local con OLED + 2 botones
- Modo **WiFi SD** con web manager (upload/download/rename/delete)
- Captive portal DNS para mejor compatibilidad en Windows

## Documentación

- **Manual de Usuario:** `documentacion/MANUAL_USUARIO.md`
- **Manual Técnico:** `documentacion/MANUAL_TECNICO.md`
- **Historial de cambios:** `documentacion/CAMBIOS.md`
- **Guía de desarrollo/versionado:** `documentacion/DEVELOPER_GUIDELINES.md`
- **Estructura de menú:** `documentacion/menu_structure.md`
- **Licencia:** `LICENSE`

## Compilación y carga (Arduino CLI)

### Compilar

```bash
arduino-cli compile --fqbn esp32:esp32:esp32 FirmwarePro.ino
```

### Subir a dispositivo (ejemplo COM5)

```bash
arduino-cli upload -p COM5 --fqbn esp32:esp32:esp32 FirmwarePro.ino
```


## Licenciamiento propuesto — en revisión

El esquema descrito en
[`LICENCIAMIENTO_PROPUESTO.md`](LICENCIAMIENTO_PROPUESTO.md) es una **propuesta
en revisión**. Todavía no constituye una política institucional aprobada ni una
concesión definitiva de licencia. Debe ser validado por las unidades jurídica
y de transferencia tecnológica de la Universidad del Desarrollo antes de su
adopción.

El archivo [`LICENSE`](LICENSE) existente (CC BY-NC 4.0) no se modifica y sigue
vigente mientras la revisión no concluya.

Mientras esa revisión no termine, no debe asumirse que los logos, marcas,
código, documentación o datos de este repositorio pueden reutilizarse bajo las
licencias propuestas.

**Aviso de uso:** los diseños, prototipos, software y firmware de este proyecto
se proporcionan tal como están y sin garantía, conforme a la licencia
aplicable. Su publicación no constituye certificación de seguridad,
rendimiento ni idoneidad para un uso particular. Quien fabrique, modifique,
integre u opere estos materiales fuera de una actividad expresamente
supervisada por C+/UDD debe realizar su propia evaluación técnica, de
seguridad y regulatoria. Este aviso no agrega restricciones a los derechos
concedidos por la licencia abierta.
