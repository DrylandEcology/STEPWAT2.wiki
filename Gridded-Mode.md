## Overview
The gridded mode of STEPWAT2 simulates an N x M grid of cells. Each cell is a standalone unit, meaning it tracks its own [RGroups](https://github.com/DrylandEcology/STEPWAT2/wiki/Resource-Groups), [disturbances](https://github.com/DrylandEcology/STEPWAT2/wiki/Disturbances), [establishment](https://github.com/DrylandEcology/STEPWAT2/wiki/Establishment) and so on. You can think of each cell as its own individual STEPWAT2 simulation, run in parallel with the cells around it. However, there are some modules specific to gridded mode which allow you to run complex simulations that would not be possible on a single plot.

## Setting up the Grid
The [grid setup file](https://github.com/DrylandEcology/STEPWAT2/wiki/grid_setup.in) is where you can specify the number of cells for the simulation as well as turn on or off the various modules available to gridded mode.

The size of each cell is specified in the [plot input file](https://github.com/DrylandEcology/STEPWAT2/wiki/plot.in) from single-plot mode.

The gridded mode will also read in the input parameters from single-plot mode. Depending on your configuration of the grid setup file these single-plot input parameters will either be applied to all cells or be overwritten by cell-specific inputs.

## Cell-Specific Inputs
There are two input files that allow you to customize each cell in the grid:
* [The soil file](https://github.com/DrylandEcology/STEPWAT2/wiki/grid_soils.csv) allows you to input custom soil parameters for each cell.
* [The disturbance file](https://github.com/DrylandEcology/STEPWAT2/wiki/grid_disturbances.csv) allows you to customize the disturbance regime for each cell.

## Gridded-mode-specific Modules 
The following modules are only available in gridded mode:
1) [Seed Dispersal](https://github.com/DrylandEcology/STEPWAT2/wiki/Seed-Dispersal)
2) [Colonization](https://github.com/DrylandEcology/STEPWAT2/wiki/Colonization)
3) [Spinup](https://github.com/DrylandEcology/STEPWAT2/wiki/Spinup)

Each of these modules have their own input files.

## Running Gridded Mode
Gridded mode is turned on by providing the `-g` flag to the program. See the [getting started](https://github.com/DrylandEcology/STEPWAT2/wiki/Getting-Started) tutorial to run a basic gridded mode simulation.

## Output from Gridded Mode
The basic output from gridded mode is described [here](https://github.com/DrylandEcology/STEPWAT2/wiki/Gridded-Mode-Output). Seed dispersal can also output some results which are described [here](https://github.com/DrylandEcology/STEPWAT2/wiki/Seed-Dispersal-Output).
 