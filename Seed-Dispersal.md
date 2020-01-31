## Overview
Seed dispersal is an additional restraint on species establishment that only allows species to establish if they have received seeds from another cell. This module is a fantastic way to simulate recovery after [disturbance events](https://github.com/DrylandEcology/STEPWAT2/wiki/Disturbances) or, coupled with [colonization](https://github.com/DrylandEcology/STEPWAT2/wiki/Colonization), can be used to simulate a colonizing species entering the simulation.

Seed dispersal is only available in [gridded mode](https://github.com/DrylandEcology/STEPWAT2/wiki/Gridded-Mode).

***

## Turning on Seed Dispersal
Seed dispersal must be turned on first at the simulation level in the [grid setup file](https://github.com/DrylandEcology/STEPWAT2/wiki/grid_setup.in). If this step is not taken seed dispersal will not be used at all.

Seed dispersal is then turned on at the species level in the [species.in file](https://github.com/DrylandEcology/STEPWAT2/wiki/species.in).

***

## Customizing Seed Dispersal
The parameters for the seed dispersal algorithm are also input in the [species.in file](https://github.com/DrylandEcology/STEPWAT2/wiki/species.in). Remember that these values are only relevant if the associated species is turned on for seed dispersal _and_ seed dispersal is turned on for the simulation.

***

## Seed Dispersal Output
A description of the output options for seed dispersal can be found [here](https://github.com/DrylandEcology/STEPWAT2/wiki/Seed-Dispersal-Output).

***

## Note on Seed Dispersal
Seed dispersal is particularly sensitive to initial conditions. Remember that the only way for a species to establish in a given cell is by receiving seeds from a nearby cell, and every simulation begins from scratch with no species established. This means that without some intervention a species with seed dispersal turned on will never establish a first individual and therefore never establish at all.

There are two ways of overcoming this problem:
1) Use [Spinup](https://github.com/DrylandEcology/STEPWAT2/wiki/Spinup) to allow the species to establish before seed dispersal is turned on. This is your best bet to ensure the species will have mature individuals ready to disperse seeds when the simulation begins.
2) Use [colonization](https://github.com/DrylandEcology/STEPWAT2/wiki/Colonization) to establish the species any time during the simulation. Using colonization can turn the problem of establishing the first individuals to your advantage because it guarantees that no individuals will establish early. For example, if you would like to simulate a species colonizing an ecosystem in the middle of a simulation you can create a colonization event for that species to allow the first individual(s) to establish then let seed dispersal do the rest.

***

## References
Find references for the Seed Dispersal algorithm [here](https://github.com/DrylandEcology/STEPWAT2/wiki/Seed-Dispersal-References).

