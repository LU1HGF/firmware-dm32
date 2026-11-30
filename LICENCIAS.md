# Licencias y componentes de terceros

Este documento es un checklist de cumplimiento, no un dictamen legal.

## Fuentes identificadas

- Firmware base: la auditoría previa encontró licencia GPL-3.0-or-later para el firmware base.
- RadioFoundry: la fuente upstream consultada indica MIT.
- OpenDMR: la documentación analizada señala condiciones no comerciales y requisito de permiso escrito para usos fuera de esas condiciones. Revisar el archivo LICENSE y los avisos de cada archivo antes de portar/distribuir.
- DM32Mayhem, M7OCM y los parches NXDN/P25: verificar licencias y avisos concretos dentro de cada ZIP antes de integrar o publicar código derivado.

## Reglas

1. Mantener LICENSE, COPYING, NOTICE y encabezados originales.
2. No asumir que una licencia de repositorio cubre automáticamente todo archivo o submódulo.
3. Antes de copiar código OpenDMR, revisar exactamente la licencia efectiva y compatibilidad con el árbol destino.
4. No subir ni redistribuir firmware binario propietario, claves, blobs AMBE+2 ni material extraído del equipo.
5. No eliminar atribuciones de autores.
6. Para distribución pública, preparar un inventario de componentes, licencias y modificaciones.

## Componentes propietarios

El códec AMBE+2 puede estar sujeto a propiedad intelectual/licencia y no debe redistribuirse desde este proyecto. Si se requiere para funcionamiento, cualquier uso local debe mantenerse separado del código publicado y cumplir las condiciones aplicables.

## Pendientes

- [ ] Extraer y revisar los LICENSE/COPYING de los seis ZIP.
- [ ] Preparar tabla archivo/directorio → licencia.
- [ ] Confirmar compatibilidad de licencias antes de cada port.
- [ ] Añadir avisos de modificaciones y autores.
