# Firmware multimodo — Baofeng DM-32UV

Proyecto de investigación e integración de firmware para el Baofeng DM-32UV, orientado inicialmente a uso personal y a validación técnica antes de cualquier instalación en el equipo.

> **Estado:** fase de auditoría e integración. Este repositorio no contiene todavía un firmware combinado listo para flashear.

## Objetivo

Consolidar, de forma trazable y por etapas, funciones procedentes de distintos proyectos de firmware y documentación para evaluar su compatibilidad con las revisiones de hardware del DM-32UV.

Funciones objetivo bajo evaluación:
- DMR y protocolos digitales compatibles con el hardware.
- P25 y NXDN.
- Modos experimentales M17, YSF y D-STAR, sujetos a memoria, códec y soporte real.
- AM RX y SSB RX (USB/LSB) en VHF/UHF, sin pretensión de recepción HF.
- SSTV y RTTY RX/TX.
- CW RX/TX, APRS, GPS y funciones satelitales/Doppler cuando el hardware y las ramas lo permitan.

La presencia de código en un repositorio de origen no equivale a una función integrada, compilada o validada por RF.

## Reglas del proyecto

1. **No flashear durante la fase de auditoría.**
2. Identificar la revisión exacta de hardware antes de compilar una imagen destinada al equipo.
3. Conservar los avisos de copyright y licencias de cada upstream; no mezclar código con licencias incompatibles sin resolverlo.
4. No incluir ni redistribuir componentes propietarios (por ejemplo, blobs AMBE+2). Cualquier extracción o uso de componentes del equipo original debe respetar sus condiciones.
5. Mantener separados los resultados: código encontrado, integración compilada, pruebas de banco y pruebas RF reales.
6. Hacer respaldo verificable de ambas memorias flash y documentar un método de recuperación antes de cualquier prueba de instalación.

## Fuentes de trabajo

Los repositorios originales se conservan como respaldo separado. Consultar [FUENTES.md](FUENTES.md) para su función y estado de auditoría.

## Documentación del proyecto

- [FUENTES.md](FUENTES.md): inventario de los seis repositorios/documentos de origen.
- [MATRIZ_FUNCIONES.md](MATRIZ_FUNCIONES.md): mapa inicial de funciones, procedencia y validación pendiente.
- [PLAN_INTEGRACION.md](PLAN_INTEGRACION.md): etapas, criterios de aceptación y precauciones.
- [HARDWARE.md](HARDWARE.md): datos de hardware que deben confirmarse en la unidad física.
- [LICENCIAS.md](LICENCIAS.md): controles de licencias y componentes propietarios.

## Entregables esperados

- Auditoría reproducible por función y archivo de origen.
- Árbol de integración con cambios rastreables.
- Compilaciones de prueba identificadas por commit, configuración y revisión de hardware.
- Registro de pruebas de banco y RF.
- Paquete final acompañado de instrucciones de recuperación y notas de versión.

## Advertencia

Este proyecto es experimental. No usar imágenes de firmware de este repositorio para actualizar un equipo hasta que la compatibilidad con su revisión de hardware, la recuperación y las pruebas hayan sido documentadas expresamente.
