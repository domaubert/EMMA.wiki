### MAIN OPTIONS

- PIC       - Particle In Cell
- WHYDRO2   - Hydrodynamical solver
- WGRAV     - Gravitational solver. Compute the gravitational potential with a multigrid solver.
- WRAD      - Radiative solver with M1 enclosure.
- WRADHYD   - The radiation influence the state of the hydro.
- TESTCOSMO - Scale factor not always 1 and function of the cosmology.
- STARS     - Create stars under certain conditions defined in [param.run](https://github.com/domaubert/EMMA/wiki/param.run#starformation)
- SUPERNOVAE - At the end of their life, stars explode in supernovae. Parameters are [here](https://github.com/domaubert/EMMA/wiki/param.run#supernovae)
- \#AGN - 
- \#ZOOM - 

### PRECISION OPTIONS

- SINGLEPRECISION - Compute in 4 bytes precision if activated, 8bytes if commented.

### MPI OPTIONS

- WMPI - Use MPI for multiprocessor
- \#FLOORDT - Sanity check on a ?BUG? during an all reduce on the time step

### OPEN MP OPTIONS

- \#WOMP - test openMP

### CUDA OPTIONS

- WCUDA_ERR - ?
- \#NOCOMP - test

### ICs OPTIONS

- GRAFIC - Use the GRAPHIC file format 
- SPLIT - read MPI formated GRAFIC files
- EMMAZELDO - Perform Zeldovich 
- \#BULKFLOW - Velocity drift at high redshift

- \#JUSTIC - Test only the reading of IC
- \#ZELDOVICH - test zeldovich
- \#EVRARD - test
- \#EDBERT - test
- \#TUBE - Shock tude 
- \#PARTN - test
- \#PART2 - test
- \#WRADTEST - Stromgren sphere 
- \#TESTCLUMP # RADTEST MUST BE SET 
- \#SNTEST    # RADTEST MUST BE SET Sedov test

### PIC OPTIONS 

- \#PART_EGY - REMOVE ?
- \#PERFECT - REMOVE ?
- \#AMRPART - definition ?
- AMR\_SEMILAGRANGIAN - definition ?

### GRAV OPTIONS

- \#FASTGRAV - REMOVE ?
- ONFLYRED - Do the multigrid reduction on the fly 

### HYDRODYNAMICS OPTIONS

- RIEMANN_HLLC - definition ?
- \#RIEMANN_EXACT - REMOVE ?
- PRIMITIVE - definition ?
- DUAL_E - definition ?
- \#NOADX - REMOVE ?

### RADIATION OPTIONS
    
- WCHEM - Compute the chemistry.
- COOLING - Compute the cooling of the gas.
- SEMI\_IMPLICIT - In chemical solver, use always the last state of the needed variable. 
- ACCEL\_RAD\_STAR - If use, set c to 1e-3 before the apparition of the first star. We do not need to compute the transport if there are no stars. After the first star, c is set the value define in param.run
- OTSA - "On The Spot Approximation" 
- COARSERAD - Do the radiative transport only on the coarse grid. The chemistry is still done on all levels.
- STARBURST\_3MYR\_TH
- S\_X
- DECREASE\_EMMISIVITY\_AFTER\_TLIFE - After a time [tlife](https://github.com/domaubert/EMMA/wiki/param.run#tlife) the emmissivity of source is decrease with a power law of exponent -4 to fit [fig 77 of Starburst99](http://www.stsci.edu/science/starburst99/figs/912_inst_e.html)
    
- \#STARS\_TO\_UVBKG
- \#SIMPLESTAR
    
- \#HESIMPLE
- \#S\_50000
- \#NORECSOURCE - Cut the recombination in cells with sources.
- \#POLYTROP
- \#UVBKG - UV background.
- \#OLDCHEMRAD
- \#HOMOSOURCE - Take all the sources of the cube and rearrange it uniformly in the volume. It can be useful to compare with UV-background.
- \#RADSTEP - Force the hydrodynamical solver to use the radiative time step. The cost of the simulation is greatly increase if activated.
- \#SCHAYE - Stellar formation from Schaye ?

### STAR OPTIONS

- MULTIPLESTARS - If a cell should create N unit mass m* of stars in one time step, it creates one stellar particle of Nm* if commented, and N stellar particles of m* if activated.

- \#TEMPCRIT - Temperature criterion for star formation. Currently hardcoded to 2e4K.
- \#JEANSCRIT - Jeans criterion for star formation.
- \#CONTINUOUSSTARS - Each cell, allowed to create stars, creates a star of mass calculated with the theoretical SFR. Useful to test, but can generate a huge amount of stellar particles.


### BOUNDARY CONDITIONS (PERIODIC BY DEFAULT)

- \#TRANSZM
- \#TRANSZP
- \#TRANSYM
- \#TRANSYP
- \#TRANSXM
- \#TRANSXP
- \#REFXM \# TRANS must be turned on too
- \#REFYM \# TRANS must be turned on too
- \#REFZM \# TRANS must be turned on too

### OUTPUT

- \#WDBG - debug flag
- \#MOVIE - Dump movie file 
- BKP - Dump restart file
- HDF5 - format of the output
- MULTIFOLDER - Create a folder for each timestep
- ALLOCT - ?
- \#MPIIO ?
- \#CURIE ?
- \#FULLCHECK ?