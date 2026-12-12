# Práctica 8 (Parte 1): XOR con Michigrad

La implementación y las salidas están en `entrega.ipynb`.

## Pregunta 3: ¿por qué la arquitectura con ReLU no logra aprender XOR correctamente?
La arquitectura con ReLU no aprende XOR correctamente bajo la metodologia del descenso de gradiente debido a que la derivada de ReLU es 0 cuando la entrada de la neurona es < 0. Por lo que esto termina generando eventos en donde las neuronas con preactivacion negativa, su gradiente es 0 y no puede recuperarse (Dying ReLU). Como el ejercicio nos pide trabajar con 2 neuronas no hay redundancia: si muere una celula, la red pierde la mitad de su capacidad y la red queda reducida a una unica region lineal lo cual no alcanza para separar XOR y si ambas mueren la salida queda constante.


## Pregunta 6: ¿por qué la arquitectura con Tanh es capaz de aprender XOR correctamente?
La arquitectura con Tanh aprende XOR con mucha mayor facilidad bajo descenso por gradiente porque su derivada es distinta de cero en toda la recta real, evitando que las neuronas se apaguen por completo con gradiente nulo. Además, al estar centrada en cero (rango (-1, 1)), permite que las activaciones tomen valores positivos y negativos y que los pesos ajusten las fronteras de decisión de forma continua y, a diferencia de ReLU, donde perder una de las 2 neuronas ocultas deja sin margen de maniobra a la red por falta de redundancia, tanh mantiene el flujo de gradientes activo para que ambas neuronas se acomoden y separen el XOR.
