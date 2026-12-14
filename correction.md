# Devolución del TP8 (Parte 1) — Preguntas 3 y 6
[**NOTA de Joaquin**: Lo que sigue es una corrección automática usando un agente basado en modelos de lenguajes (DeepSeek Flash 4.1) instruido para recorrer los readmes de las entregas, detectar concensos y resaltar "respuestas interesantes" de la entrega. El reporte está decorado con notas como esta en las que explico algunas cosas que me parecen importantes, sobre todo en las que el agente contradice algunas de las cosas que expliqué en clase y que son importantes. Les recomiendo leerlo todo! Más allá del reporte que no asiga nota alguna, todas las entregas están aprobadas, con una nota a definir en estos días y que se promediará para la nota final.]

## 1. Alcance y criterio

Se revisaron las 44 entregas subidas al repositorio (PR #1 a #44). Como varias son entregas grupales y comparten el mismo texto, el análisis se hizo sobre **alrededor de 22 respuestas distintas**. Por eso van a encontrar carpetas con README idénticos: es esperable dentro de un trabajo grupal, y no invalida la entrega.

Este informe se concentra en las preguntas 3 y 6: por qué la red 2-2-1 con ReLU no aprende XOR y por qué la red con Tanh sí puede hacerlo. Los conteos de semillas que se citan son los que reportó cada grupo; **no son directamente comparables** porque no todos usaron la misma tasa de aprendizaje, la misma cantidad de épocas ni la misma forma de inicializar los pesos.

## 2. La idea central

Si tienen que quedarse con una sola idea, es esta:

> ReLU no falla porque “sea lineal”, sino porque puede dejar neuronas muertas y, con solo dos neuronas ocultas, la red se queda sin las dos fronteras que XOR necesita. Tanh evita ese problema porque su gradiente no se anula, pero tampoco es infalible: puede saturarse y aprender más lento.

[**NOTA de Joaquin**: Esto es lo correcto y lo que intenté expresar en clase. Es super importante. Mi explicación de que la red con ReLU no puede representar el XOR es incorrecta, no solo por que ReLU no es lineal (es lineal a trozos), si no que ReLU **si** puede representar el XOR con dos neuronas (eligiendo bien dos rectas, el XOR es separable) y el motivo por el que a veces falla es por que alguna de las neuronas se muere o por que el entrenamiento se estanca en un mínimo local. En el primer caso, no hay solución más que reiniciar los pesos y probar nuevamente. En el segundo, se puede cambiar el learning rate y seguir entrenando.]

El consenso de la clase es amplio en el mecanismo. Las diferencias aparecen en la **precisión de la explicación** y en la **evidencia experimental**, no en la conclusión.

## 3. Pregunta 3: ¿por qué la red con ReLU no aprende XOR?

### 3.1 Lo que respondió la mayoría

Casi todas las entregas coinciden en estos puntos:

1. **XOR no es linealmente separable.** Los casos con salida 0, `(0,0)` y `(1,1)`, y los casos con salida 1, `(0,1)` y `(1,0)`, quedan en diagonales opuestas. Ninguna recta sola puede separarlos; hacen falta al menos dos fronteras de decisión, y por eso se necesitan las dos neuronas de la capa oculta.
2. **ReLU puede matar neuronas.** Para `z ≤ 0`, ReLU devuelve 0 y su derivada también es 0. Si una neurona oculta da 0 para las cuatro entradas, no recibe gradiente y sus pesos dejan de actualizarse: queda “muerta”.
3. **Con dos neuronas no hay redundancia.** Si una muere, la red se queda con una sola frontera y se comporta como un clasificador lineal. Si mueren las dos, la salida es constante.
4. **El problema es de entrenamiento, no de representación.** La arquitectura sí puede representar XOR con los pesos adecuados; lo que falla es que el descenso de gradiente no siempre encuentra esos pesos.
5. **El resultado depende de la inicialización.** El sesgo arranca en 0 y los pesos se inicializan en `[-1, 1]`, así que una neurona con sus dos pesos negativos nace muerta. Por eso distintas semillas dan distintos resultados.

También hay coincidencia en las **señales de falla**: la pérdida se estanca en `0.25` cuando la red responde `0.5` para todo, o en `0.1667` cuando logra separar un solo caso y acierta 3 de 4.

### 3.2 Los matices que hacen la diferencia

**a) “ReLU es lineal” vs. “ReLU es lineal a trozos”.** Esta es la diferencia conceptual más importante.

