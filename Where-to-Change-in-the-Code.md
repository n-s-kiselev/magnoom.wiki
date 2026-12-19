# Where to change in the code

The table points to functions rather than line numbers, so it stays valid as
the code moves. The main source files are `magnoom.c` (context, defaults,
lattice, `main`), `visualization.c` (GUI bars, keyboard, rendering, and config
parsing), `anisotropy.c` (anisotropy tensors and quaternions), `solvers.c`
(LLG integration for the $\mathbb{S}^2$ and $\mathbb{S}^3$ models), `initial_states.c` (initial and
$\mathbb{S}^3$ seed states), `math_utils.c`, and `lattice_geometry.c` (neighbor shells and
the Zhang–Li gradient stencil). All GUI bars are
built in `setupTweakBar()` in `visualization.c`; the physics parameters below
live on its F3 `Parameters&Controls` bar. Config keys are read by
`readConfigFile()` in `visualization.c`, using the scalar key table
`CONFIG_SCALAR_FIELDS[]` (see [Configuration file](Configuration-File)).

| What you want to change | Where to look |
| --- | --- |
| Compile-time limits `MAX_ATOMS_PER_BLOCK`, `MAX_SHELL_NUM`, `MAX_THREADS` (the number of calculation threads is the config key `Threads`, resolved by `magnoom_resolve_thread_count()`) | `#define`s near the top of `magnoom.c` |
| Crystal basis / atoms per block (config `Atom<N>x/y/z`) | `magnoom_ctx_set_block()` in `magnoom.c`; parsing in `readConfigFile()` |
| Unit-cell lattice vectors `abc[][3]` (config `ax`–`cz`) | defaults in `magnoom_ctx_init()`; parsing via `CONFIG_SCALAR_FIELDS[]` |
| Super-cell size `uABC[3]` (config `Na`–`Nc`) | defaults in `magnoom_ctx_init()`; parsing via `CONFIG_SCALAR_FIELDS[]` |
| Number of shells (`ShellNumber`, config `Shells`, `MAX_SHELL_NUM`) | default in `magnoom_ctx_init()`; validation in `readConfigFile()`; shells built by `magnoom_ctx_build_neighbor_map()` and `BuildShellLevels()` in `lattice_geometry.c` |
| Heisenberg exchange `Jij[]` | default in `magnoom_ctx_init()`; GUI in `setupTweakBar()`; used in `GetEffectiveField()` in `solvers.c` |
| Biquadratic exchange `Bij[]` | default in `magnoom_ctx_init()`; GUI in `setupTweakBar()`; used in `solvers.c` |
| DMI `Dij[]` | default in `magnoom_ctx_init()`; GUI in `setupTweakBar()`; used in `solvers.c` |
| Anisotropy tensors `K2`/`K4` and rotation quaternion | `anisotropy.c` (operations and config application); F6 bar in `setupTweakBar()`; config `Atom<N>_K..`/`Atom<N>_Q.` parsing in `readConfigFile()` |
| Config keys of the run (solver, exchange, field, start state, limits, recording), `Mode`, the command-line config path | `CONFIG_SCALAR_FIELDS`, `HandleConfigKeyValue()` and the writer in `visualization.c` (`readConfigFileFrom()` takes the path); the names of the enumerations in the key-name tables next to them; the start state is applied by `magnoom_apply_start_state()` and the solver reconciled by `magnoom_reconcile_scheme()` in `main()` |
| Stop criteria of the engine (`MaxIteration`, `StopTorque`, `StopReason`) | `StopEngineByItself()` and the check after `ITERATION++` in `CALC_THREAD()` (`solvers.c`) |
| Silent (batch) run, interactive run | `magnoom_run_silent()` and `magnoom_run_interactive()` in `magnoom.c`, chosen in `main()` by `RunMode`; the barrier semaphores `magnoom_open_barrier_semaphores()` (names with the process number); the end-to-end test of the silent run is `run_silent_end_to_end()` in `nob.c` |
| Adding a value to an enumeration | put the enumerator before the `<PREFIX>_COUNT` counter at the end of the enum in `magnoom.c` and its label in the matching `...Names[]` table in `visualization.c`; array sizes, cycling and the AntTweakBar lists use the counter (`DefineEnumFromNames()`), so no number has to be changed by hand; `test_enum_name_tables` finds a missing label |
| Spin torque (`Torque`: none / Zhang-Li / Slonczewski; config `Torque`) | enum `SpinTorque` and default in `magnoom.c`; the solvers read the amplitudes only through `CurrentAmplitude()` and `DriftSpeed()` in `solvers.c`, which ignore a torque that is not selected; `SchemeSupportsTorque()` says which scheme has which torque; GUI: `CB_SetTorque()` and the `WIDGET_RULES` table (which widgets are shown) in `visualization.c` |
| Speed comparison of the solvers | `benchmark_minimizers()` in `tests/s3_test.c`, run as `build/s3_test-<platform> --benchmark-minimizers [L [iterations]]` (not part of `./nob -test`); results on the [Simple performance test](Simple-Performance-Test) page |
| NCG minimizer (`NCG` scheme, both models) | `ncg.c`: charts and gradient (`NcgChartGradient`), series of the energy (`NcgEnergySeries`, every term of `GetTotalEnergy`), line search (`NcgLowOrderMinimum` for orders 2 and 3, `NcgPadeMinimum` above; the order is the key `NCGSeriesOrder`, `ctx->NcgSeriesOrder`, at most `NCG_SERIES_ORDER`), the threaded iteration `NcgStep`, buffers `magnoom_ncg_allocate`/`magnoom_ncg_free`; dispatch in `SelectSolver()`; the buffers are allocated in `CB_SetScheme()` when NCG is first chosen. A new term in the energy needs its series in `NcgEnergySeries()`: `test_ncg_energy_series` compares it with `GetTotalEnergy()` |
| Solver (HEUN/SIB/RK2/RK4/RELAX/NCG) | default in `magnoom_ctx_init()`; GUI in `setupTweakBar()` (the callbacks refuse a scheme the spin model does not have); the solver for a model and scheme is looked up by `SelectSolver()` in `solvers.c` and called by `CALC_THREAD()`, which refuses to run when there is none |
| Spin model $\mathbb{S}^2$/$\mathbb{S}^3$ (`model`, `model_request`, config `Model`) | enum `SpinModel` and the fields in `magnoom_ctx` (`magnoom.c`); the switch is requested by `magnoom_request_model()` and applied between two iterations by `magnoom_apply_model_switch()` (`SwitchToS3()`, `SwitchToS2()` with its D6 rule for cores) in `solvers.c`; the `Spin model` control and the `S3 model` group in `setupTweakBar()` |
| $\mathbb{S}^3$ solvers (precession, damping, $\varepsilon$ term, uniform current, Zhang–Li) | `LLG_S3_RK2()`, `LLG_S3_RK4()` (both on the stage `LLG_S3_RK_Stage()`) and `LLG_S3_SIB()` in `solvers.c`, with `S3Torques`, `S3Rhs()`, `S3SibK()` and `Cayley4()`; the field and the energy with the fourth component are `GetEffectiveFieldNu()` and `GetTotalEnergy()` |
| $\mathbb{S}^3$ parameters `Kappa`, `Epsilon` (config `Kappa`, `Epsilon`) | defaults in `magnoom_ctx_init()`; parsing via `CONFIG_SCALAR_FIELDS[]`; GUI in the `S3 model` group of `setupTweakBar()` |
| Zhang–Li gradient (`GradShell`, `CurrDir`, config `GradShell`, `CurrDirX`–`CurrDirZ`) | stencil built by `magnoom_build_gradient_stencil()` in `lattice_geometry.c` (it must be rebuilt when `GradShell` or the boundary conditions change; the GUI callbacks do that); gradient in `S3ZhangLiGradient()` in `solvers.c` (also used by the $\mathbb{S}^2$ schemes `StochasticLLG()`, `StochasticLLG_RK2()` and `StochasticLLG_RK4()`; the stencil is built on first use); the pseudo-inverse is `SymmetricPseudoInverse3()` in `math_utils.c` |
| Setting of $\nu_4$ and import of $\mathbb{S}^3$ states | `SeedNu4Uniform()`, `SeedNu4Localized()`, `SeedNu4Gradient()` and `ReconstructNu4()` in `initial_states.c`; the buttons and `magnoom_finish_import()` in `visualization.c`; config `SeedNu4`, `SeedWidth`, `SeedGradient`, `SeedX`–`SeedZ` |
| Pinned spins (`Pinned`, used by Relax and the $\mathbb{S}^3$ solvers) | `PinBoundaryLayers()` in `initial_states.c` (there is no config key or GUI control yet) |
| Colouring of the spins in the $\mathbb{S}^3$ model (`ColorBy`) | `NuColor()` and `EmitSpinGeometry()` in `visualization.c`; the `colour by` control in the View bar |
| Damping, time step, temperature | damping and time step defaults in `magnoom_ctx_init()`; temperature has no explicit default and starts at zero (the `memset` in `magnoom_ctx_init()`); GUI in `setupTweakBar()` |
| Non-adiabaticity `Xi`, Zhang–Li current `Curr_u` | no explicit defaults, both start at zero (the `memset` in `magnoom_ctx_init()`); GUI in `setupTweakBar()`; used in `solvers.c` |
| Boundary conditions `Boundary[3]` (config `BCa`–`BCc`) | defaults in `magnoom_ctx_init()`; GUI in `setupTweakBar()` (`Boundary conditions` group, through `SetBoundary()`, which rebuilds the $\mathbb{S}^3$ gradient stencil); parsing via `CONFIG_SCALAR_FIELDS[]` |
| Keyboard shortcuts | `GLFWKeyCallback()`, `HandleKeyDown()`, `HandleSpecialKey()`, and `key=`/`keyIncr=` options in `setupTweakBar()` |
