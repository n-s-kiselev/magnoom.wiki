![](https://github.com/n-s-kiselev/magnoom/blob/master/MagnoomWiki/TitleVideo.gif)
# Welcome to the Magnoom wiki!

Contents

1. [Introduction](#Introduction)
2. [Graphic User Interface](#GUI)
3. [Keyboard shortcuts](#Shortcuts)
4. [Anisotropy (F6)](#Anisotropy)
5. [Configuration file](#Config)
6. [Where to change in the code](#Code)
7. [Simple performance test](#Test)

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

Startup settings live in `magnoom.cfg` between the markers

```
begin magnoom config
...
end magnoom config
```

Geometry and Hamiltonian parameters:

```
ax: ay: az:        lattice vector a (unit-cell fractional coordinates)
bx: by: bz:        lattice vector b
cx: cy: cz:        lattice vector c
Na: Nb: Nc:        super-cell repetitions along a, b, c
Shells:            number of interaction shells (<= MAX_SHELL_NUM)
BCa: BCb: BCc:     boundary conditions (0 = open, 1 = periodic) along a, b, c
```

Anisotropy records use zero-based atom indices and one-based tensor indices.
Atom `-1` applies a record to every atom in the active basis. Records are applied
in order, so later records override earlier ones. Tensor values must be finite.

```
# K2: atom i j value
# K4: atom i j k l value
# Q:  atom qx qy qz qs
```

`Q:` defines a local-to-global unit quaternion in AntTweakBar's
`{qx, qy, qz, qs}` order. The obsolete `R:` rotation-matrix syntax is rejected.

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