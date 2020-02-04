`env.in` contains input parameters relating to the [environment](https://github.com/DrylandEcology/STEPWAT2/wiki/Environment). These parameters affect temperature, temperature growth modifiers, and precipitation. There are also some parameters related to [disturbances](https://github.com/DrylandEcology/STEPWAT2/wiki/Disturbances), specifically disturbances caused by animals.

STEPWAT2 expects this file to contain six lines of input with each line containing a varying number of parameters separated by _at least_ one space. The parameters, in the order that them must appear, are
```
(average precipitation) (standard deviation of precipitation) (minimum precipitation) (maximum precipitation) (dry year) (wet year) (% precipitation during growing season) (transpiration window)
(average temperature) (standard deviation of temperature) (minimum temperature) (maximum temperature) (base growing temperature)
(Use fecal pats) (probability of pats) (probability that a pat will decompose) (slope for recolonization equation) (intercept for recolonization equation)
(use ant mounts) (probability of mounds) (minimum years before plants can reestablish) (maximum years before plants can reestablish)
(use animal burrows) (probability of burrows) (min years before reestablishment) 
(cool season additive factor) (cool season slope for linear term) (cool season slope for quadratic term) (warm season additive factor) (warm season slope for linear term) (warm season slope for quadratic term)
```

### average precipitation
The average precipitation in millimeters for a single year.

### standard deviation of precipitation
The standard deviation in millimeters for a single year.

### minimum precipitation
The minimum precipitation in millimeters for a single year.

### maximum precipitation
The maximum precipitation in millimeters for a single year.

### dry year
A value in millimeters. Any year where total transpiration is less than or equal to this value will be treated as a dry year.

### wet year
A value in millimeters. Any year where total transpiration is greater than or equal to this value will be treated as a wet year. Wet years negatively affect succulents.

### % precipitation during growing season
The percent of precipitation that occurs during the growing season.

### transpiration window
STEPWAT2 tracks the average precipitation over a number of years to determine if the current year's transpiration is notably lower than average. If it is, a small amount of additional transpiration is made available to plants. This value controls the size of the transpiration window, meaning the number of past years over which the average is calculated.