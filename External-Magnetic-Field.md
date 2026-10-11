# External magnetic field

Magnoom separates the external magnetic field into two components:

- `BextDC` is the static component, controlled by its magnitude and direction angles.
- `BextAC` is the time-dependent component, controlled by its amplitude, direction, waveform, and timing parameters.

The AC component supports sinusoidal, Gaussian pulse, sinc pulse, and circular waveforms. When `ImageRecording = 1` is set in the [configuration file](Configuration-File), the F5 `BextAC` control bar also provides phase-resolved dynamical-mode recording controls. The arrow shown in the 3D view represents `BextDC`; its visual scale does not change the field used by the solvers.
