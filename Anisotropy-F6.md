# Anisotropy (F6)

The F6 bar controls the magnetocrystalline anisotropy, which is stored per
unit-cell atom as a symmetric rank-2 tensor `K2` and a rank-4 tensor `K4`.
The energy convention is

```
E = - ( K2[i][j] m[i] m[j]  +  K4[i][j][k][l] m[i] m[j] m[k] m[l] )
```

### Tensor contraction, by hand

`K2_ij m_i m_j` sums all 9 terms of the symmetric 3&times;3 matrix `K2` (6 independent):

```
K2_ij m_i m_j = K11 m1² + K22 m2² + K33 m3² + 2K12 m1m2 + 2K13 m1m3 + 2K23 m2m3
```

`K4_ijkl m_i m_j m_k m_l` sums all `3⁴ = 81` terms of the fully symmetric
rank-4 tensor `K4`, of which only 15 are independent. Each independent
component appears with a multiplicity equal to the number of permutations of
its index pattern:

| Index pattern | Multiplicity | Contribution |
|---|---|---|
| `1111` | 1  | `K1111 · m1⁴` |
| `1112` | 4  | `4·K1112 · m1³m2` |
| `1122` | 6  | `6·K1122 · m1²m2²` |
| `1123` | 12 | `12·K1123 · m1²m2m3` |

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
contraction one power of `m` short, with prefactors 2 and 4 instead of 1:
`B_eff = 2·(K2·m) + 4·(K4·m·m·m)`.

### From tensor components to textbook formulas

Uniaxial, cubic, orthorhombic, tetragonal, ... anisotropy is this same
tensor with some components zeroed out and the rest tied together by the
crystal's symmetry — not a different formula. Using the energy convention
above (note the built-in minus sign):

**Uniaxial** (easy axis/plane along z, `K_u > 0` &rarr; easy axis):

```
E = K_u sin²θ  =>  K33 = K_u   (all other components zero)
```

**Cubic** (4th order): `E = K1(m1²m2²+m2²m3²+m3²m1²)` =>

```
K1122 = K2233 = K3311 = -K1/6      (K1111 = K2222 = K3333 = 0)
```

**Orthorhombic** (no relation between axes):

```
E2 = K1'm1²+K2'm2²+K3'm3²  =>  K11=-K1', K22=-K2', K33=-K3'
E4 = A m1⁴+B m2⁴+C m3⁴+D m1²m2²+E m2²m3²+F m3²m1²
  =>  K1111=-A, K2222=-B, K3333=-C, K1122=-D/6, K2233=-E/6, K3311=-F/6
```

**Tetragonal** (z = 4-fold axis), in the form found in textbooks, with `θ`
the polar angle from z and `φ` the azimuth from x:

```
E_T = E0 + K1 sin²θ + K2 sin⁴θ + K3 sin⁴θ cos4φ
```

maps (choosing `E0 = 3K3` to drop the additive constant) to:

| Component | Value |
|---|---|
| `K11 = K22` | `-K1` |
| `K1111 = K2222` | `-(K2+4K3)` |
| `K1122` | `-K2/3` |
| `K3333` | `-3K3` |
| `K1133 = K2233` | `-K3` |

`K1133`/`K2233` are **not** zero in general — a simplified `K4⊥`/`K4∥` split
(which sets them to zero) only covers the `K2 = K3` special case.

The bar exposes **all six** independent `K2` components and **all fifteen**
independent `K4` components (including those initialized to zero). Two modes are
available:

* **Global** &ndash; every spin uses atom 0's tensor.
* **Individual** &ndash; an atom selector chooses the basis atom whose tensor is
  edited; each atom keeps its own tensor.

The **Copy atom 0 to all** button copies atom 0's local `K2`/`K4` tensors to
every atom while preserving each atom's rotation quaternion.

The **Anisotropy map to file** button samples the anisotropy energy over all
directions (theta, phi) and writes a CSV file and legacy VTK surfaces (`En`
and the inverse `1-En`) for every atom and for the total.

### Rotation

Each atom's local tensor is rotated into the global frame by a unit quaternion
using the convention `m_global[i] = R[i][a] m_local[a]`. The **Rotation** widget
edits the selected atom's quaternion `{qx, qy, qz, qs}` (all four components are
editable) and refreshes its rotated tensor immediately.

To build up a rotation incrementally from the GUI:

* **Axis** &ndash; unit axis of the additional rotation (a direction widget).
* **Angle** &ndash; angle of the additional rotation in degrees (`-360`..`360`).
* **compose axis-angle** &ndash; multiplies the current quaternion by the
  axis-angle quaternion, so rotations can be stacked one on top of another.
* **reset to identity** &ndash; restores the quaternion to `{0, 0, 0, 1}`.

The quaternion is normalized when set; a zero-norm quaternion is rejected.
