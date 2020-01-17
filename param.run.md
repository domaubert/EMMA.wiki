### MemoryManagement

- max_number_of_octs - ``int ngridmax;`` the max oct numbers (per process)
- max_number_of_part  - ``int npartmax;`` the max particles number (per process)
- mpi_buffer_size  - ``int nbuff;`` the mpi buffer size

### TimestepManagement

- output_frequency - ``int ndumps;`` the frequency of outputs in time step
- dt_dump - ``REAL dt_dump;`` the physical time between 2 dumps in years if dt_dump !=0 it surpass the [output_frequency (https://github.com/domaubert/EMMA/wiki/param.run#output_frequency) parameter
- max_nuber_of_steps - ``int nsteps;`` the maximal number of timesteps
- time_step_max - ``  REAL dt;`` the timsestep
- tmax_or_amax - ``REAL tmax;`` the simulation stops at tmax : corresponds to amax in cosmo

### AMRGrid

- level_coarse - ``  int lcoarse;`` the coarse level
- level_max - ``  int lmax;`` the max level of refinement
- amr_thresh - ``  REAL amrthresh;`` the refinement criterion (refine if mcell>amrthresh)
- n_smooth - ``  int nsmooth;`` the number of neighbor refinement steps

### DM
- dm_res - ``  int ?;``
- dx_res - ``  int ?;``

### PoissonSolver

- max_number_of_relaxation_poisson - ``  int niter;`` the maximal number of iterations for the Poisson solver
- poisson_accuracy - ``  REAL poissonacc;`` relaxation accuracy for Poisson equation
- mgrid_lmin - ``  int mgridlmin;`` coarsest level for multigrid relaxation
- mgrid_nvcycles - ``  int nvcycles;``  number of vcycles for multigrid relaxation
- mgrid_nsmooth - ``  int nrelax;``  number of smoothing cycles

### Restart

- restart_snap  - ``  int nrestart;``  the restart snapshot, if=0 start from the beginning, else, the number of the bkp folder. 

### ThreadManagement

- grav_stencil_size - ``  int gstride;``  the size of the stencil for vector-based computations (gravity)
- cons_stencil_size - ``  int hstride;``  the size of the stencil for vector-based computations (hydro)
- max_subcycles - ``  int ?;``
- nthread - ``  int nthread;``  number of GPU threads
- nstream - ``  int nstream;``  number of GPU streams
- ompthreads - ``  int ompthread;``  number of OMP threads 

### RadTransfert

- clight - ``  REAL clight;``  speed of light in units of the real one
- dens_threshold - ``  REAL denthresh;``  Density threshold to turn the sources on.
Ineffective if [STARS](https://github.com/domaubert/EMMA/wiki/param.mk#stars) is defined.
- temp_threshold - ``  REAL tmpthresh;``  Temperature threshold to turn the sources off. Ineffective if [STARS](https://github.com/domaubert/EMMA/wiki/param.mk#stars) is defined.
- src_int - ``  REAL srcint;``  Intensity of the sources in photons/s/kg. If [STARBURST_(time)MYR](https://github.com/domaubert/EMMA/wiki/param.mk#starburst_timemyr) is set became the escape fraction. ?? what ??
- fesc 1. - ``  REAL ?;`` Escape fraction at the stelar particle level
- atomic_file ``file path`` 

### StarFormation
All the parameters in this category need [STARS](https://github.com/domaubert/EMMA/wiki/param.mk#stars) to be defined.

- overdensity_cond - ``  REAL overdensity_cond;`` need overdensity_cond times the mean density to begin star formation. Implementation details are [here](https://github.com/domaubert/EMMA/wiki/Stars#localisation-of-star-forming-region)
- density_cond - ``  REAL density_cond;`` Physical density in the number of Hydrogen atoms per cubic meter (m-3)

if <0 in comoving unit (constant in code unit).

if >0 in physical unit (function of a^3 in code unit).

if ==0 ineffective.

Implementation details are [here](https://github.com/domaubert/EMMA/wiki/Stars#localisation-of-star-forming-region)

- efficiency - ``  REAL efficiency;`` star formation efficiency
- tlife - ``  REAL tlife;`` lifetime of a radiative source (yr)
- mass_res ``  REAL mass_res;`` Resolution parameter of stars.

if >=0 reference level = Lcoarse+mass_ress. (fix mass)
 
if <0 reference level = curLev-1 + |mass_ress| . (adaptative mass)

if >100 star.mass = mass_res in solar masses.

Implementation details are [here](https://github.com/domaubert/EMMA/wiki/Stars#mass-resolution)

### SuperNovae
All the parameters in this category need [SUPERNOVAE](https://github.com/domaubert/EMMA/wiki/param.mk#supernovae) to be defined.

- feedback_eff - ``REAL feedback_eff;``	feedback efficiency
- feedback_frac - ``  REAL feedback_frac;`` fraction of kinetic feedback over thermal feedback
- feedback_mass_return  - ``  REAL feedback_mass_return;``
- feddback_egy - ``  REAL feddback_egy;``
- feedback_tlife - ``  REAL feedback_tlife;``
- feedback_wind - ``  REAL feedback_wind;``

## Movie
All the parameters in this category need [MOVIE](https://github.com/domaubert/EMMA/wiki/param.mk#movie) to be defined.

- lmap - ``  int ?;`` Level of projection of the output.
- mode avg
- xmin 
- xmax 
- ymin 
- ymax 
- zmin 
- zmax 