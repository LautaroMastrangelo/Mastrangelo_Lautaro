TP8 Primera parte

## Punto 3: ¿por que puede costar que la red ReLU aprenda XOR?

Como XOR no es linealmente separable, una sola neurona no alcanza para resolverlo; necesitamos combinar al menos dos regiones lineales. Si bien en teoría una capa oculta con 2 neuronas ReLU puede representar la funcion XOR si tiene los pesos exactos, en la práctica el entrenamiento con descenso por gradiente suele fallar por como funciona ReLU. 
Cuando la entrada de una neurona ReLU es negativa, su salida es 0 y su derivada tambien es 0. Si por la inicialización aleatoria de los pesos o por un paso grande del gradiente una de las dos neuronas queda dando 0 para las cuatro combinaciones de entrada, deja de recibir gradientes y sus pesos no se actualizan más (queda "muerta"). Al tener únicamente 2 neuronas en la capa oculta, perder una sola deja a la red funcionando como si tuviera una única neurona activa, lo que hace imposible que aprenda XOR.

En esta ejecución, la pérdida se estancó en 0.166667 desde la época 500. Las predicciones fueron (0, 0) = 0.333333, (0, 1) = 0.333333, (1, 0) = 1.000000 y (1, 1) = 0.333333; por lo tanto, la red acertó tres de los cuatro ejemplos, pero no aprendió XOR. Esto es consistente con que una neurona ReLU haya quedado inactiva y no haya recibido gradientes útiles. El resultado muestra una limitación de esta inicialización y entrenamiento concretos, no una imposibilidad de representación de la arquitectura en general.

## Punto 6: ¿por qué la arquitectura Tanh puede aprender XOR?

XOR no es linealmente separable, pero las dos neuronas de la capa oculta aplican transformaciones no lineales distintas a las entradas. Al combinarlas en la salida lineal, la red puede construir una frontera de decisión que separe las cuatro combinaciones de XOR.

A diferencia de ReLU, Tanh es suave y para entradas finitas su derivada es positiva, incluso cuando la entrada de la neurona es negativa. Así, esas neuronas pueden seguir recibiendo gradientes y ajustando sus pesos, en lugar de quedar totalmente inactivas por una derivada exactamente igual a cero. Tanh sí puede saturarse con valores muy grandes y producir gradientes pequeños, por lo que esto facilita el aprendizaje pero no garantiza por sí solo que cualquier entrenamiento converja.
