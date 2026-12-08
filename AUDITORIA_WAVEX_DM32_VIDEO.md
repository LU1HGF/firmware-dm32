# Auditoría WaveX DM-32 — video DjnWMp19cbg

- Video: https://youtu.be/DjnWMp19cbg
- Proyecto correcto: https://github.com/uv32-wavex/wavex-dm32
- Rama inspeccionada: `main`
- README commit: `05c0a272d429bddf7ebce58f8727e6ba3bcec0a1`
- Versión declarada en README: 1.1.2
- Licencia declarada: GPL-3.0
- Fecha de auditoría: 2026-12-08

## Corrección importante respecto de la auditoría WaveX anterior

El enlace de video no corresponde al proyecto WaveX para UV-32 (`wavex-uv32`) que se había revisado antes. Corresponde a **WaveX para Baofeng DM-32** (`wavex-dm32`). Es otro proyecto, para nuestra misma familia de radio y plataforma. La auditoría anterior del UV-32 se conserva como referencia de interfaz/ideas, pero no debe confundirse con este firmware.

No fue posible reproducir el flujo de YouTube directamente desde esta sesión. La revisión técnica se basa en el repositorio enlazado expresamente por el propio README como “video tour”, en su README, código fuente, Makefile, documentación de funciones y licencia. Por ello, las conclusiones siguientes son una auditoría del proyecto mostrado/enlazado, no una afirmación de haber inspeccionado cada segundo del video.

## Conclusión ejecutiva

**WaveX DM-32 es una referencia técnica de primer orden para nuestro proyecto.** A diferencia del WaveX UV-32, este proyecto está escrito para el DM-32, utiliza el SoC HR_C7000 / C-SKY CK803S y controla el FD6818; el README declara además soporte para radios nuevos con firmware Baofeng 01.050 y FD6818B.

No obstante, no debemos reemplazar automáticamente nuestra base candidata `DM32-nxdn-p25`. WaveX es una implementación independiente, escrita desde cero, y contiene investigación valiosa sobre inicialización RF, diferencias entre FD6818 y FD6818B, audio/modulación en HR_C7000, protocolos, UI y el enlace por cable. La estrategia correcta es comparar módulo por módulo y reutilizar conceptos o código solo después de revisar licencias y compatibilidad.

## Compatibilidad de plataforma

El README y el Makefile confirman:
- CPU: C-SKY CK803S / HR_C7000.
- Compilador: `csky-elf-gcc`, `-mcpu=ck803s`.
- Firmware C bare-metal.
- FD6818 clásico y FD6818B en radios nuevos 01.050.
- Imagen WaveX: 420 KB de 880 KB indicados por el badge del README.
- Build: `make`; simulador: `make sim`.
- Código fuente principal bajo `src/`.

Esto hace que el código sea potencialmente mucho más reutilizable que el firmware WaveX UV-32. Aun así, las diferencias de revisión de PCB, calibración, mapa de flash, bootloader, secciones RF y configuración deben comprobarse antes de portar o ejecutar nada.

## Hallazgos especialmente valiosos

### 1. Detección y soporte de FD6818 / FD6818B

`src/rf.c` contiene dos juegos de inicialización RF diferenciados, sección A (clásica) y sección B (nueva), y la rutina de selección intenta identificar la sección funcional mediante lectura/lock del sintetizador. El código documenta que las tablas de registros se derivan de valores de trabajo del chip, ya que no hay datasheet público.

`src/c7000.c` documenta una diferencia de polaridad de recepción en `RF_MODE` entre FD6818 y FD6818B: el bit 15 debe configurarse distinto para evitar que los equipos B transmitan DMR pero no sincronicen ráfagas recibidas.

**Valor para nuestro proyecto: crítico.** Debemos auditar cómo `DM32-nxdn-p25` y RadioFoundry identifican y configuran las dos revisiones, y asegurarnos de que la compilación no asuma una sola variante.

No copiar las tablas de registros sin trazabilidad: hay que comparar con RadioFoundry, OpenDMR, firmware stock y mediciones en ambos tipos de placa.

### 2. Ruta de audio, micrófono y modulación FM en HR_C7000

`src/c7000.c` contiene inicialización del codec de audio, ADC/DAC, micrófono, speaker, modulación FM de dos puntos, CTCSS/DCS, tono 1750 Hz, roger beep, tonos y AFSK.

**Valor: alto.** Es una fuente de comparación para comprender la ruta de audio y señalización analógica del SoC. Puede ayudar a portar SSTV/RTTY/APRS AFSK y a corregir diferencias de modulación, micrófono o niveles.

### 3. APRS y módem de datos por cable

`src/aprs.c` implementa AFSK 1200, demodulación mark/space, reloj de bits, NRZI, HDLC, bit stuffing, FCS y beacon. `src/port.c` incluye salida KISS y CAT/rigctld sobre el cable de programación, además de un modo de enlace de red.

**Valor: muy alto.** Comparar el demodulador y generador AFSK, framing AX.25 y KISS con RadioFoundry. El enlace KISS/CAT podría abrir integración con software de radio y estaciones terrestres.

### 4. Satélites y Doppler

El README anuncia cálculo de pasadas, órbitas actualizadas desde la web y seguimiento Doppler para satélites FM. El Makefile incluye `src/sats.c`, `src/sgp4.c` y `src/fmath.c`.

**Valor: alto.** Comparar SGP4, cálculo de pases y actualización de frecuencia con RadioFoundry. No sustituir una implementación por otra sin pruebas de predicción y seguimiento.

### 5. Interfaz web sobre el cable de programación

