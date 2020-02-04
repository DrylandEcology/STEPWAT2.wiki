# Example rgroup.in File

Note that:
* Comments are denoted with a pound sign (`#`). 
* Everything after the pound sign until the end of the line is considered a comment.
* Blank lines, white space, and comments may be used freely.
* `[end]` denotes the end of a table.
* The order of inputs is important. The groups must be defined in the same order for all tables.

```
####################################################
#              All-group parameters:
# name         space  density  maxest slow     stretch xres  estann  on  startyr  xgrow  veg_prod_type  killyr killfreq_startyr Prescribed_killfreq   extirp  mort proportion_killed proportion_recovered grazing_frq proportion_grazing  grazingfreq_startyr biomass transpiration
 sagebrush     0.320  1.0000   1      0.0500   8       1       0     1      1     0.10000    2            0          0                0                 0      1          1.00              0.00            0              0.00                0                900        23
 a.cool.forb   0.030  5.0000   1      0.0500   2       1       0     1      1     0.20000    4            0          0                0                 0      1          1.00              0.00            0              0.24                0                900        23
 a.warm.forb   0.020  3.0000   1      0.0500   2       1       0     1      1     0.20000    4            0          0                0                 0      1          1.00              0.00            0              0.24                0                900        23
 p.cool.forb   0.160  8.0000   1      0.0500   2       1       0     1      1     0.20000    4            0          0                0                 0      1          1.00              0.50            0              0.24                0                900        23
 p.warm.forb   0.040  3.0000   1      0.0500   2       1       0     1      1     0.20000    4            0          0                0                 0      1          1.00              0.50            0              0.24                0                900        23
 a.cool.grass  0.050  50.000   1      0.0500   2       1       0     1      1     0.30000    3            0          0                0                 0      1          1.00              0.00            0              0.24                0                900        23
 p.cool.grass  0.220  15.000   1      0.0500   2       1       0     1      1     0.30000    3            0          0                0                 0      1          1.00              0.80            0              0.24                0                900        23
 p.warm.grass  0.040   5.000   1      0.0500   2       1       0     1      1     0.30000    3            0          0                0                 0      1          1.00              0.80            0              0.24                0                900        23
 shrub         0.090  1.0000   1      0.0500   2       1       0     1      1     0.20000    2            0          0                0                 0      1          1.00              0.50            0              0.00                0                900        23
 succulents    0.030  0.3100   1      0.0500   8       1       0     1      1     0.10000    2            0          0                0                 0      1          1.00              0.00            0              0.00                0                900        23
# a.warm.grass 0.000  5.0000   1      0.0500   2       1       0     0      1     0.00000    3   

[end]

#=============================================================
# Parameters for resource availability in wet/dry/normal years

# name            nslope   nint     wetslope wetint   dryslope dryint  
sagebrush 	  0.00093  0.70935  0.00093  0.70935  0.00093  0.70935
a.cool.forb 	  0.00093  0.70935  0.00093  0.70935  0.00093  0.70935
a.warm.forb 	  0.00093  0.70935  0.00093  0.70935  0.00093  0.70935
p.cool.forb 	  0.00093  0.70935  0.00093  0.70935  0.00093  0.70935
p.warm.forb 	  0.00093  0.70935  0.00093  0.70935  0.00093  0.70935
a.cool.grass	  0.00093  0.70935  0.00093  0.70935  0.00093  0.70935
p.cool.grass	  0.00093  0.70935  0.00093  0.70935  0.00093  0.70935
p.warm.grass	  0.00093  0.70935  0.00093  0.70935  0.00093  0.70935
shrub    	  0.00093  0.70935  0.00093  0.70935  0.00400  0.70935
succulents        0.00093  0.70935  0.00093  0.70935  0.00400  0.70935
#a.warm.grass	  0.00093  0.70935  0.00093  0.70935  0.00093  0.70935

[end]

#=============================================================
# Parameters for wet-year growth modifiers

# name            gslope  gint  mslope  gint 
succulents	 -0.0025 6.736 -0.0217 6.736

[end]

#=============================================================
#                 Cheatgrass-Wildfire Inputs
 
# ignition cheatgrass_coefficient wild_fire_slope  
  0        -0.117                 0.0093  

[end]
```

## Notes
* This example file does not use any disturbances. 
* `ignition` in the cheatgrass-wildfire table is turned OFF. If you would like to turn it on we recomend ignition = 12.05 (see references).

## References
* density values from Biondini et al 1998 - used density% in Table 2 for p.cool.forb (Achillea millefolium) and p.warm.forb (Grindelia squarrosa)
* density values for annual cool grasses from http://www.fs.fed.us/database/feis/plants/graminoid/brojap/all.html converted 56 stems/sqft to stems/sqmeter
* density for perennial warm grasses from http://www.fs.fed.us/database/feis/plants/graminoid/koemac/all.html#4 used 1052 KOMA per 2 rod squar and converted to 11 per meter square
* densities from GZTX data for shrub (gusa), a.warm.forb, a.cool.forb, and p.cool.grass (stco)
* density for a.warm.grass is an arbitrary value. In this example a.warm.grass is turned off, so the values doesn't matter.
* space parameter for sagebrush, p.cool.grass, p.warm.grass, a.cool.grass, a.warm.grass, forbs from [Bradford & Lauenroth 2006](https://github.com/DrylandEcology/STEPWAT2/wiki/Publications#controls-over-invasion-of-bromus-tectorum-the-importance-of-climate-soil-disturbance-and-seed-availability)
* space parameter for shrubs was a guess by Kyle Palmquist.
* The values and equations for resource availability come from [Bradford and Lauenroth 2006](https://github.com/DrylandEcology/STEPWAT2/wiki/Publications#controls-over-invasion-of-bromus-tectorum-the-importance-of-climate-soil-disturbance-and-seed-availability)
* The values and equations for wet-year growth modifiers come from [Bradford and Lauenroth 2006](https://github.com/DrylandEcology/STEPWAT2/wiki/Publications#controls-over-invasion-of-bromus-tectorum-the-importance-of-climate-soil-disturbance-and-seed-availability)
* All three cheatgrass-wildfire parameters were derived from Fig. 2 of Whisenant et al. 1990 Changing fire frequencies on Idaho's Snake River Plains: ecological and management implications
