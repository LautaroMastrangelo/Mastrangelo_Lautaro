# TP8.1

## Ejercicio 3

En una neurona con activación ReLU cuando la suma z = w * x + b que recibe una neurona es menor o igual a 0, su salida es 0 y su derivada también es 0, así que el gradiente no pasa. Esa neurona queda muerta y no se actualiza mas.
Con dos neuronas de activación ReLU se puede llegar a representar el XOR con ciertos parámetros. Cada neurona arma una recta en el plano: de un lado da 0 y del otro crece de forma lineal, o sea que dobla el plano por esa recta. Con dos dobleces bien ubicados los puntos quedan separados y la salida los puede clasificar. El problema es que entrenando no siempre se llega a esos parámetros. Puede pasar que se muera una neurona y quede dando 0 para todos los puntos, que las dos neuronas terminen haciendo el mismo corte, o que la red se quede trabada acertando 3 de los 4 puntos. Por eso con algunas inicializaciones entrena y con otras no.

## Ejercicio 6

Con la tangente hiperbólica las neuronas no se mueren como pasaba con ReLU. La derivada de la tanh es 1 − tanh²(z), que da entre 0 y 1 pero nunca llega a ser exactamente 0. Entonces a la neurona siempre le llega algo de gradiente para ajustar sus pesos y su sesgo, sin importar si z = w * x + b da positivo o negativo.
Lo que sí puede pasar es que la neurona se sature. Cuando z es muy grande o muy chico, la tanh queda pegada a 1 o a −1 y la derivada da casi 0. Entonces esa neurona aprende mucho más lento que las que tienen z cerca de 0, que es donde la derivada es máxima. Pero como el gradiente no llega a ser 0, la neurona se puede llegar a recuperar y seguir aprendiendo, aunque tarde más.
Con la misma red de dos neuronas ocultas y las mismas inicializaciones, con tanh ninguna neurona quedó con gradiente 0. Con 3000 pasos y learning rate de 0.05 la red aprendió el XOR en 26 de 30 inicializaciones, contra 9 de 30 con ReLU. Pero la tanh aprende más lento, porque con 1000 pasos y learning rate de 0.01 no lo aprendió en ninguna inicialización, por lo que necesita más pasos o un learning rate más alto.
