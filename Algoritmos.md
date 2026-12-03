# Diseño y análisis de algoritmos

Algoritmos del sistema pick and place: qué hace cada etapa, en qué orden y cuánto cuesta. El pseudocódigo sigue a los programas `rasp_camera_calibration.m`, `robot_calibration.m`, `rasp_vision.m` y `ejecutar.py`. La versión para PDF está en [`docs/algoritmos.tex`](https://github.com/Fer1307/TE2004B-Origin-PickPlace-Lite6/blob/main/docs/algoritmos.tex).

**Notación:** $`N`$ píxeles del recorte, $`n`$ piezas ($`\leq 7`$), $`h`$ huecos observados, $`m`$ marcas candidatas, $`c`$ componentes etiquetados.

## Índice

1. [Flujo general del sistema](#algoritmo-1-flujo-general-del-sistema)
2. [Calibración de la cámara](#algoritmo-2-calibración-de-la-cámara)
3. [Calibración del robot](#algoritmo-3-calibración-del-robot)
4. [Detección y clasificación de piezas y huecos](#algoritmo-4-detección-y-clasificación-de-piezas-y-huecos)
5. [Etiquetado por color mediante Union-Find](#algoritmo-5-etiquetado-por-color-mediante-union-find)
6. [Estimación de la pose de la charola mediante Kabsch](#algoritmo-6-estimación-de-la-pose-de-la-charola-mediante-kabsch)
7. [Orientación de las piezas y del poste de agarre](#algoritmo-7-orientación-de-las-piezas-y-del-poste-de-agarre)
8. [Corrección por paralaje y transformación al robot](#algoritmo-8-corrección-por-paralaje-y-transformación-al-robot)
9. [Optimización del orden mediante ramificación y poda](#algoritmo-9-optimización-del-orden-mediante-ramificación-y-poda)
10. [Generación y ejecución del plan Pick and Place](#algoritmo-10-generación-y-ejecución-del-plan-pick-and-place)
11. [Validación y ejecución de órdenes en Python](#algoritmo-11-validación-y-ejecución-de-órdenes-en-python)
12. [Verificación visual de la colocación](#algoritmo-12-verificación-visual-de-la-colocación)

## Códigos de salida del sistema

El sistema usa códigos de salida para indicar cómo terminó la ejecución, identificar en qué etapa ocurrió un error y no continuar con datos inválidos.

| Código | Descripción |
|---|---|
| 0 | Ejecución exitosa del sistema |
| 1 | Error en la visión o en la planificación de movimientos |
| 2 | Archivos de calibración o parámetros faltantes o incompletos |
| 3 | Error de comunicación con el robot o al ejecutar sus movimientos |
| 4 | Uno o más huecos quedaron vacíos en la verificación visual final |

---

## Flujo general

<p align="center"><img src="https://github.com/Fer1307/TE2004B-Origin-PickPlace-Lite6/raw/main/media/process_flowchart.png" alt="Diagrama de flujo del proceso" width="420"></p>

### Algoritmo 1. Flujo general del sistema

**Entrada:** Calibraciones guardadas, parámetros y modo de operación  
**Salida:** Plan y estado final del sistema

- Cargar homografía, ROI, transformación afín y parámetros
- **si** faltan datos de calibración o parámetros **entonces**
   - **devolver** código 2
- **si** movimiento habilitado **entonces**
   - Ejecutar HOME y abrir pinza; detener si falla
- Capturar imagen y detectar piezas y huecos
- Estimar orientación de siluetas y postes de agarre
- Corregir paralaje de piezas y huecos
- Ajustar pose de charola mediante Kabsch y predecir destinos
- Transformar posiciones y orientaciones al marco del robot
- Descartar poses fuera de alcance
- **si** no hay piezas válidas, huecos o una charola válida **entonces**
   - **devolver** código 1
- Optimizar orden mediante ramificación y poda
- **si** no existe orden factible **entonces**
   - **devolver** código 1
- Generar archivo de movimientos y mostrar diagnósticos
- **si** movimiento habilitado **entonces**
   - Validar y ejecutar archivo mediante Python
   - **si** ejecución fallida **entonces**
      - **devolver** código 3
   - Verificar visualmente la colocación y devolver su estado
- **devolver** código 0

---

## Calibración de la cámara

<p align="center"><img src="https://github.com/Fer1307/TE2004B-Origin-PickPlace-Lite6/raw/main/media/camera_calibration_flowchart.png" alt="Diagrama de flujo de la calibración de la cámara" width="460"></p>

### Algoritmo 2. Calibración de la cámara

**Entrada:** Cámara, dimensiones y posiciones físicas de las cuatro marcas  
**Salida:** Homografía $`H`$, región de interés $`ROI`$

- Abrir la cámara y fijar exposición y balance de blancos
- Capturar una imagen después de estabilizar la cámara
- Convertir la imagen a escala de grises
- Obtener el percentil 95 de intensidad, $`b`$
- Identificar componentes oscuros con intensidad menor que $`0.45b`$
- Inicializar el conjunto de marcas candidatas
- **para** cada componente oscuro **hacer**
   - **si** cumple los criterios de área, forma y entorno claro **entonces**
      - Registrar su centro y su rectángulo delimitador
- **para** cada combinación de cuatro candidatas **hacer**
   - Ordenar los centros por esquina y descartar esquinas repetidas
   - Evaluar la diferencia relativa entre las escalas X e Y
   - Conservar la combinación con menor diferencia
- **si** no existe una combinación válida **entonces**
   - **devolver** error de calibración
- **si** la diferencia de escalas supera el 3 % **entonces**
   - Emitir una advertencia
- Construir y resolver el sistema proyectivo de ocho ecuaciones
- Obtener $`H`$ y delimitar el $`ROI`$ con un margen de 25 píxeles
- Guardar la calibración y visualizar las marcas
- **devolver** $`H,ROI`$

**Complejidad.** Con $`N`$ píxeles, $`m`$ candidatas y $`B_i`$ el área de cada caja examinada, una cota es $`O(N+\sum_i B_i+m^4)`$. Si las cajas tienen solapamiento limitado, se simplifica a $`O(N+m^4)`$. Memoria: $`O(N+m)`$.

---

## Calibración del robot

<p align="center"><img src="https://github.com/Fer1307/TE2004B-Origin-PickPlace-Lite6/raw/main/media/robot_calibration_flowchart.png" alt="Diagrama de flujo de la calibración del robot" width="400"></p>

### Algoritmo 3. Calibración del robot

**Entrada:** Puntos físicos $`P`$, puntos medidos del robot $`Q`$, desplazamiento $`o`$  
**Salida:** Matriz afín $`A`$ y errores de calibración

- Definir cuatro puntos de referencia del área de trabajo
- Registrar las coordenadas correspondientes del robot
- **para** cada punto de referencia $`P_i`$ **hacer**
   - $`M_i\gets P_i-o`$
- Estimar $`A`$ por mínimos cuadrados entre $`M`$ y $`Q`$
- **para** cada punto de calibración **hacer**
   - Transformar $`M_i`$ al marco del robot
   - Calcular la distancia entre la posición estimada y la medida
- Calcular el error promedio del ajuste
- **para** cada punto de prueba independiente **hacer**
   - Restar el desplazamiento $`o`$ y aplicar $`A`$
   - Calcular el error respecto a la medición del robot
- Guardar $`A`$ y $`o`$ junto con los datos de calibración
- **devolver** $`A,o`$ y errores

**Complejidad.** Con $`p`$ puntos de ajuste y $`q`$ de validación: tiempo y almacenamiento $`O(p+q)`$, pues el número de coeficientes afines es fijo.

---

## Detección y clasificación
### Algoritmo 4. Detección y clasificación de piezas y huecos

**Entrada:** Imagen $`I`$, homografía $`H`$, ROI, umbrales HSV y modelos de área  
**Salida:** Piezas $`P`$, huecos observados $`D`$ y pose preliminar de charola

- Recortar $`I`$ y ajustar la homografía al origen del recorte
- Calcular el percentil 95 de intensidad $`r`$ y el factor $`215/\max(r,1)`$
- **para** cada píxel del recorte **hacer**
   - Convertir a HSV, normalizar brillo y asignar clase de color
- Segmentar regiones oscuras con umbral $`0.45r`$
- Seleccionar la región más próxima al área nominal de la charola
- **si** no existe una región dentro de la tolerancia **entonces**
   - **devolver** error de visión
- Rellenar la máscara y estimar centro y eje principal por momentos
- Etiquetar por grupo de color mediante Union-Find (Algoritmo [5](#algoritmo-5-etiquetado-por-color-mediante-union-find))
- **para** cada componente dentro del área de trabajo **hacer**
   - Calcular centroide, área física, color mayoritario, solidez y proporción
   - **si** la clase es roja o naranja **entonces**
      - Reclasificar como cruz si solidez $`<0.85`$; si no, como círculo
   - Proyectar el centroide en los ejes locales de la charola
   - **si** $`|u|\leq100`$ mm y $`|v|\leq50`$ mm **entonces**
      - Conservar el mejor hueco de su clase dentro de la tolerancia de área
   - **si no**
      - **si** cumple criterios de área y geometría **entonces**
         - Conservar la mejor pieza de su clase según error de área
- **devolver** $`P,D`$ y pose preliminar

**Complejidad.** La clasificación HSV es $`O(N)`$ para siete clases. El etiquetado incluye búsquedas de raíces, ordenamiento de $`c`$ regiones y rellenos de cajas. Con $`U`$ el costo total de las operaciones de conjuntos disjuntos y $`b_i`$ puntos extremos usados para la envolvente, una cota es $`O(N+U+c\log c+\sum_i B_i+\sum_i b_i\log b_i)`$. Memoria $`O(N)`$; no se afirma linealidad estricta ni la cota de unión por rango, que no se implementa.
### Algoritmo 5. Etiquetado por color mediante Union-Find

**Entrada:** Matriz de clases $`C`$, radio $`R=3`$, fracción $`f=0.35`$, área mínima 50  
**Salida:** Matriz de etiquetas finales $`L`$

- Agrupar rojo y naranja en una misma clase de unión
- Inicializar etiquetas y conjuntos disjuntos vacíos
- **para** cada píxel clasificado **hacer**
   - Examinar vecinos ya visitados del mismo grupo a distancia local $`R`$
   - **si** no hay etiquetas vecinas compatibles **entonces**
      - Crear una etiqueta y un conjunto nuevo
   - **si no**
      - Asignar una etiqueta vecina y unir las raíces compatibles
      - Comprimir los caminos durante la búsqueda de raíces
- Compactar etiquetas según sus raíces y contar áreas
- Identificar la región vecina de mayor área para cada componente
- Ordenar componentes por área ascendente
- **para** cada componente en ese orden **hacer**
   - **si** su raíz difiere de la raíz vecina y su área es menor que $`f`$ veces la vecina **entonces**
      - Absorber el componente en la región vecina y actualizar áreas
- Descartar regiones con menos de 50 píxeles y compactar etiquetas
- **para** cada componente restante **hacer**
   - Rellenar huecos internos en su caja delimitadora sin sustituir otras etiquetas
- **devolver** $`L`$

---

## Pose de la charola
### Algoritmo 6. Estimación de la pose de la charola mediante Kabsch

**Entrada:** Huecos corregidos por paralaje, modelo STL y centro de charola corregido  
**Salida:** Destinos predichos $`D^*`$, ángulo $`\theta_c`$ y residual máximo

- **si** no se detectó ningún hueco **entonces**
   - **devolver** error de visión
- Asociar cada hueco observado con su centro del modelo por color
- Expresar las observaciones en un marco cartesiano derecho
- **si** solo existe una correspondencia **entonces**
   - Añadir la correspondencia entre los centros de la charola
- Calcular los centroides $`\bar m`$ y $`\bar d`$ de ambos conjuntos
- Centrar los conjuntos de puntos $`M_c`$ y $`D_c`$
- $`Q\gets M_c^T D_c`$
- Descomponer $`Q`$ mediante SVD: $`Q=U\Sigma V^T`$
- $`R\gets V\operatorname{diag}(1,\operatorname{sign}(\det(VU^T)))U^T`$
- $`t\gets \bar d-R\bar m`$  *(Centroides como columnas)*
- Obtener $`\theta_c`$ a partir de la matriz $`R`$
- **para** cada hueco $`M_i`$ del modelo **hacer**
   - $`D_i^*\gets RM_i+t`$
   - Convertir el destino al marco del área de trabajo
- Calcular el residual máximo de los huecos observados
- **devolver** $`D^*,\theta_c`$ y residual máximo

**Complejidad.** Para $`h`$ correspondencias y $`n`$ destinos, Kabsch cuesta $`O(h+n)`$ en tiempo y espacio. La SVD es de una matriz $`2\times2`$. La pose preliminar por momentos y la segmentación de la charola ya se contabilizan en la etapa 3.
Pose preliminar usada en la clasificación: $`\theta=\tfrac12\operatorname{atan2}(2C_{xy},C_{xx}-C_{yy})`$. Kabsch determina la pose definitiva después de corregir el paralaje.

---

## Orientación de piezas y agarre
### Algoritmo 7. Orientación de las piezas y del poste de agarre

**Entrada:** Piezas detectadas, imagen gris, homografía, simetrías y fases STL  
**Salida:** Orientación de silueta $`\theta_i`$, agarre $`\alpha_i`$ y calidad $`q_i`$

- **para** cada pieza detectada $`i`$ **hacer**
   - $`\theta_i\gets 0`$
   - **si** la pieza no es circular **entonces**
      - Extraer el contorno y convertirlo al marco cartesiano en mm
      - **si** el contorno contiene al menos ocho puntos **entonces**
         - Centrar los puntos del contorno
         - Obtener distancias radiales $`r_j`$ y ángulos $`\phi_j`$
         - $`F_k\gets\sum_j r_j e^{-\mathrm{i}k\phi_j}`$
         - $`\theta_i\gets(\phi_{ref}-\arg F_k)/k`$ módulo $`360^\circ/k`$
         - Elegir el representante angular centrado en cero
   - Delimitar una región de 7 mm alrededor del centroide
   - Obtener magnitudes $`g_j`$ y direcciones $`\beta_j`$ mediante Sobel
   - $`G_4\gets\sum_j g_j e^{\mathrm{i}4\beta_j}`$
   - $`q_i\gets |G_4|/\max(\sum_j g_j,\varepsilon)`$
   - Estimar el ángulo del poste a partir de $`\arg(G_4)/4`$
   - Transformar la dirección del poste al marco cartesiano de la mesa y asignarla a $`\alpha_i`$
   - **si** $`q_i<0.25`$ **entonces**
      - $`\alpha_i\gets\theta_i`$
- **devolver** $`\theta,\alpha,q`$

**Complejidad.** Con $`B_i`$ píxeles de caja, $`b_i`$ de borde y $`g_i`$ de ventana de agarre, tiempo $`O(\sum_i(B_i+b_i+g_i))`$. Para siete piezas fijas, $`O(N)`$. Memoria auxiliar $`O(N)`$ como cota. Se calcula un armónico, no una FFT completa.

---

## Paralaje y coordenadas
### Algoritmo 8. Corrección por paralaje y transformación al robot

**Entrada:** $`P,D,H,A,o`$, alturas, ajustes, orientaciones y modelo STL  
**Salida:** Poses válidas de recogida y colocación

- Estimar el nadir $`N`$ mediante el centro de la imagen completa
- **para** cada clase de pieza y hueco **hacer**
   - Seleccionar la altura $`h`$ correspondiente al tipo de objeto
   - $`X_c\gets N+(X-N)(1-h/H_{cam})`$
- Corregir el centro de charola con la altura del hueco
- Obtener destinos $`D^*`$ y ángulo $`\theta_c`$ mediante el Algoritmo [6](#algoritmo-6-estimación-de-la-pose-de-la-charola-mediante-kabsch)
- **para** cada pieza detectada $`i`$ **hacer**
   - Transformar $`P_i`$ y $`D_i^*`$ al marco del robot restando $`o`$
   - Aplicar ajustes finos de recogida y colocación
   - **si** ambas posiciones están dentro del radio máximo configurado **entonces**
      - Transformar las direcciones de agarre, figura y charola
      - Obtener yaw de recogida considerando simetría de $`90^\circ`$
      - **si** la pieza es circular **entonces**
         - $`\Delta\theta\gets0`$
      - **si no**
         - Obtener el giro mínimo equivalente según la simetría
      - Obtener yaw de colocación sumando el giro con signo calibrado
      - Registrar las poses válidas
- **si** no existen poses válidas **entonces**
   - **devolver** error de visión
- **devolver** poses de recogida y colocación

**Complejidad.** Tiempo y almacenamiento de resultados $`O(n+h)`$; cada transformación tiene dimensión fija. El costo de Kabsch se contabiliza en la etapa 4. El radio de alcance se lee de los parámetros; 415 mm es el valor utilizado.

---

## Optimización del orden
### Algoritmo 9. Optimización del orden mediante ramificación y poda

**Entrada:** Poses $`P,D`$, HOME, radio de bloqueo, velocidad $`v`$, aceleración $`a`$  
**Salida:** Mejor orden $`O^*`$ y tiempo XY estimado $`T^*`$

- Calcular tiempos de traslado con perfiles triangular o trapezoidal
- Construir costos desde HOME, costos entre piezas y matriz de bloqueos
- Acumular costo fijo $`F`$ de recoger y transportar cada pieza a su destino
- Calcular el costo mínimo de entrada $`m_j`$ de cada pieza
- $`UB\gets\infty`$; $`O^*\gets\varnothing`$
- Construir una secuencia inicial eligiendo la entrada factible más barata
- **si** la secuencia inicial está completa **entonces**
   - Guardar su orden en $`O^*`$ y su costo variable en $`UB`$
- Inicializar DFS iterativo con una secuencia parcial vacía
- **mientras** existan niveles por explorar **hacer**
   - Seleccionar el siguiente candidato no explorado del nivel
   - **si** se agotaron los candidatos del nivel **entonces**
      - Retroceder y liberar la última pieza seleccionada
   - **si no, si** el candidato no está usado ni bloqueado por piezas colocadas **entonces**
      - Calcular costo acumulado $`c`$ al añadir el candidato
      - $`LB\gets c+\sum_{j\text{ restantes tras añadir candidato}}m_j`$
      - **si** $`LB<UB`$ **entonces**
         - Añadir candidato y marcarlo como usado
         - **si** la secuencia está completa **entonces**
            - $`O^*\gets`$ secuencia actual; $`UB\gets c`$
            - Liberar el candidato y continuar en el mismo nivel
         - **si no**
            - Avanzar al siguiente nivel y reiniciar sus candidatos
      - **si no**
         - Descartar la rama
- **si** $`UB=\infty`$ **entonces**
   - **devolver** error: no existe un orden factible
- **devolver** $`O^*,UB+F`$

**Complejidad.** Preprocesamiento $`O(n^2)`$; vecino más cercano con restricciones $`O(n^3)`$. El árbol tiene $`\Theta(n!)`$ estados sin poda. Una cota conservadora de tiempo es $`O(n^2n!)`$, incluyendo comprobación de candidatos y cotas. Memoria $`O(n^2)`$ por matrices; estado DFS $`O(n)`$. El objetivo modela traslados XY y no incluye el regreso final a HOME.

---

## Generación y ejecución
### Algoritmo 10. Generación y ejecución del plan Pick and Place

**Entrada:** Orden óptimo, poses, alturas, velocidades y modo de ejecución  
**Salida:** Archivo de movimientos y estado de ejecución

- Iniciar el plan con una instrucción HOME
- **para** cada pieza $`i`$ en el orden óptimo **hacer**
   - Añadir movimiento sobre la pieza a altura segura con yaw de agarre
   - Añadir descenso a la altura de agarre
   - Añadir cierre de pinza y tiempo de espera
   - Añadir elevación a la altura segura
   - Añadir traslado sobre el destino con yaw de colocación
   - Añadir descenso a la altura de liberación
   - Añadir apertura de pinza y tiempo de espera
- Añadir elevación desde el último destino, retorno a HOME y fin
- Guardar el plan temporal y renombrarlo como archivo definitivo
- Mostrar y guardar los resultados de visión
- **si** la ejecución física está habilitada **entonces**
   - Enviar el plan al ejecutor (Algoritmo [11](#algoritmo-11-validación-y-ejecución-de-órdenes-en-python))
   - **si** el ejecutor devuelve un error **entonces**
      - **devolver** error de ejecución
- **devolver** plan y estado

**Complejidad.** El generador escribe $`7n+3`$ órdenes ejecutables (incluyendo HOME inicial, elevación final y HOME final), además de FIN. Tiempo $`O(n)`$ y archivo $`O(n)`$; Python conserva el plan en memoria $`O(n)`$. Diagnósticos de imagen se contabilizan aparte. No se modela el tiempo físico ni el controlador interno del SDK.
### Algoritmo 11. Validación y ejecución de órdenes en Python

**Entrada:** Archivo de movimientos y opción de ejecución en seco  
**Salida:** Estado de ejecución

- Leer todas las órdenes y comprobar que exista FIN al final
- **para** cada orden del archivo **hacer**
   - Validar tipo y argumentos de la orden
   - **si** la orden es MOV **entonces**
      - Comprobar alcance radial, altura, velocidad y aceleración
   - **si** la orden es inválida **entonces**
      - **devolver** código 2
- **si** modo seco **entonces**
   - **devolver** código 0 sin conectar el robot
- Conectar al robot; si falla, devolver código 3
- Limpiar errores, habilitar movimiento y configurar modo y estado
- **para** dos ciclos de preparación **hacer**
   - Cerrar la pinza, esperar 1 s, abrirla y esperar 1 s
- Detener accionamiento de la pinza
- **para** cada orden válida **hacer**
   - Ejecutar HOME, MOV o PINZA según corresponda
   - Esperar fin de movimiento o pausa de pinza y revisar respuesta
   - **si** ocurre un error de ejecución **entonces**
      - Intentar recuperar estado y elevar hasta altura segura si procede
      - Desconectar y devolver código 1
- Desconectar y devolver código 0

La validación de límites no comprueba colisiones ni confirma físicamente el estado de la pinza.

---

## Verificación visual
### Algoritmo 12. Verificación visual de la colocación

**Entrada:** Imagen inicial, destinos predichos, homografía, piezas detectadas  
**Salida:** Estado de los siete huecos e imagen de verificación

- Capturar una segunda imagen con el robot en HOME
- Recortar y convertir a escala de grises
- **para** cada pieza detectada inicialmente **hacer**
   - Medir magnitud promedio de Sobel en su ventana de agarre de 7 mm
- Obtener la mediana de las mediciones como referencia $`E_{ref}`$
- Reclasificar colores y detectar charola y componentes de la segunda imagen
- Identificar las piezas válidas que permanecen fuera de la charola
- $`vacios\gets0`$
- **para** cada destino físico $`D_i^*`$ **hacer**
   - Predecir posición aparente del poste con altura de 19 mm
   - Transformar esa posición a píxeles mediante la homografía inversa
   - Medir magnitud promedio de Sobel $`E_i`$ alrededor del poste esperado
   - **si** $`E_i\geq0.65E_{ref}`$ y la pieza no se detecta fuera de la charola **entonces**
      - Marcar hueco lleno con cruz verde
   - **si no**
      - Marcar hueco vacío con X roja y registrar motivo probable
      - $`vacios\gets vacios+1`$
- Guardar y mostrar la imagen de verificación
- **si** $`vacios>0`$ **entonces**
   - **devolver** código 4 (sin reintento automático)
- **devolver** código 0

**Complejidad.** La segunda clasificación y etiquetado tienen la misma cota que la etapa 3; se añaden ventanas Sobel y una mediana de hasta siete referencias. La comprobación de destinos usa una búsqueda lineal en el plan por clase. Para siete clases fijas, estos costos adicionales son $`O(N)`$ como cota. Memoria $`O(N)`$.

---

## Resumen de complejidad

| Etapa | Tiempo (cota superior) |
|---|---|
| Cámara | $`O(N+\sum_i B_i+m^4)`$ |
| Robot | $`O(p+q)`$ |
| Detección | $`O(N+U+c\log c+\sum_i B_i+\sum_i b_i\log b_i)`$ |
| Kabsch | $`O(h+n)`$ |
| Orientación | $`O(\sum_i(B_i+b_i+g_i))`$ |
| Paralaje y coordenadas | $`O(n+h)`$ |
| Optimización | $`O(n^2n!)`$ |
| Generación y ejecución | $`O(n)`$ (órdenes, no tiempo físico) |

$`N`$: píxeles; $`m`$: marcas candidatas; $`p,q`$: puntos de ajuste y validación; $`c`$: componentes; $`B_i`$: área de caja delimitadora; $`b_i`$: puntos de envolvente o borde según etapa; $`g_i`$: píxeles de ventana; $`U`$: costo de Union-Find; $`h`$: huecos observados; $`n`$: piezas. El etiquetado ordena regiones y recorre cajas, por lo que no se garantiza $`O(N)`$ para toda imagen. La verificación detecta posibles fallos pero no replanifica ni garantiza el encaje físico.

---

## Preguntas frecuentes sobre la detección

### 3. ¿Guarda todas las características que utiliza para reconocerlas?

No. Hay algunas características que **calcula durante la detección**, pero no guarda individualmente:

- Rangos HSV y valores HSV medidos.
- Solidez (`Solidity`).
- Relación de aspecto.
- Coincidencia del contorno con los bordes Sobel.
- Puntuación utilizada para seleccionar la mejor región.

Esas características ayudan a decidir si una región corresponde a una figura válida, pero no quedan almacenadas en `piezas` ni `destinos`.