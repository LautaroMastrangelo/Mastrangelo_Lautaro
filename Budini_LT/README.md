# TP8 - Entrega 1

Lógica e Inteligencia Artificial. Facultad de Informática, UNLP. Curso 2026, Práctica 8 (Parte 1).

Integrantes del grupo:

| Apellido y nombre | Legajo |
| --- | --- |
| Budini Lautaro Tomas | 21290/4 |
| Defelipe Bianca Eugenia | 21341/7 |
| Gubia Lautaro Jose | 21688/4 |

Respuestas a las preguntas 3 y 6. El código y las salidas mencionadas están en `entrega.ipynb`.

## Pregunta 3: ¿Por qué la red con ReLU no aprende el XOR?

El XOR no se puede resolver con una sola recta. Si se dibujan los 4 casos en un plano, los que dan 1 que son (0,1) y (1,0) quedan en una diagonal y los que dan 0 que son (0,0) y (1,1) quedan en la otra. Por eso hace falta la capa oculta. Cada neurona de esa capa tiene que cortar el plano en algún lugar y con las dos juntas se puede separar el XOR.

Una neurona con ReLU calcula su suma (`w1*x1 + w2*x2 + b`). Si la suma es negativa devuelve 0 y si es positiva devuelve la suma tal cual. O sea que cada neurona aporta un quiebre y la red entera queda como una función lineal a trozos. Con dos neuronas hay como mucho dos quiebres y eso es justo lo mínimo que necesita el XOR. Entonces las dos neuronas tienen que funcionar bien. Cada una tiene que estar prendida en algunos casos y apagada en otros.

El problema es que al entrenar eso casi nunca pasa. Una neurona ReLU puede terminar de dos formas que no sirven:

1. Muerta. Si su suma da negativa (o cero) en los 4 casos siempre devuelve 0. Ahí la derivada de ReLU también es 0 así que no le llega gradiente y sus pesos no se actualizan nunca más. En el libro de Prince (cap. 3) esto aparece como dying ReLU. En Michigrad se ve en el backward de ReLU que hace `self.grad += (out.data > 0) * out.grad`. Si la salida fue 0 el gradiente se multiplica por 0.
2. Siempre prendida. Si su suma da positiva en los 4 casos ReLU no hace nada porque deja pasar el valor como está. La neurona se comporta como una recta y no aporta ningún quiebre.

Además `MLP` arranca con el bias en 0 entonces si a una neurona le tocan los dos pesos negativos ya nace muerta. Eso pasa con probabilidad 1/4 por neurona. Con dos neuronas hay más o menos un 44% de chance de que al menos una comience muerta.

En el notebook con seed 0 pasó exactamente esto. La neurona 2 terminó muerta (da 0 en los 4 casos) y la neurona 1 terminó prendida en los 4 casos. Sin ningún quiebre la red es básicamente lineal y lo mejor que puede hacer una función lineal con el XOR usando error cuadrático es contestar 0.5 para todo. Eso fue lo que hizo. El loss quedó en 0.25 desde la epoch 100 y la red no acertó ningún caso.

Para ver si era mala suerte con la seed se repitió el entrenamiento con 20 seeds distintas y solo en 4 aprendió el XOR. En el resto el loss terminó en 0.25 (respondía 0.5 para todo) o en 0.167 (le quedaba un solo quiebre útil, separaba un caso y acertaba 3 de 4). Y entrenar más epochs no lo arregla porque una neurona muerta tiene gradiente 0 y no se vuelve a mover.

Sin embargo, la arquitectura en sí, sí alcanza. Si se setean los pesos a mano con `h1 = ReLU(x1 + x2)`, `h2 = ReLU(x1 + x2 - 1)` y `salida = h1 - 2*h2` la red da 0, 1, 1 y 0 en los 4 casos. O sea que la red puede representar el XOR. Lo que pasa es que con solo dos neuronas ReLU, el bias arrancando en 0 y una derivada que vale 0 para valores negativos el descenso de gradiente casi nunca llega a esos pesos.

## Pregunta 6: ¿Por qué la red con Tanh sí aprende el XOR?

Con tanh el problema es el mismo. El XOR necesita que las dos neuronas ocultas quiebren el plano en lugares distintos. Lo que cambia es cómo responde cada neurona y sobre todo cuánto de la corrección le llega a sus pesos en el backward.

Tanh es una curva en forma de S que da valores entre -1 y 1. Michigrad no la trae así que se armó con exponenciales usando la fórmula `(e^(2z) - 1)/(e^(2z) + 1)`. Como está armada con operaciones de Michigrad la derivada se calcula sola en el backward. Esa derivada es `1 - tanh(z)^2` y como tanh siempre da un valor entre -1 y 1 sin llegar nunca a los extremos, la derivada nunca vale 0. O sea que a todas las neuronas les llega gradiente en todos los casos y ninguna puede quedar muerta. Justo eso era lo que hacía fallar a la red ReLU.

Con seed 0 se ve muy claro porque las dos redes arrancan con los mismos pesos. En la red ReLU la neurona 2 terminó muerta. En cambio en la red tanh esa misma neurona siguió recibiendo gradiente en cada epoch y terminó aprendiendo algo útil.

Además tanh es curva en todo su recorrido. Con ReLU una neurona prendida en los 4 casos se comporta como una recta y no aporta nada. Con tanh eso no pasa porque cualquier neurona dobla un poco el espacio. Como tanh da valores negativos y positivos cada neurona puede aprender a separar los casos en valores altos y bajos, parecido a lo que hace una compuerta lógica. En el notebook se ve que la red aprendió eso, ya que la neurona 1 da un valor bajo solo para (0,0) y alto para el resto, de forma similar a un OR. La neurona 2 da su valor más bajo en (1,1), de forma similar a un NAND. La salida combina las dos y "OR y NAND" es justamente el XOR.

Los resultados lo confirman. Con seed 0 el loss llegó prácticamente a 0 y la red acertó los 4 casos con el mismo entrenamiento con el que la ReLU falló. Con 20 seeds distintas aprendió el XOR en 18 contra 4 de la red ReLU. Algo a destacar es que al principio el loss de la red tanh también pasó cerca de 0.25 pero como el gradiente nunca se anula pudo seguir bajando y entre las epochs 300 y 500 cayó a casi 0.

De todas formas, tanh no es infalible ya que con 1000 epochs falló en 2 de las 20 seeds (el loss terminó en 0.132 y 0.248). Una causa posible es la saturación. Cuando la suma de una neurona es muy grande o muy chica tanh queda casi plana y su derivada se acerca a 0, así que la neurona aprende muy lento. Prince lo menciona en las notas del capítulo 3 para las funciones con forma de S.

Aun así, en una red tan chica, donde no hay margen para perder neuronas, lo que define el resultado es que tanh no deja ninguna neurona muerta. Con ReLU fallaron 16 de 20 entrenamientos y con tanh solo 2.
