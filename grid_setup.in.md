This is the main setup file for the grid module. Similar to [model.in](https://github.com/DrylandEcology/STEPWAT2/wiki/model.in), this file is where you make big-picture decisions about the simulation.
* The `#` character is the comment symbol. Anything written after a `#` on the same line will be ignored.
* All white space is ignored.

The parameters in this file, in order of appearance, are:

\<number of rows\> \<number of columns\>

\<use [disturbance file](https://github.com/DrylandEcology/STEPWAT2/wiki/grid_disturbances.csv)?\>     # 0 for no, 1 for yes

\<use [soil file](https://github.com/DrylandEcology/STEPWAT2/wiki/grid_soils.csv)?\>      # 0 for no, 1 for yes

\<use seed dispersal?\>     # 0 for no, 1 for yes

\<initialization method\>    # Acceptable inputs are "spinup" or "none"

\<number of years to perform initialization\>  # A value must exist here, but it will only be used if "spinup" is used.

\<write separate output files for each cell?\>    # 0 for no, 1 for yes

\<write seed dispersal summary file?\>    # 0 for no, 1 for yes

\<output separator\> # We recommend using a comma (`,`)

This file is expected to change in the near future, so make sure you read the file carefully in case this guide is no longer up-to-date.