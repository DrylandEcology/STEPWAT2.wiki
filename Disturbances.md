# Overview
A disturbance is any physical event that disturbs the growth of the plant community. "Physical" because disturbances do not include [environmental events](https://github.com/DrylandEcology/STEPWAT2/wiki/Environment) like droughts which can also kill plants.

There are three types of disturbances in STEPWAT2:
1) [Fire](https://github.com/DrylandEcology/STEPWAT2/wiki/Disturbances#fire)
2) [Grazing](https://github.com/DrylandEcology/STEPWAT2/wiki/Disturbances#grazing)
3) [Animal disturbances](https://github.com/DrylandEcology/STEPWAT2/wiki/Disturbances#animal-disturbances)

# Fire
Fire causes a complete killing of all above-ground biomass for every species in the cell. Some species, most notably grasses, can be allowed to recover a proportion of their biomass following a fire by setting the [proportion recovery](https://github.com/DrylandEcology/STEPWAT2/wiki/rgroup.in#proportion_recovered) input parameter to a values greater than 0.

There are two mutually-exclusive fire regimes: prescribed and cheatgrass-driven.

## Prescribed fire
Prescribed fire is a way of simulating fires started by human for rangeland management purposes. The input parameters responsible for prescribed fire are located in the [resource group input file](https://github.com/DrylandEcology/STEPWAT2/wiki/rgroup.in#prescribed_killfreq). Because it is defined in the rgroup file, it is possible to cause a fire for some [resource groups](https://github.com/DrylandEcology/STEPWAT2/wiki/Resource-Groups) but not others. It might seem unintuitive to allow a fire to affect some plants in a plot while leaving others alone, but this can reflect a real-world scenario if you are running a simulation including trees.

There are two mutually exclusive types of prescribed fire.

### Stochastic prescribed fire
Stochastic prescribed fire occurs randomly based on a percentage specified [in inputs](https://github.com/DrylandEcology/STEPWAT2/wiki/rgroup.in#prescribed_killfreq).

### Periodic prescribed fire
Periodic prescribed fire occurs on a schedule specified [in inputs](https://github.com/DrylandEcology/STEPWAT2/wiki/rgroup.in#prescribed_killfreq).

## Cheatgrass-driven wildfire
Cheatgrass-driven wildfire assumes that cheatgrass (brte) is the main determinant in the wildfire cycle. In order for this option to work correctly cheatgrass **must** be one of the species included in the [species input file](https://github.com/DrylandEcology/STEPWAT2/wiki/species.in).

The algorithms and constants behind cheatgrass-driven wildfire come from Balch et al and Whisenant et al.

# Grazing
Grazing simulates large herbivores eating a portion of the above-ground biomass of the plants in the cell. The amount of biomass consumed is defined at the [rgroup](https://github.com/DrylandEcology/STEPWAT2/wiki/Resource-Groups) level and can be customized in the [rgroup input file](https://github.com/DrylandEcology/STEPWAT2/wiki/rgroup.in#proportion_grazing). The frequency of grazing can be either stochastic or periodic and is also defined in the [rgroup input file](https://github.com/DrylandEcology/STEPWAT2/wiki/rgroup.in#grazing_frq).

# Animal disturbances
Animal disturbances represent animals disturbing the soil and preventing plants from growing. These disturbances can be turned on and customized in the [environment input file](https://github.com/DrylandEcology/STEPWAT2/wiki/env.in)

There are three types of animal disturbances:

## Ant mounds
Represent an ant colony building a mound on the plot.

## Fecal pats
Represents an animal pat on the plot.

## Animal Burrows
Represents an animal burrowing on the plot.

