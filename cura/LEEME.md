# Perfil de Cura para la Weedo F192

Ejecutar `instalar-cura.bat` con Cura cerrado (después de haberlo abierto una vez). Instala:

- `definitions/weedo_f192.def.json`: la impresora (280 × 200 × 200 mm, origen al centro, pasos por mm de fábrica, inicio con home de Z en el centro).
- `extruders/`: boquilla derecha (T0, extrusor 1) e izquierda (T1, extrusor 2).
- `plugins/X3GWriter/`: complemento que guarda en formato X3G, modificado para el firmware de Weedo (ver `CAMBIOS-WEEDO.md`).

No actualizar X3GWriter desde el Marketplace de Cura: la versión original no sirve para la F192.


## Calibración de altura Z: importante

Este perfil incorpora una **compensación de +2,0 mm en Z** dentro de X3GWriter, validada mediante impresión real. No es necesario agregar suplementos al sensor ni cambiar la mecánica para aplicar esta corrección.

- **NO usar** `Maintenance → Nozzle gap adjustment` para calibrar la separación entre el sensor Z y el nozzle. Puede dejar la boquilla a una altura incorrecta durante la impresión.
- Nivelar la cama desde `Ajustes → Nivelar plato de impresión` y verificar la primera capa con una impresión de prueba.
- Si se reinstala Cura, instalar el complemento de este repositorio; no actualizar X3GWriter desde Marketplace.

Procedimiento completo: [Calibración Z de la WEEDO F192](../manual/calibracion-z-f192.html).
