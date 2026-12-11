# Keyboard shortcuts

Keys   | Description
------ | -----------
`Esc`  | exit the program  
`SPACE`| start/stop the simulation run  
`F1`   | menu: help  
`F2`   | menu: visualisation  
`F3`   | menu: parameters of LLG equation and Hamiltonian  
`F4`   | menu: initial states and reading/writing files   
`F5`   | menu: time dependent applied field  
`F6`   | menu: tensor anisotropy (K2/K4 tensors and rotation)  
`i`    | show/hide the information bar
`b`    | show/hide the simulation box
`o`    | show/hide the basis (coordinate axes at the origin)
`l`    | cycle lighting: off, fixed, adaptive (see [Visualization lighting](Visualization-Lighting))
`v`    | sequential switch between vector types: arrow, cone, cane (a line with a point), point, box  
`V`    | as `v` but in reverse order
`+`,`-`| scale the vectors up / down (the same keys are also bound to the Bext DC arrow scale)
`Ctrl+1` | show/hide the a-normal slice
`Ctrl+2` | show/hide the b-normal slice
`Ctrl+3` | show/hide the c-normal slice
`Ctrl+4` | show/hide spin filter 1
`Ctrl+5` | show/hide spin filter 2
`Ctrl+6` | show/hide spin filter 3
`Tab`  | cycle the selected slice: a-normal, b-normal, c-normal, none (the selected slice is marked by magenta corners)
`Up` / `Down` | move the selected slice one layer (no effect when none is selected)
`x`    | standard view (the *x*-axis pointing to the viewer) 
`y`    | standard view (the *y*-axis pointing to the viewer)  
`z`    | standard view (the *z*-axis pointing to the viewer)
`p`    | switch between orthogonal and perspective view 
`t`,`g`| zoom out / zoom in
`w`,`s`| rotation about *x* axis
`a`,`d`| rotation about *y* axis
`q`,`e`| rotation about *z* axis
`I` | insert the last chosen initial state
`f` | On/Off AC field

The view keys `x`, `y` and `z` act only when Shift, Ctrl and Alt are all
released, so the modified combinations stay free for other bindings.

The three slices and three spin filters are independent overlays. Any enabled
combination is drawn simultaneously; spins that lie in more than one selected
overlay are emitted once.

## Mouse

Action | Description
------ | -----------
left drag   | rotate the view
right drag  | move the view sideways
middle drag | zoom
wheel       | zoom; hold `Shift` for ten times larger steps
