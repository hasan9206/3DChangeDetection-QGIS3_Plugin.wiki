<img src="https://i.imgur.com/BQk7UtX.jpg" width="400" height="300">

1. This button allow the user to take in the previously collected DEM, DSM or DTM into the plugin.

2. This button allow the user to take in the current collected DEM, DSM or DTM into the plugin. By current, we mean the raster that the change is to extracted from.

3. The minimum threshold of change is considered here. For example, if the minimum threshold is considered as 10 feet, all changes below this value will not be considered as change in the output.

4. The mask is for running the change detection on the areas that the user wants to prioritize. If the building shapefiles are provided then the change detection will focus its efforts only on the buildings rather than the entire study area.

5. This is the output and it prompts the user to save it in their desired location.

6. The error probability map which is optional will show the areas in the study area that are possibly prone to DEM errors.  
  
*The Plugin is currently designed to work with 'GeoTiffs' for rasters*