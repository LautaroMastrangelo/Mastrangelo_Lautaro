# Respuestas 3 y 6: XOR con ReLU vs. Tanh

## 3. ¿Por qué la arquitectura con ReLU no aprende XOR correctamente?

Con ReLU la red no logra aprender XOR de forma confiable: al entrenarla con 10 semillas distintas, solo la seed 1 convergió. En 6 de las 10 (seeds 0, 2, 4, 5, 7 y 8) la loss quedó clavada en 0.25 y la red predijo 0.5 para las cuatro entradas, es decir, no aprendió nada, y en las otras 3 (seeds 3, 6 y 9) quedó en 0.1667 acertando solo parte de los casos. La causa es la **Dying ReLU**: `max(0, x)` devuelve 0 y tiene derivada 0 cuando la entrada es negativa, así que la neurona deja de recibir gradiente y no puede corregirse. Con solo 2 neuronas ocultas, perder una (o las dos) deja a la red sin capacidad para separar los cuatro puntos y se estanca en un mínimo local, y como todo depende de los pesos iniciales aleatorios, el resultado cambia según la semilla. 

## 6. ¿Por qué la arquitectura con Tanh sí aprende XOR correctamente?

Con Tanh la red aprende XOR en casi todas las ejecuciones: de las 10 semillas, 8 convergieron y solo las seeds 3 y 6 quedaron atascadas, contra 1 de 10 con ReLU. Esto se debe a que la derivada de tanh, 1 − tanh²(x), es positiva para todo x, por lo que el gradiente casi nunca se anula y las neuronas no "mueren" como con ReLU.