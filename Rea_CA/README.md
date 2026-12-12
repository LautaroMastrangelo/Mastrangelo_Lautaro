### Ejercicio 3: ¿Por qué esta arquitectura no logra aprender XOR?

El problema XOR no es linealmente separable. En la tabla de verdad, los resultados están cruzados: las entradas (0, 1) y (1, 0) dan 1, mientras que (0, 0) y (1, 1) dan 0. Si se dibujan estos puntos en un plano, es imposible separar los unos de los ceros con una sola línea recta; se necesitan al menos dos fronteras de decisión, lo que requiere un mínimo de dos neuronas trabajando juntas en la capa oculta.

Al utilizar la función de activación ReLU con solo dos neuronas ocultas, el modelo falla por dos motivos principales:

1. Neuronas muertas (Dying ReLU): ReLU transforma cualquier valor negativo en 0. Si durante la inicialización o en las primeras iteraciones una de las dos neuronas recibe valores negativos, su salida pasa a ser 0 y su derivada también se vuelve 0. Al tener gradiente nulo, esa neurona deja de actualizar sus pesos y queda inutilizada durante todo el resto del entrenamiento.

2. Reducción a un modelo lineal: Al quedar una sola neurona activa en la capa oculta, la red pierde la capacidad de trazar dos fronteras y se comporta como un clasificador lineal simple. Por eso el entrenamiento se estanca en un mínimo local con un error (Loss) de 0.166667: logra aislar correctamente el punto (1, 1) prediciendo 0.0, pero agrupa los otros tres puntos en una misma región, prediciendo el promedio de sus valores esperados (0.6667).

### Ejercicio 6: ¿Por qué esta arquitectura sí logra aprender XOR correctamente?

Al reemplazar ReLU por la función tangente hiperbólica (tanh) en las dos neuronas ocultas, la red logra converger sin problemas y alcanza un error (Loss) de 0.000000 por las siguientes razones:

1. Gradientes siempre activos: A diferencia de ReLU, la función tanh es continua y su derivada es distinta de cero tanto para valores positivos como negativos. Esto evita que las neuronas "mueran", asegurando que ambas reciban correcciones en cada paso del entrenamiento y ajusten sus pesos de forma constante.

2. Salida centrada en cero: Como tanh devuelve valores entre -1 y 1, cada neurona puede representar estados opuestos de manera simétrica. Esto facilita que el descenso por gradiente acomode las fronteras de decisión sin quedar atrapado en zonas planas.

3. Combinación de dos fronteras activas: Al mantenerse operativas ambas neuronas de la capa oculta, cada una traza una línea de separación distinta sobre las entradas. Luego, la neurona de salida combina ambas señales para distinguir correctamente los casos donde las entradas son iguales (0) de aquellos donde son distintas (1).