El README describe:
- Página del equipo en 10.73.0.1.
- CAT/rigctld en puerto 4532.
- KISS TNC.
- Interfaz MMDVM hotspot.
- Editor de canales, repetidores, satélites y base DMR ID desde el navegador.

**Valor: muy alto.** Es una dirección de desarrollo útil para nuestro firmware: convertir el cable de programación en una interfaz de control/telemetría además de CPS. Hay que auditar el protocolo, estabilidad y seguridad antes de adoptarlo.

### 6. Gestión de canales y zonas

El README anuncia hasta 4.000 canales y 128 zonas, búsqueda global, prioridad y escaneo por zonas, con importación CHIRP/CSV.

**Valor: medio-alto.** Revisar el formato y la interfaz de usuario. No asumir que la cifra y el formato son intercambiables con el codeplug OEM o con los límites del firmware base.

### 7. Herramientas de señal

El README anuncia spectrum scope/waterfall, S-meter de aguja, signal graph, fox hunt y tone scan.

**Valor: alto como UX y diagnóstico.** La implementación real depende de la velocidad de barrido, acceso a RSSI/ruido y recursos del receptor. Comparar con nuestra base y no prometer waterfall de banda ancha si el chip solo permite barrido secuencial.

### 8. Funciones digitales

El README anuncia DMR Tier II, P25 Phase 1, NXDN 4800/9600, YSF/WIRES-X, M17/Codec 2 y D-STAR. También anuncia recepción de trunking P25/NXDN y algunas funciones de llamada privada.

La documentación `docs/FEATURES.md` recuperada del repositorio aún tiene encabezado antiguo `0.6.1` y marca varias funciones como simulador o pendientes; no refleja limpiamente el estado que el README 1.1.2 describe. El README 1.1.2 también identifica un problema conocido de interoperabilidad DMR entre hardware clásico 01.049 y hardware 01.050. Por eso **no debemos tratar todas las funciones digitales como verificadas en aire**.

**Valor: alto para comparación de protocolos, pero requiere pruebas independientes.** Comparar especialmente el manejo de FD6818B, sincronización de ráfagas, timing de DMR, P25/NXDN trunking y códecs.

## Estado de pruebas según el propio proyecto

El README 1.1.2 dice que se han probado en radio real la instalación, recepción, transmisión, pantalla, teclas, repetidores y satélites enviados desde la web. También detalla arreglos recientes de DMR, P25 TX y el enlace por cable.

El mismo README clasifica como solo emulador/banco o pendientes, entre otros:
- WIRES-X en aire.
- Página de red y rigctld con programas reales de radioaficionado.
- Trunking P25/NXDN en sistemas reales.
- DMR entre la variante clásica 01.049 y la nueva 01.050 (problema conocido en una dirección).

No confundir “compila”, “simulador”, “banco” y “radio real”.

## Seguridad de instalación y recuperación

El autor declara que WaveX no modifica el modo de actualización del equipo y que se puede volver al firmware Baofeng con el instalador. También indica hacer backup previo de calibración y canales y que el códec de voz se extrae localmente del firmware Baofeng del propio usuario.

Esto es una estrategia específica de WaveX. **No demuestra que nuestro firmware actual tenga la misma ruta de recuperación.** Debemos estudiar el instalador y las regiones de flash que toca antes de adoptar esa afirmación para nuestro procedimiento.

No incluir en el repositorio componentes propietarios ni redistribuir el códec Baofeng/AMBE. Mantener cualquier extracción local fuera del repositorio.

## Licencia

El proyecto declara GPL-3.0. El README identifica componentes de terceros:
- Vocoder IMBE de Pavel Yazev bajo GPL.
- Front-end MBE 2400 y Golay de RadioFoundry bajo MIT, con avisos conservados.
- Codec 2 bajo LGPL.

Cualquier copia o adaptación de código WaveX debe conservar atribuciones y cumplir GPL-3.0 y las licencias de los componentes. Antes de integrar código, comprobar compatibilidad con las licencias del árbol principal y documentar procedencia por archivo. La licencia GPL-3.0 del proyecto WaveX no significa que todo componente de terceros tenga idéntica licencia.

## Plan comparativo para nuestro proyecto

1. Obtener y fijar un commit de WaveX como referencia; no seguir una rama mutable sin registrar SHA.
2. Comparar el árbol `src/rf.c` y la inicialización FD6818/FD6818B con RadioFoundry y DM32-nxdn-p25.
3. Comparar `src/c7000.c` con los drivers de audio/modem de nuestra base.
4. Comparar `src/aprs.c`, `src/port.c`, `src/sats.c` y `src/sgp4.c` con las funciones equivalentes de RadioFoundry.
5. Comparar DMR/P25/NXDN/YSF/M17/D-STAR con nuestro candidato principal, incluyendo códecs, timing y memoria.
6. Ejecutar build y simulador de WaveX en entorno aislado, sin radio conectado.
7. Solo después seleccionar módulos para portar, con pruebas host, banco y RF.
8. No flashear en nuestro equipo hasta identificar su revisión, respaldar ambas memorias y validar recuperación.

## Referencias

- README: https://github.com/uv32-wavex/wavex-dm32/blob/main/README.md
- Funciones: https://github.com/uv32-wavex/wavex-dm32/blob/main/docs/FEATURES.md
- RF: https://github.com/uv32-wavex/wavex-dm32/blob/main/src/rf.c
- HR_C7000 / audio y modulación: https://github.com/uv32-wavex/wavex-dm32/blob/main/src/c7000.c
- APRS: https://github.com/uv32-wavex/wavex-dm32/blob/main/src/aprs.c
- Build: https://github.com/uv32-wavex/wavex-dm32/blob/main/Makefile
- Licencia: https://github.com/uv32-wavex/wavex-dm32/blob/main/LICENSE