- Varias respuestas dicen que ReLU “es una función lineal” y que por eso no puede resolver XOR. Es una simplificación: ReLU es una función no lineal, lineal a trozos. Una neurona ReLU activa en todos los casos se comporta como una recta, pero dos neuronas ReLU bien ubicadas sí pueden representar XOR.
- Las respuestas más precisas (Romagnoli / Di Nardi / Albertuz, Defelipe / Budini / Gubia, Svetlich / Cossio / Soto, Rea, Acuña, Pissaco / Juárez) aclaran exactamente eso: la arquitectura puede representar XOR; el problema es que el entrenamiento no llega a esos pesos. Dos grupos incluso dan un ejemplo con pesos puestos a mano:
  `h1 = ReLU(x1 + x2)`, `h2 = ReLU(x1 + x2 − 1)`, `salida = h1 − 2·h2`.

**b) Neuronas muertas vs. mínimos locales.** La mayoría atribuye la falla al “dying ReLU”. Algunas respuestas agregan, correctamente, que el entrenamiento también puede quedar atrapado en un mínimo local aunque las neuronas estén vivas (Pissaco / Juárez, Teves, Panico / Sánchez, Grillo / Helfer). Es un matiz que enriquece la respuesta.

**c) La probabilidad de nacer muerta.** Defelipe / Budini / Gubia calculan que, con sesgo 0 y pesos en `[-1, 1]`, la probabilidad de que una neurona tenga sus dos pesos negativos es `1/4`, y la de que al menos una de las dos nazca muerta es aproximadamente `44%`. Es un argumento muy bueno para explicar por qué el problema aparece tanto en la práctica.

[**NOTA de Joaquin**: Kudos a Romagnoli / Di Nardi / Albertuz, Defelipe / Budini / Gubia, Svetlich / Cossio / Soto, Rea, Acuña, Pissaco / Juárez por aclarar que el entrenamiento no llega a setear los pesos correctamente. En especial a  Romagnoli / Di Nardi Papovich / Albertuz y Defelipe / Budini / Gubia por la idea de demostrar que se puede seteando los pesos a mano!

Felicitaciones también al grupo de Defelipe / Budini / Gubia por calcular la probabilidad e que una neurona tenga sus dos pesos negativos y de que al menos una neurona nazca inactiva. ]

### 3.3 Evidencia experimental reportada

