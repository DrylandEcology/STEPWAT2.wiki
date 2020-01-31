## Overview
**Colonization**, as the name suggests, simulates colonizing plant species entering the simulation. **Colonization** works best when paired with [Seed Dispersal](https://github.com/DrylandEcology/STEPWAT2/wiki/Seed-Dispersal) because it allows the user to simulate a new species establishing in a small number of cells then dispersing throughout the entire grid.

In STEPWAT2 colonization occurs in discrete units called _colonization events_. You as the user have complete control over every colonization event.

This module is only available in [Gridded Mode](https://github.com/DrylandEcology/STEPWAT2/wiki/Gridded-Mode).

## Creating Colonization Events
Colonization events are specified in the colonization file. If you do not input any events in this file colonization will not occur. Please read the [colonization file documentation](https://github.com/DrylandEcology/STEPWAT2/wiki/grid_colonization.csv) to learn how to customize a colonization event.

## Colonization and Seed Dispersal.
[Seed dispersal](https://github.com/DrylandEcology/STEPWAT2/wiki/Seed-Dispersal) is the only way for species in some cells to spread to other cells. This makes turning seed dispersal on the best option for colonizing species.

## Colonization without Seed Dispersal
It is possible to run Colonization without seed dispersal, but there are some caveats.

If seed dispersal is off all species will use regular establishment. This means that the species will be able to establish in year one in all cells regardless of seeds being present. Therefore, adding a colonization event will not change anything because the species was already permitted to establish.

The only way to overcome this challenge is to turn the species off in the [species.in](https://github.com/DrylandEcology/STEPWAT2/wiki/species.in) file. This will prevent the species from establishing until the colonization event is triggered. The colonization module is smart enough to turn the species back on.

The problem with this approach is that the species will only be turned on _for the cells specified in the colonization event_. This means that the species would have no chance of spreading to other cells, which isn't representative of a true colonization event.

In conclusion, the only time you would want to use colonization without seed dispersal is probably to simulate human intervention. By creating a colonization event for all grid cells with seed dispersal off you could, in essence, simulate a forced restoration effort for a single species by humans.