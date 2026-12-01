# 5. Etapa 2: todo corre en la Raspberry Pi

**Objetivo:** que la Pi haga la visión y mueva el robot sin la laptop en el ciclo. MATLAB solo **compila** (MATLAB Coder + Support Package for Raspberry Pi); en la Pi se corre por SSH.

Código: [`matlab/pi/`](https://github.com/Fer1307/TE2004B-Origin-PickPlace-Lite6/blob/main/matlab/pi) (se compila a `.elf`) y [`pi/`](https://github.com/Fer1307/TE2004B-Origin-PickPlace-Lite6/blob/main/pi) (`ejecutar.py`, `params.txt`, instalación).

## Arquitectura

```mermaid
flowchart LR
    C[Cámara] --> CAL[rasp_camera_calibration.elf]
    CAL --> CC[(calib_cam.txt)]
    C --> VIS[rasp_vision.elf]
    CC --> VIS
    CR[(calib_robot.txt)] --> VIS
    PR[(params.txt)] --> VIS
    VIS --> MOV[(movimientos.txt)]
    MOV --> PY[ejecutar.py]
    PY --> R[Lite 6 por eth0]
```

| Programa | Lenguaje | Hace | Lee | Escribe |
|---|---|---|---|---|
| `rasp_camera_calibration.elf` | MATLAB → C | Homografía px → mm y recorte (ROI). Solo si se mueve la cámara | cámara | `calib_cam.txt`, `calib_cam.ppm` |
| `rasp_vision.elf` | MATLAB → C | Detección, charola, ángulos, coordenadas del robot, orden, verificación | cámara, `calib_cam.txt`, `calib_robot.txt`, `params.txt` | `movimientos.txt`, `deteccion.ppm`, `clases.ppm`, `verificacion.ppm` |
| `ejecutar.py` | Python 3.10 | Valida el plan y mueve el robot | `movimientos.txt` | — |

**Por qué un `.txt` intermedio:** el SDK del xArm es Python y MATLAB Coder no traduce `py.*` a C. Además, la cámara solo la puede usar un programa a la vez. El `.elf` toma la foto, calcula todo, escribe el plan y al final llama a Python con `coder.ceval('system', ...)`: para el usuario es un solo comando.

Ventajas: el plan se puede revisar antes de mover, se puede repetir sin otra foto, y alturas, velocidades y trims se cambian en `params.txt` sin recompilar.

**Escritura segura:** cada `.txt` se escribe como `.tmp` y luego se renombra con `rename()`, para que nunca se lea un archivo a medias.

## Carpetas en la Pi

```
~/MATLAB_ws/R2026b/...        <- lo genera MATLAB en cada deploy; no guardar nada aquí
   rasp_camera_calibration.elf
   rasp_vision.elf
~/pickplace/                  <- datos y scripts (rutas absolutas en los .elf)
   .venv/                     Python 3.10 + xarm-python-sdk 1.18.11
   ejecutar.py
   params.txt                 alturas, velocidades, trims, exposición, moverRobot
   calib_robot.txt            matriz mesa -> robot (de calibracion_robot.m)
   calib_cam.txt              homografía + ROI
   movimientos.txt            plan
   home.txt                   solo HOME (antes de la foto)
```

## Formato de `movimientos.txt`

| Orden | Formato |
|---|---|
| Movimiento | `MOV,x,y,z,roll,pitch,yaw,v,a` (mm, °, mm/s, mm/s²) |
| Pinza | `PINZA,ABRIR\|CERRAR,t` (t = s de espera) |
| HOME / fin | `HOME` y `FIN` (obligatorio al final) |

`ejecutar.py`:
- Valida **todo** antes de mover: alcance ≤ 415 mm, 85 ≤ z ≤ 250, v ≤ 300 mm/s, a ≤ 2000 mm/s², órdenes conocidas y `FIN`.
- Ejecuta cada orden con `wait=True`. Si algo falla, limpia el error, sube a z = 150 y sale.
- Códigos de salida: `0` OK · `1` falla de movimiento · `2` archivo inválido · `3` sin conexión · `4` huecos vacíos en la verificación.
- `--seco` solo valida. Plan real de 7 piezas: `Plan válido: 52 órdenes (36 MOV)`.

## `rasp_camera_calibration`

```bash
# laptop (MATLAB):  setenv('PI_PASS','...');  rasp_camera_calibration
# Pi (SSH):
DISPLAY=:0 $(find ~/MATLAB_ws -name rasp_camera_calibration.elf | head -1); echo "salida $?"
```

Detección final de marcas:
1. Referencia de brillo = percentil 95 del gris (el papel).
2. Oscuro = gris < 0.45 × referencia (marcas ≈ 0.1–0.25; cinta ≈ 0.62; mesa ≈ 0.55).
3. Filtro: área 500–2600 px, proporción 0.6–1.4, `Extent` > 0.65.
4. **Prueba del anillo:** franja de 6 px alrededor con media > 0.75 × referencia (rodeada de papel).
5. Si hay más de 4, se elige la combinación con menor diferencia de escala X/Y.

Resultado: 4/4 marcas, diferencia de escala **0.2 %**, recorte de 572 × 671 px (20 % de la imagen).

**Exposición fija:** en automático, el papel variaba de 190 a 206 entre corridas y los umbrales fallaban. El `.elf` fija los controles **después** de abrir la cámara y descarta 10 cuadros:

```bash
v4l2-ctl -d /dev/video0 -c auto_exposure=1 -c exposure_time_absolute=300 \
         -c white_balance_automatic=0 -c white_balance_temperature=4500
```

## `rasp_vision`

1. Lee `calib_cam.txt` (25 números), `calib_robot.txt` (11) y `params.txt` (27).
2. Robot a HOME con `ejecutar.py home.txt`.
3. Foto → **recorte** al ROI; la homografía se corrige una vez para el recorte.
4. Brillo normalizado a 215 → **clasificación de color en una pasada** (cada píxel → 0..7).
5. Charola = mancha oscura de ~110 × 210 mm. **Etiquetado por color**: dentro = hueco, fuera = pieza (ver [Robustez](07-Robustez-Piezas-Pegadas)).
6. Color de cada mancha por mayoría; validación por área (±50 %), solidez y proporción.
7. Ángulo de la figura (armónico k) y del poste (Sobel local).
8. Paralaje, Kabsch, coordenadas del robot, trims, yaw.
9. **Ramificación y poda** → `movimientos.txt` → muestra el plan 15 s en el monitor (Ctrl+C aborta) → `ejecutar.py`.
10. **Verificación** con una segunda foto.

## Adaptaciones para que compile

| En la laptop | Problema | En el `.elf` |
|---|---|---|
| `regionprops(...,'Solidity')` | No soportado | Envolvente convexa propia (cadena monótona) |
| `fitgeotform2d`, `transformPointsForward` | Objetos no soportados | Homografía 3×3 por sistema lineal 8×8 |
| `bwboundaries` | Soporte incierto | Píxeles del borde sin ordenar (error < 0.7°) |
| `perms(1:7)` | Matriz de 5040 × 7 | Ramificación y poda iterativa, sin recursión |
| `str2double` | Regresa complejo | `real(str2double(...))` |
| `displayImage` con títulos distintos | Título fijo | Un título; el borde de color indica el estado |
| `py.*`, `input`, `figure` | No existen en C | `movimientos.txt` + `ejecutar.py`; imágenes `.ppm` |
| Recorte de tamaño variable | `displayImage` pide tamaño fijo | Se pega el recorte en la foto de 1600 × 1200 y se muestra a 800 × 600 |

Resultado: **14/14 objetos** con su color correcto (pureza 92–100 %), huecos predichos centrados.

> Las imágenes `.ppm` son binarias: para compartirlas, convertir a PNG:
> `python3 -c "from PIL import Image; Image.open('deteccion.ppm').save('deteccion.png')"`
