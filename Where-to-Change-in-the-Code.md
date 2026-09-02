# Where to change in the code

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
