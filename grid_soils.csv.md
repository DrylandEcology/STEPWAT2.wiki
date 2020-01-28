In this file you can provide cell-specific inputs for soil parameters.
* This file will only be read if the corresponding flag in [grid_setup.in](https://github.com/DrylandEcology/STEPWAT2/wiki/grid_setup.in) is turned on.
* For every cell there must be N rows where N is the number of soil layers you would like.
* There must be _at least_ M entires where M is the number of cells specified in [grid_setup.in](https://github.com/DrylandEcology/STEPWAT2/wiki/grid_setup.in).


The columns of the file are 

| cell | copy_cell | num_layers | layer | depth | matricd | gravel_content | evco | trco_grass | trco_shrub | trco_tree | trco_forb | sand | clay | imperm | soiltemp | sxw_roots |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|

## cell
The number of the cell that this soil layer applies to. Remember, cells are 0-indexed and numbered by row, so a 4 x 4 grid is numbered

| 0 | 1 | 2 | 3 |
|:--:|:--:|:--:|:--:|
| 4 | 5 | 6 | 7 | 
| 8 | 9 | 10 | 11 |
| 12 | 13 | 14 | 15 |

## copy_cell
This column should be left blank if you do not want to copy another cell. If you do want to copy another cell put the cell number of the other cell here.

If you do choose to copy another cell you do not need to provide any other inputs for the current cell.

## num_layers
The number of soil layers that the current cell has. This value **must** match the number of rows containing inputs for the current cell (see example).

## layer
The soil layer that the current row is describing. This value must be between 1 and **num_layers** where 1 is the topmost layer.

## depth
The depth, in centimeters, of the layer currently being described.

## matricd

**NOT FINISHED**

