# Graphic User Interface

Figure below illustrate the Magnoom window with main elements of interface:
  1. Information bar (use i-key to show/hide information bar)
    * Run/Stop - current status of calculations
    * RECORD - Recording the data during the simulations into output file "table.csv"
    * Bext AC x, y, z - components of the time dependent external field
    * Bext DC x, y, z - components of the constant external field
    * NPB - **N**umber of spins **P**er single **B**lock
    * N_a - **N**umber of translation of single bloc along **a**-vector
    * N_b - **N**umber of translation of single bloc along **b**-vector
    * N_c - **N**umber of translation of single bloc along **c**-vector
    * NOS - total **N**umber **O**f **S**pins
    * ITR - current **It**e**r**ation
    * FPS - **F**rame **P**er **S**econd  
    * IPS - **I**teration **P**er **S**econd
    * Etot- total energy in arbitrary units of coupling constants 
    * etot - energy density per spin e = Etot/NOS 
    * esat - energy density per spin of ferromagnetic **s**aturated state
    * de   - energy density per spin with respect to the energy of ferromagnetic state
    * M_x, M_y, M_z are corresponding components of total sum of all spin
    * m_x, m_y, m_z are averaged value of spin per lattice site M_x/NOS, M_y/NOS, M_z/NOS 
    * Torque - maximal value of toque over all spins
  2. Help bar (use F1-key to show/hide help bar)

    It contains short description of all elements and shortcut keys
  3. View menu (use F2-key to show/hide view menu)

    * The `Slices` group controls the a-normal, b-normal, and c-normal
      slices independently. Each slice has a show/hide control and a one-based
      layer control. The a-normal slice is shown at startup.
    * The `Filters` group controls spin filters 1, 2, and 3 independently, so
      filters and any number of slices can be displayed together. Filters are
      hidden at startup except spin filter 1 (polar angle 70° to 90°, azimuth 0° to 360°). Grid-filter bounds restrict filter-derived selections
      only; they do not hide an explicitly enabled slice.
    * In the $\mathbb{S}^3$ model `colour by` chooses what the colour shows: the direction
      of $\mathbf{n}$ as usual, $|\mathbf{n}|$, or $\nu_4$ (blue at 0, white at 0.5, red at 1). The arrow
      length is $|\mathbf{n}|$ in any case.
    * Use `Ctrl+1` through `Ctrl+3` to show or hide the three slices, and
      `Ctrl+4` through `Ctrl+6` to show or hide spin filters 1 through 3.
    * The `Selected slice` control in the `Slices` group, or `Tab`, chooses
      the slice that `Up` and `Down` move: a, b, c, or none. The selected slice
      is marked by four magenta L-shaped corners and can be moved while hidden.
  4. Parameters&Controls menu (use F3-key to show/hide parameters menu)

    * `Spin model` chooses between $\mathbb{S}^2$ (unit vectors) and $\mathbb{S}^3$ (the regularized
      order parameter with a fourth component $\nu_4$, see
      [Configuration file](Configuration-File)). The switch is made between two
      iterations, also while the simulation runs, and a dialog reports what it
      did: that an $\mathbb{S}^2$-only integration scheme was replaced by SIB, that
      Bloch-point cores cannot appear while $\varepsilon = 0$ (use the `Set nu_4`
      buttons), that the temperature is ignored in $\mathbb{S}^3$, or, when going back to
      $\mathbb{S}^2$, the energy before and after and the number of cores that had to be
      given a direction. The way back is not reversible, because the length
      of $\mathbf{n}$ is lost.
    * The `S3 model` group is visible in the $\mathbb{S}^3$ model only and keeps its
      values in the $\mathbb{S}^2$ model: `kappa` and `epsilon`. $\nu_4$ is set in
      the Initial_State menu, group `Set nu_4` ($\mathbb{S}^3$ model only):
      `Set nu_4 (uniform)` uses `nu_4`; `Set nu_4 (localized)` uses `width`
      and the centre shift `shift x/y/z`, in the length unit of the cell
      vectors; `Set nu_4 (gradient)` uses `gradient c` and gives
      $\nu_4 = c\, |\nabla \mathbf{n}|^2 / \max |\nabla \mathbf{n}|^2$, so the faster $\mathbf{n}$ changes the larger
      $\nu_4$ is (with $c = 1$ the site of the largest gradient, the core of a
      hedgehog, gets $\mathbf{n} = 0$).
    * `Spin torque` chooses the torque of the electric current: `None`,
      `Zhang-Li` or `Slonczewski`. Only the chosen one acts and only its
      parameters are shown. The `Zhang-Li torque` group holds `xi`, `u` and
      the drift direction. The `Slonczewski torque` group
      holds `STT strength` and `Spin polarization`. `Zhang-Li` is refused
      with a message in $\mathbb{S}^2$ Heun (it exists in RK (2), RK (4) and SIB of $\mathbb{S}^2$
      and in both $\mathbb{S}^3$ solvers); going back to $\mathbb{S}^2$ under `Zhang-Li` replaces Heun
      by RK (4). The `S3 model` group ($\mathbb{S}^3$ only) holds `kappa` and `epsilon`.
      `GradShell` is shown in $\mathbb{S}^3$ and in $\mathbb{S}^2$ under `Zhang-Li`; changing it pauses the simulation while the gradient
      stencil (the set of neighbours of each site used for the least-squares derivative of the
      Zhang–Li torque, see the Configuration File page) is rebuilt.
    * `Solver`: the $\mathbb{S}^3$ model has SIB, RK2, RK4 and NCG; the other schemes are
      refused with a message.
      `Relax` is a plain steepest descent without precession and noise: the
      `Time step` is the length of the descent step (the `Damping` is not used),
      and the step must be small enough, or the highest modes oscillate instead
      of relaxing: for a ferromagnet with six neighbours and $J = 1$ the step
      0.03 converged, 0.04 stayed in a small oscillation and 0.05 did not settle
      (the limit scales inversely with the strongest coupling per spin).
      `NCG` is a nonlinear conjugate-gradient minimizer (Polak–Ribière+ with
      a near-exact line search) for both the $\mathbb{S}^2$ and the $\mathbb{S}^3$ model. One iteration
      is one gradient and one line search, so it usually needs far fewer
      iterations than `Relax`, and it needs no time step (`Time step` and
      `Damping` are not used). Like `Relax` it minimizes the energy only: the
      spin torques, the temperature and the $\varepsilon$ term are ignored, and
      pinned spins stay. It does not stop by itself: it keeps running until
      `Max. Iteration` or a manual stop, and the `Torque` field shows how far
      from a stationary state it is. Its buffers (about 320 bytes per site) are
      allocated when `NCG` is first chosen; a dialog says so if there is not
      enough memory. Parameters (field, exchange) and the spins may be changed
      while it runs. The speed of the solvers is compared on the page
      [Simple performance test](Simple-Performance-Test).
    * `Max. Iteration` and `Stop at torque` (Parameters&Controls bar, next to the recording controls) stop the run by itself: after that many
      iterations, or as soon as the maximum torque (the `Torque` field of the Info bar) falls below the
      value (0 switches the second one off). A line in the terminal says which one stopped the run. The same
      two limits are the keys `MaxIteration` and `StopTorque` of the configuration file, where `Mode = Silent` also
      runs without a window ([Configuration file](Configuration-File)).
    * Changing a boundary condition pauses the simulation and
      rebuilds the Zhang–Li gradient stencil when there is one (always in $\mathbb{S}^3$, in
      $\mathbb{S}^2$ once a Zhang–Li run has built it); otherwise it only sets the flag.
  5. Initial state menu (use F4-key to show/hide initial state menu). Its `Save slice`
     option exports the selected `Export plane` and its current layer for CSV
     and PNG output. This export selection is independent of visible slices
     and filters.
  6. AC Field control (use F5-key to show/hide AC field menu)
  7. Anisotropy menu (use F6-key to show/hide anisotropy bar)

![](figures/GUI.png)
