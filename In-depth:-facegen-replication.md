Sea cual sea el algoritmo utilizado por FromSoftware, antes de aplicar los sliders de apariencia facial la cara se encuentra en un estado $\mathbf{s}_0$ definido por el vector de coeficientes de FaceGen. A continuación, aplicamos los sliders en un orden preestablecido, modificando dichos coeficientes. Cuando se aplica el primer slider, el vector cambia de acuerdo con:

$$
\mathbf{s}_1 = \mathbf{s}_0 + \mathbf{c}_1(q_1 - \bar q_1)
$$

Dado que $\bar q_1 = \mathbf{c}_1^\top \mathbf{s}_0$ (el valor real previo de ese control), obtenemos:

$$
\mathbf{s}_1 = (\mathbf{I} - \mathbf{c}_1\mathbf{c}_1^\top) \mathbf{s}_0 + \mathbf{c}_1 q_1
$$

Donde $\mathbf{I}$ es la matriz identidad y $\mathbf{c}_1\mathbf{c}_1^\top$ es la matriz de proyección paralela en el subespacio del control $1$. Así mismo, después de aplicar el segundo slider:

$$
\mathbf{s}_2 = (\mathbf{I} - \mathbf{c}_2\mathbf{c}_2^\top) \mathbf{s}_1 + \mathbf{c}_2 q_2 = (\mathbf{I} - \mathbf{c}_2\mathbf{c}_2^\top)(\mathbf{I} - \mathbf{c}_1\mathbf{c}_1^\top) \mathbf{s}_0 + (\mathbf{I} - \mathbf{c}_2\mathbf{c}_2^\top)\mathbf{c}_1 q_1 + \mathbf{c}_2 q_2
$$

Para abreviar, sea $N_i = \mathbf{I} - \mathbf{c}_i\mathbf{c}_i^\top$, la matriz de proyección ortogonal en el subespacio del control $i$. Si aplicamos sucesivamente todas las transformaciones de todos los sliders en el orden establecido, el resultado final será:

```math
\mathbf{s} = (\mathbf{N}_n \cdots \mathbf{N}_1) \mathbf{s}_0 + (\mathbf{N}_n \cdots \mathbf{N}_2) \mathbf{c}_1 q_1 + (\mathbf{N}_n \cdots \mathbf{N}_3) \mathbf{c}_2 q_2 + \cdots + (\mathbf{N}_n) \mathbf{c}_{n-1} q_{n-1} + \mathbf{c}_n q_n
```
Como puede verse, es una combinación lineal de todos los sliders. De hecho, si definimos $\mathbf{c}_i^\prime = \mathbf{N}_n \cdots \mathbf{N}_{i+1} c_i$ y $\mathbf{s}_0^\prime = \mathbf{N}_n \cdots \mathbf{N}_1 \mathbf{s}_0$, la expresión anterior queda simplificada:

```math
\mathbf{s} = \mathbf{s}_0^\prime + \mathbf{c}_1^\prime q_1 + \mathbf{c}_2^\prime q_2 + \cdots + \mathbf{c}_{n-1}^\prime q_{n-1} + \mathbf{c}_n^\prime q_n
```
Finalmente, si $\mathbf{q}$ es el vector columna con todos los valores de los sliders, y empaquetamos todos los vectores $\mathbf{c}^\prime_i$ como columnas de una matriz $\mathbf{C}$, llegamos al sistema lineal:

$$
\mathbf{s} = \mathbf{s}_0^\prime + \mathbf{C}\cdot\mathbf{q}
$$

Conocida la relación entre los sliders y los coeficientes de FaceGen, es relativamente fácil utilizar algún algoritmo de optimización (que admita restricciones) para encontrar la secuencia de sliders que más se aproxima a una cara objetivo.