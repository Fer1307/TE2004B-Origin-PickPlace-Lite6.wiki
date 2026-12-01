# 10. Pendientes

## Por probar
- [ ] Compilar `rasp_vision` con el etiquetado por color y la charola por forma; probar con piezas juntas y pegadas a la charola.
- [ ] Ciclo completo de 7 piezas desde la Pi con `salida 0`; medir el tiempo real contra el estimado.
- [ ] Confirmar `fLleno = 0.65` con más corridas.

## Por mejorar
- [ ] Recalibrar el robot con 9 puntos tocando las marcas a la altura de agarre (error actual 2.21 mm promedio) para dejar los trims en 0.
- [ ] Leer la posición real de HOME en `params.txt` para el orden óptimo.
- [ ] Reservar la IP de la Pi o usar su nombre `.local`.
- [ ] Quitar `deteccion.ppm` y `clases.ppm` en la versión final.
- [ ] Probar `radioBlend > 0` solo cuando todo sea estable.
- [ ] Medir y anotar la posición real (x, y) del tripié y del área en la mesa para ajustar la macro.

## CAD
- [ ] No hay un script que genere las piezas y la charola en su versión final; los STL impresos son la referencia.
- [ ] Los STEP de UFACTORY (`Lite 6`, `Gripper Lite`) no se suben por ser del fabricante; la macro los usa si están en `cad/3d_robot/`.

## Para el repo
- [ ] Copiar el texto real de `/usr/local/bin/g++`, `/usr/local/include/lc_compat.h` y la regla udev.
- [ ] Fotos reales: celda armada, `calib_cam`, `deteccion`, `verificacion` (en PNG).

## Riesgos conocidos
- Rojo y naranja están a ~0.02 de tono; un cambio fuerte de luz obliga a volver a medir.
- El rectángulo tiene ~3° de tolerancia angular: es el primero en fallar si se sube la velocidad.
- El triángulo da la medición del poste menos estable.
