# 6. Optimización y complejidad

Requisito del curso: código eficiente y de bajo consumo; se evalúa complejidad temporal y espacial.

Notación: **N** = píxeles procesados, **n** = piezas (≤ 7). Imagen completa = 1600 × 1200 = 1.92 Mpx; recorte ≈ 0.38 Mpx.

## Visión: antes y después

| Etapa | Original (laptop v2) | Optimizada (Pi y laptop v3) | Mejora |
|---|---|---|---|
| Área procesada | Imagen completa (1.92 Mpx) | Recorte del ROI (~0.38 Mpx) | ~5× menos píxeles |
| Clasificación de color | 7 pasadas (una por color, cada una con cierre, relleno y etiquetado) | 1 pasada (píxel → 0..7) + 1 etiquetado | ~7× menos pasadas |
| Tipo de dato | `double` | `uint8` / `logical` | 8× menos memoria por imagen |
| Validación por bordes | Sobel RGB de toda la imagen | Eliminada (área + solidez + proporción) | −4 convoluciones de 1.92 Mpx |
| Ángulo del poste | Gradiente de toda la imagen | Sobel solo en ~30 × 30 px por pieza | O(N) → O(n·r²) |
| Marcas | Umbral fijo + `imfill` + `imreconstruct` | Umbral relativo + prueba de anillo | Más robusta y ligera |
| **Total** | O(7·N) tiempo, O(N) en `double` | **O(N) tiempo, O(N) en `uint8`** | |
| Memoria estimada* | ~150 MB | ~8–10 MB | ~15× |

\* Estimada a partir del tamaño de los arreglos, no medida.

## Orden de recogida

Es un problema del viajante con precedencias: el costo de i → j es el tiempo de ir del hueco de i a la pieza j (perfil trapezoidal de velocidad), y no se puede soltar una pieza a menos de 30 mm de otra que no se ha recogido.

| Algoritmo | ¿Óptimo? | Peor caso (n = 7) | Promedio | Memoria |
|---|---|---|---|---|
| Fuerza bruta (original) | Sí | O(n!·n) = 35 280 | 35 280 | ≈ 282 KB |
| Held-Karp | Sí | O(n²·2ⁿ) = 6 272 | 6 272 | ≈ 8 KB |
| **Ramificación y poda (elegido)** | Sí | O(n!) = 13 699 nodos | ~525 nodos (mediana 388) | **O(n) < 100 B** |
| Vecino más cercano | No (+11.8 % prom., hasta +40 %) | 28 | 28 | O(n) |
| Vecino + 2-opt | No (+6.6 % prom., hasta +25 %) | ~105 | ~38 | O(n) |

Promedios de 2000 escenas simuladas con la geometría real de la mesa.

Detalles de la ramificación y poda:
- **Cota inferior:** costo parcial + la arista de entrada más barata de cada pieza que falta. Nunca sobrestima, así que el resultado es exacto.
- **Primera solución:** vecino más cercano (respetando precedencias), para podar desde el primer nodo.
- **Iterativa** con pila explícita de profundidad n, porque MATLAB Coder no maneja bien la recursión.
- **Validación:** 500 casos al azar contra fuerza bruta, **0 discrepancias**, 252 nodos en promedio.

## Complejidad por programa

| Programa | Tiempo | Memoria |
|---|---|---|
| `rasp_camera_calibration` | O(N) sobre la imagen completa | O(N) en `uint8` |
| `rasp_vision` | O(N) en el recorte + O(n·r²) poste + B&B (~250–525 nodos) | O(N) + O(n) |
| `ejecutar.py` | O(m), m = 52 órdenes para 7 piezas | O(m) |

Gasto que se mantiene a propósito: escribir `deteccion.ppm` y `clases.ppm`, que permiten revisar la detección de cada corrida.
