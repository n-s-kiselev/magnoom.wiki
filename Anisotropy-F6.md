# Anisotropy (F6)

The F6 bar controls the magnetocrystalline anisotropy, which is stored per
unit-cell atom as a symmetric rank-2 tensor `K2` and a rank-4 tensor `K4`.
The energy convention is

$$
E = - \left( K^{(2)}_{ij}\, m_i m_j + K^{(4)}_{ijkl}\, m_i m_j m_k m_l \right)
$$

(summation over repeated indices; in the code and in the key names $K^{(2)}$ is `K2` and $K^{(4)}$ is `K4`).

### Tensor contraction, by hand

$K^{(2)}_{ij} m_i m_j$ sums all 9 terms of the symmetric $3 \times 3$ matrix $K^{(2)}$ (6 independent):

$$
K^{(2)}_{ij} m_i m_j = K_{11} m_1^2 + K_{22} m_2^2 + K_{33} m_3^2 + 2K_{12} m_1 m_2 + 2K_{13} m_1 m_3 + 2K_{23} m_2 m_3
$$

$K^{(4)}_{ijkl} m_i m_j m_k m_l$ sums all $3^4 = 81$ terms of the fully symmetric
rank-4 tensor $K^{(4)}$, of which only 15 are independent. Each independent
component appears with a multiplicity equal to the number of permutations of
its index pattern:

| Index pattern | Multiplicity | Contribution |
|---|---|---|
| 1111 | 1  | $K_{1111}\, m_1^4$ |
| 1112 | 4  | $4 K_{1112}\, m_1^3 m_2$ |
| 1122 | 6  | $6 K_{1122}\, m_1^2 m_2^2$ |
| 1123 | 12 | $12 K_{1123}\, m_1^2 m_2 m_3$ |

This is exactly what the code sums (`anisotropy.c`):

```c
for (int i = 0; i < 3; ++i)
  for (int j = 0; j < 3; ++j)
    energy -= tensor->K2[i][j]*m[i]*m[j];
      // + the analogous quadruple loop over K4[i][j][k][l]
```

Setting one component (e.g. `Atom0_K1122`) fills every permuted array slot
with the same value, so the plain sum above picks up the multiplicity
automatically — divide the textbook coefficient by it before entering the
value (see the cubic example below). The effective field is the same
contraction one power of $\mathbf{m}$ short, with prefactors 2 and 4 instead of 1:
$$
B^\mathrm{eff}_i = 2 K^{(2)}_{ij} m_j + 4 K^{(4)}_{ijkl} m_j m_k m_l .
$$

### From tensor components to textbook formulas

Uniaxial, cubic, orthorhombic, tetragonal, ... anisotropy is this same
tensor with some components zeroed out and the rest tied together by the
crystal's symmetry — not a different formula. Using the energy convention
above (note the built-in minus sign):

**Uniaxial** (easy axis/plane along $z$, $K_u > 0$ → easy axis):

$$
E = K_u \sin^2\theta \;\Rightarrow\; K_{33} = K_u \quad \text{(all other components zero)}
$$

**Cubic** (4th order): $E = K_1 (m_1^2 m_2^2 + m_2^2 m_3^2 + m_3^2 m_1^2)$ ⇒

$$
K_{1122} = K_{2233} = K_{3311} = -K_1/6 \quad (K_{1111} = K_{2222} = K_{3333} = 0)
$$

**Orthorhombic** (no relation between axes):

$$
E_2 = K_1' m_1^2 + K_2' m_2^2 + K_3' m_3^2 \;\Rightarrow\; K_{11} = -K_1',\; K_{22} = -K_2',\; K_{33} = -K_3'
$$

$$
E_4 = A m_1^4 + B m_2^4 + C m_3^4 + D m_1^2 m_2^2 + E m_2^2 m_3^2 + F m_3^2 m_1^2
$$

$$
\Rightarrow\; K_{1111} = -A,\; K_{2222} = -B,\; K_{3333} = -C,\; K_{1122} = -D/6,\; K_{2233} = -E/6,\; K_{3311} = -F/6
$$

**Tetragonal** ($z$ = 4-fold axis), in the form found in textbooks, with $\theta$
the polar angle from $z$ and $\varphi$ the azimuth from $x$:

$$
E_T = E_0 + K_1 \sin^2\theta + K_2 \sin^4\theta + K_3 \sin^4\theta \cos 4\varphi
$$

maps (choosing $E_0 = 3K_3$ to drop the additive constant) to:

| Component | Value |
|---|---|
| $K_{11} = K_{22}$ | $-K_1$ |
| $K_{1111} = K_{2222}$ | $-(K_2 + 4K_3)$ |
| $K_{1122}$ | $-K_2/3$ |
| $K_{3333}$ | $-3K_3$ |
| $K_{1133} = K_{2233}$ | $-K_3$ |

$K_{1133}$ and $K_{2233}$ are **not** zero in general — a simplified $K_{4\perp}$/$K_{4\parallel}$ split
(which sets them to zero) only covers the special case $K_2 = K_3$.

The bar exposes **all six** independent `K2` components and **all fifteen**
independent `K4` components (including those initialized to zero). Two modes are
available:

* **Global** – every spin uses atom 0's tensor.
* **Individual** – an atom selector chooses the basis atom whose tensor is
  edited; each atom keeps its own tensor.

The **Copy atom 0 to all** button copies atom 0's local `K2`/`K4` tensors to
every atom while preserving each atom's rotation quaternion.

The **Anisotropy map to file** button samples the anisotropy energy over all
directions ($\theta$, $\varphi$) and writes a CSV file and legacy VTK surfaces (`En`
and the inverse `1-En`) for every atom and for the total.

### Rotation

Each atom's local tensor is rotated into the global frame by a unit quaternion
using the convention $m^\mathrm{global}_i = R_{ia}\, m^\mathrm{local}_a$. The **Rotation** widget
edits the selected atom's quaternion `{qx, qy, qz, qs}` (all four components are
editable) and refreshes its rotated tensor immediately.

To build up a rotation incrementally from the GUI:

* **Axis** – unit axis of the additional rotation (a direction widget).
* **Angle** – angle of the additional rotation in degrees (−360 … 360).
* **compose axis-angle** – multiplies the current quaternion by the
  axis-angle quaternion, so rotations can be stacked one on top of another.
* **reset to identity** – restores the quaternion to `{0, 0, 0, 1}`.

The quaternion is normalized when set; a zero-norm quaternion is rejected.
