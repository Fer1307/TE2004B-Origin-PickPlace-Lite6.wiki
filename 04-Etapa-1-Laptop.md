# 4. Etapa 1: todo desde la laptop

La laptop corre MATLAB, pide la foto a la Pi con `raspi()`/`webcam()`, procesa la imagen y manda los movimientos al robot por Ethernet con `py.xarm.wrapper.XArmAPI`.

```mermaid
flowchart LR
    Pi[Pi + cámara] -- foto --> L[MATLAB en la laptop]
    L -- set_position --> R[Lite 6]
```

## Sub-etapas y archivos

| Paso | Archivo | Qué hace | Salida |
|---|---|---|---|
| 1.0 | `deteccion_trabajo.m` *(prototipo, no está en el repo)* | Vista en vivo y delimitación del área (primer intento con cinta azul) | Validación de resolución y recorte |
| 1.1 | `camera_calibration.m` | Detecta las 4 marcas y calcula la homografía píxel → mm | `calibracion.mat` |
| 1.2 | `robot_calibration.m` | Relaciona mm de la mesa con mm del robot con puntos medidos | `calibracion_robot.mat` (matriz `T`), `calib_robot.txt` |
| 1.3 | `camera_pieces.m` | Detecta las 7 piezas por color, contorno y centro en mm | `piezas_etapa1.mat` |
| 1.4 | `camera_targets.m` | Detecta piezas y huecos de la charola | `vision_completa.mat` |
| 1.5 | `attemp1` *(prueba de movimiento, no está en el repo)* | Pick & place con coordenadas fijas | Alturas y velocidades base |
| 1.6 | **`pick_and_place.m`** (v3.1) | Todo junto y automático | Ciclo completo |

Los archivos están en [`matlab/laptop/`](https://github.com/Fer1307/TE2004B-Origin-PickPlace-Lite6/blob/main/matlab/laptop). La contraseña de la Pi no va en el código: se define antes con `setenv('PI_PASS', '...')`.

### Por qué se abandonó la cinta azul

El muestreo HSV de la cinta fallaba: la cinta es delgada y la mediana del tono se iba hacia el color de la madera. Se probó clic manual de esquinas (con `ginput`: clic = punto, `u` = deshacer, `z` = cerrar) y al final se cambió a **4 marcas negras impresas**, que se detectan solas.

## Calibración

**Cámara (homografía):** 4 marcas de 18 mm, 232 × 282 mm entre centros. Cada marca se acepta por área, proporción y solidez. La homografía convierte cualquier píxel a mm del área.

<p align="center"><img src="https://github.com/Fer1307/TE2004B-Origin-PickPlace-Lite6/raw/main/media/camera_calibration_flowchart.png" alt="Calibración de la cámara" width="420"></p>

**Robot (afín):** se mueve la pinza a puntos conocidos de la mesa y se ajusta una transformación mesa → robot. Error promedio 2.21 mm (4.3 mm en el centro). Es la parte menos precisa del sistema; se compensa con `trimPick` / `trimPlace`. El código imprime el error y la decisión de aceptarlo se toma al revisarlo.

<p align="center"><img src="https://github.com/Fer1307/TE2004B-Origin-PickPlace-Lite6/raw/main/media/robot_calibration_flowchart.png" alt="Calibración del robot" width="380"></p>

## Flujo de `pick_and_place.m`

1. **Robot a HOME** con `move_gohome` (no tapa la cámara). Si está abajo, primero sube en vertical. Prueba cerrar/abrir la pinza.
2. **Una sola foto** → marcas → homografía.
3. **Charola:** la mancha negra de ~110 × 210 mm. Huecos = manchas de color **dentro**; piezas = manchas de color **fuera**.
4. **Paralaje:** `xReal = nadir + (x − nadir)·(1 − h/Hcam)`, con `Hcam = 630`, `hPieza = 10`, `hHueco = 4`.
5. **Pose de la charola:** ajuste rígido (Kabsch) de los huecos detectados contra `huecoModelo`. Con 2 huecos ya se predicen los 7; el color resuelve la ambigüedad de 180°. Avisa si un hueco se aleja > 5 mm.
6. **Ángulos:**
   - **Figura:** firma polar r(φ) y fase del armónico de simetría k: θ = (argRef − arg Rₖ)/k. Error < 1° en pentágono, cuadrado, triángulo y estrella; ~2.4° en rectángulo y cruz.
   - **Poste:** Sobel local, armónico 4 → yaw de agarre (módulo 90°).
   - **Giro al traslado:** Δθ = θ_hueco − θ_pieza, el más corto dentro de ±180°/k. El robot gira mientras viaja.
   - Círculo: no tiene ángulo de forma; el yaw sale solo del poste.
7. **mm → robot** con `T`, más trims. Se descartan puntos fuera de alcance.
8. **Orden óptimo** (v2: fuerza bruta de 7! = 5040; v3: ramificación y poda).
9. **Figura de revisión** → ENTER → ejecución.
10. Por pieza: arriba de la pieza → baja → cierra → sube → viaja girando → baja → abre.

## Ajustes que salieron de las pruebas físicas

| Tema | Hallazgo |
|---|---|
| Yaw | `signoYaw = +1` confirmado con `roll = 180`; `anguloRobot` pasa cada ángulo por `T` completa |
| Error C21 | Salía con movimientos encolados + blending + cambio de yaw. Solución: `radioBlend = 0` y `esperarCadaMov = true` (idea tomada del código de un compañero) |
| Altura de soltado | `Zsoltar` relativo a `Zagarre`. Con `Zagarre + 17` cae ~13 mm; se probó hasta `+27`. Más caída = más riesgo de que entre inclinada |
| Altura segura | `Zsegura ≥ 125`: cargando una pieza hay que librar las demás (20 mm) |
| Velocidad | Lo que más ahorra tiempo es `vZ`/`aZ` (4 movimientos verticales por pieza), luego `aXY`. Subir de 40 % en 40 % |
| Ajuste fino | Un error de ~1 mm en X se corrigió con trims. Más de ~2 mm indica un problema de calibración |
