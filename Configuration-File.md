# Configuration file

`magnoom.cfg` configures Magnoom at startup. It is opened from the current
working directory, not from the directory of the executable, so start Magnoom
from the folder that holds the file (normally the repository root). It uses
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
lattice vectors, cell counts, shell count,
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

**Mode recording memory.** `ImageRecording = 1` enables the phase-resolved
dynamical-mode recording of the F5 `BextAC` bar: the snapshot buffers are
allocated at startup and the `Mode recording`, `Num Mode Average`, and
`Phase count` controls appear in that bar. The default `ImageRecording = 0`
saves that memory and leaves the controls out. Only `0` and `1` are accepted.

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
Anisotropy bar's control labels exactly (see [Anisotropy (F6)](Anisotropy-F6)
above). Any subset may be given — omitted components stay at their default
(normally zero); this is why the syntax is sparse. The four quaternion
components (`Qx`, `Qy`, `Qz`, `Qs`, AntTweakBar's `{x, y, z, scalar}` order)
must be given together if any one of them is; they are normalized
automatically and must have a nonzero finite norm. Keys are applied in file
order, so a later key overrides an earlier one for the same atom and
component.
