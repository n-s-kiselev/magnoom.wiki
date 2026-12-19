# Configuration file

`magnoom.cfg` configures Magnoom at startup. It is opened from the current
working directory, not from the directory of the executable, so start Magnoom
from the folder that holds the file (normally the repository root). Another
file is chosen with the first command-line argument, `./magnoom batch.cfg`;
a file given this way must exist (nothing is created for it). It uses
plain `key = value` lines; `#` starts a comment that runs to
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

`magnoom.cfg.example` (repo root) is a reference listing of the keys
`readConfigFile()` understands (except `ImageRecording`, described below) —
lattice vectors, cell counts, shell count, boundary conditions, the spin model
and its $\mathbb{S}^3$ parameters, the run, the dynamics and the start state (below), a one-atom
simple-cubic basis, and the full set of per-atom anisotropy keys. The values of the
run keys are the defaults; the lattice and the atom are a simple cubic example, not
the compiled-in default (a four-atom cell of an EuSi-type crystal that is used when
the file has no lattice or atom keys). Copy it to `magnoom.cfg` and edit the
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

**Spin torque.** `Torque = None` (the default), `ZhangLi` or `Slonczewski`
selects the one torque of the electric current that acts; the parameters of
the others are kept but have no effect. `ZhangLi` exists in RK2, RK4 and SIB of the
$\mathbb{S}^2$ model and in SIB, RK2 and RK4 of the $\mathbb{S}^3$ model ($\mathbb{S}^2$ Heun refuses it; Relax
and NCG ignore every torque). Every scheme that has it takes the drift direction
`CurrDirX`–`CurrDirZ` and the gradient stencil described below, in both models. It can also be chosen at run time with `Spin torque` in
the Parameters&Controls bar (F3).

**Spin model ($\mathbb{S}^2$ or $\mathbb{S}^3$).** `Model = S2` (the default) is the usual model of
unit vectors. `Model = S3` selects the regularized order parameter
$(\mathbf{n}, \nu_4)$ on the 3-sphere of Kuchkin et al., Commun. Phys. **9**, 147 (2026):
the magnetization $\mathbf{n}$ may be shorter than one, with $|\mathbf{n}|^2 + \nu_4^2 = 1$, which
lets a Bloch point exist without a singularity. The $\mathbb{S}^3$ model has the SIB, RK2, RK4 and NCG integrators; Heun and
Relax exist in the $\mathbb{S}^2$ model only, and there is no thermal noise in $\mathbb{S}^3$. The
model can also be switched at run time in the `Spin model` control of the
Parameters&Controls bar (F3); the switch is made between two iterations. The
other keys below take effect in the $\mathbb{S}^3$ model only and keep their values while
the $\mathbb{S}^2$ model is active. All of them are optional:

```
Model = S3

# Penalty Kappa * nu_4^2 on every site (energy units); default 0
Kappa = 0.05

# Coefficient of the conservative term that changes |n|; default 0.
# With Epsilon = 0 and nu_4 = 0 everywhere the state never leaves S2.
Epsilon = 0.5

# Last neighbour shell of the least-squares gradient that the Zhang-Li torque
# uses: 0 (default) is the nearest shell, k takes shells 0..k.
GradShell = 0

# Direction of the Zhang-Li drift velocity u = Curr_u * (CurrDirX, CurrDirY, CurrDirZ),
# in the length unit of the lattice vectors per time unit; default (1, 0, 0)
CurrDirX = 1
CurrDirY = 0
CurrDirZ = 0

# Settings of nu_4 (the "Set nu_4" buttons of the Initial_State menu): SeedNu4 is the value
# of the uniform setting (default 0.05); the localized setting is the Gaussian
# exp(-r^2 / SeedWidth^2) (default width 3), centred on the centre of the box
# shifted by (SeedX, SeedY, SeedZ) (default 0, 0, 0); the gradient setting is
# nu_4 = SeedGradient * |grad n|^2 / max |grad n|^2 (SeedGradient in 0 .. 1,
# default 0.1)
SeedNu4 = 0.05
SeedWidth = 3
SeedGradient = 0.1
SeedX = 0
SeedY = 0
SeedZ = 0
```

