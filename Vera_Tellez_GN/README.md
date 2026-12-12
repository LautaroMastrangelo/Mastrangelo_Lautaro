3. Explicar porqué dicha arquitectura es incapaz de aprender el XOR correctamente.

Aunque con ciertas inicializaciones es posible aprender el XOR, esta arquitectura presenta dificultades para aprender XOR.
Al ser ReLU una funcion lineal (a trozos), la combinación de las activaciones de 2 neuronas ocultas no proporciona la separación requerida para el aprendizaje de XOR.
Además, ReLU puede llevar activaciones a 0 permitiendo muerte de neuronas dejando de actualizar sus pesos.

6. Explicar porqué dicha arquitectura es capaz de aprender el XOR correctamente.

La arquitectura tanh es capaz de aprender XOR por que al ser no lineal este puede serparar correctamente los valores de activación.
Tambien es una función suave, permitiendo aprendizaje sin una muerte abrupta de neuronas.