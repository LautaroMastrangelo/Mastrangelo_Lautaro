## Ejercicio 3

En términos generales, la red neuronal no logra aprender cuando las neuronas utilizan la función de activación ReLU. 

Esto se debe a la propia naturaleza matemática de ReLU y su interacción con el problema que se busca resolver que es predecir la operación lógica XOR. 

Por definición, la derivada de la función ReLU es cero para entradas negativas. Esto supone una desventaja en el contexto del entrenamiento de redes neuronales, donde las derivadas son fundamentales para aplicar el descenso de gradientes que hace que la red neuronal aprenda.

En _Understanding Deep Learning_ se explica: "Si todos los ejemplos de entrenamiento producen entradas negativas para una función ReLU determinada, entonces no podemos mejorar los parámetros que alimentan a esta ReLU durante el entrenamiento. El gradiente con respecto a los pesos de entrada es localmente plano, por lo que no podemos _descender por la pendiente_. Esto se conoce como el problema de _dying ReLU_."

Este es nuestro caso: ya que el objetivo es aprender XOR, el dataset cuenta con entradas binarias (0 o 1); a su vez, los bias se inicializan en 0, y los pesos mediante el uso de la función `random.uniform(-1,1)`. De esta forma, se dan las condiciones para que muera una neurona. Observando la fórmula de preactivación `w0*x0 + w1*x1 + b`, podemos ver que basta con que, por aleatoriedad pura, ambos pesos de las neuronas de capa oculta sean menores o iguales 0 para que la preactivación de un valor negativo, "matando" a la neurona.

Incluso podría "morirse" una neurona durante el proceso de entrenamiento, si el "paso" hacia el mínimo global lleve a los parámetros de la fórmula de preactivación a que el resultado sea negativo o cero.

Por último, es importante aclarar por qué un modelo de dos neuronas en capa oculta es incapaz de aprender cuando se da el tan probable _dying ReLU_. Como se explica en _Understanding Deep Learning_, cada neurona de una capa oculta representa un punto de articulación (joint) que divide el espacio de entrada en dos regiones. En el contexto de aprender y predecir la salida de un XOR, las clases de respuestas (0 o 1) ocupan regiones que necesitan dos lineas para separarlas correctamente.

## Ejercicio 6

A diferencia de la red neuronal con activación ReLU, cuando las neuronas utilizan Tanh la red logra aprender de forma consistente.

Tanh no sufre el problema de _dying ReLU_ porque su derivada nunca llega a ser exactamente cero para ningún número real finito. Esto significa que no dependemos de asignaciones aleatorias para el éxito de la red neuronal. Los gradientes siempre podrán propagarse y ambas neuronas actualizarán sus parámetros hasta disminuir la función de pérdida a cero.

Con las dos neuronas vivas, contamos con dos respuestas de neuronas que se pueden combinar para llegar a la salida esperada.
