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
- [x] NCG minimizer: every bond of the neighbour list is counted once instead of twice in the series of the energy (about 17% less time per iteration on the tube-in-cone test, 16 threads)
- [ ] NCG minimizer: take the modulo and the boundary tests out of the inner loop of the pair series (split the range of `na` into an interior part with a constant index offset to the neighbour and a short edge part; or copy ghost cells once as a padded lattice); first measure how much of an iteration the index arithmetic takes, then add a closed-form pair kernel for series order 2
