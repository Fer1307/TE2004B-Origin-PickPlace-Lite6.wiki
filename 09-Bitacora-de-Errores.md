# 9. Bitácora de errores

## Etapa 1 (laptop)

| # | Síntoma | Causa | Solución |
|---|---|---|---|
| 1 | `raspi()`: *Transport layer object is corrupted* | Servidor R2026a requiere libcamera 0.7; faltaban nnpy/tornado | R2026b + parche g++/`lc_compat.h` + dependencias |
| 2 | Copiar libcamera 0.7: símbolos indefinidos | ABI incompatible | Descartado |
| 3 | MATLAB no abre desde el dock | Sin enlace en `$PATH` ni `.desktop` | Symlink + `.desktop` con `StartupWMClass` |
| 4 | Sin enlace Ethernet al robot (carrier 0) | Driver r8169 en Killer E3000 | Regla udev + `r8125-dkms` + blacklist |
| 5 | Pinza no abría/cerraba al iniciar | Sin inicialización | Cerrar/abrir al arrancar |
| 6 | Aviso con `sync=false` | Firmware v1.12.7 no lo acepta | Se quitó el argumento |
| 7 | Error al graficar | Variable `py` tapa el paquete de Python | Renombrada |
| 8 | "Solo 3 marcas candidatas" | Umbral 0.55 muy bajo para esa luz | `factorUmbral = 0.65` + ventana de área |
| 9 | Error C21 / código −9 en la 2.ª pieza | Blending con cambio de yaw | `radioBlend = 0`, `esperarCadaMov = true` |
| 10 | Pentágono tomado por el lado equivocado del poste | Yaw sacado de la silueta | Medir el poste 10 × 10 en la imagen |
| 11 | `snapshot` falla en la 2.ª corrida | Cámara ocupada | 3 reintentos + `clear cam r` |
| 12 | "Cruz fuera de alcance (> 405 mm)" | Cerca del límite | Acercar la charola o `alcanceMax = 415` |
| 13 | Agarre/soltado corrido ~1 mm en X | Error residual de calibración | Trims |

Errores previos al CAD/entorno: venv bloqueado por el antivirus en Windows; MATLAB se cerraba con el SDK (→ `OutOfProcess`); 1024×768 inválida (solo MJPG); `/dev/video0` ocupado por `mwUnifiedSrvr`; muestreo HSV de la cinta azul contaminado por la madera.

## Etapa 2 (Raspberry Pi)

| # | Síntoma | Causa | Solución |
|---|---|---|---|
| 14 | `Solidity` not supported for code generation | `regionprops` no la calcula en C | `Extent` en marcas; envolvente propia en piezas |
| 15 | *Unable to reassign nontunable property 'Title'* | Dos títulos en `displayImage` | Un solo título |
| 16 | *Unable to connect to Raspberry Pi* | IP de Wi‑Fi cambió (.246 → .210) | `hostname -I`; actualizar la IP |
| 17 | 0 marcas candidatas | Se rellenaba lo oscuro de toda la imagen | Buscar dentro del papel; umbrales relativos + anillo |
| 18 | 2 y luego 0 candidatas con otra exposición | Exposición automática + umbral fijo | Exposición fija + percentil 95 |
| 19 | Imagen PPM corrupta al subirla | Binario tratado como texto | Convertir a PNG |
| 20 | *left-hand side ... complex* | `str2double` en codegen | `real(str2double(...))` |
| 21 | Cuadrado rosa detectado como rojo | Con cámara fija el rosa mide H ≈ 0.985 | Nuevos rangos de rojo, rosa y naranja |
| 22 | Cruz y pentágono no detectados | `imclose` 7×7 los unió | Cierre 3×3 |
| 23 | Huecos predichos corridos 15–30 mm | Hueco rosa tomado como rojo → Kabsch torcido | Se corrige con #21 |
| 24 | Área de la estrella casi fuera de tolerancia | `areaHueco` era la boca, no el piso | Áreas de hueco medidas |

## Robustez

| # | Síntoma | Causa | Solución |
|---|---|---|---|
| 25 | Dos piezas juntas desaparecen | Etiquetado sin color | `etiquetarPorColor` |
| 26 | Pieza partida en dos | Sombra del poste | Unión del mismo color a 3 px |
| 27 | Cruz sola no detectada | Caras oscuras entre rojo y naranja | S mínima 0.60 + grupo rojo/naranja |
| 28 | Pieza pegada a la charola tomada como hueco | Sombra unida a la mancha negra | Charola por forma conocida, reducida 5 mm |
