# Simple performance test

The figure below shows the results of simple performance test for Magnoom.
The iterations per second in the SIB solver of LLG equation are estimated for simulations done on a simple cubic lattice with N sites along each of three directions. 
Here the nearest neighbour approximation is used.
The model Hamiltonian contains only exchange energy term, Dzyaloshinskii-Moriya term, magnetocrystalline anisotropy and external magnetic field.
Simulations are done on OS-Ubuntu 16.04/Intel Core i5/16GB RAM/Nvidia GTX690-4GB RAM.
![](figures/Magnoom1.png)

The figure below illustrates an inter-thread synchronisation scheme implemented in the code with the use of [POSIX Threads](https://en.wikipedia.org/wiki/POSIX_Threads) and [semaphores](https://en.wikipedia.org/wiki/Synchronization_(computer_science)#Semaphores).
![](figures/Semaphore.png)

## Solvers and minimizers on a $128 \times 128 \times 128$ lattice

How fast do the solvers of the $\mathbb{S}^2$ and the $\mathbb{S}^3$ model bring a random state to equilibrium? A ferromagnet (`J = 1`, nearest
neighbours on a simple cubic lattice, periodic boundaries, no other interaction) of $2\,097\,152$ sites relaxes in a
field along *z* from the same random state; the $\mathbb{S}^3$ solvers start from a random unit vector of the 4D sphere
(`kappa = 0.05`, `epsilon = 0`). The damping of the dynamical solvers is 1; the time steps are
0.1 (SIB) and 0.2 (RK4), close to the largest stable ones; `Relax` takes the step 0.03 (0.04 already
oscillates); NCG has no step. The tables give the time of one iteration and the number of iterations
(and the time) needed to bring the largest torque $|G_\perp|$ (the `Torque` field of the Info bar) below 1e-3, 1e-6 and 1e-9.
The 100-iteration renormalization of the engine is done between the iterations and is not counted.

**Machine.** AMD Ryzen 9 3950X (16 cores, 32 threads, up to 4.7 GHz), 31 GB RAM, Linux 7.2.15 x86_64,
gcc 15.2.0, the test build (`-O2`; the program itself is built with `-O3`), 9 calculation threads (the key `Threads` of the [configuration file](Configuration-File) sets the number in the program; the test program uses 9 unless told otherwise). One run of each, on a desktop that was otherwise idle.

**Strong field, `B = 0.5`** (the minimum, $E/N = -3.5$, is reached by all):

| solver | ms per iteration | iterations (time) to 1e-3 | to 1e-6 | to 1e-9 |
|---|---|---|---|---|
| $\mathbb{S}^2$ Relax | 117 | 118 (14 s) | 215 (25 s) | 320 (37 s) |
| $\mathbb{S}^2$ SIB | 223 | 105 (24 s) | 215 (48 s) | 333 (74 s) |
| $\mathbb{S}^2$ RK4 | 457 | 117 (54 s) | 242 (110 s) | 372 (170 s) |
| **$\mathbb{S}^2$ NCG** | 523 | **38** (20 s) | **54** (28 s) | **70** (37 s) |
| $\mathbb{S}^3$ SIB | 318 | 101 (32 s) | 211 (67 s) | 329 (105 s) |
| $\mathbb{S}^3$ RK4 | 570 | 115 (66 s) | 238 (135 s) | 369 (210 s) |
| **$\mathbb{S}^3$ NCG** | 608 | **36** (22 s) | **51** (31 s) | **68** (41 s) |

**Weak field, `B = 0.05`** (soft modes; at most 800 iterations; the minimum is $E/N = -3.05$):

| solver | ms per iteration | iterations (time) to 1e-3 | to 1e-6 | to 1e-9 |
|---|---|---|---|---|
| $\mathbb{S}^2$ Relax | 115 | not reached | not reached | not reached |
| $\mathbb{S}^2$ SIB | 224 | 644 (144 s) | not reached | not reached |
| $\mathbb{S}^2$ RK4 | 455 | 744 (339 s) | not reached | not reached |
| **$\mathbb{S}^2$ NCG** | 509 | **151** (77 s) | **199** (101 s) | **249** (127 s) |
| $\mathbb{S}^3$ SIB | 316 | 637 (202 s) | not reached | not reached |
| $\mathbb{S}^3$ RK4 | 574 | 731 (419 s) | not reached | not reached |
| **$\mathbb{S}^3$ NCG** | 616 | **131** (81 s) | **179** (110 s) | **229** (141 s) |

What the numbers say:

* One NCG iteration costs about the same as an RK4 step (about 0.25 $\mu$s per site and iteration), but needs several times fewer iterations.
  On this lattice the $\mathbb{S}^2$ NCG is about twice as fast as SIB and 4.6 times as fast as RK4 to a torque of 1e-9 in the strong field; in the $\mathbb{S}^3$ model
  2.5 and 5 times. In the weak field it is the only solver that reaches 1e-6 within 800 iterations, and it reaches 1e-3 about
  two (SIB) to five (RK4) times sooner.
* `Relax` is a cheap iteration (117 ms) and, with its step tuned to the stable limit, as fast as NCG for the strong field; in the weak field,
  where the modes with a small stiffness decide, it does not reach 1e-3 in 800 iterations. Its step has to be found by hand,
  NCG needs no parameter.
* The number of iterations hardly depends on the size of the lattice: at $24 \times 24 \times 24$ the $\mathbb{S}^2$ NCG needs 68 iterations
  to 1e-9 in the strong field (70 at $128^3$), RK4 365 (372).
* NCG keeps about 320 bytes per site in addition to the arrays of the other solvers (about 0.7 GB at $128^3$).
* The ferromagnet has one minimum, so all solvers end in the same state (the last column of the program output, the energy per
  site, agrees to 1e-6 or better). A comparison on a problem with several minima (skyrmions, hedgehogs) would also compare *which* minimum is found.

The measurement is a mode of the test program: `./nob -test` builds it, then
`build/s3_test-<platform> --benchmark-minimizers 128 800` (lattice size and the largest number of iterations) prints these tables.
Add the numbers of another machine by running the same command there.

## Scaling with the number of calculation threads

The time of one iteration on the same $128 \times 128 \times 128$ lattice (strong field, random start) for 1 to 32 calculation threads,
the same machine as above (16 cores, 2 hardware threads each), the mean of 25 iterations, in milliseconds:

| solver | 1 | 2 | 4 | 8 | 16 | 32 |
|---|---|---|---|---|---|---|
| $\mathbb{S}^2$ Relax | 261 | 186 | 132 | 128 | 108 | 129 |
| $\mathbb{S}^2$ SIB | 511 | 384 | 257 | 225 | 183 | 227 |
| $\mathbb{S}^2$ RK4 | 1102 | 772 | 518 | 468 | 356 | 469 |
| $\mathbb{S}^2$ NCG | 1150 | 803 | 541 | 480 | 415 | 439 |
| $\mathbb{S}^3$ SIB | 850 | 551 | 365 | 318 | 253 | 296 |
| $\mathbb{S}^3$ RK4 | 1184 | 848 | 609 | 571 | 465 | 606 |
| $\mathbb{S}^3$ NCG | 1392 | 930 | 649 | 622 | 485 | 491 |

* The speed-up at 16 threads is a factor of 2.8 to 3.2: the solvers read and write a lot of memory per site, and
  above 4 threads the gain per thread is small.
* The fastest is one thread per physical core. The second hardware thread of a core brings nothing (NCG) or costs 15 to 30 percent
  (the others), because the threads wait for each other at the barriers. Therefore `Threads = 0` in the
  [configuration file](Configuration-File) means the number of physical cores.
* One machine, one run; the command is `build/s3_test-<platform> --benchmark-minimizers 128 25 <threads>` (lattice size, the largest number of
  iterations, number of threads).


## Convergence in terms of the energy (series order 2, 16 threads)

The tables above use the torque as the stopping measure. Here the measure is the energy above the minimum per site, with the NCG line search at the
default `NCGSeriesOrder = 2` (see the [configuration file](Configuration-File)), 16 calculation threads, the same machine as above, Linux only, one run
from one random start. Iterations (time of the iterations alone) until the energy per site is 1e-4 / 1e-6 / 1e-8 above the minimum.

**Ferromagnet, $48 \times 48 \times 48$ sites** (the minimum is $-3 - B$ per site exactly; command
`build/s3_test-<platform> --benchmark-minimizers 48 3000 16`):

| solver | B = 0.5: 1e-4 | 1e-6 | 1e-8 | B = 0.05: 1e-4 | 1e-6 | 1e-8 |
|---|---|---|---|---|---|---|
| $\mathbb{S}^2$ Relax | 66 (0.5 s) | 96 (0.6 s) | 129 (0.9 s) | 489 (3.4 s) | 794 (5.5 s) | 1157 (8.0 s) |
| $\mathbb{S}^2$ SIB | 54 (0.7 s) | 88 (1.1 s) | 124 (1.5 s) | 351 (4.2 s) | 644 (7.8 s) | 993 (12.0 s) |
| $\mathbb{S}^2$ RK4 | 59 (1.4 s) | 97 (2.3 s) | 137 (3.3 s) | 388 (9.3 s) | 716 (17.2 s) | 1109 (26.7 s) |
| **$\mathbb{S}^2$ NCG** | **28** (0.5 s) | **34** (0.5 s) | **40** (0.6 s) | **88** (1.3 s) | **108** (1.6 s) | **126** (1.8 s) |
| $\mathbb{S}^3$ SIB | 53 (0.9 s) | 86 (1.5 s) | 121 (2.1 s) | 320 (5.6 s) | 603 (10.6 s) | 952 (16.7 s) |
| $\mathbb{S}^3$ RK4 | 56 (1.6 s) | 93 (2.6 s) | 132 (3.7 s) | 352 (9.9 s) | 666 (18.7 s) | 1051 (29.5 s) |
| **$\mathbb{S}^3$ NCG** | **19** (0.4 s) | **25** (0.5 s) | **30** (0.5 s) | **68** (1.2 s) | **86** (1.5 s) | **105** (1.8 s) |

An iteration takes 6.6 ms (Relax), 12 ($\mathbb{S}^2$ SIB), 24 ($\mathbb{S}^2$ RK4), 15 ($\mathbb{S}^2$ NCG) in the strong field. To 1e-8 the $\mathbb{S}^2$ NCG is 1.5 times faster than
`Relax` in time (3.2 times in iterations) in the strong field and 4.4 times faster (9 times in iterations) in the weak one.

**A skyrmion tube in the conical phase**, $40 \times 40 \times 21$ sites, $J = 1$, $D = \tan (4\pi/21)$, field 0.5 of the saturation field,
periodic in all directions, start: a tube of radius 6 in the cone. The reference is the state to which NCG converged (torque 9e-10, 5073 iterations,
30 s); command `build/s3_test-<platform> --benchmark-skyrmion 16 0.5 12000`:

| solver | ms per iteration | 1e-4 | 1e-6 | 1e-8 |
|---|---|---|---|---|
| $\mathbb{S}^2$ Relax | 2.7 | 282 (0.76 s) | 788 (2.1 s) | not reached in 12000 |
| $\mathbb{S}^2$ SIB | 4.1 | 87 (0.36 s) | 313 (1.3 s) | not reached |
| $\mathbb{S}^2$ RK4 | 8.0 | 90 (0.69 s) | 335 (2.7 s) | not reached |
| **$\mathbb{S}^2$ NCG** | 6.2 | **40** (0.25 s) | **57** (0.36 s) | **748** (4.7 s) |

* To 1e-6 the NCG is 6 times faster than `Relax` in time (14 times in iterations). Only NCG reaches 1e-8: the others stop 3.3–3.5e-8
  above the reference after 12000 iterations, the same offset for all of them, which looks like a property of the flat minimum (soft modes) and not of one method.
* By the torque the picture is different: NCG needs 2444 iterations to a torque of 1e-6 and `Relax` 3507; the torque of this
  system does not fall monotonically (soft modes), so the energy is the more reliable measure of how close the state is.
* The reference is found by NCG itself, so its own gap is zero by definition. One system, one run.

**The cost of an iteration.** The series of the energy along the search direction counts every bond of the neighbour list once (the list holds each bond
twice, as a canonical entry and its reciprocal). This made an NCG iteration on the tube 17 percent shorter (7.1 to 5.9 ms) without changing the trajectory.

## A hopfion with competing exchange (Bogolubsky model)

Simple cubic lattice, periodic in all directions, Heisenberg exchange in the first four shells with $J = 61, -10, 0, -5$
(the shells at the distances $1$, $\sqrt{2}$, $\sqrt{3}$ and $2$), no field, no DMI, no anisotropy. The ferromagnetic state has the energy $-108$ per
site, the stiffness of the long waves is small (the sum $\sum J z r^2$ over the shells is 6, against 366 for the nearest neighbours alone),
so the hopfion is large. The start is the initial state *Hopfion* of the program with the size parameter 14 in the ferromagnetic
background along +z. The own energy of the hopfion is $E - E_\mathrm{ferro}$, the energy of the box with the hopfion minus that of the same box
in the ferromagnetic state (the total, not per site). 16 calculation threads, the machine of the tables above, Linux only, NCG with the default
`NCGSeriesOrder = 2`. A hopfion of the size 8 is not stable: it collapses into the ferromagnet within about 600 iterations; the sizes 14 and 20 end
in the same hopfion.

**Convergence compared with the fixed-step solvers**, box $40 \times 40 \times 40$. The reference is the NCG run to a torque of 1e-9
(1561 iterations, 32 s): $E - E_\mathrm{ferro} = 1261.2864$ (start: 1936.26). The steps of the fixed-step solvers are the largest ones that are stable with
a margin: at $32^3$ `Relax` diverged at 0.001, SIB at 0.003 and RK4 at 0.006 (the scan is the mode `--benchmark-hopfion-scan`).

| solver | step | ms per iteration | iterations (time) to the energy 0.1 / 1e-3 / 1e-5 above the reference | the energy above the reference after 5000 iterations |
|---|---|---|---|---|
| $\mathbb{S}^2$ Relax | 0.0004 | 10.4 | not reached in 20000 | 8.5 |
| $\mathbb{S}^2$ SIB | 0.0015 | 21.6 | not reached in 20000 | 5.3 |
| $\mathbb{S}^2$ RK4 | 0.003 | 42.4 | not reached in 20000 | 5.5 |
| **$\mathbb{S}^2$ NCG** | | 20.9 | **239** (5.0 s) / **478** (10.0 s) / **678** (14.2 s) | 1e-5 reached after 678 |

(The 20000-iteration column comes from an earlier run of the same command; its torque at the end was 3e-3 for Relax, 1.7e-3 for SIB, 2e-3 for RK4.)
The fixed-step solvers need a step of about 1/1000 of the nearest-neighbour exchange for stability, while the soft modes of the hopfion relax
on a scale set by the stiffness 6: the condition number is of the order of $10^3$ and the iterations are far apart in speed. In this problem
NCG reaches in 14 s what the others do not reach in 200 s (Relax) to 850 s (RK4).

**The own energy against the size of the box**, NCG from the same start to a torque of 1e-5 (command
`build/s3_test-<platform> --benchmark-hopfion-box 14 16 4000 1e-5 24 32 40 48 56 64 72 80 96 112`):

| box | iterations (time) | $E - E_\mathrm{ferro}$ | reversed volume $\sum (1-n_z)/2$ | radius of the reversed region |
|---|---|---|---|---|
| $24^3$ | 724 (4 s) | 1348.2378 | 1362 | 6.7 |
| $32^3$ | 795 (7 s) | 1286.0486 | 2391 | 8.0 |
| $40^3$ | 865 (17 s) | 1261.2864 | 3287 | 8.9 |
| $48^3$ | 1020 (30 s) | 1250.1947 | 3981 | 9.2 |
| $56^3$ | 1219 (66 s) | 1244.5941 | 4507 | 9.3 |
| $64^3$ | 1368 (85 s) | 1241.4807 | 4912 | 9.5 |
| $72^3$ | 1396 (120 s) | 1239.6166 | 5230 | 9.6 |
| $80^3$ | 1433 (154 s) | 1238.4338 | 5485 | 9.6 |
| $96^3$ | 1521 (295 s) | 1237.1046 | 5868 | 9.6 |
| $112^3$ | 1736 (563 s) | 1236.4347 | 6140 | 9.6 |

* The own energy decreases with the size of the box and saturates: a fit of $E(L) = E_\infty + c / L^p$ to the boxes from 48 to 112 gives
  $p = 3.06$ and $E_\infty = 1235.3$ (with $p = 3$ fixed: 1235.2–1235.3). At $L = 112$ the box value is 1.1 (0.09 percent) above that limit,
  at $L = 64$ it is 6.2 above, at $L = 24$ it is 113 above. The own energy of a hopfion should therefore be quoted for boxes of at least 80 sites.
* The radius of the reversed region reaches 9.6 sites from the box of 72, while the volume with $\sum (1-n_z)/2$ still grows (the tail of the
  texture is long), consistent with the power law above and not with an exponential approach.
* One start (size 14), one run per box, and the torque of 1e-5 (the energy error of that is far below the differences in the table, the shape may still change
  in the tail). The fit is of three parameters on ten points. Only Linux.

The test `test_bogolubsky_hopfion` of the test program checks the $24^3$ and $32^3$ values and that the ferromagnet energy is exactly $-108$;
the comparison is `build/s3_test-<platform> --benchmark-hopfion 40 14 16 5000` (box, size parameter, threads, largest number of iterations).
