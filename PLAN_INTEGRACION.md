# Plan de integración

## Etapa 0 — Preservación y control de riesgos

- [x] Preservar los seis ZIP originales fuera del repositorio de integración.
- [x] Registrar nombres de las fuentes y checksum del respaldo consolidado.
- [ ] Confirmar si el repositorio debe mantenerse público o cambiarse a privado.
- [ ] Confirmar el modelo exacto, variante (GPS/no GPS) y revisión física del DM-32UV.
- [ ] Establecer un procedimiento real de backup/restauración de ambas SPI flash.
- [ ] Registrar herramienta, cable, versión y método de recuperación.

**Salida:** ficha de hardware y recuperación aprobada. Hasta entonces no flashear.

## Etapa 1 — Auditoría del árbol principal

Base candidata: `DM32-nxdn-p25`, que deriva de RadioFoundry y agrega parches de NXDN/P25.

- Comparar árbol base, upstream RadioFoundry y parches.
- Identificar commits/versions exactos y archivos modificados.
- Revisar licencias por directorio y por archivo.
- Ejecutar build limpio en entorno reproducible.
- Registrar tamaño de imagen, uso de RAM/flash y feature flags.
- No incorporar aún SSTV/RTTY/SSB en la misma rama.

**Salida:** baseline que compila y lista exacta de cambios.

## Etapa 2 — Funciones digitales y GPS/APRS/satélite

- Validar DMR, P25 y NXDN de forma independiente.
- Revisar M17, YSF y D-STAR con especial atención al consumo de memoria.
- Confirmar GPS, APRS AFSK, recepción APRS, APRS DMR, TLE y Doppler.
- Diferenciar funciones compiladas de funciones comprobadas en banco.

**Salida:** matriz de funciones por configuración.

## Etapa 3 — AM y SSB RX VHF/UHF

- Confirmar revisión del transceptor RF (FD6818/FD6818B u otra variante) y driver aplicable.
- Adaptar AM RX y SSB USB/LSB a la base principal.
- Conservar pasos de sintonía de 100 Hz.
- Incorporar clarificador independiente sin cambiar VFO ni Doppler.
- Cerrar rango y método de manejo del clarificador antes de implementar.
- Bloquear PTT en AM/SSB.
- Probar salida de SSB y retorno a FM/DMR para detectar estados residuales.

**Límite:** no se plantea HF; el equipo no dispone del front-end HF necesario.

## Etapa 4 — SSTV y RTTY

- Portar módulos de DM32Mayhem uno por vez.
- Adaptar buffers, tasa de muestreo, codec/ruta de audio, UI y PTT.
- Medir RAM/flash y latencia.
- Ejecutar tests host y pruebas de banco con audio conocido.
- Para TX, confirmar legalidad, potencia, PTT y comportamiento de emergencia antes de pruebas RF.

**Salida:** pruebas reproducibles RX y TX separadas.

## Etapa 5 — CW

- Distinguir detector de envolvente Morse de decodificador de audio CW.
- Diseñar RX de audio con filtros/umbral/temporización si el DSP lo permite.
- Investigar TX de tono CW por cadena de audio/PTT y limitaciones del hardware.
- No presentar una función como terminada hasta tener pruebas con señales conocidas.

## Etapa 6 — Integración final y pruebas

- Integrar solo módulos que compilen y tengan pruebas.
- Crear configuraciones de build reproducibles.
- Verificar memoria y estabilidad al cambiar entre modos.
- Ejecutar pruebas de banco con carga controlada.
- Documentar pruebas RF y condiciones.
- Preparar paquete de instalación solo después de validar recuperación.

## Política de versiones

Cada hito debe incluir:
- commit SHA;
- fuentes/upstreams y commits de origen;
- revisión del hardware objetivo;
- configuración y comandos de compilación;
- tamaño de binario y memoria;
- tests y resultados;
- riesgos conocidos y procedimiento de vuelta atrás.

## No hacer

- No flashear firmware de otra revisión.
- No asumir que una feature habilitada en el build funciona por aire.
- No copiar blobs propietarios al repositorio.
- No mezclar código con licencias incompatibles sin análisis.
