# Celda Pick & Place con UFACTORY Lite 6 (visión + Raspberry Pi)

<p align="center"><img src="https://github.com/Fer1307/TE2004B-Origin-PickPlace-Lite6/raw/main/media/workcell_iso.jpg" alt="Celda pick and place" width="640"></p>

Sistema que, con **una sola foto**, detecta 7 piezas de colores y una charola negra con sus huecos, calcula dónde y con qué giro tomar cada pieza, planea el orden más rápido y mueve un brazo **UFACTORY Lite 6** para colocar cada pieza en su hueco. Al final verifica con una segunda foto.

- **Visión y planeación:** MATLAB (laptop en la etapa 1 y `.elf` compilado para la Raspberry Pi en la etapa 2).
- **Control del robot:** Python 3.10 + `xarm-python-sdk`.
- **Código:** [repositorio](https://github.com/Fer1307/TE2004B-Origin-PickPlace-Lite6) (`cad/`, `matlab/`, `pi/`).

<!-- VIDEO: reemplaza VIDEO_ID por el código del enlace de YouTube (lo que va después de "watch?v=" o de "youtu.be/")
     y borra las marcas de comentario de este bloque.

## Video

<p align="center">
  <a href="https://www.youtube.com/watch?v=VIDEO_ID">
    <img src="https://img.youtube.com/vi/VIDEO_ID/maxresdefault.jpg" alt="Video de la celda pick and place" width="640">
  </a>
</p>

-->

## Equipo Origin

**Reto:** Pick and place usando visión computacional, Raspberry Pi y MATLAB  
**Materia:** TE2004B Diseño de sistemas embebidos avanzados, Grupo 501, Tecnológico de Monterrey Campus Puebla, noviembre 2026.

| Integrante | Matrícula |
|---|---|
| Luis Fernando Salazar Hernández | A01738527 |
| Magdaleno Pérez Olmos | A01739632 |
| Fatima Valeria Huerta Cabrera | A01739997 |

| Profesor | Módulo |
|---|---|
| Dr. César Torres Huitzil | 1. Análisis y diseño de algoritmos |
| Dr. David Antonio Torres | 2. Procesamiento digital de señales |
| Dr. Emmanuel Torres Ríos | 3. Arquitecturas de memoria compartida |

## Mapa del proyecto

```mermaid
flowchart LR
    A[0. Diseño de la celda<br/>FreeCAD + STL] --> B[1. Piezas y charola<br/>agarre, colores, holguras]
    B --> C[2. Entorno<br/>MATLAB R2026b, SDK, red]
    C --> D[3. Etapa 1: Laptop<br/>calibración + pick & place]
    D --> E[4. Etapa 2: Raspberry Pi<br/>.elf + txt + Python]
    E --> F[5. Optimización<br/>O N, ramificación y poda]
    F --> G[6. Robustez<br/>piezas pegadas, verificación]
```

## Páginas

| # | Página | Contenido |
|---|---|---|
| 1 | [Hardware y celda](01-Hardware-y-Celda) | Mesa, robot, cámara, Pi, layout y su evolución |
| 2 | [Piezas, agarre y charola](02-Piezas-Agarre-y-Charola) | Evolución del agarre, medidas de los STL, colores, holguras |
| 3 | [Entorno de desarrollo](03-Entorno-de-Desarrollo) | MATLAB R2026b, parches de la Pi, red con el robot, Python |
| 4 | [Etapa 1: Laptop](04-Etapa-1-Laptop) | Calibración de cámara y robot, `pick_and_place.m` |
| 5 | [Etapa 2: Raspberry Pi](05-Etapa-2-Raspberry-Pi) | `.elf` + `.txt` + `ejecutar.py` |
| 6 | [Optimización y complejidad](06-Optimizacion-y-Complejidad) | Visión O(N), comparación de algoritmos de orden |
| 7 | [Robustez: piezas pegadas](07-Robustez-Piezas-Pegadas) | Piezas juntas, pegadas a la charola, verificación final |
| 8 | [Parámetros](08-Parametros) | Valores finales y para qué sirve cada uno |
| 9 | [Bitácora de errores](09-Bitacora-de-Errores) | 27 errores: síntoma, causa y solución |
| 10 | [Limitaciones](10-Limitaciones) | Escenas que el código no resuelve y qué pasa en cada una |
| 11 | [Toolboxes de MATLAB](11-Toolboxes-de-MATLAB) | Toolboxes que usa el código y por qué algunas funciones son propias |
| — | [Algoritmos](Algoritmos) | Pseudocódigo, complejidad y diagramas de flujo |

## Diagrama de flujo

<p align="center"><img src="https://github.com/Fer1307/TE2004B-Origin-PickPlace-Lite6/raw/main/media/process_flowchart.png" alt="Diagrama de flujo del proceso" width="420"></p>

## Resultados

| Resultado | Estado |
|---|---|
| Detección de marcas, charola, 7 huecos y 7 piezas | 14/14 objetos, residuo de la charola ~1 mm |
| Orientación de agarre y giro para encajar | Funciona (`signoYaw = +1` confirmado) |
| Orden óptimo | Ramificación y poda, mismo óptimo que fuerza bruta con ~250–525 nodos |
| Ciclo completo desde la laptop | Funciona (ajuste fino con trims) |
| Calibración de cámara en la Pi (`.elf`) | 4/4 marcas, diferencia de escala 0.2 % |
| Visión en la Pi (`.elf`) | 14/14 objetos, plan válido de 52 órdenes |
| Ciclo completo de 7 piezas desde la Pi | Funciona: foto, plan, robot y verificación con un solo comando |
| Piezas pegadas entre sí / a la charola | Funciona en la versión compilada en la Pi |
| Verificación final de huecos | Implementada; `fLleno = 0.65` (lleno ≥ 0.8, vacío ≤ 0.5) |
