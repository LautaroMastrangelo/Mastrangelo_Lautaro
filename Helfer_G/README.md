## Pregunta 3: ¿Por qué la red con ReLU no logra aprender XOR?

El problema **XOR** no es linealmente separable: en el plano cartesiano, los puntos con salida `0` —`(0,0)` y `(1,1)`— y los puntos con salida `1` —`(0,1)` y `(1,0)`— están ubicados en diagonales opuestas, por lo que ninguna recta única puede separarlos.

Al entrenar una arquitectura `2 -> 2 -> 1` con activación **ReLU** mediante descenso por gradiente, la red no logra aprender la función por dos motivos principales:

1. **Neuronas muertas (*Dying ReLU*):** Para cualquier entrada negativa (z < 0), la salida de ReLU es `0` y su derivada local también es `0`. Durante el *backpropagation*, ese cero anula el gradiente de la neurona e impide que sus pesos vuelvan a actualizarse. Al contar con solo **2 neuronas ocultas**, basta con que una quede en la región negativa durante el entrenamiento para que la red pierda su capacidad no lineal y colapse a un separador lineal incapaz de resolver XOR.
2. **Linealidad por tramos y mínimos locales:** ReLU divide el espacio mediante cortes rectos planos de un lado y lineales del otro. Con solo dos neuronas, la función de pérdida (ECM) presenta amplias mesetas y mínimos locales donde el descenso por gradiente queda atrapado (típicamente prediciendo `0.5` para tres combinaciones y acertando solo una), sin lograr alinear ambos pliegues sobre la diagonal de XOR.

---

## Pregunta 6: ¿Por qué la red con Tanh sí logra aprender XOR?

Al reemplazar ReLU por la tangente hiperbólica manteniendo exactamente la misma arquitectura `2 -> 2 -> 1`, la red logra aprender las cuatro combinaciones de XOR durante el entrenamiento debido a:

1. **Ausencia de zonas muertas (gradientes no nulos en todo el dominio):** A diferencia de ReLU, $\tanh$ es una función suave en forma de "S" continua y diferenciable. Como nunca se anula por completo para valores negativos, ambas neuronas ocultas reciben señales de gradiente durante todo el entrenamiento y ninguna queda inactiva.
2. **Curvatura suave y simetría respecto al origen:** tanh mapea las entradas al rango acotado (-1, 1), saturando suavemente tanto los valores negativos como los positivos. Al combinar linealmente las salidas curvas de las 2 neuronas ocultas, el descenso por gradiente construye una superficie no lineal continua (un "lomo" sobre la diagonal `(0,1)`–`(1,0)` y valles en `(0,0)` y `(1,1)`) que separa correctamente ambas clases.
