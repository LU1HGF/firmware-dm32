# Auditoría externa: WaveX para Baofeng UV-32

- Repositorio: https://github.com/uv32-wavex/wavex-uv32
- Rama inspeccionada: `main`
- README consultado: versión indicada 8.3
- Árbol Git inspeccionado: commit/tree `2512ab10d0f0c3995845d11bce8b6edb1fcf2fc1`
- Licencia declarada: GPL-3.0
- Fecha de esta auditoría: 2026-12-05

## Conclusión ejecutiva

WaveX es una referencia muy útil de diseño de firmware para handy analógico, interfaz, gestión de canales, GPS, APRS, satélites y herramientas de operación. **No es una base de código que podamos compilar o copiar directamente al firmware DM-32UV.**

La razón principal es que WaveX apunta a otra plataforma:
- WaveX: MCU FMD FT32F072, ARM Cortex-M0 a 96 MHz, 128 KB de flash y al menos 16 KB de RAM.
- DM-32UV según las fuentes de nuestro proyecto: SoC HR_C7000 y transceptor RF FD6818 (la revisión exacta de la unidad física sigue pendiente).
- WaveX controla un transceptor compatible con la familia Beken BK4819 y usa su propio mapa de registros, buses, pines, pantalla y cargador.

Por lo tanto, sus secuencias de registros RF, drivers, controladores de pantalla, arranque, linker, manejo de memoria y actualización **no deben trasladarse al DM-32UV**. Sí podemos estudiar algoritmos de alto nivel, UX, formatos de datos y comportamiento de funciones para reimplementarlos sobre el hardware DM-32UV.

## Funciones que aportan ideas útiles

| Función WaveX | Qué hace según la documentación | Valor para nuestro firmware | Decisión |
|---|---|---|---|
| Squelch de fábrica | Usa señal y ruido, umbrales por banda y decisión del chip; incluye histéresis temporal | Muy interesante para mejorar apertura/cierre y evitar ruido espurio | Estudiar el concepto; no copiar registros BK4819 |
| S-meter | Lectura en S-units/dBm, aguja con pico y datos crudos | Mejora clara de interfaz y diagnóstico | Adaptar a métricas reales del FD6818 |
| Spectrum scope / waterfall | Vista de actividad alrededor de la frecuencia | Útil si el FD6818/SoC permite barrido suficientemente rápido | Investigar capacidades reales del DM-32 |
| Signal hunter / range scanner | Busca una señal por intensidad y barre rangos | Herramientas útiles para operación analógica | Evaluar como función secundaria |
| Repetidores por GPS | Lista los cinco repetidores más cercanos, con distancia, rumbo, offset y tono | Muy útil y complementa la base GPS/APRS existente | Prioridad alta; reutilizar el concepto y formato de lista |
| Offsets por canal | Offset editable por canal y automático en VFO según plan de banda | Mejora práctica para FM analógica | Prioridad media |
| Auto tone CTCSS | Detecta el tono recibido y lo usa para TX si el canal no tiene tono propio | Ahorra configuración manual | Prioridad media; confirmar detección CTCSS del chip DM32 |
| CTCSS/DCS separados RX/TX | Páginas independientes, códigos separados y autodetección | Completa la configuración de canales analógicos | Evaluar con driver actual |
| Tail elimination | Genera/acepta tonos/códigos de fin para reducir ruido de cola | Mejora la experiencia en repetidores | Estudiar compatibilidad |
| Busy-channel lockout | Impide TX mientras el canal está ocupado | Función de seguridad operacional útil | Prioridad media |
| VOX y talk timer | VOX configurable y temporizador de transmisión | Funciones sencillas de operación | Evaluar recursos y controles |
| MDC1200 / DTMF | Identificación y decodificación de tonos/señalización | Podría ampliar señalización analógica | Investigar DSP/audio; no asumir que está validado |
| Radio-to-radio TEXT | Mensajes breves usando el módem de datos incorporado en el chip RF | Idea interesante, pero no equivale a APRS ni a DMR | Investigar protocolo y capacidades del FD6818; no portar sin análisis |
| Dual watch / scan groups | Escucha de dos lados y grupos de escaneo | Mejora de uso cotidiano | Adaptar la lógica a la arquitectura del DM-32 |
| FM watch | La radio FM se pausa cuando hay actividad en el receptor de comunicaciones | Buena idea de integración de audio | Solo si el DM-32 tiene ruta FM broadcast compatible y control independiente |
| GPS / brújula / waypoints | Posición, velocidad, rumbo y seis destinos guardados | Reutilizable a nivel de lógica | Ya hay GPS en RadioFoundry; comparar y complementar |
| Satélites / Doppler | Pases, cuenta regresiva, orientación y corrección Doppler RX | Coincide directamente con nuestro objetivo | Comparar algoritmos con RadioFoundry; no reemplazar sin pruebas |
| APRS beacon | Envía posición GPS por APRS | Coincide con nuestro alcance | Ya existe base en RadioFoundry; comparar configuración regional |
| Bluetooth PC app | Estado en vivo, S-meter, teclado remoto, canales y mensajes | Posible mejora futura de control remoto | Investigar módulo/interfaz Bluetooth del DM-32 y compatibilidad |
| Actualización Bluetooth | Actualiza firmware con rutina en RAM y CRC | No trasladable sin conocer bootloader/flash DM-32 | Solo referencia conceptual |

