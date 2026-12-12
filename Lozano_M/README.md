### Pregunta 3

El principal problema con ReLU para este tipo de problemas es que es en esencia una función lineal, como primer punto; cosa que hace que XOR sea un problema dificil de representar.

Por otro lado, los weights en el sistema se inicializan entre -1 y 1. Esto hace que haya un 50% de probabilidades de que cada neurona se vuelva inactiva por defecto. Al tratarse de un modelo con tan pocos parámetros, es una pérdida enorme.

Esto se puede aliviar usando una distribución distinta para inicializar los W. Armé algo de eso en mi solución, pero no llegué a explorar mucho porque se van sumando variables a ajustar, etc.

ReLU produce valores entre 0 e inf; esto hace que sea difícil llegar a una forma más o menos precisa de resolver un problema binario como éste.

Esto no quiere decir que sea IMPOSIBLE entrenar un modelo con ReLu que resuelva el problema. Sólo que es muy inconsistente. ReLU no es la mejor herramienta para este problema.

### Pregunta 6
Tanh es más consistente para resolver XOR porque se comporta como una curva. Además tiene rango -1/1 para la salida, así que se acopla bien a los valores iniciales de w.

Cercanía a -1 podría indicar un resultado binario, cercanía a 1 podría indicar otro, por ejemplo.

Sigmoid tiene propiedades similares, pero con rango (0-1); también es una buena elección.

### Adicional
En mi cuaderno van a ver mucha... exploración rara. Quería tener la libertad de poder configurar cómo se inicializan los pesos, agregar funciones de activación no previstas por el sistema, combinar funciones de activación para las capas internas y la de salida, etc. Por eso van a ver un bloque al principio del documento que re-implementa partes del código. CREO que está bien, pero no va a andar bien la visualización con grafos.

También hay un par de funciones auxiliares que van a querer revisar, supongo. El loop de entrenamiento está ahí.

Perdón por la molestia.

### Conclusiones
- Dada la poca cantidad de neuronas, cualquier configuración tiene considerables posibilidades de fallar debido a que la aleatorieadad del random puede caer en weights que vuelvan imposible la resolución (o tan chicos que las pasadas no alcancen) -> experimentar con la inicialización de weights puede ayudar

- Por esto mismo la función "correcta" puede fallar y la función "errada" puede equivocarse.

- Más neuronas, más pasadas -> mejor performance & mayor tiempo/costo de ejecución