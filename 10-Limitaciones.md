# 10. Limitaciones

El sistema trabaja con **una foto cenital**, reconoce cada objeto por **color, área y forma**, y no tiene sensor en la pinza. Estas son las escenas que quedan fuera de lo que resuelve el código y lo que hace en cada una.

Las reglas del código que explican casi todos los casos:
- Un objeto se ignora si su centro cae fuera del área de las marcas (menos un margen).
- Dentro del rectángulo de la charola (reducido 5 mm) todo objeto de color es **hueco**; fuera, es **pieza**.
- Por cada color se queda **un solo** candidato: el que más se parece al área del STL (pieza) o al área medida del hueco.
- Una pieza se acepta si su área está a ±50 % del STL y pasa la solidez y la proporción de su figura.
- La posición de los huecos sale del ajuste de la charola (Kabsch) con los huecos que sí se vieron.

## Posición de las piezas

| Escena | Qué hace el código | Resultado |
|---|---|---|
| Pieza **de lado** (descansa sobre una cara lateral) | Desde arriba se ve una franja de ~36 × 20 mm: el área no coincide con el STL | `[FALTA]`; no se mueve y la verificación marca su hueco vacío (salida 4) |
| Pieza **al revés** (poste hacia abajo) | La silueta es la de la base, así que el área y la forma pasan; el poste no se ve (calidad < 0.25) y el agarre usa la silueta | La pinza baja a la altura del poste y encuentra la base de 36 mm, más ancha que su apertura de 16 mm: no la toma o la empuja |
| Pieza **inclinada** sobre otra o sobre la orilla de la charola | Área proyectada menor y centro corrido | Puede pasar el filtro con un centro y un ángulo equivocados, o salir como `[FALTA]` |
| Piezas **encimadas** | La de abajo queda tapada; la de arriba está 20 mm más alta de lo que supone el paralaje | La de abajo no se detecta; la de arriba se toma con error de altura |
| Pieza **fuera del área** de las marcas | Se descarta por posición | No se mueve; su hueco queda vacío en la verificación |
| Pieza **tapando una marca** | En la visión se usa `calib_cam.txt`, no las marcas, pero la pieza queda en la orilla del recorte | Si su centro cae en el margen o el recorte la corta, `[FALTA]` |
| Marca tapada **al calibrar la cámara** | Solo hay 3 candidatas o se elige otra mancha | Salida 1; o una homografía mala si una pieza oscura pasa como marca |
| Pieza **fuera de alcance** (> 415 mm del eje del robot) | Se omite antes de planear | `[OMITIDA]`; su hueco queda vacío |

## Piezas en la charola

| Escena | Qué hace el código | Resultado |
|---|---|---|
| Pieza **ya colocada** en su hueco | Se ve del color de su hueco y cuenta como hueco | No se mueve; la verificación la marca llena. Es el comportamiento correcto |
| Pieza **en el hueco de otra** | Cuenta como hueco de *su* color en una posición equivocada; el hueco que ocupa no se ve | El ajuste de la charola se tuerce o sube el residuo; el robot puede soltar sobre la pieza que estorba |
| Pieza **sobre la superficie** de la charola (no en un hueco) | Cae dentro del rectángulo: se toma como hueco y compite con el hueco real de su color | La pieza no se mueve (`[FALTA]`) y su hueco puede quedar mal ubicado |
| Pieza **debajo de la orilla** de la charola | Parte de la pieza queda tapada; el área baja | `[FALTA]` o un centro corrido |
| Pieza **tocando su propio hueco** | Mismo color: pieza y hueco se unen en una mancha | Un solo objeto que se clasifica por la posición de su centro |

## Charola

| Escena | Qué hace el código | Resultado |
|---|---|---|
| Charola **fuera del área**, cortada por el recorte o tapada | El área de la mancha negra no coincide con 110 × 210 mm | Salida 1: no se encontró la charola |
| Charola **boca abajo** | No hay huecos de color | Salida 1: ningún hueco detectado |
| Objeto **negro** grande cerca de la charola (estuche, cable, mano con guante) | Se une a la mancha negra y cambia su área | Salida 1, o una pose de la charola corrida |
| Charola girada 180° | El color de los huecos resuelve la ambigüedad | Funciona |

## Escena y entorno

| Escena | Qué hace el código | Resultado |
|---|---|---|
| **Dos piezas del mismo color** | Se queda con la de área más parecida al STL | Mueve una; la otra queda en la mesa |
| Objeto ajeno **de color** (tapa, cinta, mano) | Si su área y forma pasan el filtro, se toma como pieza | El robot va por un objeto que no es una pieza |
| **Hexágono negro** en la mesa | No tiene color válido y es más chico que la charola | Se ignora. Es el comportamiento esperado |
| Huecos **bloqueados en ciclo** (la pieza A está junto al hueco de B y la B junto al de A, a < 30 mm) | No existe un orden que respete `radioLibre` | Salida 1: no hay orden válido |
| **Cambio fuerte de luz** o sol directo | Los rangos de color se midieron con exposición y blanco fijos | Rojo y naranja (a ~0.02 de tono) o rosa y rojo se confunden |
| **Cámara movida** sin volver a calibrar | La homografía ya no corresponde | Todas las posiciones se corren; hay que correr `rasp_camera_calibration` |
| Robot o mesa **movidos** respecto a la calibración | La matriz mesa → robot ya no corresponde | Agarres corridos; hay que repetir `robot_calibration` |

## Durante la ejecución

| Escena | Qué hace el código | Resultado |
|---|---|---|
| Alguien **mueve una pieza** después de la foto | El plan no se recalcula | El robot baja donde estaba; la verificación lo detecta (salida 4) |
| La pinza **no toma** la pieza o se le cae | No hay sensor de agarre: el plan sigue | La verificación marca el hueco vacío (salida 4) |
| Pieza que entra **inclinada** en su hueco | El poste se ve, aunque chueco | Puede salir como `[ LLENO ]`: la verificación revisa que haya poste, no que esté plano |
| Rectángulo con más de ~3° de error | Es la pieza con menos holgura angular | Queda sobre la boca del hueco en lugar de entrar |

## Regla práctica

Para que el ciclo salga con código 0: piezas **boca arriba, separadas de la charola y dentro del área**, charola completa dentro del cuadro de marcas, nada de color o negro ajeno en la escena, y la misma luz con la que se midieron los colores.
