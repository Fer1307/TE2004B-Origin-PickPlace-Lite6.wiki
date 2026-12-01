# 7. Robustez: piezas pegadas y verificación final

Una vez que el ciclo funcionó, las pruebas mostraron cuatro casos donde se perdían piezas. Todos se corrigieron en `rasp_vision.m` y `pick_and_place.m`.

```mermaid
flowchart TD
    A[Pieza no detectada] --> B{¿Qué toca?}
    B -->|Otra pieza de otro color| C[Etiquetado por color<br/>union-find]
    B -->|Nada, pero sale partida| D[Unión del mismo color hasta 3 px<br/>+ grupo rojo/naranja]
    B -->|La charola| E[Charola por su forma conocida<br/>rectángulo 110x210 reducido 5 mm]
    C --> V[Verificación final con 2.ª foto]
    D --> V
    E --> V
```

## Caso 1: dos piezas de distinto color que se tocan

- **Causa:** el etiquetado juntaba todo lo que tuviera color. Dos piezas juntas (o a 1–3 px, que el cierre de 3×3 tapaba) salían como un solo objeto, que no pasaba el filtro de área ni de forma. Se perdían las dos.
- **Solución:** `etiquetarPorColor(C, 0.35, 50)`:
  1. Une píxeles vecinos **solo si son del mismo color** (unión de conjuntos, una pasada, O(N)).
  2. Una mancha de menos del 35 % de su vecina se absorbe en ella (bordes o reflejos de otro tono no parten la pieza). Dos piezas reales miden al menos ~55 % una de otra, así que nunca se unen.
  3. Rellena los huecos de cada objeto dentro de su caja y descarta manchas < 50 px.
- **Resultado (Python, foto real):** cruz y pentágono tocándose o a 1–3 px: **0/21 → 21/21** separadas. Escena normal: área cambia ≤ 1.6 %, centro ≤ 0.09 mm.

## Caso 2: pieza partida por la sombra del poste

- **Causa:** la sombra del poste deja una línea sin color de 1–2 px. Sin el cierre morfológico, la pieza quedaba en dos mitades con área incorrecta.
- **Solución:** se unen píxeles **del mismo color** hasta a 3 px (`R = 3`). Colores distintos siguen sin unirse.
- **Resultado:** cruz partida y pegada al pentágono, completa y separada en **15/15** casos.

## Caso 3: la cruz roja se perdía sola

- **Causa:** las caras oscuras de la cruz miden H ≈ 0.029–0.06 y S ≈ 0.88: justo en la frontera rojo/naranja y en el mínimo de saturación del rojo. Con el etiquetado por color, la cruz quedaba en pedazos rojos, naranjas y sin color.
- **Solución:** S mínima del rojo de 0.88 a **0.60**, y **rojo y naranja cuentan como un solo grupo** al unir píxeles; la mayoría de votos decide el color final. El rosa ya está separado por tono (0.85–1.0).

## Caso 4: pieza pegada a la charola

- **Causa:** las caras laterales y la sombra de la pieza (oscuras) se unían a la mancha negra de la charola. Al rellenar esa mancha, la pieza quedaba encerrada y se clasificaba como **hueco**. Dependía de qué tan oscura saliera la sombra de cada lado.
- **Solución:** ya no se usa la silueta de la charola para decidir. Se usa **su forma conocida**: rectángulo de 210 × 110 mm, con centro y ángulo sacados de los momentos de la mancha negra. Un objeto es hueco solo si su centro cae dentro de ese rectángulo **reducido 5 mm**. Una pieza pegada por fuera queda a más de ~12 mm del borde interior.
- **Resultado:** piezas pegadas arriba, abajo, izquierda y derecha: **0/4 → 4/4**. Escena normal: 0 errores.
- **Límite:** si una pieza se mete debajo de la charola o queda encima de su orilla, el resultado puede variar.

## Verificación final

Con el robot ya en HOME:
1. Otra foto.
2. Para cada hueco se miden los **bordes del poste 10 × 10** en su centro (el color no sirve: una pieza colocada se ve igual que su hueco). La referencia sale de los postes en la primera foto, así que se adapta a la luz.
3. Busca piezas que sigan fuera de la charola.
4. Imprime `[ LLENO ]` / `[ VACIO ]` por hueco, guarda `verificacion.ppm` (cruz verde = lleno, X roja = vacío) y sale con **código 4** si falta alguno.

Primera prueba real: detectó bien los 3 casos (pentágono afuera, cuadrado chueco, hueco de la cruz vacío).

## Estado

| Corrección | Probado en Python | Probado compilado en la Pi |
|---|---|---|
| Etiquetado por color | Sí, con foto real | Pendiente |
| Unión del mismo color a 3 px | Sí, simulado | Pendiente |
| Grupo rojo/naranja | Sí, con foto real | Pendiente |
| Charola por forma conocida | Sí, con foto real | Pendiente |
| Verificación final | — | 3/3 casos bien; `fLleno = 0.65` (medido: lleno ≥ 0.8, vacío ≤ 0.5) |

**Límites que no se pueden resolver con una cámara cenital:** piezas encimadas (la de abajo queda tapada) y una pieza tocando su propio hueco (mismo color; no pasa en la práctica por el borde negro).