| Grupo (carpetas) | Semillas con ReLU | Semillas con Tanh |
|---|---|---|
| Teves / Bamba (#21, #38) | 1 de 10 | 8 de 10 |
| Carballo / Basaj / Miglio (#9, #10, #11) | 1 de 10 | 7 de 10 |
| Panico / Sánchez (#24, #25) | 1 de 10 | no reportado |
| Romagnoli / Di Nardi / Albertuz (#12, #14, #31) | 4 de 20 | 19 de 20 |
| Defelipe / Budini / Gubia (#20, #27, #42) | 4 de 20 | 18 de 20 (1000 épocas) |
| Mendoza (#16) | 9 de 30 | 26 de 30 (3000 pasos, lr 0.05) |
| Svetlich / Cossio / Soto (#32, #33, #37) | 25 de 100 | 91 de 100 |
| Pissaco / Juárez (#13, #19) | 1 éxito en 6 corridas | no reportado |

**No comparen estos porcentajes como si fueran el mismo experimento.** Por ejemplo, Mendoza muestra que con Tanh, 1000 pasos y tasa 0.01 la red no aprendió en ninguna semilla, pero con 3000 pasos y tasa 0.05 aprendió en 26 de 30. La tasa de aprendizaje y la cantidad de épocas cambian mucho el resultado.

### 3.4 Errores o simplificaciones frecuentes

- Decir “ReLU es lineal” sin aclarar que es **lineal a trozos**. ReLU no es lineal; lo que ocurre es que una neurona activa en todos los casos se comporta como una recta [**NOTA de Joaquin**: Esta fue una simplificación que yo también hice en clase.]. 
- Decir “la arquitectura no puede representar XOR”. Es falso: puede representarlo; lo que falla es el entrenamiento. [**NOTA de Joaquin**: Lo dije yo en el enunciado! :facepalm:]
- Atribuir todo a “la semilla” sin explicar el mecanismo. La semilla decide si se cae en una configuración con neuronas muertas; hay que explicar por qué.
- Confundir “no aprende” con “no puede aprender”. La forma correcta es “no aprende de manera confiable” o “no aprende en la mayoría de las inicializaciones”.

## 4. Pregunta 6: ¿por qué la red con Tanh sí aprende XOR?

### 4.1 Lo que respondió la mayoría

1. **La derivada de Tanh no se anula exactamente.** `1 − tanh²(z)` es positiva para todo `z` finito, así que las neuronas no quedan muertas y ambas siguen recibiendo gradiente.
2. **Tanh conserva información negativa.** Su rango es `(-1, 1)` y está centrada en 0, a diferencia de ReLU, que aplasta los negativos a 0. Eso permite que las neuronas representen estados opuestos y que la salida combine signos.
3. **La capa oculta transforma el espacio de entradas.** Con esa transformación no lineal, los cuatro puntos de XOR quedan en un espacio donde sí se pueden separar con una recta; la neurona de salida es la que traza esa separación.
4. **En la práctica es mucho más confiable.** La mayoría reporta que Tanh aprende en la gran mayoría de las semillas, aunque no en todas.

Una formulación muy clara es la de Defelipe / Budini / Gubia: una neurona oculta termina comportándose como un OR y la otra como un NAND; la salida combina ambas, y OR + NAND es XOR.

### 4.2 Los matices que hacen la diferencia

**a) Tanh no es infalible: saturación.** Cuando `z` es muy grande o muy chico, Tanh se pega a `1` o `-1` y su derivada se vuelve muy pequeña (no exactamente 0, pero casi). Ahí la neurona aprende muy lento y el entrenamiento puede estancarse. Las respuestas más completas mencionan este límite: Romagnoli / Di Nardi / Albertuz (la semilla que falló quedó saturada y entrenando más épocas terminó aprendiendo), Defelipe / Budini / Gubia (2 de 20 fallas con 1000 épocas), Svetlich / Cossio / Soto (9 de 100 fallas) y Mendoza (la cantidad de pasos y la tasa de aprendizaje importan).

**b) “Con Tanh un solo perceptrón resuelve XOR” no es correcto.** Dalla Gasperina / McGovern escriben que con Tanh “se puede identificar XOR con un solo perceptrón” y “con una sola línea”. La separabilidad se logra en el espacio transformado por las **dos neuronas ocultas**; la salida sigue siendo lineal en ese nuevo espacio. Es un detalle conceptual importante.

**c) Aportes extras.** Lozano propone Sigmoid como alternativa y explora la inicialización de pesos; Mendoza separa el efecto de la tasa de aprendizaje y la cantidad de pasos; Rea da una explicación muy ordenada con valores exactos de pérdida y predicciones.

### 4.3 Errores o simplificaciones frecuentes

- “Tanh nunca tiene derivada cero, entonces siempre aprende.” La derivada no es exactamente cero, pero puede ser muy chica por saturación. Tanh también puede fallar.
- “Con Tanh alcanza un solo perceptrón.” No: la no linealidad la aportan las dos neuronas ocultas. [**NOTA de Joaquin**: Puedo haberlo dicho yo en clase también, lo cual es incorrecto].
- “Tanh es mejor porque es no lineal.” ReLU también es no lineal. La diferencia clave está en el comportamiento del gradiente, no solo en la forma de la curva.

## 5. Respuestas destacadas

**Muy completas**, porque explican representación y entrenamiento, dan evidencia y reconocen límites:

- Romagnoli / Di Nardi / Albertuz (#12, #14, #31)
- Defelipe / Budini / Gubia (#20, #27, #42)
- Svetlich / Cossio / Soto (#32, #33, #37)
- Rea (#6)
- Pissaco / Juárez (#13, #19)
- Mendoza (#16)
- Acuña (#28)

**Claras y correctas**, con margen para agregar algún matiz o evidencia:

- Panico / Sánchez (#24, #25)
- Montoya / Raimundi / Roche (#22, #23, #26)
- Carballo / Basaj / Miglio (#9, #10, #11)
- Muñoz / Seba (#7, #8)
- Teves / Bamba (#21, #38)
- Amato / Luna (#29, #30)
- Grillo / Helfer (#40, #43)
- Aruanno / Capelli / Torrejón (#36, #39, #41)
- Martín (#44)
- Aberastain (#1)
- Lozano (#17)

**Necesitan revisar el mecanismo** (ver sugerencias abajo):

- Coelho / Buzzada / Lencinas (#2, #3, #4)
- García / Alvarado (#15, #18)
- Dalla Gasperina / McGovern (#34, #35)
- Vera (#5)

## 6. Sugerencias para mejorar

### 6.1 Coelho Soria / Buzzada / Lencinas (#2, #3, #4)

**Qué falta:** la respuesta se queda en “ReLU solo traza líneas rectas” y no explica el mecanismo de la neurona muerta.

**Cómo mejorarla:**

- Aclarar que ReLU es **lineal a trozos**, no lineal, y que dos neuronas ReLU bien ubicadas sí pueden representar XOR.
- Explicar qué pasa con el gradiente cuando `z ≤ 0`: la salida es 0, la derivada es 0 y los pesos dejan de actualizarse.
- Mostrar por qué, al morir una neurona, la red queda con una sola frontera y no alcanza para XOR.
- Agregar un ejemplo numérico: pérdida estancada en `0.25` (responde 0.5 para todo) o en `0.1667` (acierta 3 de 4).
- Las imágenes están bien, pero tienen que acompañar una explicación escrita; solas no alcanzan.

### 6.2 García / Alvarado (#15, #18)

**Qué falta:** atribuyen la falla a que “la función es lineal” y no desarrollan el dying ReLU.

**Cómo mejorarla:**

- Corregir la idea de que ReLU “es lineal”: es no lineal y lineal a trozos. El problema no es solo la forma de la función, sino el gradiente nulo y la falta de redundancia.
- Reformular “no puede aprender” como “no puede aprender de forma confiable”. Los propios seeds que mencionan (1, 23, 60, 40, 70, 65, 50) muestran que a veces aprende; eso contradice la afirmación absoluta.
- Agregar que la arquitectura sí puede representar XOR con pesos dados a mano.
- Explicar el caso de Tanh con el espacio transformado, no solo con “es una curva”.

### 6.3 Dalla Gasperina / McGovern (#34, #35)

**Qué falta:** la parte de ReLU está encaminada, pero la de Tanh tiene un error conceptual.

**Cómo mejorarla:**

- Revisar la frase “con Tanh se puede identificar XOR con un solo perceptrón / una sola línea”. La separación se logra en el espacio transformado por las dos neuronas ocultas; la salida es lineal en ese espacio, no en el espacio de entradas.
- Agregar la saturación de Tanh y el hecho de que puede fallar si el gradiente se vuelve muy chico.
- En ReLU, explicar mejor por qué XOR no es linealmente separable y por qué la arquitectura sí puede representarlo.

### 6.4 Vera (#5)

**Qué falta:** la respuesta es muy breve y se queda en afirmaciones generales.

**Cómo mejorarla:**

- Desarrollar el mecanismo: `ReLU(z) = max(0, z)` y derivada 0 para `z ≤ 0`; si la neurona da 0 en los cuatro casos, no recibe gradiente.
- Agregar un ejemplo concreto de pérdida y de predicciones.
- Aclarar que ReLU es lineal a trozos.
- En Tanh, explicar el rango `(-1, 1)`, la derivada `1 − tanh²(z)` y la transformación del espacio de entradas.

### 6.5 Mejoras puntuales en respuestas correctas

- **Panico / Sánchez, Teves / Bamba, Carballo / Basaj / Miglio, Amato / Luna, Aruanno / Capelli / Torrejón, Martín:** agregar el límite de Tanh. Decir “la derivada nunca se anula” es correcto, pero conviene aclarar que en la saturación se vuelve muy pequeña y que Tanh también puede fallar. En los grupos que reportan fallas (2 de 10, 9 de 100, etc.), explicar la causa.
- **Grillo / Helfer:** agregar que la arquitectura con ReLU **sí puede representar** XOR; el problema es que el entrenamiento no encuentra esos pesos.
- **Aberastain:** sumar la no separabilidad lineal y la diferencia entre representar y aprender. En Tanh, explicar el espacio transformado, no solo que “no da cero”.
- **Lozano:** ordenar la respuesta central. La explicación de XOR y dying ReLU está dispersa entre los experimentos; conviene poner primero la respuesta conceptual y dejar la exploración de inicializaciones como anexo. También conviene matizar “ReLU es en esencia lineal” y aclarar que Sigmoid también puede saturar.
- **Mendoza:** la respuesta es muy buena; solo falta explicitar que la arquitectura ReLU puede representar XOR y que el problema es la optimización.

## 7. Checklist para una respuesta completa

### Pregunta 3

1. XOR no es linealmente separable: hacen falta al menos dos fronteras.
2. ReLU devuelve 0 y derivada 0 para `z ≤ 0`; la neurona puede quedar muerta.
3. Con solo dos neuronas ocultas no hay redundancia: si una muere, la red se vuelve lineal.
4. La arquitectura **puede representar** XOR; el problema es que el entrenamiento no siempre encuentra los pesos.
5. Evidencia: pérdida estancada, semillas que fallan, ejemplo de pesos que sí resuelven XOR.

### Pregunta 6

1. La derivada de Tanh es `1 − tanh²(z)` y no se anula exactamente para `z` finito.
2. Su rango es `(-1, 1)` y está centrada en 0; conserva información negativa.
3. La capa oculta transforma las entradas; en ese espacio, las clases de XOR se pueden separar con una recta.
4. Límite: la saturación hace que el gradiente sea muy chico; Tanh no es infalible.
5. Evidencia: comparación de semillas y pérdida final.

## 8. Comentario final

La conclusión de la clase es correcta y está bien fundamentada: ReLU falla por el gradiente nulo y la falta de redundancia; Tanh funciona porque mantiene el gradiente activo y transforma el espacio de entradas. Las mejores respuestas no se quedan en “ReLU es lineal”, sino que distinguen **representación** de **entrenamiento**, explican el mecanismo de la neurona muerta y reconocen que Tanh tampoco garantiza el éxito.

Para las próximas entregas, les recomendamos acompañar cada afirmación teórica con un dato de la práctica (pérdida, predicciones, cantidad de semillas) y cerrar con una frase que conecte la teoría con lo observado. Eso es lo que separa una respuesta correcta de una respuesta completa.

[**NOTA de Joaquin**: Los comentarios valen para mi también :) ]
