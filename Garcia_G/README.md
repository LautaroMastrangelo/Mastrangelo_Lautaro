# Ejercicio 3

La arquitectura con la activación ReLU no puede aprender correctamente el XOR debido a que la función es lineal. Como es lineal solo es capaz de aprender un solo resultado, si lo comparamos con aprender la compuerta OR, ReLU lo podria aprender debido a que solo existe una combinación de entradas para la cual la salida es "0" y las demas "1" pero como con el XOR devuelve "0" para 2 entradas distintas es mas complejo para poder hacer una separación con una función lineal.

# Datos extra sobre las pruebas con ReLU

Según que seed se le inicialize al MLP con ReLU puede que aprenda el xor completo (Hay un caso sin establecer seed y con el learning rate en 0.03 u otros con la seed 1 o 23 y learning rate en 0.01 que hasta ciertas iteraciones del entrenamiento aprende bien el xor).
Con otras seed por ejemplo 60 o 40 aprende solo la salida de (0,1) y con las seed 70, 65, 50 aprende (1,0)
El caso que dejé es con la seed 15 la cual aprende perfecto la salida para (1,0)


# Ejercicio 6

En el plano los puntos con salida 1 (0,1) y (1,0) están en las esquinas opuestas y pasa lo mismo con los puntos con salida 0 (0,0) y (1,1) no hay ninguna recta que deje a todos los 1 de un lado y a los 0 del otro.

La red con Tanh tiene la capa oculta que mueve los puntos de lugar. Como Tanh es una curva, los acomoda de forma que los que dan 0 quedan juntos y los que dan 1 quedan del otro lado. 
Entonces ahí sí se puede trazar una recta que los separe, que es lo que hace la última neurona.
