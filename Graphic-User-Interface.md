# Graphic User Interface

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

    * The `Slices` group controls the a-normal, b-normal, and c-normal
      slices independently. Each slice has a show/hide control and a one-based
      layer control. The c-normal slice is shown at startup.
    * The `Filters` group controls spin filters 1, 2, and 3 independently, so
      filters and any number of slices can be displayed together. Filters are
      hidden at startup. Grid-filter bounds restrict filter-derived selections
      only; they do not hide an explicitly enabled slice.
    * Use `Ctrl+1` through `Ctrl+3` to show or hide the three slices, and
      `Ctrl+4` through `Ctrl+6` to show or hide spin filters 1 through 3.
    * The `Selected slice` control in the `Slices` group, or `Ctrl+`` ` ``, chooses
      the slice that `Up` and `Down` move: a, b, c, or none. The selected slice
      is marked by four red L-shaped corners and can be moved while hidden.
  4. Parameters&Controls menu (use F3-key to show/hide view menu)
  5. Initial state menu (use F4-key to show/hide view menu). Its `Save slice`
     option exports the selected `Export plane` and its current layer for CSV
     and PNG output. This export selection is independent of visible slices
     and filters.
6. AC Field control (use F5-key to show/hide AC field menu)
7. Anisotropy menu (use F6-key to show/hide anisotropy bar)

![](figures/GUI.png)
