Describe the rationale behind the choice of data for the given scenario.

Describe in specific terms the data component of the SDSS:
* type of data used
* input format
* data (structure) requirements
* output format
* functions created for data handling
* other packages and functions used for data handling (if any)

## UML Datamodel

In the picture below, the UML Datamodel can be found. As can be seen, the QGIS project has a global coordinate reference system, set to RD. The project consists of three categories of layers; the basemap, the analysis layers and the output layers.  
  
_Basemap_   
The basemap is locked, because the features represented by this map will not (and, more important, may not) change while running the plugin. The purpose of the basemap is to visualize the city of Rotterdam for the user by showing the roads, the buildings, the municipality border, the water, the building information and possibly dangerous spatial objecttypes during storm, namely trees and electricity towers. Furthermore, the layer 'roads' is used to calculate the network which in turn is used to calculate the shortest routes.  
  
_Analysis layers_  
The analysis layers are used to perform calculations while running the plugin. During runtime, they are automatically edited when certain buttons are pushed and some attributes of the layer will be different after running the plugin. Below, all the analysis layers are discussed in more detail.
* Incident layer  
* Emergency locations layer  
   

_Output layers_  
The output layers are a result of the calculations performed on the analysis layer. 

![UML Datamodel](https://github.com/OTWillems/GEO1005/blob/master/TwisterSolutions/WIKI/UML%20datamodel.jpg)
_plaatje aanpassen!_
