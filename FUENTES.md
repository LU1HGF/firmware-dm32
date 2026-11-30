# Fuentes originales

Los seis archivos originales fueron aportados por el usuario y se conservaron en la Biblioteca personal de ChatGPT bajo:

`/Radios-Mods/DM32UV-Firmware-Originales/`

También existe un ZIP de respaldo consolidado con inventario y sumas SHA-256. Los nombres de abajo identifican exactamente las fuentes usadas en la auditoría previa.

| Fuente | Archivo original | Función en el análisis | Estado |
|---|---|---|---|
| Firmware comunitario base | `DM-32UV-main.zip` | Referencia del firmware y CPS original comunitario M7OCM | Archivado; revisar licencia y base |
| Integración NXDN/P25 | `DM32-nxdn-p25-main(1).zip` | Candidato principal de integración; basado en RadioFoundry y parches `integration/current/base.patch` | Candidato principal; requiere auditoría y compilación |
| Mayhem | `DM32Mayhem-main.zip` | SSTV RX/TX y RTTY RX/TX | Funciones identificadas; adaptación pendiente |
| OpenDMR | `OpenDMR-develop.zip` | Referencia de AM/USB/LSB RX | Solo RX SSB/AM según auditoría previa; revisar condiciones de licencia |
| RadioFoundry | `RadioFoundry-main.zip` | GPS, APRS, AM RX, TLE, satélites y Doppler | Referencia principal de esas funciones |
| Documentación | `dm32-info-main.zip` | Especificaciones, firmware y revisiones de hardware | Fuente documental; confirmar contra unidad física |

## Ubicación y respaldo

- Biblioteca: `/Radios-Mods/DM32UV-Firmware-Originales/`
- Respaldo consolidado: `DM32UV_Firmware_Originales_BACKUP_2026-11-29.zip`
- SHA-256 del ZIP consolidado: `fa7d401492766a2cb7b49376af53c97127d1139b2bbdeb7e656d1337a51c0b01`

Los ZIP originales no se duplican todavía dentro de este repositorio para evitar inflar el historial Git y porque contienen árboles upstream completos. La procedencia queda documentada aquí; el código integrado deberá incorporarse por componentes y con sus avisos de licencia.

## Notas de interpretación

- Una casilla/feature habilitada en una matriz de compilación no demuestra por sí sola funcionamiento real en RF.
- Los resultados host de pruebas SSTV/RTTY no equivalen a validación sobre el transceptor.
- La matriz de funciones debe distinguir implementación encontrada, integración, compilación y prueba real.
