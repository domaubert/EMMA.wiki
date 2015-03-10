#Localisation of star forming region
To define where stars are allowed to formed, we use a standard recipe based on a density criterion. Cells are flagged like able to form stars if their density are over the threshold.

![](http://latex.codecogs.com/gif.latex?flag%20%3D%20%5Cbegin%7Bcases%7D%20True%2C%20%26%20%5Ctext%7Bif%20%7D%20%5Crho%20%3E%20%5Crho_%7Bthresh%7D%5C%5C%20False%2C%20%26%20%5Ctext%7Botherwise%7D%20%5Cend%7Bcases%7D)

Where:
![](http://latex.codecogs.com/gif.latex?%5Crho_%7Bthresh%7D%20%3D%20max%5Cleft%28%20%5Cdelta_%7Bin%7D%20%5Crho_c%2C%20%5Crho_%7Bin%7D%20a%5E3%20%5Cright%29)

With:

![](http://latex.codecogs.com/gif.latex?%24%5Crho_c%20%3D%20%5Cfrac%7B3H%5E2%7D%7B8%5Cpi%20G%7D%20%5COmega_b%24) is the critical barionic density

![](http://latex.codecogs.com/gif.latex?%24a%24) is the expansion factor

![](http://latex.codecogs.com/gif.latex?%24%5Cdelta_%7Bin%7D%24) is the [overdensity parameter](https://github.com/domaubert/EMMA/wiki/param.run#overdensity_cond).

![](http://latex.codecogs.com/gif.latex?%24%5Crho_%7Bin%7D%24) is the [density parameter](https://github.com/domaubert/EMMA/wiki/param.run#density_cond).


#Quantity of star formed
Then, in each cells allowed to formed stars, we need to define which quantity of gas will be converted into stars particles. We defined a SFR as :

![](http://latex.codecogs.com/gif.latex?SFR%20%3D%20%5Cepsilon%20%5Cfrac%7B%5Crho_b%7D%7Bt_%7Bff%7D%7D%20%5Calpha)

with a free fall time:

![](http://latex.codecogs.com/gif.latex?t_%7Bff%7D%20%3D%20%5Csqrt%7B%5Cfrac%7B3%5Cpi%7D%7B32G%5Crho_m%7D%7D)

and a Jeans factor:

![](http://latex.codecogs.com/gif.latex?%5Calpha%20%3D%20%5Cfrac%7Bt_j%7D%7Bt_%7Bff%7D%7D)
with a Jeans time:
![](http://latex.codecogs.com/gif.latex?t_j%3D%5Cfrac%7Bh%7D%7Bc_s%7D)

where 
![](http://latex.codecogs.com/gif.latex?h)
is the size of the cell and
![](http://latex.codecogs.com/gif.latex?c_s)
is the local sound speed.

We can now compute the mean number of stars to create in each cells allowed to form star.

![](http://latex.codecogs.com/gif.latex?%5Clambda%20%3D%20SFR%20.%20%5Cfrac%7Bdv%20.dt%7D%7Bm_%7Bstar%7D%7D)

 We use of stochastic approach based on a Poisson distribution:
![](http://latex.codecogs.com/gif.latex?P%28N%29%20%3D%20%5Cfrac%7B%5Clambda%5EN%7D%7BN%21%7D%20e%5E%7B-%5Clambda%7D)

##Mass resolution
![](http://latex.codecogs.com/gif.latex?m_%7Bstar%7D%20%3D%20%5Crho_c%20%5Cleft%28%20%5Cfrac%7B1%7D%7B2%5E%7BL&plus;res_*%7D%7D%5Cright%29%5E3)

With:

![](http://latex.codecogs.com/gif.latex?%24res_*%24) is the [mass resolution parameter](https://github.com/domaubert/EMMA/wiki/param.run#mass_res).

##Caracteristic time

![](http://latex.codecogs.com/gif.latex?t_*%20%3D%20t_%7Bstar%7D%20%5Cleft%28%20%5Cfrac%7B%5Crho%7D%7B%5Crho_%7Bthresh%7D%7D%20%5Cright%29%5E%7B-1/2%7D)

 2.1 Gyr (Kennicutt 1998)

 2.4 Gyr (Rownd & Young 1999)

 3.0 Gyr (Rasera & Teyssier 2006)

 3.2 Gyr (Springel & Hernquist 2003)