## Qué funciones están confirmadas y cuáles no

El README de WaveX separa explícitamente pruebas en radio real de pruebas solo en emulador.

### Confirmadas por el autor en un UV-32 real (según README)

Recepción, pantalla, teclas, ambos tipos de squelch y medidor, escaneo, transmisión, radio FM, GPS, TEXT entre radios, voz, enlace Bluetooth a 9600 baudios y aplicación PC, actualización por Bluetooth, lista REPEAT con GPS, recepción DCS, MDC1200 roger; y, en versiones posteriores, páginas CTCSS/DCS, busy lock, tail, VOX, reloj, contador, talk timer, ráfaga 1750 Hz, transmisión 1.25 m, USB, nivel de audio, waterfall, registro Heard y práctica Morse.

### Probadas solo en emulador según README

Valores Low/Mid/High de potencia (no medidos), battery saver, grupos y exclusión de canales en scan, key lock, reverse, weather alert, air-band AM, sintonía de repetidor desde REPEAT, FM watch, offsets manuales/automáticos, auto tone, NFM, MDC1200 caller ID, DTMF decode, auto DCS; y varias funciones agregadas en 8.1/8.2.

Esto importa: no debemos tomar toda la lista de características como validada en RF. Además, las pruebas declaradas corresponden al UV-32 del autor, no al DM-32UV.

## Datos técnicos que NO debemos reutilizar

WaveX documenta:
- FT32F072 Cortex-M0, 96 MHz.
- Flash 128 KB, con el cargador de fábrica en los primeros 4 KB y aplicación enlazada desde `0x08001000`.
- Pantalla 240×320 ST7789 por bus paralelo de 8 bits.
- Chip RF compatible BK4819, bus de tres hilos y registros propios.
- GPS por USART2 PA2/PA3, 9600 NMEA.
- Bluetooth por UART PB6/PB7, módulo BLE a 9600.
- FM broadcast por chip separado.
- Protocolo de cargador serie propio, con tramas y CRC específicos.

No asumir que ninguno de esos pines, registros, direcciones de memoria, comandos del bootloader, dimensiones de RAM/flash o periféricos coinciden con DM-32UV.

## Compilación y límites

El README describe compilación con Clang/LLD para `thumbv6m-none-eabi`, Cortex-M0, código C bare-metal y límite de imagen de 120 KB. El repositorio contiene firmware binario de WaveX, pero **no se debe probar en el DM-32UV**: no es una imagen para ese hardware.

## Licencia

El repositorio declara GPL-3.0. La licencia permite estudiar, modificar y reutilizar código bajo sus condiciones, pero cualquier incorporación de código GPL-3.0 a nuestro proyecto debe revisarse como obra derivada y conservar avisos, licencia y obligaciones de fuente correspondientes. Además, nuestro árbol reúne componentes con otras licencias; la compatibilidad debe resolverse antes de copiar código. Esta auditoría no autoriza por sí sola una mezcla de licencias.

## Plan recomendado para nuestro firmware

1. **No importar el firmware ni sus drivers.**
2. Añadir WaveX como fuente de referencia en la matriz del proyecto.
3. Priorizar un análisis comparativo de:
   - GPS → repetidores cercanos → selección de canal y offset.
   - Squelch por señal + ruido y tiempos de apertura/cierre.
   - S-meter / waterfall / signal hunter.
   - CTCSS/DCS RX/TX, auto tone y busy lock.
   - Mensajería de radio por módem, para determinar si el FD6818 ofrece algo comparable.
   - UI de apps y gestión de canales.
4. Para cada función elegida, localizar primero el equivalente de hardware/driver en RadioFoundry/DM32-nxdn-p25.
5. Reimplementar sobre la API del DM-32UV y crear pruebas propias de host, banco y RF.

## Referencias inspeccionadas

- README: https://github.com/uv32-wavex/wavex-uv32/blob/main/README.md
- Matriz de funciones: https://github.com/uv32-wavex/wavex-uv32/blob/main/docs/FEATURES.md
- Notas de hardware: https://github.com/uv32-wavex/wavex-uv32/blob/main/docs/HARDWARE.md
- Build: https://github.com/uv32-wavex/wavex-uv32/blob/main/src/build.sh
- Licencia: https://github.com/uv32-wavex/wavex-uv32/blob/main/LICENSE
