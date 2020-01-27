`grid_initSpecies.csv` is the file where you can specify which species will be a part of initialization.
* This file is species specific and cell specific.
* This file will only be read if initialization is turned on in [grid_setup.in](https://github.com/DrylandEcology/STEPWAT2/wiki/grid_setup.in).

The columns in the file are

| cell | copy_cell | copy_which | artr | trdu | ... |
|:---:|:---:|:---:|:---:|:---:|:---:|

## cell
The cell number for this line of input. Remember that cells are numbered by row and are 0-indexed. For example, a 4 x 4 grid would be numbered

| 0 | 1 | 2 | 3 |
| :--: | :--: | :--: | :--: |
| 4 | 5 | 6 | 7 |
| 8 | 9 | 10 | 11 |
| 12 | 13 | 14 | 15 |

There **must** be an entry present for every cell. There may be more entries than cells, but never less.

## copy_cell
Input either 0 or 1. 
* 0 means "don't copy another cell's inputs".
* 1 means "do copy another cell's inputs".
  * If you do choose to copy another cell the _copy\_which_ column must contain a valid cell number. 

## copy_which
This field will only be read if _copy\_cell_ is `1`. 
* If that is the case, it must contain a valid cell number to copy information from.
* If you choose to copy another cell you will not need to provide any inputs after this column.

## artr, trdu, ...
The rest of the columns are named after every species in the simulation. 
* Inputing 1 will turn on initialization for the species.
* Inputing 0 will turn off initialization for the species. 