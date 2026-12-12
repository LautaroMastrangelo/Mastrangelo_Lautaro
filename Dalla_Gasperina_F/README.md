Simon McGovern
Franco Dalla Gasperina

# Punto 3 
Por qué RELU es menos capaz para aprender XOR en este caso especifico

La función de activación RELU es una función cuya derivada para los números negativos es igual a cero siendo una escala que va desde cero a uno. Esto hace que tenga una derivada con comportamiento discontinuo en x=0.
XOR no es linealmente separable lo que hace que, por ejemplo, con un perceptrón solo no se pueda clasificar las entradas correctamente al utilizar esta función de activación. 

En el caso del perceptrón realizado para este ejercicio, la profunidad no es suficiente para que se pueda aprender XOR mediante RELU. Dependiendo prácticamente del azar con el que se cargan los pesos iniciales de las neuronas el que se aprenda o no la operación. 
Michigrad genera los pesos para cada neurona entre valores -1 y 1. Esto puede causar, por ejemplo, que una neurona quede inactiva ya que al pasar un valor que sea menor a cero la funcion siempre retornara 0, por lo que las siguientes operaciones al hacer backpropagation se van a ir realizando con cero. Lo que significa que podríamos terminar con una sola neurona util para resolver la función en este caso.


# punto 6

A diferencia del caso anterior esta arquitectura es más capaz de aprender la función XOR en este caso. Una de las principales causas es que el comportamiento de la función TANH para su derivada no es lineal y que nunca da exactamente cero, lo que vuelve más probable que no queden neuronas que no sumen valor al hacer la operación de backpropagation.
Al tener un comportamiento hiperbólico puede lograrse identificar la operación XOR con un solo perceptrón ya que esto permite que con una sola linea se pueda clasificar las diferentes entradas con la salida correspondiente y aproximarse a los valores esperados.
