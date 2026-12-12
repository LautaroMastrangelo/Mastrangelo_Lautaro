## 3. ¿Por qué la red con ReLU no aprende el XOR?

Al entrenarla, la pérdida baja hasta 0.1667 y se estanca: más épocas no la mejoran.
Las predicciones finales son 0, 0.667, 0.667 y 0.667, así que la red no distingue
[1,1] de [0,1] y [1,0].

La causa es la combinación de ReLU con sólo 2 neuronas ocultas:

- **Neuronas muertas:** si una neurona ReLU recibe z < 0 para todas las entradas,
  su salida es siempre 0 y su derivada también. No le llega gradiente y sus pesos
  no cambian más. En nuestra corrida, h1 terminó con los mismos pesos iniciales.
- **Una sola neurona no alcanza:** con h1 muerta, sólo queda h2, que se activa
  únicamente para [0,0]. La red sólo puede separar [0,0] del resto. Lo mejor que
  puede hacer es predecir el promedio de los otros tres casos ((1+1+0)/3 = 0.667),
  y ahí el gradiente se anula: es un mínimo local.
- **Sin redundancia:** con sólo 2 neuronas, basta con que una muera o quede mal
  ubicada para que la red no pueda recuperarse.

## 6. ¿Por qué la red con Tanh sí aprende el XOR?

Con la misma arquitectura (2 entradas, 2 neuronas ocultas, 1 salida), cambiar ReLU
por Tanh hace que la red aprenda el XOR: la pérdida llega prácticamente a 0 y las
predicciones son 0, 1, 1, 0.

Las razones son las propiedades de la función Tanh:

- **No tiene neuronas muertas:** su derivada, 1 − tanh²(z), es mayor que 0 para
  cualquier z. Siempre llega algo de gradiente a cada peso, así que ninguna neurona
  queda congelada como pasaba con ReLU cuando z < 0.
- **Salida negativa y positiva:** Tanh devuelve valores en (−1, 1) y no recorta los
  negativos a 0. Las dos neuronas siguen aportando información para todas las
  entradas, y la capa de salida puede combinarlas con signo para distinguir [1,1]
  de [0,1] y [1,0].

Con esto las 2 neuronas ocultas se mantienen activas y la red puede separar las
dos clases del XOR, algo que una sola neurona (o una función lineal) no puede hacer.