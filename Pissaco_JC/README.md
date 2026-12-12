# TP8 - Redes Neuronales con Michigrad (XOR)

## Respuesta ejercicio 3

El principal problema al usar ReLU en una red tan chica es que muchas veces las neuronas terminan "muriendo" y dejan de aprender. Como ReLU(z) = max(0, z) devuelve 0 y tiene derivada exactamente igual a 0 para cualquier entrada negativa o nula (z ≤ 0), cuando los pesos arrancan al azar en [-1, 1] y los biases en 0, pasa muy seguido que una o las dos neuronas ocultas caigan en la zona negativa. Al hacer backpropagation, el gradiente se multiplica por 0 y los pesos de esa neurona dejan de actualizarse para siempre. Si ubicamos las entradas del XOR en un plano cartesiano y dibujamos las rectas de decisión, se ve claro que necesitamos sí o sí dos neuronas activas para separar las salidas: apenas muere una, una sola recta no alcanza por la no linealidad del problema y la red queda trabada (estancándose en un mínimo local con errores como 0.25, 0.1667 o 0.125). Cabe aclarar que el estancamiento en mínimos locales también puede presentarse incluso con las neuronas activas, aunque en esta arquitectura la muerte de una sola neurona garantiza con certeza quedar atrapado en uno.

Igualmente, esto no quiere decir que sea imposible resolver el XOR con dos neuronas ocultas usando ReLU, sino que depende muchísimo de la suerte con los pesos iniciales. Si justo nos toca una inicialización favorable donde las dos neuronas se mantienen activas desde el principio, el descenso por gradiente logra bajar el error hasta cero. De hecho, ejecutando varias veces el código, después de cinco corridas que se quedaron estancadas, en la sexta la red logró aprender la tabla del XOR con pérdida 0.000000:

```text
MLP of [Layer of [ReLUNeuron(2), ReLUNeuron(2)], Layer of [LinearNeuron(2)]]
Cantidad total de parámetros: 9
Resultados antes del entrenamiento:
Entrada: [0, 0] | Esperado: 0.0 | Predicción: 0.0000
Entrada: [0, 1] | Esperado: 1.0 | Predicción: 0.0555
Entrada: [1, 0] | Esperado: 1.0 | Predicción: 0.1313
Entrada: [1, 1] | Esperado: 0.0 | Predicción: 0.0903
Iteracion N  0 | Loss: 0.413734
Iteracion N2000 | Loss: 0.131102
Iteracion N4000 | Loss: 0.000001
Iteracion N6000 | Loss: 0.000000
Iteracion N7999 | Loss: 0.000000

Resultados después del entrenamiento:
Entrada: [0, 0] | Esperado: 0.0 | Predicción: -0.0000
Entrada: [0, 1] | Esperado: 1.0 | Predicción: 1.0000
Entrada: [1, 0] | Esperado: 1.0 | Predicción: 1.0000
Entrada: [1, 1] | Esperado: 0.0 | Predicción: 0.0000
```

## Respuesta ejercicio 6

Como el XOR no es linealmente separable, para resolverlo hace falta un perceptrón multicapa con al menos dos neuronas activas en la capa oculta y una función de activación no lineal para evitar el problema de las neuronas muertas que tiene ReLU. En esta arquitectura, las dos neuronas ocultas junto con sus biases permiten desplazar las rectas de decisión fuera del origen y transformar las entradas mediante la no linealidad de `tanh`, de modo que la neurona lineal de salida pueda combinarlas y separar correctamente las cuatro combinaciones de la tabla de verdad.

La diferencia clave frente al modelo anterior con ReLU está en cómo se propaga el gradiente durante el entrenamiento. La función tangente hiperbólica, acota las salidas en (-1, 1) y es diferenciable en todo su dominio, con derivada positiva. A diferencia de ReLU —donde cualquier valor negativo da derivada exactamente igual a 0 y termina "matando" a la neurona—, la derivada de tanh se mantiene distinta de cero tanto para entradas positivas como negativas (siempre que no se sature en los extremos ±1). Además, al inicializar los pesos al azar en [-1, 1] y los biases en 0, las sumas iniciales caen cerca de 0, justo donde tanh tiene su mayor pendiente. Así, las dos neuronas ocultas arrancan activas y siguen recibiendo gradiente en backpropagation desde la primera iteración, permitiendo que el descenso por gradiente ajuste los 9 parámetros hasta llevar el error a cero.

Si bien esto no elimina por completo la posibilidad de quedar atrapado en un mínimo local (dependiendo de los pesos iniciales, en alguna corrida aislada la pérdida también puede estancarse en valores como 0.125), al evitar el problema de las neuronas muertas logra que el entrenamiento sea mucho más estable y que la red aprenda el XOR de forma confiable en la mayoría de las ejecuciones.
