# Mesh convergence of the first cavity

*An example of the format. The task and the numbers are invented.*

**Task:** issue 12, "Mesh convergence of the first cavity"

## Result

The resonant frequency of the first cavity changes by less than 0.1 MHz once the mesh has more than 400,000 cells. Every later simulation of this cavity uses 450,000 cells.

## How it was obtained

- **Tool:** CST Studio Suite 2025, eigenmode solver.
- **Inputs:** the cavity's dimensions from the parameter table, as of the commit given in the report.
- **Method:** six runs, from 50,000 to 600,000 cells. The frequency of the accelerating mode was compared between each run and the next.

## Still open

- The coupler port is not in the model yet. Its effect on the frequency is the next task.
