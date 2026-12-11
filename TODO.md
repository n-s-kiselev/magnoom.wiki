# TODO list (not in priority order)

- [ ] implement Monte Carlo simulation
- [ ] implement Geodesic Nudged Elastic Band method
- [ ] Landau–Lifshitz–Gilbert–Slonczewski equation
- [x] Reading from OVF-file binary and text
- [x] Write to OVF-file
- [x] Save slices to CSV file
- [x] Save vector field averaged over one of the dimensions
- [x] Save slices averaged over one of the dimensions  
- [x] Reading/writing of config file
- [x] Zhang-Li adiabatic/non-adiabatic spin-transfer torque
- [ ] Dipole–dipole interaction
- [ ] Iso-surface mode by use of [marching cube algorithm](https://en.wikipedia.org/wiki/Marching_cubes)
- [ ] NCG minimizer: count every bond of the neighbour list once instead of twice in the series of the energy (the pair loop, the main cost of an iteration, becomes about twice as fast); needs care for periodic lattices of one or two cells and for several atoms per cell, and the order of summation changes
