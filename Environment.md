# Overview

The environment module of STEPWAT2 generates two outputs:
* Precipitation in millimeters.
* Temperature in celcius.

Both temperature and precipitation are calculated using [SOILWAT2 repository](https://github.com/DrylandEcology/SOILWAT2). SOILWAT2 runs on a daily time step and the environment module consolidates these values to monthly and yearly time steps for STEPWAT2. These monthly and yearly values are then used as determinants in plant growth and mortality.

# In plant mortality

The precipitation values are used to determine if the current year is wet, dry, or normal. 
* In wet years succulents are subject to some die off according to equations 10 and 16 from [Coffin and Lauenroth 1990](https://github.com/DrylandEcology/STEPWAT2/wiki/Publications#a-gap-dynamics-simulation-model-of-succession-in-a-semiarid-grassland).
* Precipitation also affects the [cheatgrass-driven wildfire cycle](https://github.com/DrylandEcology/STEPWAT2/wiki/Disturbances#cheatgrass-driven-wildfire).

# In plant growth

Temperature plays a large role in plant growth. Years with temperature extremes affect plant growth according to equations 12 and 13 from [Coffin and Lauenroth 1990](https://github.com/DrylandEcology/STEPWAT2/wiki/Publications#a-gap-dynamics-simulation-model-of-succession-in-a-semiarid-grassland).

# Input Parameters

Modifiable environment parameters are located in the [environment input file](https://github.com/DrylandEcology/STEPWAT2/wiki/env.in). The environment module is heavily dependent on [SOILWAT2](https://github.com/DrylandEcology/SOILWAT2), so if you would like to make serious changes to precipitation or temperature please see the [SOILWAT2 repository](https://github.com/DrylandEcology/SOILWAT2).