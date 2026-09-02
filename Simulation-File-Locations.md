# Simulation file locations

The Initial State panel provides separate `Input directory` and `Output
directory` fields. Both start as the directory containing the running Magnoom
executable and can be edited for the current session. Relative input and output
file names are resolved against these fields; an absolute file name overrides
the corresponding directory.

The panel has one `Import` button and one `Export` button. Magnoom selects the
format from the final lowercase file extension. Import supports `.csv`, `.ovf`,
`.vtk`, and `.bin`; export additionally supports `.png`. Extensions are
case-sensitive. Before importing, Magnoom checks that CSV contains exactly the
expected bounded six-value spin rows, OVF has the expected header, dimensions,
and data marker, VTK contains a complete binary-float vector field for the
current grid, and BIN has the exact payload size required by the current grid.
Missing, unsupported, export-only, or content-mismatched extensions produce a
modal error message. Manual import stops the simulation and leaves it stopped;
export writes the current spin state without changing whether the simulation is
running.

The output directory applies to manual CSV, OVF, VTK, BIN, and PNG exports as
well as `table.csv`, `phase*.vtk`, and `dTdF*.vtk`. Changing it starts a new
`table.csv` after flushing buffered records to the previous file. Magnoom does
not create missing directories, and reports the resolved path when opening a
file fails. Paths may contain spaces and dots and are limited to 4095 bytes.
Windows paths use the MinGW C runtime's narrow-character encoding. If an
installed executable directory is read-only, select a writable output
directory before recording or exporting data. On Windows, use fully qualified
drive or UNC paths; drive-relative paths such as `C:file.csv` and current-drive
rooted paths such as `\file.csv` are rejected as ambiguous.
