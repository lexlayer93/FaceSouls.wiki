Whatever algorithm FromSoftware uses, before any facial appearance sliders are applied, the face starts in a state $\mathbf{s}_0$, defined by the FaceGen coefficient vector. The sliders are then applied in a specific order, each one modifying these coefficients. When the first slider is used, the vector updates as follows:

$$
\mathbf{s}_1 = \mathbf{s}_0 + \mathbf{c}_1(q_1 - \bar q_1)
$$

Here, $\bar q_1 = \mathbf{c}_1^\top \mathbf{s}_0$ represents the previous value of that control, so we get:

$$
\mathbf{s}_1 = (\mathbf{I} - \mathbf{c}_1\mathbf{c}_1^\top) \mathbf{s}_0 + \mathbf{c}_1 q_1
$$

In this context, $\mathbf{I}$ is the identity matrix, and $\mathbf{c}_1\mathbf{c}_1^\top$ acts as the projection matrix onto the subspace associated with control 1. Similarly, after applying the second slider:

$$
\mathbf{s}_2 = (\mathbf{I} - \mathbf{c}_2\mathbf{c}_2^\top) \mathbf{s}_1 + \mathbf{c}_2 q_2 = (\mathbf{I} - \mathbf{c}_2\mathbf{c}_2^\top)(\mathbf{I} - \mathbf{c}_1\mathbf{c}_1^\top) \mathbf{s}_0 + (\mathbf{I} - \mathbf{c}_2\mathbf{c}_2^\top)\mathbf{c}_1 q_1 + \mathbf{c}_2 q_2
$$

To simplify notation, let $N_i = \mathbf{I} - \mathbf{c}_i\mathbf{c}_i^\top$, which is the orthogonal projection matrix onto the subspace for control $i$. If all the slider transformations are applied in sequence, the final state is:

```math
\mathbf{s} = (\mathbf{N}_n \cdots \mathbf{N}_1) \mathbf{s}_0 + (\mathbf{N}_n \cdots \mathbf{N}_2) \mathbf{c}_1 q_1 + (\mathbf{N}_n \cdots \mathbf{N}_3) \mathbf{c}_2 q_2 + \cdots + (\mathbf{N}_n) \mathbf{c}_{n-1} q_{n-1} + \mathbf{c}_n q_n
```

As you can see, this results in a linear combination of all the sliders. In fact, if we define $` \mathbf{c}_i^\prime = \mathbf{N}_n \cdots \mathbf{N}_{i+1} c_i `$ and $\mathbf{s}_0^\prime = \mathbf{N}_n \cdots \mathbf{N}_1 \mathbf{s}_0$, the expression becomes neater:

```math
\mathbf{s} = \mathbf{s}_0^\prime + \mathbf{c}_1^\prime q_1 + \mathbf{c}_2^\prime q_2 + \cdots + \mathbf{c}_{n-1}^\prime q_{n-1} + \mathbf{c}_n^\prime q_n
```

Finally, if $\mathbf{q}$ is the column vector containing all the slider values, and all the $\mathbf{c}^\prime_i$ vectors are assembled as columns in a matrix $\mathbf{C}$, we arrive at the linear system:

$$
\mathbf{s} = \mathbf{s}_0^\prime + \mathbf{C}\cdot\mathbf{q}
$$

Given the relationship between the FaceGen coefficients and the slider sequence, it’s relatively straightforward to use an optimization algorithm (with support for constraints) to find the sequence that best matches a target face.