# 1. Hardware y celda

## Componentes

| Componente | Detalle | Dato clave |
|---|---|---|
| Mesa | Tablero de madera con 2 patas en T | **1200 × 600 mm, superficie a 735 mm del piso** |
| Brazo | UFACTORY Lite 6 + pinza Lite 6, firmware v1.12.7 | IP `192.168.1.171`; alcance 440 mm (manual p. 27) |
| Placa base del robot | 130 × 190 mm | Borde izquierdo a 310 mm del borde izquierdo de la mesa |
| Pinza | Instalación normal | Abre **0–16 mm** (invertida: 20–38 mm), manual p. 54 |
| Cámara | UGREEN 4K (CM831), USB, en tripié K&F + **brazo extensor de 165 mm** | **630 mm sobre la mesa**, casi vertical; se usa a 1600×1200 |
| Raspberry Pi 4B | Raspberry Pi OS Trixie, libcamera 0.8, usuario `origin_labs`, case impreso | Wi‑Fi por DHCP; `eth0` fija `192.168.1.50` al robot |
| Laptop | Acer Predator Helios Neo 16S AI, Ubuntu, NIC Killer E3000 | `192.168.1.100/24` por cable; solo en la etapa 1 y para compilar |
| Fuente | Mornsun LM350, 115 × 220 × 30 mm | Sobre soportes impresos, esquina trasera izquierda |
| Paro de emergencia | Caja 90 × 70 × 45 mm | Esquina delantera izquierda, girada 90° |
| Impresora | Bambu Lab H2S, PETG | Piezas, charola, case de la Pi, soportes |

## Área de trabajo

- Hoja de papel con **4 marcas negras cuadradas de 18 mm**.
- **232 × 282 mm entre centros** (250 × 300 mm por fuera).
- Marco: origen en la esquina **exterior superior izquierda**, X hacia la marca P2, Y hacia P4 (Y hacia abajo en la imagen).
- La charola va **dentro** del cuadro de marcas; las piezas sueltas alrededor.

## Evolución de la cámara

| Versión | Posición | Por qué cambió |
|---|---|---|
| Inicial | ~1.22 m de altura, cerca de un borde, casi vertical | Primer montaje en el laboratorio |
| Modelo FreeCAD | Tripié sobre la mesa a 390 mm, brazo impreso de 50 mm, inclinada 44–47° | Las patas debían quedar fuera del alcance del robot (> 443.7 mm del hombro) |
| Opción descartada | Pórtico de perfil 2020 sobre el borde frontal | Más rígido, pero más piezas; no se construyó |
| **Final** | Tripié + **aditamento de 165 mm** que proyecta la cámara hacia afuera del punto de montaje; lente a **630 mm sobre la mesa, casi vertical** | El extensor saca la cámara de la columna del tripié para que apunte hacia abajo sin que las patas o la cabeza entren en la imagen; menos perspectiva y la homografía de 4 marcas corrige el resto |

**Montaje final:** el aditamento de 16.5 cm se fija donde normalmente va la cámara en la cabeza del tripié y sobresale en horizontal; la cámara va en su extremo. Sin él, la cámara quedaría sobre el eje del tripié y habría que inclinarla (como en el modelo de FreeCAD, 44–47°) para ver el área.

Con 630 mm, la cara superior de una pieza de 20 mm se desplaza ~3.2 % de su distancia al nadir (unos 4–5 mm en la orilla del área). Por eso se corrige el paralaje (ver [Etapa 1](04-Etapa-1-Laptop)).

## Modelo 3D de la celda (`workcell_lite6.FCMacro`)

<p align="center"><img src="https://github.com/Fer1307/TE2004B-Origin-PickPlace-Lite6/raw/main/media/workcell_front.jpg" alt="Vista frontal de la celda" width="640"></p>

Macro paramétrica de FreeCAD 1.x en [`cad/`](https://github.com/Fer1307/TE2004B-Origin-PickPlace-Lite6/blob/main/cad). Todos los valores están en diccionarios al inicio (`WORKZONE`, `TRAY`, `PIECES`, `CAMERA`, `EXTENSOR`, `TRIPOD`, …): se cambia un número, se vuelve a correr y se reconstruye la escena.

Modela la celda como está armada:
- Área blanca con las 4 marcas, la charola de 8 huecos y las 7 piezas de colores sueltas alrededor.
- Tripié **afuera del área, a la derecha** viendo al robot de frente, con dos patas alineadas al borde del área y abiertas un poco más que ella.
- Extensor de 165 mm **montado de canto** (amortigua las vibraciones que aparecían montándolo plano) y cámara girada 90°, mirando hacia abajo a **630 mm**.
- Robot con la pinza abierta, Raspberry Pi, fuente y paro de emergencia en su lugar. Sin laptop.

En el Report view imprime el radio de cada pieza y cada hueco al eje del robot contra 415 mm, si las 4 marcas quedan en la vista de la cámara y si las patas del tripié chocan con la placa del robot o caen dentro del área.

<p align="center"><img src="https://github.com/Fer1307/TE2004B-Origin-PickPlace-Lite6/raw/main/media/workspace_top.jpg" alt="Área de trabajo vista desde arriba" width="480"></p>

## Seguridad

- Configurar un **Safety Boundary** en UFACTORY Studio para que el brazo no llegue a las patas del tripié.
- `ejecutar.py` rechaza cualquier punto con alcance > 415 mm o z fuera de 85–250 mm.
