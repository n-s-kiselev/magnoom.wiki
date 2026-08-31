![](https://github.com/n-s-kiselev/magnoom/blob/master/MagnoomWiki/TitleVideo.gif)
# Welcome to the Magnoom wiki!

Contents

1. [Introduction](#Introduction)
2. [Graphic User Interface](#GUI)
3. [External magnetic field](#Field)
4. [Visualization lighting](#Lighting)
5. [Keyboard shortcuts](#Shortcuts)
6. [Anisotropy (F6)](#Anisotropy)
7. [Configuration file](#Config)
8. [Simulation file locations](#FileLocations)
9. [Where to change in the code](#Code)
10. [Simple performance test](#Test)

## Introduction <a name="Introduction"></a>

The main aim of the project is to make the work with Atomistic Spin Dynamics more user-friendly by allowing both in real-time visualisation and control of parameters of the model.  

## Graphic User Interface <a name="GUI"></a>
Figure below illustrate the Magnoom window with main elements of interface:
  1. Information bar (use F12-key to show/hide information bar)
    * Run/Stop - current status of calculations
    * RECCORD - Recording the data during the simulations into output file "table.csv"
    * AC field - time dependent external field
    * DC field - constant external field
    * NPB - **N**umber of spins **P**er single **B**lock
    * N_a - **N**umber of translation of single bloc along **a**-vector
    * N_b - **N**umber of translation of single bloc along **b**-vector
    * N_c - **N**umber of translation of single bloc along **c**-vector
    * NOS - total **N**umber **O**f **S**pins
    * FPS - **F**rame **P**er **S**econd  
    * ITR - current **It**e**r**ation
    * IPS - **I**teration **P**er **S**econd
    * Etot- total energy in arbitrary units of coupling constants 
    * etot - energy density per spin e = Etot/NOS 
    * esat - energy density per spin of ferromagnetic **s**aturated state
    * de   - energy density per spin with respect to the energy of ferromagnetic state
    * Mx, My, Mz are corresponding components of total sum of all spin
    * mx, my, mz are averaged value of spin per lattice site Mx/NOS, My/NOS, Mz/NOS 
    * Torque - maximal value of toque over all spins
  2. Help bar (use F1-key to show/hide view bar)

    It contains short description of all elements and shortcut keys
  3. View menu (use F2-key to show/hide view menu)
  4. Parameters&Controls menu (use F3-key to show/hide view menu)
  5. Initial state menu (use F4-key to show/hide view menu)
6. AC Field control (use F5-key to show/hide AC field menu)
7. Anisotropy menu (use F6-key to show/hide anisotropy bar)

![](https://github.com/n-s-kiselev/magnoom/blob/master/MagnoomWiki/GUI.png)

## External magnetic field <a name="Field"></a>

Magnoom separates the external magnetic field into two components:

- `BextDC` is the static component, controlled by its magnitude and direction angles.
- `BextAC` is the time-dependent component, controlled by its amplitude, direction, waveform, and timing parameters.

The AC component supports sinusoidal, Gaussian pulse, sinc pulse, and circular waveforms. The F5 `BextAC` control bar also provides phase-resolved dynamical-mode recording controls. The arrow shown in the 3D view represents `BextDC`; its visual scale does not change the field used by the solvers.

## Visualization lighting <a name="Lighting"></a>

Press `l` or use the View bar's `Lighting` control to cycle between three modes:

- `Off` disables lighting for all 3D geometry.
- `Fixed` uses the configurable directional light.
- `Adaptive` places a point light at the camera so it follows the view.

## Keyboard shortcuts <a name="Shortcuts"></a>
Keys   | Description
------ | -----------
`Esc`  | exit the program  
`SPACE`| start/stop the simulation run  
`F1`   | menu: help  
`F2`   | menu: visualisation  
`F3`   | menu: parameters of LLG equation and Hamiltonian  
`F4`   | menu: initial states and reading/writing files   
`F5`   | menu: time dependent applied field  
`F6`   | menu: tensor anisotropy (K2/K4 tensors and rotation)  
`v`    | sequential switch between vector types: box, arrow, cone, cane (a line with a point), point  
`V`    | as `v` but in revers order
`/`    | sequential switch between slicing modes: parallel a-axis, c-axis, b-axis, filter mode (iso-surfaces)
`?`    | as `/` but in revers order
`.`    | add one more layer to a slicing on the top [:bulb:](####Note1) 
`,`    | remove the most top layer from a slicing [:bulb:](####Note1)
`<`    | add one more layer to a slicing in the bottom [:bulb:](####Note1)  
`>`    | remove the most bottom layer from a slicing [:bulb:](####Note1)
`x` or `X` | standard view (the *x*-axis pointing to the viewer) 
`y` or `Y` | standard view (the *y*-axis pointing to the viewer)  
`z` or `Z` | standard view (the *z*-axis pointing to the viewer)
`p` or `P` | switch between orthogonal and perspective view 
`t`,`g`| zoom in / zoom out
`w`,`s`| rotation about *x* axises
`a`,`d`| rotation about *y* axises
`q`,`e`| rotation about *z* axises
`I` | insert the last chosen initial state
`f` | On/Off AC field
 
#### :bulb: <a name=Note1></a> These shortcuts do not work in filter mode.

## Anisotropy (F6) <a name="Anisotropy"></a>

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

The **copy** button copies atom 0's local `K2`/`K4` tensors to every atom while
preserving each atom's rotation quaternion.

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

## Configuration file <a name="Config"></a>

`magnoom.cfg` (repo root, next to the built executable) configures Magnoom at
startup. It uses plain `key = value` lines; `#` starts a comment that runs to
the end of the line, blank lines are ignored, and whitespace around keys,
`=`, and values is ignored. Unknown keys and malformed or out-of-range values
are rejected with a `magnoom.cfg:<line>: ...` error and the program exits — a
typo in the file is never silently ignored. If `magnoom.cfg` is missing, a
default file is written in its place and the program starts from built-in
defaults; if it can't be written (e.g. a read-only directory), the program
just starts from the built-in defaults. Values not mentioned in the file keep
their default. The old `# begin magnoom config` / `# key: value` syntax
(shown in earlier versions of this page) is no longer supported; a file
starting with the old header produces a clear error telling you to convert
it.

`magnoom.cfg.example` (repo root) is a reference listing of every key
`readConfigFile()` understands — lattice vectors, cell counts, shell count,
boundary conditions, the default atom position, and the full set of per-atom
anisotropy keys — each set to the same value `magnoom_ctx_init()` already
uses, so loading it changes nothing. Copy it to `magnoom.cfg` and edit the
values you actually want to change; any key you omit keeps its default.

```
# Lattice vectors
ax = 1.0
ay = 0.0
az = 0.0
bx = 0.0
by = 1.0
bz = 0.0
cx = 0.0
cy = 0.0
cz = 1.0

# Number of cells
Na = 50
Nb = 50
Nc = 50

Shells = 4

# Boundary conditions (optional; defaults shown)
BCa = 1
BCb = 1
BCc = 0
```

**Atom positions.** The crystal basis (the atoms inside one unit cell,
`magnoom_ctx_set_block()`'s target) is configured with `Atom<N>x`/`Atom<N>y`/
`Atom<N>z` keys, `N` starting at `0` and counting up with no gaps — the number
of atoms is inferred from how many are given, up to `MAX_ATOMS_PER_BLOCK = 5`.
If no `AtomNx/y/z` keys are present, the built-in one-atom simple-cubic basis
(`{0.5, 0.5, 0.5}`) is kept. Positions are given in the same Cartesian units
as the lattice vectors above, and must map to a fractional position inside
the half-open unit cell `[0, 1)` once expressed in that lattice basis. For
example, a two-atom basis:

```
Atom0x = 0.0
Atom0y = 0.0
Atom0z = 0.0

Atom1x = 0.5
Atom1y = 0.5
Atom1z = 0.5
```

A few other crystal structures, for reference (set the matching lattice
vectors above alongside the atom positions):

```
# B20 (u = 0.138), cubic unit cell (identity lattice vectors, as shown above):
Atom0x = 0.0     Atom0y = 0.0     Atom0z = 0.0
Atom1x = 0.5     Atom1y = 0.224   Atom1z = 0.724
Atom2x = 0.724   Atom2y = 0.5     Atom2z = 0.224
Atom3x = 0.224   Atom3y = 0.724   Atom3z = 0.5

# FCC2, orthogonal unit cell (Cartesian positions; by=1.4142136, cz=1.4142136):
Atom0x = 0.0     Atom0y = 0.0        Atom0z = 0.0
Atom1x = 0.0     Atom1y = 0.7071068  Atom1z = 0.0
Atom2x = 0.5     Atom2y = 0.3535534  Atom2z = 0.3535534
Atom3x = 0.5     Atom3y = 1.0606602  Atom3z = 0.3535534
Atom4x = 0.0     Atom4y = 0.7071068  Atom4z = 0.7071068
```

**Anisotropy.** Per-atom magnetocrystalline anisotropy tensor and rotation
components are set with `Atom<N>_...` keys (or `AtomAll_...` to assign every
atom at once, matching the atom `-1` wildcard used internally):

```
# Rank-2 and rank-4 components use one-based tensor indices 1..3
Atom0_K11 = 0.5
Atom0_K1111 = 0.1

# Local-to-global rotation quaternion
Atom0_Qx = 0
Atom0_Qy = 0
Atom0_Qz = 0
Atom0_Qs = 1

# AtomAll applies to every atom in the active basis
AtomAll_K22 = 0.2
```

The `K11`..`K33` (6) and `K1111`..`K3333` (15) component names match the F6
Anisotropy bar's control labels exactly (see [Anisotropy (F6)](#Anisotropy)
above). Any subset may be given — omitted components stay at their default
(normally zero); this is why the syntax is sparse. The four quaternion
components (`Qx`, `Qy`, `Qz`, `Qs`, AntTweakBar's `{x, y, z, scalar}` order)
must be given together if any one of them is; they are normalized
automatically and must have a nonzero finite norm. Keys are applied in file
order, so a later key overrides an earlier one for the same atom and
component.

## Simulation file locations <a name="FileLocations"></a>

The Initial State panel provides separate `Input directory` and `Output
directory` fields. Both start as the directory containing the running Magnoom
executable and can be edited for the current session. Relative input and output
file names are resolved against these fields; an absolute file name overrides
the corresponding directory.

The panel has one `Import` button and one `Export` button. Magnoom selects the
format from the final lowercase file extension. Import supports `.csv`, `.ovf`,
`.vtk`, and `.bin`; export additionally supports `.png`. Extensions are
case-sensitive. Before importing, Magnoom checks that CSV contains exactly the
expected bounded six-value spin rows, OVF has the expected header, dimensions,
and data marker, VTK contains a complete binary-float vector field for the
current grid, and BIN has the exact payload size required by the current grid.
Missing, unsupported, export-only, or content-mismatched extensions produce a
modal error message. Manual import stops the simulation and leaves it stopped;
export writes the current spin state without changing whether the simulation is
running.

The output directory applies to manual CSV, OVF, VTK, BIN, and PNG exports as
well as `table.csv`, `phase*.vtk`, and `dTdF*.vtk`. Changing it starts a new
`table.csv` after flushing buffered records to the previous file. Magnoom does
not create missing directories, and reports the resolved path when opening a
file fails. Paths may contain spaces and dots and are limited to 4095 bytes.
Windows paths use the MinGW C runtime's narrow-character encoding. If an
installed executable directory is read-only, select a writable output
directory before recording or exporting data. On Windows, use fully qualified
drive or UNC paths; drive-relative paths such as `C:file.csv` and current-drive
rooted paths such as `\file.csv` are rejected as ambiguous.

## Where to change in the code <a name="Code"></a>

Line numbers below are approximate and shift as the code evolves. The main source
files are `magnoom.c` (context, init, lattice), `visualization.c` (GUI bars and
config parsing), `anisotropy.c` (anisotropy tensors and quaternions),
`solvers.c` (LLG integration), and `lattice_geometry.c` (neighbor shells).

| What you want to change | Where to look |
| --- | --- |
| Compile-time limits `MAX_ATOMS_PER_BLOCK`, `MAX_SHELL_NUM`, `THREADS_NUMBER` | `magnoom.c` (~lines 67&ndash;69) |
| Crystal basis / atoms per block (`basis[][3]`, `magnoom_ctx_set_block`) | `magnoom.c` (`main`, ~lines 2524&ndash;2594) |
| Unit-cell lattice vectors `abc[][3]` (config `ax:`&ndash;`cz:`) | `magnoom.c` init ~lines 1381&ndash;1384; parsing `visualization.c` ~lines 2157&ndash;2165 |
| Super-cell size `uABC[3]` (config `Na:`&ndash;`Nc:`) | `magnoom.c` ~line 1384; parsing `visualization.c` ~lines 2166&ndash;2168 |
| Number of shells (`ShellNumber`, config `Shells:`, `MAX_SHELL_NUM`) | `magnoom.c` ~lines 337, 1385; validation `visualization.c` ~lines 2169, 2193; shells in `lattice_geometry.c` |
| Heisenberg exchange `Jij[]` | `magnoom.c` ~lines 247, 1330; GUI `visualization.c` ~line 2450; used in `solvers.c` |
| Biquadratic exchange `Bij[]` | `magnoom.c` ~lines 248, 1332; GUI `visualization.c` ~line 2459 |
| DMI `Dij[]` | `magnoom.c` ~lines 249, 1334; GUI `visualization.c` ~line 2468 |
| Anisotropy tensors `K2`/`K4` and rotation quaternion | `anisotropy.c` (ops and config application); F6 bar `visualization.c` ~line 2602; config `K2:`/`K4:`/`Q:` parsing `visualization.c` ~lines 2040&ndash;2150 |
| Integration scheme (HEUN/SIB/RK2/RK4/RELAX) | `magnoom.c` ~lines 280, 1354; GUI `visualization.c` ~line 2419; dispatch `solvers.c` ~lines 1582&ndash;1600 |
| Damping, time step, temperature | `magnoom.c` ~lines 290&ndash;292, 1362&ndash;1363; GUI `visualization.c` ~lines 2422&ndash;2424 |
| Non-adiabaticity `Xi`, Zhang&ndash;Li current `Curr_u` | `magnoom.c` ~lines 295&ndash;296; GUI `visualization.c` ~lines 2427&ndash;2428 |
| Boundary conditions `Boundary[3]` (config `BCa:`&ndash;`BCc:`) | `magnoom.c` ~lines 201, 1319; GUI `visualization.c` ~lines 2408&ndash;2410; parsing ~lines 2170&ndash;2172 |

## Simple performance test <a name="Test"></a>
The figure below shows the results of simple performance test for Magnoom.
The iterations per second in the SIB solver of LLG equation are estimated for simulations done on a simple cubic lattice with N sites along each of three directions. 
Here the nearest neighbour approximation is used.
The model Hamiltonian contains only exchange energy term, Dzyaloshinskii-Moriya term, magnetocrystalline anisotropy and external magnetic field.
Simulations are done on OS-Ubuntu 16.04/Intel Core i5/16GB RAM/Nvidia GTX690-4GB RAM.
![](https://github.com/n-s-kiselev/magnoom/blob/master/MagnoomWiki/Magnoom1.png)

The figure below illustrates an inter-thread synchronisation scheme implemented in the code with the use of [POSIX Threads](https://en.wikipedia.org/wiki/POSIX_Threads) and [semaphores](https://en.wikipedia.org/wiki/Synchronization_(computer_science)#Semaphores).
![](https://github.com/n-s-kiselev/magnoom/blob/master/MagnoomWiki/Semaphore.png)

## TODO list (not in priority order):
- [ ] implement Monte Carlo simulation
- [ ] implement Geodesic Nudged Elastic Band method
- [ ] Landau–Lifshitz–Gilbert–Slonczewski equation
- [x] Reading from OVF-file binary and text
- [x] Write to OVF-file
- [x] Save slices to CSV file
- [x] Save vector field averaged over one of the dimensions
- [x] Save slices averaged over one of the dimensions  
- [x] Reading/writing of config file
- [ ] Dipole–dipole interaction
- [ ] Iso-surface mode by use of [marching cube algorithm](https://en.wikipedia.org/wiki/Marching_cubes) 