**Gradient stencil.** The Zhang–Li torque needs the derivative of the spin field along the drift
direction, $(\mathbf{u}\cdot\nabla)\mathbf{n}$. On a lattice with an arbitrary basis and arbitrary
direction a plain finite difference does not exist, so the derivative is a least-squares fit over a
fixed set of neighbours of every site. That set of neighbour pairs, with the pseudo-inverse of the
geometric matrix of every site, is called the *stencil*. `GradShell` sets how far it reaches: `0` takes
the nearest shell, `k` takes shells `0..k`. The stencil also depends on the boundary conditions,
because a site at an open boundary has fewer neighbours, so it is rebuilt when `GradShell` or the
boundary conditions change (the simulation pauses meanwhile). The $\mathbb{S}^3$ model builds it at start;
in $\mathbb{S}^2$ it is built the first time a scheme runs with the Zhang–Li torque. The drift
velocity $u$ is in the length unit of the lattice vectors per time unit, so a lattice with vectors of
length 2 and the drift $2u$ behave like vectors of length 1 and $u$.

`Model` accepts only `S2` or `S3`. `GradShell` must lie between `0` and
`Shells - 1`; anything else is rejected with the usual
`magnoom.cfg:<line>: ...` error, and the same check protects the model switch
and the `GradShell` control. The states made by the initial-state buttons have
$\nu_4 = 0$, and an imported state gets $\nu_4 = +\sqrt{1 - |\mathbf{n}|^2}$ (the file holds $\mathbf{n}$
only); to get a Bloch-point core out of an $\mathbb{S}^2$ state either seed $\nu_4$ or set
`Epsilon` to a nonzero value.

## The run: parameters, start state, stop criteria, batch mode

Every parameter that the interface offers for a run can also be set in the file. All the keys
are optional (an omitted key keeps the value of the interface), invalid values are rejected with the line number,
and the file that Magnoom writes when `magnoom.cfg` is missing lists all of them.

```
# Mode: Interactive (the window; the default) or Silent (no window, no graphics; for batch runs)
Mode = Interactive

# Exchange constants per shell (shell 0, 1, ...): Heisenberg J, biquadratic Bq, Dzyaloshinskii-Moriya D
J0 = 1
Bq0 = 0
D0 = 0.1963495

# Static external field: magnitude and direction (polar angle theta, azimuth phi; degrees)
BextDC = 0.0135
BextDCTheta = 0
BextDCPhi = 0

# Dynamics: Solver is Heun, SIB, RK2, RK4, Relax or NCG (names without spaces, case does not matter);
# time step (the step of the descent in Relax; unused by NCG), damping (unused by Relax and NCG),
# temperature, precession (0 or 1). A solver that the model or the torque cannot use
# (Relax in S3, Zhang-Li in Heun) is replaced at start, with a message, by SIB or RK4.
Solver = Relax
TimeStep = 0.01
Damping = 0.01
Temperature = 0
Precession = 1

# Amplitudes of the torques (the key Torque says which one acts)
Xi = 0
DriftSpeed = 0
STTStrength = 0
SpinPolarizationX = 0
SpinPolarizationY = 0
SpinPolarizationZ = 1

# Start state: Random, Homogeneous, Skyrmion1, Skyrmion2, Bimeron, BobberTop, BobberBottom,
# BobberLattice, BobberLatticeTop, BobberLatticeBottom, Hopfion, Spiral, SkyrmionLattice,
# Globula, MultiQ or Normalize, with its size, three parameters and direction
InitialState = Random
InitialSize = 12
InitialParam1 = 0
InitialParam2 = 0
InitialParam3 = 0
InitialDirX = 0
InitialDirY = 0
InitialDirZ = 1
# An OVF file that replaces the initial state (the lattice must match; the format is the one the export writes)
# InitialFile = state.ovf
# Outer layers of sites that stay fixed, and the setting of nu_4 in the S3 model
# (None, Uniform, Localized or Gradient; with the Seed keys above)
PinLayers = 0
Nu4Setting = None

# Limits and the recording of the table table.csv every RecordEvery iterations
MaxIteration = 100000
StopTorque = 0
Record = 0
RecordEvery = 100
# Calculation threads: 0 = the physical cores of the machine; at most 64 and not more than the
# longest side of the lattice. The number in use is printed at start, after the table of the neighbor pairs.
Threads = 0
# NCG minimizer: order of the energy series along the search direction, 2 to 6. 2 = parabola, 3 = cubic,
# 4 and above = Pade [2/2]. A low order makes an iteration cheaper (the series is the main cost of it).
NCGSeriesOrder = 2
# Folder of the outputs (by default the folder of the program) and the file name of the export
# OutputDirectory = results
# OutputFile = state.ovf
```

