# Hardware — datos pendientes de confirmación física

## Identificación necesaria

Antes de compilar o instalar una imagen para el equipo, registrar:
- Modelo comercial exacto y variante GPS/no GPS.
- Revisión de PCB/placa y etiquetas internas.
- Identificador/revisión del SoC y transceptor RF.
- Capacidad y disposición de las memorias SPI flash.
- Módulo GPS instalado y cableado.
- Versión del bootloader/firmware original.
- Método de lectura y restauración de memorias.

## Datos documentados por las fuentes

Los archivos de documentación analizados indican:
- SoC de la familia HR_C7000.
- Transceptor RF indicado como FD6818 en la documentación de RadioFoundry.
- Pantalla 240 × 320, 16 colores.
- GPS documentado como ATGM336H (GPS + BeiDou).
- NMEA 9600 8N1 por UART1.
- Control de alimentación GPS por GPIO documentado como 0x2C (nivel bajo = encendido).
- El documento dm32-info enumera revisiones de hardware como DM32.01.*, DM32.NRF.* y DM32.00.*.

Estos datos son referencias documentales, no confirmación de la unidad física del usuario. No inferir la revisión del hardware solo por el número de serie o por el modelo DP570UV.

## SSB

Antes de portar el código OpenDMR:
- Verificar si la placa usa FD6818, FD6818B u otra variante.
- Verificar que el controlador/driver corresponda a esa revisión.
- SSB es solo RX en la fuente analizada.
- SSB/AM no debe habilitar TX.
- El alcance del proyecto para SSB es VHF/UHF, no HF.

## Registro de la unidad

Completar aquí cuando se inspeccione físicamente:

| Campo | Valor |
|---|---|
| Modelo/variante | Pendiente |
| Revisión PCB | Pendiente |
| SoC | Pendiente |
| Transceptor RF | Pendiente |
| Flash(s) | Pendiente |
| GPS | Pendiente |
| Firmware original | Pendiente |
| Método de recuperación | Pendiente |
