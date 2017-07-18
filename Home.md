# Welcome to the Magnoom wiki!

Contents

1. [Introduction](#Introduction)
2. [Graphic User Interfaces](#GUI)
3. [Keyboard shortcuts](#Shortcuts)
4. [Simple performance test](#Test)

## Introduction <a name="Introduction"></a>

The main aim of the project is to make the work with Atomistic Spin Dynamics more user-friendly by allowing both in real-time visualisation and control of parameters of the model.  

## Graphic User Interfaces <a name="GUI"></a>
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
  4. Slicing menu (use F2-key to show/hide slicing menu)
  5. Parameters&Controls menu (use F4-key to show/hide view menu)
  6. Initial state menu (use F5-key to show/hide view menu)
  7. AC Field control (use F6-key to show/hide AC field menu)

![](https://github.com/n-s-kiselev/magnoom/blob/master/MagnoomWiki/GUI.png)
## Keyboard shortcuts <a name="Shortcuts"></a>
Keys   | Description
------ | -----------
`Esc`  | exit the program  
`r`| start/stop the simulation run  
`F1`   | menu: help  
`F2`   | menu: visualisation  
`F3`   | menu: slicing and filters  
`F4`   | menu: parameters of LLG equation and Hamiltonian  
`F5`   | menu: initial states and reading/writing files   
`F6`   | menu: time dependent applied field  
`v`    | sequential switch between vector types: box, arrow, cone, cane (a line with a point), point  
`V`    | as `v` but in revers order
`/`    | sequential switch between slicing modes: parallel a-axis, c-axis, b-axis, filter mode (iso-surfaces)
`?`    | as `/` but in revers order
`.`    | add one more layer to a slicing on the top [:bulb:](####Note1) 
`,`    | remove the most top layer from a slicing [:bulb:](####Note1)
`<`    | add one more layer to a slicing in the bottom [:bulb:](####Note1)  
`>`    | remove the most bottom layer from a slicing [:bulb:](####Note1)
`x` or `X` | standard view (the *x*-axis pointing to the viewer) 
`y` or `Y` | standard view (the *y*-axis pointing to the viewer)  
`z` or `Z` | standard view (the *z*-axis pointing to the viewer)
`p` or `P` | switch between orthogonal and perspective view 
`t`,`g`| zoom in / zoom out
`w`,`s`| rotation about *x* axises
`a`,`d`| rotation about *y* axises
`q`,`e`| rotation about *z* axises
`I` | insert the last chosen initial state
`f` | On/Off AC field
 
#### :bulb: <a name=Note1></a> These shortcuts do not work in filter mode.

##Simple performance test <a name="Test"></a>
The figure below shows the results of simple performance test for Magnoom.
The iterations per second in the SIB solver of LLG equation are estimated for simulations done on a simple cubic lattice with N sites along each of three directions. 
Here the nearest neighbour approximation is used.
The model Hamiltonian contains only exchange energy term, Dzyaloshinskii-Moriya term, magnetocrystalline anisotropy and external magnetic field.
Simulations are done on OS-Ubuntu 16.04/Intel Core i5/16GB RAM/Nvidia GTX690-4GB RAM.
![](https://github.com/n-s-kiselev/magnoom/blob/master/MagnoomWiki/Magnoom1.png)

The figure below illustrates an inter-thread synchronisation scheme implemented in the code with the use of [POSIX Threads](https://en.wikipedia.org/wiki/POSIX_Threads) and [semaphores](https://en.wikipedia.org/wiki/Synchronization_(computer_science)#Semaphores).
![](https://github.com/n-s-kiselev/magnoom/blob/master/MagnoomWiki/Semaphore.png)

## TODO list (not in priority order):
- [ ] implement Monte Carlo simulation
- [ ] implement Geodesic Nudged Elastic Band method
- [ ] Landau–Lifshitz–Gilbert–Slonczewski equation
- [x] Reading from OVF-file binary and text
- [ ] Write to OVF-file
- [x] Save slices to CSV file
- [x] Save vector field averaged over one of the dimensions
- [x] Save slices averaged over one of the dimensions  
- [ ] Reading/writing of config file
- [ ] Iso-surface mode by use of [marching cube algorithm](https://en.wikipedia.org/wiki/Marching_cubes) 