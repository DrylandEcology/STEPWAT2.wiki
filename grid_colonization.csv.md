`grid_colonization.csv` is the file where all [colonization](https://github.com/DrylandEcology/STEPWAT2/wiki/Colonization) events are specified. 
* A colonization event will provide a species with seeds and, if the species is turned off, it will turn the species on.
* Each row in this file is referred to as a "colonization event". 
* Removing all events from this file will **turn off colonization**. 
* There can be a maximum of 50 events in a single simulation.

The colonization file has four columns:

| Cell(s) | Start_Year | Duration | Species |
| :--: | :--: | :--: | :--: |

## Cell(s)
The cells that will be colonized. Remember that the grid is numbered by row, so a 4 x 4 grid will have cells numbered

| 0 | 1 | 2 | 3 |
| :--: | :--: | :--: | :--: |
| 4 | 5 | 6 | 7 |
| 8 | 9 | 10 | 11 |
| 12 | 13 | 14 | 15 |

This field can be populated three ways:
1) A single cell, for example

| Cell(s) |
| :--: |
| 3 |

2) `-1` to specify all cells. Note that this method works for all grid sizes.

| Cell(s) |
| :--: |
| -1 |

3) A range of cells, for example 1 through 10, is specified using the following syntax

| Cell(s) |
| :--: |
| 1-10 |

## Start_Year
The first year that the species will be allowed to colonize. This fields must be populated with a single whole number.

## Duration
How many years the species will be allowed to colonize. This fields must be populated with a single whole number.

Just because a species is allowed to colonize does not guarantee it will establish. That is because there is a stochastic number draw (which is compared to the probability of establishment) in the [establishment module](https://github.com/DrylandEcology/STEPWAT2/wiki/Establishment) that could result in no individuals establishing for any given year.

_Duration_ gives the species more than one year to establish to combat the stochastic nature of establishment. The higher the value for _Duration_, the greater the chance that the species will establish.

## Species
The species field must be populated with the name of a species that is described in the [species.in](https://github.com/DrylandEcology/STEPWAT2/wiki/species.in) file. If the species name does not match the name of any species known to the program it will terminate and generate a log error.

## Example

| Cell(s) | Start_Year | Duration | Species |
| :--: | :--: | :--: | :--: |
| 0-5 | 50 | 5 | brte |
| -1 | 1 | 10 | artr |
| 10 | 25 | 15 | brte |

In this example you can see all three ways to specify cells.

The first row generates a colonization event in cells 0, 1, 2, 3, 4 and 5. Cheatgrass (brte) will begin colonizing in year 50. It will be allowed to colonize for 5 years: 50, 51, 52, 53 and 54.

The second row generates a colonization event in all cells. Sagebrush (artr) will begin colonizing in year 1 and it will continue colonizing for 10 years including year 1.

The third row generates a colonization event in cell 10 at year 25. Cheatgrass (brte) will have 15 years to establish.
