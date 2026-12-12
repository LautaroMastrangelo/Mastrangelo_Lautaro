# TP8 Parte 1 - XOR con Michigrad

Alumno: Agustín Di Nardi Papovich
Grupo: Di Nardi Papovich, Albertuz, Romagnoli

La implementación y los resultados están en `entrega.ipynb`. Las dos redes tienen la misma arquitectura (2 entradas, una capa oculta de 2 neuronas y una salida sin activación) y se entrenan igual: error cuadrático medio, descenso por gradiente con learning rate 0.1 y 2000 épocas. Lo único que cambia es la activación de la capa oculta.

## Ejercicio 3: ¿por qué la red con ReLU no aprende XOR?

Con esta arquitectura y entrenada por descenso por gradiente, la red con ReLU en la mayoría de los casos no logra aprender XOR (en nuestras pruebas, 4 de 20 inicializaciones). No es que no pueda representarlo (más abajo mostramos pesos que lo resuelven), sino que el entrenamiento queda trabado en configuraciones de las que no sale.

XOR no es linealmente separable: no hay una recta que deje (0,1) y (1,0) de un lado y (0,0) y (1,1) del otro. Para resolverlo, al menos una de las neuronas ocultas tiene que comportarse de forma no lineal sobre esos cuatro puntos.

ReLU es max(0, z): si lo que le llega a la neurona es negativo devuelve 0, y si es positivo lo deja igual. Sobre los cuatro casos del XOR una neurona puede quedar en tres situaciones:
- **muerta:** le llegan valores ≤ 0 en todos los casos, devuelve siempre 0 y su derivada también es 0, así que no recibe gradiente y sus pesos no cambian más;
- **lineal:** le llegan valores positivos en todos los casos y ReLU no la modifica;
- **cortando:** se activa en algunos casos y en otros no.

Sólo en la última aporta algo no lineal, y para resolver XOR hace falta que al menos una corte en el lugar justo.

Si ninguna corta, la red entera es lineal sobre los cuatro puntos, y lo mejor que puede hacer una función lineal con XOR es responder 0.5 siempre: error 0.25. Si las neuronas que no están muertas se activan todas en un mismo y único punto, la red acierta ese punto y en los otros tres responde el promedio: error 1/6 ≈ 0.167. En los dos casos el gradiente queda en cero y entrenar más no cambia nada. Con dos neuronas no hay margen, alcanza con caer en una de estas situaciones.

Es lo que pasa en el notebook con la semilla 0:
- La segunda neurona arranca con sus dos pesos negativos y el bias en 0 (Michigrad inicializa los bias en 0), así que está muerta desde el principio.
- La primera queda lineal.
- La red termina respondiendo 0.5 para todo y el error se queda en 0.25.

Con 20 semillas aprendió XOR sólo en 4. En el resto el error quedó en 0.25 o en 0.167.

De todas formas, la arquitectura puede representar XOR. En el notebook ponemos los pesos a mano (h1 = ReLU(x1 + x2), h2 = ReLU(x1 + x2 - 1), salida = h1 - 2*h2) y da bien los cuatro casos. Ahí h2 es la que corta: vale 0 en tres puntos y 1 en (1,1). Lo que falla es el entrenamiento: desde la mayoría de las inicializaciones el descenso por gradiente cae en alguna de las situaciones anteriores y no sale.

## Ejercicio 6: ¿por qué la red con Tanh sí aprende XOR?

tanh(z) = (e^(2z) - 1) / (e^(2z) + 1) tiene forma de S y va de -1 a 1. Michigrad no la trae, así que la armamos con `exp`. En el notebook verificamos que el gradiente da 1 - tanh(z)^2.

La diferencia con ReLU está en el entrenamiento:
- La derivada de tanh, 1 - tanh(z)^2, nunca es cero. Así que ninguna neurona se muere: aunque arranque mal ubicada sigue recibiendo gradiente y se puede corregir.
- Como es curva en todo su recorrido, ninguna neurona queda comportándose exactamente como una recta sobre los cuatro puntos.

Esto se ve con la semilla 0. La red arranca con exactamente los mismos pesos que la de ReLU, incluida la neurona con los dos pesos negativos que con ReLU nacía muerta, y con tanh esa neurona entrena normalmente.

Al final las dos neuronas ocultas responden distinto en cada esquina: para (0,0) dan -0.44 y 0.73, y para (1,1) 0.997 y -0.555. La salida las combina para dar 0 en (0,0) y (1,1) y 1 en (0,1) y (1,0). El error baja prácticamente a cero y acierta los cuatro casos.

Con 20 semillas aprendió en 19. En la que no (semilla 3) las dos neuronas ocultas quedaron saturadas (tanh ≈ -1) en (1,0) y (1,1), así que la red no distingue esos dos puntos y responde ≈ 0.5 en ambos; ahí la derivada es casi cero: el gradiente no se anula, pero es tan chico que en 2000 épocas no llega. Entrenándola más termina aprendiendo, como se muestra en el notebook.