**NCG series order.** `NCGSeriesOrder` (2 to 6, default 2) sets how many terms of the energy along the search direction
the `NCG` minimizer computes before it chooses the step: order 2 takes the minimum of the parabola, order 3 the minimum
of the cubic, orders 4 to 6 the minimum of the Padé approximant [2/2] built from the first four terms (the fallbacks
are the same). The order is read at the start; the series is the main cost of an iteration, so order 2 is the cheapest
(on a 40x40x21 skyrmion tube, one thread: 21 ms per iteration against 36 ms at order 6), and on the tests made so far it
needs about the same number of iterations as the higher orders (the minimum of a single-site chain, a ferromagnet and a
hedgehog are reached by every order; on the tube the parabola was not slower). A value outside 2 to 6 is an error.

**Stop criteria.** The run stops by itself when `MaxIteration` iterations have been made, or, if
`StopTorque` is above 0, as soon as the maximum torque (the `Torque` field of the Info bar) falls below
it. For the minimizers `Relax` and `NCG` this means a stationary state within the threshold; with a temperature above
zero the torque does not fall below a threshold and only `MaxIteration` stops the run. The same two criteria work in the
window (`Max. Iteration` and `Stop at torque` in the Parameters&Controls bar); a terminal line says
which one stopped the run.

**Batch runs without a window.** With `Mode = Silent` Magnoom opens no window and uses no graphics (a display is not needed):

```
./magnoom batch.cfg
```

It builds the model, applies the start state, runs until a stop criterion is met, writes the recording `table.csv`
(iteration, time, the average magnetization and the total energy every `RecordEvery` iterations, into `OutputDirectory`),
prints one summary line with the iterations, the reason of the stop, the energy per site, the maximum torque and the
time, and exits with the code 0 (1 after an error: an unreadable configuration, a solver that cannot run, or a run
that could never stop, i.e. `MaxIteration = 0` without `StopTorque`). Several silent runs may run at the same time. Without
`Record = 1` the run writes nothing but the summary line. The terminal gets the same tables of the lattice as in the
interactive mode, and the messages that the window would show as dialogs.

**Mode recording memory.** `ImageRecording = 1` enables the phase-resolved
dynamical-mode recording of the F5 `BextAC` bar: the snapshot buffers are
allocated at startup and the `Mode recording`, `Num Mode Average`, and
`Phase count` controls appear in that bar. The default `ImageRecording = 0`
saves that memory and leaves the controls out. Only `0` and `1` are accepted.

**Atom positions.** The crystal basis (the atoms inside one unit cell,
`magnoom_ctx_set_block()`'s target) is configured with `Atom<N>x`/`Atom<N>y`/
`Atom<N>z` keys, `N` starting at `0` and counting up with no gaps — the number
of atoms is inferred from how many are given, up to `MAX_ATOMS_PER_BLOCK = 5`.
If no `AtomNx/y/z` keys are present, the compiled-in basis is kept (four atoms of an
EuSi-type cell); the one-atom simple-cubic basis `{0.5, 0.5, 0.5}` has to be given. Positions are given in the same Cartesian units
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
Anisotropy bar's control labels exactly (see [Anisotropy (F6)](Anisotropy-F6)
above). Any subset may be given — omitted components stay at their default
(normally zero); this is why the syntax is sparse. The four quaternion
components (`Qx`, `Qy`, `Qz`, `Qs`, AntTweakBar's `{x, y, z, scalar}` order)
must be given together if any one of them is; they are normalized
automatically and must have a nonzero finite norm. Keys are applied in file
order, so a later key overrides an earlier one for the same atom and
component.
