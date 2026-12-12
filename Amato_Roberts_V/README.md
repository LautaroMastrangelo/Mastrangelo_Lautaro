### Ejercicio 3
Esta arquitectura tiene dificultades para aprender la función XOR correctamente debido a un fenómeno conocido como "Dying ReLU". Durante el entrenamiento las neuronas ReLU pueden entrar en estados en los que permanecen inactivas para todas las entradas. En este estado, no fluyen gradientes hacia atrás a través de la neurona, por lo que esta queda atrapada en un estado de inactividad perpetua (se "muere"). Cuando esto sucede se detiene por completo el proceso de aprendizaje de la misma.

La preactivación de una neurona de nuestro modelo, con activación ReLU, se calcula de la siguiente manera:
```
    z = w1*x1 + w2*x2 + b
```
Donde **x1**, **x2** son las entradas; **w1**, **w2** son sus respectivos pesos; y **b** es sesgo. Luego, la salida es:
```
    h = RELU(z) = max(z, 0)
```
En nuestra arquitectura las neuronas (2) que se encuentran en la capa oculta reciben como entrada los valores del dataset. Cuando en un paso determinado del entrenamiento, para todas las entradas (4) el valor de **z** es negativo, entonces **RELU(z)** sera 0 y esa sera la salida de la neurona. 

Como la salida de la neurona es 0, la derivadas de la función de perdida con respecto a los parámetros de la neurona (**w1**, **w2**, **b**) también serán 0. Es decir que sus pesos no se actualizan, y en el próximo paso de aprendizaje no cambia la salida de la neurona, provocando que nuevamente los pesos no se actualicen. De esta manera la salida de la neurona queda fija en 0 para siempre, eliminando su utilidad.

La función XOR no es linealmente separable, esto quiere decir que no existe una recta que separe los puntos (entradas del set de entrenamiento) de resultado 1 y los de resultado 0. Para separarlas necesitamos al menos dos rectas, que son calculadas por dos neuronas. 
Como se explico anteriormente, al usar la función de activación ReLU, es probable que una neurona puede dejar de funcionar, y como no tenemos un margen de neuronas, esto significa que el aprendizaje fracase.

### Ejercicio 6
Se observó anteriormente que la red neuronal con la función de activación ReLU presentaba dificultades para aprender XOR correctamente.
Al utilizar la tangente hiperbólica como función se activación, se notó que la red es capaz de aprender XOR. Esto se debe a varias cuestiones.

En primer lugar, la derivada de la tangente hiperbólica se mantiene positiva en el rango práctico, volviendose 0 en sus extremos. Esto hace improbable que su gradiente se vuelva 0 y evita el problema de neuronas "muertas" (neuronas inactivas para todos los datos del entrenamiento, que propagan un gradiente nulo) que puede suceder con ReLU. Dado que los pesos se inicializan al azar entre -1 y 1, y los bias en 0, las sumas ponderadas se encuentran en la zona central de la tangente hiperbólica, donde su pendiente es mayor. Debido a esto, las neuronas de la capa oculta se mantienen activas, lo que propicia la correcta propagación de los gradientes y el ajuste de los parámetros para llevar el error cerca de 0.

En segundo lugar, la tangente hiperbólica se encuentra centrada en 0, con valores entre -1 y 1. Esto facilita que las neuronas de la capa oculta generen tanto valores positivos como negativos que permitan separar las clases de XOR. Al combinar lo producido por ambas neuronas en la salida, la red es capaz de agrupar las entradas (0, 1) y (1, 0) por un lado, y (0, 0) y (1, 1) por el otro.

Si bien la facilidad con la que la red aprende XOR depende en parte de los valores iniciales de los parámetros (según el seed de random que se elija), el learning rate y la cantidad de pasos, se ha comprobado que en la gran mayoría de casos, modificando los mencionados valores, la red con función de activación tangente hiperbólica es capaz de aprender XOR, a diferencia de aquella que utiliza ReLU.