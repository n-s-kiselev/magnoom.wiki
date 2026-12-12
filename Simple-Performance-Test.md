# Simple performance test

The figure below shows the results of simple performance test for Magnoom.
The iterations per second in the SIB solver of LLG equation are estimated for simulations done on a simple cubic lattice with N sites along each of three directions. 
Here the nearest neighbour approximation is used.
The model Hamiltonian contains only exchange energy term, Dzyaloshinskii-Moriya term, magnetocrystalline anisotropy and external magnetic field.
Simulations are done on OS-Ubuntu 16.04/Intel Core i5/16GB RAM/Nvidia GTX690-4GB RAM.
![](figures/Magnoom1.png)

The figure below illustrates an inter-thread synchronisation scheme implemented in the code with the use of [POSIX Threads](https://en.wikipedia.org/wiki/POSIX_Threads) and [semaphores](https://en.wikipedia.org/wiki/Synchronization_(computer_science)#Semaphores).
![](figures/Semaphore.png)

## Solvers and minimizers on a 128 &times; 128 &times; 128 lattice

How fast do the solvers of the S2 and the S3 model bring a random state to equilibrium? A ferromagnet (`J = 1`, nearest
neighbours on a simple cubic lattice, periodic boundaries, no other interaction) of 2&nbsp;097&nbsp;152 sites relaxes in a
field along *z* from the same random state; the S3 solvers start from a random unit vector of the 4D sphere
(`kappa = 0.05`, `epsilon = 0`). The damping of the dynamical solvers is 1; the time steps are
0.1 (SIB) and 0.2 (RK4), close to the largest stable ones; `Relax` takes the step 0.03 (0.04 already
oscillates); NCG has no step. The tables give the time of one iteration and the number of iterations
(and the time) needed to bring the largest torque |G<sub>&perp;</sub>| (the `Torque` field of the Info bar) below 1e-3, 1e-6 and 1e-9.
The 100-iteration renormalization of the engine is done between the iterations and is not counted.

**Machine.** AMD Ryzen 9 3950X (16 cores, 32 threads, up to 4.7&nbsp;GHz), 31&nbsp;GB RAM, Linux 7.2.15 x86_64,
gcc 15.2.0, the test build (`-O2`; the program itself is built with `-O3`), 9 calculation threads (the key `Threads` of the
[configuration file](Configuration-File) sets the number in the program; the test program uses 9 unless told otherwise). One run of each, on a desktop that was otherwise idle.

**Strong field, `B = 0.5`** (the minimum, E/N = &minus;3.5, is reached by all):

| solver | ms per iteration | iterations (time) to 1e-3 | to 1e-6 | to 1e-9 |
|---|---|---|---|---|
| S2 Relax | 117 | 118 (14 s) | 215 (25 s) | 320 (37 s) |
| S2 SIB | 223 | 105 (24 s) | 215 (48 s) | 333 (74 s) |
| S2 RK4 | 457 | 117 (54 s) | 242 (110 s) | 372 (170 s) |
| **S2 NCG** | 523 | **38** (20 s) | **54** (28 s) | **70** (37 s) |
| S3 SIB | 318 | 101 (32 s) | 211 (67 s) | 329 (105 s) |
| S3 RK4 | 570 | 115 (66 s) | 238 (135 s) | 369 (210 s) |
| **S3 NCG** | 608 | **36** (22 s) | **51** (31 s) | **68** (41 s) |

**Weak field, `B = 0.05`** (soft modes; at most 800 iterations; the minimum is E/N = &minus;3.05):

| solver | ms per iteration | iterations (time) to 1e-3 | to 1e-6 | to 1e-9 |
|---|---|---|---|---|
| S2 Relax | 115 | not reached | not reached | not reached |
| S2 SIB | 224 | 644 (144 s) | not reached | not reached |
| S2 RK4 | 455 | 744 (339 s) | not reached | not reached |
| **S2 NCG** | 509 | **151** (77 s) | **199** (101 s) | **249** (127 s) |
| S3 SIB | 316 | 637 (202 s) | not reached | not reached |
| S3 RK4 | 574 | 731 (419 s) | not reached | not reached |
| **S3 NCG** | 616 | **131** (81 s) | **179** (110 s) | **229** (141 s) |

What the numbers say:

* One NCG iteration costs about the same as an RK4 step (about 0.25 &micro;s per site and iteration), but needs several times fewer iterations.
  On this lattice the S2 NCG is about twice as fast as SIB and 4.6 times as fast as RK4 to a torque of 1e-9 in the strong field; in the S3 model
  2.5 and 5 times. In the weak field it is the only solver that reaches 1e-6 within 800 iterations, and it reaches 1e-3 about
  two (SIB) to five (RK4) times sooner.
* `Relax` is a cheap iteration (117 ms) and, with its step tuned to the stable limit, as fast as NCG for the strong field; in the weak field,
  where the modes with a small stiffness decide, it does not reach 1e-3 in 800 iterations. Its step has to be found by hand,
  NCG needs no parameter.
* The number of iterations hardly depends on the size of the lattice: at 24 &times; 24 &times; 24 the S2 NCG needs 68 iterations
  to 1e-9 in the strong field (70 at 128&sup3;), RK4 365 (372).
* NCG keeps about 320 bytes per site in addition to the arrays of the other solvers (about 0.7&nbsp;GB at 128&sup3;).
* The ferromagnet has one minimum, so all solvers end in the same state (the last column of the program output, the energy per
  site, agrees to 1e-6 or better). A comparison on a problem with several minima (skyrmions, hedgehogs) would also compare *which* minimum is found.

The measurement is a mode of the test program: `./nob -test` builds it, then
`build/s3_test-<platform> --benchmark-minimizers 128 800` (lattice size and the largest number of iterations) prints these tables.
Add the numbers of another machine by running the same command there.

## Scaling with the number of calculation threads

The time of one iteration on the same 128 &times; 128 &times; 128 lattice (strong field, random start) for 1 to 32 calculation threads,
the same machine as above (16 cores, 2 hardware threads each), the mean of 25 iterations, in milliseconds:

| solver | 1 | 2 | 4 | 8 | 16 | 32 |
|---|---|---|---|---|---|---|
| S2 Relax | 261 | 186 | 132 | 128 | 108 | 129 |
| S2 SIB | 511 | 384 | 257 | 225 | 183 | 227 |
| S2 RK4 | 1102 | 772 | 518 | 468 | 356 | 469 |
| S2 NCG | 1150 | 803 | 541 | 480 | 415 | 439 |
| S3 SIB | 850 | 551 | 365 | 318 | 253 | 296 |
| S3 RK4 | 1184 | 848 | 609 | 571 | 465 | 606 |
| S3 NCG | 1392 | 930 | 649 | 622 | 485 | 491 |

* The speed-up at 16 threads is a factor of 2.8 to 3.2: the solvers read and write a lot of memory per site, and
  above 4 threads the gain per thread is small.
* The fastest is one thread per physical core. The second hardware thread of a core brings nothing (NCG) or costs 15 to 30 percent
  (the others), because the threads wait for each other at the barriers. Therefore `Threads = 0` in the
  [configuration file](Configuration-File) means the number of physical cores.
* One machine, one run; the command is `build/s3_test-<platform> --benchmark-minimizers 128 25 <threads>` (lattice size, the largest number of
  iterations, number of threads).

