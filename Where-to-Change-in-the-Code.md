# Where to change in the code

The table points to functions rather than line numbers, so it stays valid as
the code moves. The main source files are `magnoom.c` (context, defaults,
lattice, `main`), `visualization.c` (GUI bars, keyboard, rendering, and config
parsing), `anisotropy.c` (anisotropy tensors and quaternions), `solvers.c`
(LLG integration), and `lattice_geometry.c` (neighbor shells). All GUI bars are
built in `setupTweakBar()` in `visualization.c`; the physics parameters below
live on its F3 `Parameters&Controls` bar. Config keys are read by
`readConfigFile()` in `visualization.c`, using the scalar key table
`CONFIG_SCALAR_FIELDS[]` (see [Configuration file](Configuration-File)).

| What you want to change | Where to look |
| --- | --- |
| Compile-time limits `MAX_ATOMS_PER_BLOCK`, `MAX_SHELL_NUM`, `THREADS_NUMBER` | `#define`s near the top of `magnoom.c` |
| Crystal basis / atoms per block (config `Atom<N>x/y/z`) | `magnoom_ctx_set_block()` in `magnoom.c`; parsing in `readConfigFile()` |
| Unit-cell lattice vectors `abc[][3]` (config `ax`&ndash;`cz`) | defaults in `magnoom_ctx_init()`; parsing via `CONFIG_SCALAR_FIELDS[]` |
| Super-cell size `uABC[3]` (config `Na`&ndash;`Nc`) | defaults in `magnoom_ctx_init()`; parsing via `CONFIG_SCALAR_FIELDS[]` |
| Number of shells (`ShellNumber`, config `Shells`, `MAX_SHELL_NUM`) | default in `magnoom_ctx_init()`; validation in `readConfigFile()`; shells built by `magnoom_ctx_build_neighbor_map()` and `BuildShellLevels()` in `lattice_geometry.c` |
| Heisenberg exchange `Jij[]` | default in `magnoom_ctx_init()`; GUI in `setupTweakBar()`; used in `GetEffectiveField()` in `solvers.c` |
| Biquadratic exchange `Bij[]` | default in `magnoom_ctx_init()`; GUI in `setupTweakBar()`; used in `solvers.c` |
| DMI `Dij[]` | default in `magnoom_ctx_init()`; GUI in `setupTweakBar()`; used in `solvers.c` |
| Anisotropy tensors `K2`/`K4` and rotation quaternion | `anisotropy.c` (operations and config application); F6 bar in `setupTweakBar()`; config `Atom<N>_K..`/`Atom<N>_Q.` parsing in `readConfigFile()` |
| Integration scheme (HEUN/SIB/RK2/RK4/RELAX) | default in `magnoom_ctx_init()`; GUI in `setupTweakBar()`; dispatch in `CALC_THREAD()` in `solvers.c` |
| Damping, time step, temperature | damping and time step defaults in `magnoom_ctx_init()`; temperature has no explicit default and starts at zero (the `memset` in `magnoom_ctx_init()`); GUI in `setupTweakBar()` |
| Non-adiabaticity `Xi`, Zhang&ndash;Li current `Curr_u` | no explicit defaults, both start at zero (the `memset` in `magnoom_ctx_init()`); GUI in `setupTweakBar()`; used in `solvers.c` |
| Boundary conditions `Boundary[3]` (config `BCa`&ndash;`BCc`) | defaults in `magnoom_ctx_init()`; GUI in `setupTweakBar()` (`Boundary conditions` group); parsing via `CONFIG_SCALAR_FIELDS[]` |
| Keyboard shortcuts | `GLFWKeyCallback()`, `HandleKeyDown()`, `HandleSpecialKey()`, and `key=`/`keyIncr=` options in `setupTweakBar()` |
