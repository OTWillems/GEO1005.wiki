Describe the rationale behind the choice of data for the given scenario.

Describe in specific terms the data component of the SDSS:
* type of data used
* input format
* data (structure) requirements
* output format
* functions created for data handling
* other packages and functions used for data handling (if any)

## UML Datamodel

    In the picture below, the UML datamodel can be found. As can be seen, the QGIS project consists of three categories of layers; the basemap, the analysis layers and the output layers. The basemap is locked, because the features represented by this map will not (and, more important, may not) change while running the plugin. The purpose of the basemap is to visualize the city of Rotterdam for the user by showing the roads, the buildings and the water. Furthermore, the layer 'roads' is used to calculate the network which in turn is used to calculate the shortest routes.  
d

![UML Datamodel](https://github.com/OTWillems/GEO1005/blob/master/TwisterSolutions/WIKI/UML%20datamodel.jpg)
_plaatje aanpassen!_