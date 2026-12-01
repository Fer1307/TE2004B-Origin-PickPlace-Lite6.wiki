# 8. Parámetros

En la etapa 2 casi todos viven en `~/pickplace/params.txt` ([`pi/params.txt`](https://github.com/Fer1307/TE2004B-Origin-PickPlace-Lite6/blob/main/pi/params.txt)) y se cambian sin recompilar.

## Robot

| Parámetro | Valor | Uso |
|---|---|---|
| `ipRobot` | `192.168.1.171` | Lite 6 |
| `roll`, `pitch` | 180, 0 | Herramienta hacia abajo |
| `Zagarre` | 90 (empezó en 93) | Altura de agarre sobre la mesa |
| `Zsoltar` | `Zagarre + 17` (se probó +6 a +27) | Soltado sobre el hueco |
| `Zsegura` | 150 (mínimo ~125) | Traslados cargando una pieza |
| `alcanceMax` | 405 → 415 mm | Puntos más lejanos se omiten |
| `signoYaw` / `offsetYaw` | +1 / 0 | Convención del yaw con `roll = 180` |
| `trimPick` / `trimPlace` | [−1 0] / [0 0] mm | Ajuste fino en el marco del robot |
| `vXY` / `aXY` | 300 / 2000 | Traslados (mm/s, mm/s²) |
| `vZ` / `aZ` | 120 / 1000 | Subir y bajar |
| `radioBlend` | 0 | Blending apagado (causaba C21) |
| `esperarCadaMov` | true | Cada movimiento termina antes del siguiente |
| `tPinza` | 0.8 s | Espera de la pinza |
| `radioLibre` | 30 mm | No soltar cerca de una pieza aún no recogida |

## Visión

| Parámetro | Valor | Uso |
|---|---|---|
| Resolución | 1600 × 1200 YUYV, 5 fps | Modo nativo, sin reescalado |
| Exposición / blanco | `exposure_time_absolute=300`, `white_balance_temperature=4500` | Fijos con `v4l2-ctl` |
| `distX`, `distY`, `ladoMarca` | 232, 282, 18 mm | Marcas |
| `Hcam` | 630 mm | Paralaje |
| `hPieza` / `hHueco` | 10 / 4 mm | Altura del contorno visible / piso pintado del hueco |
| Cierre morfológico | 3 × 3 | 7 × 7 unía cruz y pentágono |
| `tolArea` | ±50 % | Área contra el STL |
| `areaSTL` | 720, 720, 859, 784, 499, 540, 1018 mm² | Rect, cruz, pent, cuad, tri, estr, círc |
| `areaHueco` | Medidas en la foto | La boca del STL no sirve: desde arriba se ve el piso |
| Etiquetado | frac 0.35, mín 50 px, `R = 3` | Ver [Robustez](07-Robustez-Piezas-Pegadas) |
| `fLleno` | 0.65 | Hueco lleno si sus bordes ≥ 0.65 × los de un poste (fijo en el código) |
| `hPoste` | 19 mm | Altura del poste colocado, para el paralaje de la verificación |
