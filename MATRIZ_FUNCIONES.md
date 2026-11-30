# Matriz inicial de funciones

Esta tabla resume los hallazgos de la auditoría previa de los archivos originales. Es un estado inicial, no una certificación de funcionamiento.

| Función | Fuente principal | Hallazgo inicial | Pendiente |
|---|---|---|---|
| DMR Tier II / Tier III | DM32-nxdn-p25 | Declarado en el README del candidato principal | Compilar, revisar límites y probar |
| P25 Phase 1 | DM32-nxdn-p25 | Convencional y trunking declarados | Compilación y pruebas |
| NXDN 48/96 | DM32-nxdn-p25 | Declarado | Compilación y pruebas |
| M17 | DM32-nxdn-p25 / RadioFoundry | Experimental; puede quedar excluido en variante satelital por memoria | Verificar configuración y memoria |
| YSF / C4FM | DM32-nxdn-p25 | Experimental/declarado | Validar implementación real |
| D-STAR | DM32-nxdn-p25 | Experimental/declarado | Validar implementación real y memoria |
| AM RX | RadioFoundry / OpenDMR | RadioFoundry documenta banda aérea 108–137 MHz; dm32-info aporta límites de hardware | Verificar banda y recepción real |
| SSB RX USB/LSB | OpenDMR | Recepción únicamente; pasos de sintonía de 100 Hz | Portar con cuidado, confirmar chip/revisión |
| SSTV RX | DM32Mayhem | Martin M1/M2 y Scottie S1/S2 identificados; Robot 36/72 no completo en menú/código auditado | Adaptar audio/UI y probar RF |
| SSTV TX | DM32Mayhem | Demo de imagen fija 320×256, PCM 8 kHz | Adaptar fuente de imagen, audio y PTT |
| RTTY RX/TX | DM32Mayhem | ITA2/Baudot, 45/50 baud, inversión y PLL | Adaptar rutas de audio/PTT y probar |
| CW RX | DM32-nxdn-p25 | Morse experimental por envolvente RF; no es decodificador de audio completo | Diseñar/validar decodificador de audio |
| CW TX | No confirmado | No se ha confirmado implementación utilizable | Investigar ruta de audio/PTT y restricciones |
| GPS | RadioFoundry | ATGM336H, NMEA 9600 8N1 por UART1 documentado | Confirmar módulo y alimentación en unidad |
| APRS AFSK | RadioFoundry | TX descrito como probado en banco SDR; RX desde audio FM | Integrar y repetir pruebas |
| APRS DMR / RX / iGate | RadioFoundry | Feature matrix marca funciones habilitadas | Verificar compilación, red y RF |
| TLE / predicción satelital / Doppler | RadioFoundry | Servicio TLE y predicción documentados | Confirmar interfaz, cálculo y efecto de Doppler |
| Meshtastic | Fuera de alcance | Requeriría hardware LoRa adicional no confirmado en DM-32UV | No integrar en firmware sin hardware externo |

## Restricciones SSB acordadas

- SSB limitado a recepción VHF/UHF; no HF.
- USB y LSB.
- Clarificador independiente del VFO y del Doppler.
- Paso definido: 100 Hz.
- Rango y método de manejo del clarificador aún por cerrar.
- Fórmula conceptual: `F_RX = F_VFO + D_Doppler + C_SSB`.
- Al salir de SSB, el clarificador no debe alterar FM/DMR.
- PTT bloqueado en SSB/AM RX.

## Estados de validación

Usar estas etiquetas en futuras actualizaciones:
- **Encontrado:** existe código/documentación en la fuente.
- **Portado:** código adaptado al árbol principal.
- **Compila:** build reproducible exitoso.
- **Banco:** prueba funcional con señal/audio/instrumentación.
- **RF:** prueba real de recepción/transmisión, con equipo y condiciones registradas.
