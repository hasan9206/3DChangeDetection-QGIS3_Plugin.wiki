<p align="justify">
The accuracy of a DEM can be ascertained to many functions and once the DEM is received from the user, measuring the accuracy without these functions is challenging and not worthwhile. Therefore, other measures had to be taken to ensure that the possibility of error is shown to the user with the help of the plugin. This is where this methodology comes to play. There are two parts to this, and they are the topographic ruggedness index (RI) and the slope. The topographic ruggedness index (TRI) was developed by Riley, et al. (1999) to express the amount of elevation difference between adjacent cells of a DEM.  It calculates the difference in elevation values from a center cell and the eight cells immediately surrounding it. Then it squares each of the eight elevation difference values to make them all positive and averages the squares. The topographic ruggedness index is then derived by taking the square root of this average and corresponds to average elevation change between any point on a grid and the surrounding area. This difference between the value of a cell and the mean of an 8-cell neighborhood of surrounding cells is where our interests lie. A DEM may not yield the full range of values possible (fewer ruggedness categories may result). This is not the issue. Error possibility is capsuled within the DEM which can be demonstrated by Figure&nbsp;1. The intention is to capture the instance that belong to the first class of buildings to correctly determine the change via the plugin.
</p>
<img src="https://i.imgur.com/uIUVO29.png" width="400" height="300"> <img  src="https://i.imgur.com/u0wEPXL.png" width="300" height="300">  


*Figure 1: Showing the representation of slope on two different buildings from the same DEM*  


<p align="justify">
In the following the calculation (the 3×3 neighborhood of the elevation points) is represented as follows: the top row by z1, z2, and z3, the middle row by z4, z5, and z6, and the bottom row by z7, z8, and z9. The smallest distance between the elevation points is denoted by w  <br /> <br />
p ≈ ((z3+ 2z6+ z9)-(z1+ 2z4+ z7))/8w &nbsp;&nbsp;&nbsp;(1) <br />
q ≈ ((z7+ 2z8+ z9)-(z1+ 2z2+ z3))/8w &nbsp;&nbsp;&nbsp;(2) <br />
Where p = ∂z/∂x  and q = ∂z/∂y &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(3) <br /> <br />
The error will then be the abrupt dispersion in the slope as maintained by the RI. These come as lines, but we need it in the form of area, so we reverse the process and perform a slope operation to get the areas where there is a possibility of error.  <br />
In order to do this the RI was calculated and since it represents the variability in a terrain, the non-variable parts that are later extracted from the DEM will most likely be an error. This can be demonstrated by the Figure 2.
</p>
<img src="https://i.imgur.com/DbJ7viX.png" width="300" height="300"> <img  src="https://i.imgur.com/jCthrqP.png" width="300" height="300"> 

*Figure 2: Possible error extraction from a user defined DEM* 

<p align="justify" >
This is necessary as an increase in DEM error leads to an increase in error for surface derivatives. This error propagates to the change detection and the entire result will be faulty. To further increase the capabilities of the tool, Gaussian spatial autocorrelation models with predefined number of sills will later be implemented. Although it should be noted that spatial autocorrelation models will have varying effects on the error propagation analysis depending on the application(Ã & Sarjakoski, 2005).  <br /><br /><br /><br />
Ã, J. O., & Sarjakoski, T. (2005). Error propagation of DEM-based surface derivatives. Computers & Geosciences, 31, 1015–1027. https://doi.org/10.1016/j.cageo.2005.02.014 <br />
Riley, S. J., S. D. DeGloria and R. Elliot (1999). A terrain ruggedness index that quantifies topographic heterogeneity, Intermountain Journal of Sciences, vol. 5, No. 1-4,1999.

</p>