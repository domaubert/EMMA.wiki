# MAIN OPTIONS

## PIC

## WHYDRO2

## WGRAV

## WRAD

## WRADHYD

## TESTCOSMO

## STARS
Create stars under certain conditions defined in [param.run](https://github.com/domaubert/EMMA/wiki/param.run#starformation)

## SUPERNOVAE
At the end of their life, stars explode in supernovae. Parameters are [here](https://github.com/domaubert/EMMA/wiki/param.run#supernovae)

## KPCLIMIT

## ZOOM

# PRECISION OPTIONS

## SINGLEPRECISION

# MPI OPTIONS

## WMPI

## FLOORDT

# OPEN MP OPTIONS

## WOMP

# CUDA OPTIONS

## WCUDA_ERR

## NOCOMP

# ICs OPTIONS

## JUSTIC

## BULKFLOW

## GRAFIC

## ZELDOVICH

## EVRARD

## EDBERT

## TUBE

## PARTN

## PART2

## WRADTEST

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

# HYDRODYNAMICS OPTIONS

## RIEMANN_HLLC

## RIEMANN_EXACT

## PRIMITIVE

## DUAL_E

## NOADX

# RADIATION OPTIONS

## WCHEM

## S_(temperature)
Source emmit black body spectrum with a temperature of (temperature). (temperature) can be set to 50000, 100000.

## STARBURST_(time)MYR
Source emmit spectrum defined in [fig 7 of Starburst99](http://www.stsci.edu/science/starburst99/figs/fig7e.html)
if set, SRCINT is set to. In this case [srcint](https://github.com/domaubert/EMMA/wiki/param.run#src_int) became the escape fraction of an emmissivity defined by the integral of [fig 7 of Starburst99](http://www.stsci.edu/science/starburst99/figs/fig7e.html) for each time. 
(timt) in  could be: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 30, 40, 50, 60, 70, 80, 90, 100, 200, 300, 400, 500, 600, 700, 800, 900.

## COOLING

## UVBKG

## SEMI_IMPLICIT

## OLDCHEMRAD

## ACCEL_RAD_STAR

## OTSA
"On The Spot Approximation" 


## HOMOSOURCE

## RADSTEP

## COARSERAD

## SCHAYE

## DECREASE_EMMISIVITY_AFTER_TLIFE
After a time [tlife](https://github.com/domaubert/EMMA/wiki/param.run#tlife) the emmissivity of source is decrease with a power law of exponent -4 to fit [fig 77 of Starburst99](http://www.stsci.edu/science/starburst99/figs/912_inst_e.html)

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

## MOVIE

## BKP

## MULTIFOLDER