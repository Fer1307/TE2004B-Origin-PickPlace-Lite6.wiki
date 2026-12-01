# 2. Piezas, agarre y charola

## Evolución del diseño

| Versión | Pieza | Agarre | Problema / decisión |
|---|---|---|---|
| v0 | Figuras planas de ~36 mm | Por fuera | La pinza abre 16 mm: no puede tomar una pieza de 36 mm, y sus dedos no caben junto a la pieza dentro de un hueco |
| v1 | 6 figuras de 10 mm + poste **Ø10 × 15 mm** | Poste redondo | Funciona, pero un poste redondo no impide que la pieza gire entre los dedos |
| v1b | Poste rectangular **14 × 10 mm** | Por el lado de 10 mm | Caras planas evitan el giro |
| Alternativa | Tornillos hexagonales de 3 tamaños | Por la cabeza | Se probó y se regresó a las figuras |
| Alternativa | Pieza hueca con ranura de 16 × 24 mm | Por dentro | Descartada: dedos (20 × 4 mm) muy justos |
| **Final** | 8 figuras (se agregaron hexágono y rectángulo) + **poste cuadrado 10 × 10 × 10 mm** | Mordazas paralelas a las caras del poste | Mismo agarre para todas; deja 3 mm de holgura por lado con la pinza abierta |

**Cambio de agarre en el software:** al principio el yaw de la pinza se calculaba con la silueta de la figura. El pentágono se tomó por el lado equivocado del poste (error #10). Ahora el ángulo del **poste** se mide directamente en la imagen (Sobel local + armónico 4), y la silueta solo se usa para el giro que hace falta para encajar en el hueco.

## Geometría final de las piezas (medida de los STL)

Los STL están en [`cad/parts/`](https://github.com/Fer1307/TE2004B-Origin-PickPlace-Lite6/blob/main/cad/parts).

Todas: base de **0–10 mm** con chaflán inferior de 1 mm y chaflán superior de 0.6 mm; poste **10 × 10 mm de 10 a 20 mm** con la punta redondeada; poste centrado y alineado a los ejes de la figura. Altura total 20 mm.

| Pieza | Color | Medidas (mm) | Área en planta (mm²) | Simetría k | Volumen (cm³) | Masa máx.* (g) |
|---|---|---|---|---|---|---|
| Rectángulo | Verde | 36 × 20 | 720 | 2 (180°) | 8.11 | 10.3 |
| Cruz | Rojo | 36 × 36 | 720 | 4 (90°) | 8.09 | 10.3 |
| Pentágono | Morado | 36.1 × 34.4 | 859 | 5 (72°) | 9.50 | 12.1 |
| Cuadrado | Rosa | 28 × 28 | 784 | 4 (90°) | 8.75 | 11.1 |
| Triángulo | Amarillo | 34.0 × 29.4 | 499 | 3 (120°) | 5.91 | 7.5 |
| Estrella | Azul | 37.1 × 35.3 | 540 | 5 (72°) | 5.77 | 7.3 |
| Círculo | Naranja | Ø36 | 1018 | ∞ | 11.09 | 14.1 |
| Hexágono | **Negro** (no se usa) | 37.0 × 32.0 | ~890 | 6 (60°) | 9.80 | 12.5 |

\* PETG al 100 % (1.27 g/cm³). Con relleno de 15–20 % pesan menos. La carga máxima del robot es 1 kg.

**Por qué el hexágono no participa:** se pintó de negro, igual que la charola, así que no se distingue por color. El sistema trabaja con 7 piezas.

## Colores

Cada pieza y **su hueco** tienen el mismo color, así que el color identifica qué hueco le corresponde a cada pieza. La charola es negra para que los huecos resalten.

| Color | Pieza | Rango H final (0–1) | Notas |
|---|---|---|---|
| Verde | Rectángulo | 0.330–0.500 | Sin cambios |
| Rojo | Cruz | 0.000–0.033, S ≥ 0.60 | S mínima bajó de 0.88 a 0.60 porque las caras oscuras de la cruz se perdían |
| Morado | Pentágono | 0.640–0.810 | Saturación baja (~0.40), la más cercana al papel y a la charola |
| Rosa | Cuadrado | 0.850–1.000 | Antes 0.820–0.954; con la cámara fija el rosa mide H ≈ 0.985 y salía como rojo |
| Amarillo | Triángulo | 0.101–0.210 | Sin cambios |
| Azul | Estrella | 0.510–0.635 | Sin cambios |
| Naranja | Círculo | 0.034–0.100 | Muy cerca del rojo: al etiquetar, rojo y naranja se agrupan y la mayoría decide |

Los rangos se miden siempre con la **exposición y el balance de blancos fijos** (ver [Etapa 2](05-Etapa-2-Raspberry-Pi)). Si cambia la luz, hay que volver a medir.

## Charola destino (`tray_target.stl`)

| Dato | Valor |
|---|---|
| Medidas | **110 × 210 × 12 mm**, negra |
| Huecos | 8 en rejilla de 2 × 4: x = ±27 mm, y = ±25 y ±75 mm (desde el centro) |
| Profundidad | **8 mm**: piso a z = 4, orilla a z = 12 |
| Holgura | **1.0 mm por lado** abajo, ~4 mm arriba |
| Embudo | Chaflán de **3 × 3 mm a 45°** en la boca de cada hueco |
| Orientación | Todos los huecos tienen la misma orientación que la charola |

Posición de cada hueco en el marco de la charola (`huecoModelo` en el código):

| Hueco | x, y (mm) | | Hueco | x, y (mm) |
|---|---|---|---|---|
| Rectángulo | −27, −25 | | Cuadrado | 27, −75 |
| Cruz | −27, 25 | | Triángulo | 27, −25 |
| Pentágono | −27, 75 | | Estrella | 27, 25 |
| Hexágono (negro) | −27, −75 | | Círculo | 27, 75 |

**Tolerancias críticas:** el rectángulo es la pieza con menos margen angular (~3°) y la primera en fallar si se sube la velocidad o la altura de soltado.

## Impresión (Bambu Studio, PETG)

- Piezas y charola: 3 paredes, 15–20 % de relleno, sin soportes, poste hacia arriba.
- Imprimir y probar **una** pieza en su hueco antes de imprimir el set completo.
