\#define RANK_DISP (0)  - ?  
\#define FBKP (1)       - Number of bkp files  
\#define FDUMP (1)      - ?  
\#define GAMMA (5./3.)  - ?     
\#define CFL (0.85)     - ?   
\#define GRAV (0.25)    - ? 
\#define FRACDX  (0.25) - ?   

\#define SEED (12345)   - random seed generator, for every 

\#define NCOSMOTAB (8192) - ?  
\#define VBC (30.)        - relative DM velocity ala Tseliakovich & Hirata  
\#define FRAC_VAR (0.25)  -  
\#define NORECSOURCE_FACT (1e-2) - ?  

\#define NGRP_SPACE (2) - number of photons groups at the same time 
\#define NGRP_TIME (1)  - number of photons groups successive in time (to evolve the photons properties with time)
\#define NGRP (NGRP_SPACE * NGRP_TIME) - Total number of photons groups  

\#define PMIN (1e-13) - ?  
\#define EMIN (1e-8)  - ?  
\#define TMIN (1e0)   - Temperature floor

\#define THRESH_XION_MAP (0.5) - Ionizing threshold to compute on the fly the reionization map
\#define N_BIN_PDF (128)       - number of bin in the distribution computed on the fly   
