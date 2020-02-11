# Overview 
In STEPWAT2 establishment for annuals and perennials are handled differently:

## Perennials
By default perennial establishment is stochastic. There are two steps to the algorithm:

1) Determine if any seedlings establish by comparing a random number to the probability of establishment of that species. The probability that a species establishes in a given cell in a given year is defined in the [species input file](https://github.com/DrylandEcology/STEPWAT2/wiki/species.in).
2) If the species passes the first check a second random number is used to determine how many seedlings establish. The number of seedlings is determined in the [species input file](https://github.com/DrylandEcology/STEPWAT2/wiki/species.in).

If you are using [gridded mode](https://github.com/DrylandEcology/STEPWAT2/wiki/Gridded-Mode) you can turn on [seed dispersal](https://github.com/DrylandEcology/STEPWAT2/wiki/Seed-Dispersal) which requires that the species not only pass check 1 but also pass an additional check to make sure that seeds are present in the cell.

## Annuals
To be continued...
