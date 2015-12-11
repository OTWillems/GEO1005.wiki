Describe the rationale behind the choice of analysis methods for the given scenario.

Describe in specific terms the analysis component of the SDSS:
* analysis workflow from input to output
* spatial analysis algorithms used
* functions created for data analysis
* other packages and functions used for data analysis (if any)

# Specify the analysis workflow(s)

In the following paragraphs the steps of the workflow are explained. In the appendix, the UX workflow is added.


## INPUT: Define what information is needed 

The information that serves as input for the plugin is stored in the data model; a QGIS-project. The input data is static information on the municipality of Rotterdam and a set of generated incidents of different kinds and on different locations. With this information the scenario of the day after a storm can be simulated. In figure 1 the map with all the layers present is given. The triangles with an exclamation mark are the incidents and the rounds with a picture inside are the different emergency service locations.


The different layers are explained in more detail in the following subsections.

1. 50 manually generated incidents that are an indication of the incidents that can occur in real life. The attribute table of this layer is shown in figure 2. Every incident has a location (x and y), a timestamp, a type, a subtype and a specification whether it obstructs a road or waterway. 
Based on the type of an incident and whether it obstructs an important road or waterway it is assigned a certain urgency. The incident layer is called _RD_Incidents_Coded_ROT_.


2. The locations of the police department, fire brigade and medical services are indicated on the map with a sign; fire for the fire brigade, hand cuffs for the police and a cross for the medical services. Every location has a capacity and a service area. The layer is called _points_.


3. Objects vulnerable to storm, trees and electricity towers, are indicated on the map with a green dot. Their layer is called  _TOP10NL_INRPUNT_GEM_ROT_.


4. For every address in Rotterdam its function is given in the _BAG_VBObject_GEM_ROT _layer. This is necessary if the importance of certain roads needs to be assessed.


5. All the roads in the municipality of Rotterdam are given in the _RD_roads_ROT_ layer as a network. This is needed to calculate the shortest route to an incident.


6. In the layer _RD_roads_NOT_ROT_  the roads around Rotterdam are given as a network. These are needed to calculate the shortest route from an emergency service outside of Rotterdam to an incident in Rotterdam.


7. The boundary of the municipality of Rotterdam is given in the layer _CBS_GEM_ROTTERDAM_.


8. Objects that can possibly form an obstacle (a fence for example) are important to show, because they can decrease the accessibility of an incident. These objects are stored in layer _TOP10NL_INRLIJN_GEM_ROT_.


9. The layer _BAG Pand GEM ROT_ includes all the buildings in Rotterdam and in its attribute table it stores whether the building is in use or not. This is important for urgency assessment of incidents.


10. Since the municipality of Rotterdam contains a lot of waterways, rivers, canals et cetera, this is an important feature in the data model. Furthermore, incidents can happen in the water as well, so it is important to represent the water clearly. This is done in the layer _TOP10NL_WATER_ROTT_.


## CALCULATION: Select the type of analysis 

Most of the analyses are performed ‘behind’ the scenes, so the user doesn’t have influence on it. The reason for this is that the possibility of errors will increase when the user can decide more in the plugin. 


### ‘Behind the scenes’

1. Assign urgency to all incidents, based in their (sub)type and on the question whether they obstruct a road or not. An incident that blocks a road gets the highest urgency (3), as well as an incident that causes other dangers for traffic (e.g. traffic light failure). Incidents that don’t pose a threat to human wellbeing yet, but do have a high risk of causing danger in the near future get urgency 2. Incidents that do not block roads, are not dangerous and do not cause other large inconveniences get urgency 1.

2. Determine which emergency service(s) need to be send to the incident. There are three options for this: only police, only fire brigade or both. 
In case of obstruction, both the police and the fire brigade are needed at the incident; the police to regulate traffic and the fire brigade to remove the obstruction. In the case of damages, non-obstructing debris and elevator failure, the fire brigade can operate on its own. When there is an alarm system failure (risk of burglary) or traffic light failure, the police can handle the incident alone.

3. Determine the asset availability of the different locations of each emergency service. So, what is the capacity and how many units have been send to an incident already? If a location has only one unit left at the station, it is not included in the analysis in the next step, since every location needs at least one unit for urgent matters.

4. Calculate the shortest route between all the available locations of the emergency services in the neighbourhood and the incident based on the given road network and all obstructions. 

5. Show the department with the shortest route to the incident in the incident table in the plugin, to make sure the user knows which department can be chosen best.


### To be done by the user

Afterwards, the control center can decide if it agrees to send the department location(s) that are given after step 5 behind the scenes or if it wants to send another department location. If it wants to send another location, this can be done by selecting the location of choice in the dropdown menu in the incident table.
At the end, the user selects the incident(s) and clicks on dispatch to send a message to the workers in the field.


## PARAMETERS: Specify any possible parameters 

The analysis is fixed and all parameters are given, because this makes the plugin less vulnerable to errors. Everything is hard coded, except at the last decision step. There the user can change the department location to send to the incident from default to user-chosen when an exception occurs.


## OUTPUT: Define the results format 
The analysis results in a new layer in which the shortest routes to all incidents are given. By selecting one or more incidents, only their route will be shown on the map. The other output will be given in the incident table in the plugin window; the incidents will be hidden from that table when they are resolved, so the incident table will be empty at the end. 
