rgroup.in defines resource group parameters. There are four tables in the file, and each table is delimited by a single line containing the characters `[end]`.

## All-Group Parameters
This is the first table in the file. These parameters MUST be defined for all resource groups. The columns, as they appear from left to right, are:
* `name`, a name to give the group. 
  * Maximum of 12 characters.
* `space`, the proportion of the resource space used by the group. 
  * The sum of space inputs for all groups must sum to 1.
* `density`, the number of mature individuals per square-meter.
* `maxest`, the maximum number of species in this group that can establish in a given year. 
  * Cannot be greater than the number of species assigned to the resource group in the [species.in](https://github.com/DrylandEcology/STEPWAT2/wiki/species.in) file.
* `slow`, the slow growth rate. Defines when to count years as slow-growth years.
* `stretch`, the maximum number of years that resources can be stretched before low-resource mortality occurs.
* `xres`, a boolean value indicating whether or not to use extra resources. 
  * Set to 1 to indicate that this group can use other group's resources. 
  * Set to 0 to indicate that this group cannot use other group's resources.
* `estann`, a boolean value indicating if this group should be established annually or stochastically.
  * Set to 1 to force this group to establish every year. 
  * Set to 0 to establish this species randomly.
* `on`, a boolean to turn this group on or off.
  * Set to 1 to turn the group on.
  * Set to 0 to turn the group off.
* `startyr`, indicates the year at which this group is first allowed to establish. 
  * This is especially useful for establishing a plant community then introducing an invasive species.
* `veg_prod_type`, the type of vegetation this group represents.
  * Input 1 if this group is trees.
  * Input 2 if this group is shrubs.
  * Input 3 if this group is grasses.
  * Input 4 if this group is forbs.
  * Further information on veg types can be found in the [VegProd.h](https://github.com/DrylandEcology/SOILWAT2/blob/master/SW_VegProd.h) file in [SOILWAT2](https://github.com/DrylandEcology/SOILWAT2).
* `killyr`, a year to kill all members of the group.
  * Input 0 to turn off killyr.
* `killfreq_startyr`, the start year for killing due to fire.
* `Prescribed_killfreq`, The frequency of fires. 
  * Input 0 to turn off.
  * If Prescribed_killfreq is greater than 1 a fire will occur at a fixed interval.
  * If Prescribed_killfreq is less than 1 fire will occur randomly with Prescribed_killfreq representing the probability of fire.
  * Prescribed_killfreq overrides `killyr` meaning if Prescribed_killfreq is greater than 0 `killyr` will be ignored.
  * Prescribed_killfreq also overrides the cheatgrass-wildfire table below.
* `extirp`, the year at which all groups all extirpated without recovery. 
  * Input 0 to turn off extirpation.
* `mort` a boolean determining the use of age-independent and slow-growth mortality.
  * Input 0 to turn off age-independent and slow-growth mortality.
  * Input 1 to turn on age-independent and slow-growth mortality.
* `proportion_killed`, the proportion of total biomass removed by fires.
* `proportion_recovered`, the proportion of total biomass (pre-fire) recovered by all members of the group following a fire.
* `grazing_frq`, the frequency of livestock grazing.
  * Input 0 to turn off grazing.
  * Input a value less than 1 to indicate random grazing where grazing_freq is the probability of grazing.
  * Input a value greater than 1 to indicate grazing on a fixed interval.
* `proportion_grazing`, the proportion of total biomass revved due to grazing.
* `grazingfreq_startyr`, the start year for grazing.
* `biomass`, along with transpiration, construct a simple linear relationship (grams per centimeter) used to calculate bvt.
* `transpiration`, along with biomass, construct a simple linear relationship (grams per centimeter) used to calculate bvt.

## Resource Availability Parameters
The second table in the file. These parameters all relate to resource availability and must be defined for every group defined in the first table. The columns, as they appear from left to right, are:
* `name`, the same names used in the "All-Group Parameters" table.
* `nslope`, the slope of resource availibility in normal years.
* `nint`, the intercept of resource availability in normal years.
* `wetslope`, the slope of resource availability in wet years.
* `wetint`, the intercept of resource availability in wet years.
* `dryslope`, the slope of resource availability in dry years.
* `dryint`, the intercept of resource availability in dry years.

## Wet-Year Growth Modifiers
The third table. Only groups that are negatively affected by wet years, mainly succulents, need entries in this table. However, **the program expects at least one entry in this table**. Therefore, if you are not using succulents as a resource group you **MUST** choose one other resource group and enter it in this table with all entries, except `name`, equal to 0. The columns, as they appear from left to right, are:
* `name`, the name of the group.
  * Must match the name used in the Resource Availibility and All-Group tables. 
* `gslope`, the slope for growth reduction in wet years.
* `gint`, the intercept for growth reduction in wet years.
* `mslope`, the slope for mortality in wet years.
* `gint`, the intercept for mortality in wet years

## Cheatgrass-Wildfire Inputs
The fourth and last table. These inputs allow for the implementation of wildfire based on cheatgrass biomass (g/m2). This option cannot be used if prescribed fire is on. The prescribed fire and wildfire options are mutually exclusive. The columns, as they appear from left to right, are:
* `ignition`, the cheatgrass biomass in g/m^2 required to ignite a fire.
  * Input 0 to turn off cheatgrass-driven wildfire.
* `cheatgrass_coefficient`, the intercept of the cheatgrass biomass-fire probability equation.
* `wild_fire_slope`, the slope of the cheatgrass biomass-fire probability equation. 

# [Click here to see an example file with references](https://github.com/DrylandEcology/STEPWAT2/wiki/Example-group.in-File)