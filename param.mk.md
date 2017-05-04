# MAIN OPTIONS

## PIC
Particle In Cell

## WHYDRO2
Hydrodynamical solver

## WGRAV
Gravitational solver.
Compute the gravitational potential with a multigrid solver.

## WRAD
Radiative solver with M1 enclosure.

## WRADHYD
The radiation influence the state of the hydro.

## TESTCOSMO
Scale factor not always 1 and function of the cosmology.

## STARS
Create stars under certain conditions defined in [param.run](https://github.com/domaubert/EMMA/wiki/param.run#starformation)

## SUPERNOVAE
At the end of their life, stars explode in supernovae. Parameters are [here](https://github.com/domaubert/EMMA/wiki/param.run#supernovae)

## ZOOM

# PRECISION OPTIONS

## SINGLEPRECISION
Compute in 4 bytes precision if activated, 8bytes if commented.

# MPI OPTIONS

## WMPI
Use MPI for multiprocessor

## FLOORDT

# OPEN MP OPTIONS

## WOMP

# CUDA OPTIONS

## WCUDA_ERR

## NOCOMP

# ICs OPTIONS

## JUSTIC
Test only the reading of IC

## BULKFLOW

## GRAFIC
Use the GRAPHIC file format 

## ZELDOVICH

## EVRARD

## EDBERT

## TUBE
Shock tude


## PARTN

## PART2

## WRADTEST
Stromgren sphere

## TESTCLUMP # RADTEST MUST BE SET

## SNTEST    # RADTEST MUST BE SET
Sedov test

# PIC OPTIONS 

## PART_EGY

## PERFECT

## AMRPART

# GRAV OPTIONS

## FASTGRAV

## ONFLYRED
Do the multigrid reduction on the fly 

# HYDRODYNAMICS OPTIONS

## RIEMANN_HLLC

## RIEMANN_EXACT

## PRIMITIVE

## DUAL_E

## NOADX

# RADIATION OPTIONS

## WCHEM
Compute the chemistry.

## COOLING
Compute the cooling of the gas.

## UVBKG
UV background.

## SEMI_IMPLICIT
In chemical solver, use always the last state of needed variable. 
 
## ACCEL_RAD_STAR
If use, set c to 1e-3 before the apparition of the first star.
We do not need to compute the transport if their is no star.
After the first star, c is set the tha one in param.run

## OTSA
"On The Spot Approximation" 

## HOMOSOURCE
Take all the sources of the cube and rearange it uniformly in the volume.
Can be usefull to compare with UV background.

## NORECSOURCE
Cut the recombination in cells with sources.

## RADSTEP
Force the hydrodynamical solver to use the radiative time step.
The cost of the simulation is greatly improved if activated.

## COARSERAD
Do the radiative transport only on the coarse grid.
The chemistry is still done on all level.

## SCHAYE
Stellar formation from Schaye

## DECREASE_EMMISIVITY_AFTER_TLIFE
After a time [tlife](https://github.com/domaubert/EMMA/wiki/param.run#tlife) the emmissivity of source is decrease with a power law of exponent -4 to fit [fig 77 of Starburst99](http://www.stsci.edu/science/starburst99/figs/912_inst_e.html)

## STARS_TO_UVBKG

# STARS OPTIONS

## TEMPCRIT
Temperature criterion for star formation. Currently hardcoded to 2e4K.

## JEANSCRIT
Jeans criterion for star formation.

## DMULTIPLESTARS
If a cell should create N unit mass m* of stars in one time step, it create one stars of Nm* if commented, and N stars of m* if activated

## CONTINUOUSSTARS
Each cells allowed to create stars create a star of mass calculated with the theoretical SFR.
Useful for test, but can generate a huge amount of stars.


# BOUNDARY CONDITIONS (PERIODIC BY DEFAULT)

## TRANSMISSIVE
TRANSZM

TRANSZP

TRANSYM

TRANSYP

TRANSXM

TRANSXP

## REFLECTIVE

TRANS must be turned on too

REFXM

REFYM

REFZM 

# OUTPUT

## WDBG
debug flag

## MOVIE
Dump movie file 

## BKP
Dump restart file

## MULTIFOLDER
Create a folder for each timestep