# TP 8 (parte 1) - Lógica e Inteligencia Artificial

###### Montoya Diodati, Raimundi y Roche

## 3. Red neuronal con ReLU

XOR no es linealmente separable, así que ninguna neurona sola puede resolverlo. La capa oculta introduce una no linealidad que, en principio, permite superar esa limitación: existen pesos para esta arquitectura 2-2-1 con ReLU que representan XOR. Sin embargo, en la práctica la red no logra aprenderlo de forma confiable. ReLU tiene gradiente nulo cuando `z < 0`, de modo que una neurona oculta que queda inactiva para las cuatro entradas deja de recibir actualizaciones y no se recupera. Con solo dos neuronas ocultas, perder una deja a la red con una única unidad activa, es decir, una función lineal de una sola ReLU, que no alcanza para separar los cuatro casos.

En nuestros experimentos, los resultados variaron según la semilla (2/4, 3/4 y 4/4), porque el descenso del gradiente sobre una función de pérdida no convexa depende de la inicialización. Con la semilla 1, la segunda neurona oculta quedó inactiva para las cuatro entradas, la red acertó 3 de 4 casos y el error cuadrático medio fue de aproximadamente 0,1667. Por lo tanto, esta arquitectura con ReLU no garantiza aprender XOR: puede quedar atrapada en soluciones parciales.

## 6. Red neuronal con Tanh

La arquitectura 2-2-1 con Tanh sí puede aprender XOR. La capa oculta transforma las entradas de modo no lineal, y en ese espacio transformado los puntos de clase 0 y clase 1 pasan a ser separables por una recta, que es lo que la neurona de salida aprende a trazar. La red acertó los cuatro casos con un error cuadrático medio de 7.257662*10^-24.

A diferencia de ReLU, la derivada de Tanh, `1 - tanh(z)^2`, es positiva para cualquier entrada finita, por lo que no existe una región donde el gradiente sea exactamente cero y las neuronas ocultas siguen recibiendo señal de aprendizaje. Esto la hace, en principio, menos propensa a bloquearse. Esto no garantiza la convergencia para cualquier inicialización, ya que Tanh también puede saturar o quedarse en mesetas, pero a diferencia de ReLU, no se bloquea de forma permanente.
