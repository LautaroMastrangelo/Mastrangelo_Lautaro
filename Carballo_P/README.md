## Ejercicio 3

En la red neuronal del ejercicio 1, que sigue la arquitectura de 2 entradas, 1 capa oculta (2 neuronas), función de activación ReLU y 1 salida, la red no puede aprender la función XOR correctamente. Al entrenarla (ejercicio 2, con semilla 0), la loss se queda trabada en 1.0, o sea que la red deja de reducir su error, y predice 0.5 para los 4 casos sin distinguir ninguna entrada.

Esto pasa por el gradiente de la ReLU. Si lo que calcula una neurona oculta es negativo para todos los casos, la ReLU le devuelve siempre 0. En esa parte su pendiente es 0, así que los pesos de esa neurona reciben gradiente 0 y no se modifican más: la neurona queda "muerta".

Como la red tiene solo 2 neuronas ocultas, no hay margen: si muere una, la otra sola no alcanza para resolver el XOR, y si mueren las dos, la salida ya no depende de la entrada. En ese caso la red devuelve el promedio de las salidas esperadas (0, 1, 1, 0), que es 0.5 (es lo que sucede en el ejercicio 2).

Con la semilla 1 la red llega a aprender el XOR, pero eso no significa que esta arquitectura lo aprenda correctamente, porque es un caso aislado entre muchos. Si probamos con semillas de 0 a 9, la red aprende solamente en 1 de los 10 casos.

## Ejercicio 6

En la red neuronal del ejercicio 4, que sigue la arquitectura de 2 entradas, 1 capa oculta (2 neuronas), función de activación Tanh y 1 salida, la red sí puede aprender la función XOR correctamente. Al entrenarla (ejercicio 5, con semilla 0), la loss disminuye a lo largo de las iteraciones (de 1.75 a casi 0). Como la loss mide el error total de la red en los 4 casos del XOR, que baje casi a 0 significa que la red casi no se equivoca. Por eso predice los valores correctos de la tabla del XOR (aproximadamente 0, 1, 1, 0).

Esto pasa porque la tanh nunca tiene pendiente 0, a diferencia de la ReLU. Entonces las neuronas ocultas siempre reciben algo de gradiente, sus pesos se siguen ajustando y no pueden quedar "muertas". Así, las 2 neuronas siguen aprendiendo durante todo el entrenamiento hasta resolver el XOR.

Igualmente, no aprende con todas las semillas: a veces el entrenamiento se queda trabado. Pero si probamos con semillas de 0 a 9, la red aprende en 7 de esos 10 casos, mientras que con ReLU aprendía solamente en 1 de 10.