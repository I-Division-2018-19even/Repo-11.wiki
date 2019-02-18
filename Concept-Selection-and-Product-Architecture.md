## List of Objectives Identified

* Accurate
* User-friendly 
* Portable
* Automatic
* Interactive

## Weight-age of stated objectives

|Objectives| weight-age|
|-|-|
|Accurate|9|
|User-friendly|7|
|Interactive|5|
|Portable|4|
|Automatic|6|

## Pugh Chart 
|Objectives|Design 1| Design 2| Design 3| Design 4|
|-|-|-|-|-|
|Accurate|++|0|datum|--|
|User-friendly|+|0|datum|+|
|Interactive|+|-|datum|0|
|Portable|-|+|datum|+|
|Automatic|++|++|datum|-|
|+Score|42|16|0|-24|
|Score|4|5|0|11|
|Total|32|11|0|-13|

## Justification Chart

|Design Idea No.|Objective|Score given|Justification|
|-|-|-|-|
|1|Accurate|18|The dropper can be controlled by the movement along X-Y axis so it is able to draw accurate designs.|
| |User friendly|7|The machine will be fully controlled by the inputs given by user.|
| |Interactive|5|The machine will have various functions so that user can use it easily.|
| |Portable|-4|It can be easily moved as the design and seize of the machine is small.|
| |Automatic|12|The machine will be having various functions directly controlled by the input given by user.|
|2|Accurate|0|It cannot not draw sharp designs.|
| |User friendly|0|While inserting design sheet user may face some problems.|
| |Interactive|-5|It will be less interactive and aesthetically pleasing than datum.|
| |Portable|4|It can be easily moved from one place to another due to its structure.|
| |Automatic|12|It can be easily controlled by the user through various means. |
|3|Accurate|0|-|
| |User friendly|0|-|
| |Interactive|0|-|
| |Portable|0|-|
| |Automatic|0|-|
|4|Accurate|-18|It can be moved 360 degrees and beacuse of the arm joint it can make designs but it can draw square and rectangle properly..|
| |User friendly|7|It can be used easily by user.|
| |Interactive|0|It will have almost similar function as compared to datum.|
| |Portable|4|Due to less complex structure it will have greater portability.|
| |Automatic|-6|User may have to control certain things.|

# The Best Concept selected is Design Idea 1.

## Clustering of Sub-functions and functions in glass box
![clustering](https://user-images.githubusercontent.com/46894997/52928431-a08fc180-3365-11e9-87ee-b1ef025d7b4a.png)


## Identified Sub System List

|SI.No| Sub System Name|
|-|-|
|1|Input System|
|2|Colour Module||
|3|Rangoli Drawing System|
|4|Rangoli Cleaning System|

## Functional Tree vs Component Hierarchy

|-|Functions|Components|
|-|-|-|
1|image input and processing|Inkspace|
|2|Movement of the pen|Belt and pulley mechanism|
|3|Choosing colour|switches|
|4| Adding colour|Use of broad tip|
|5|Storage|Cylindrical|
|6|Tip design|Broad tip|
|7| Indication| LED |
|8| Cleaning| Brush |
 

## System Interaction Details Table
###  Sub System 1
|-|Sub System 2|Sub System 3|Sub System 4|
|-|-|-|-|
|Energy Interaction|1|1|1|
|Data Interaction|0|1|0|
|Material Interaction|0|0|0|
|Spatial Interaction|0|0|0|

Justification: The system sends data if rangoli powder is available or no. If rangoli powder is empty then user is asked to add colour. The system send data how the pen should move. It gives data from which the motors are controlled. The user will input if cleaning is required. 

### Sub System 2
|-|Sub System 1|Sub System 3|Sub System 4|
|-|-|-|-|
|Energy Interaction|1|1|1|
|Data Interaction|0|0|0|
|Material Interaction|0|1|0|
|Spatial Interaction|0|1|0|

Justification: The colour storage system will send the rangoli powder to the drawing machine, it will send the data about the availability of colour in the machine. 

### Sub System 3
|-|Sub System 1|Sub System 2|Sub System 4|
|-|-|-|-|
|Energy Interaction|1|1|1|
|Material Interaction|0|1|0|
|Data Interaction|1|0|1|
|Spatial Interaction|0|1|1|

Justification: The rangoli drawing sub-system will interact with colour system by sending the the powder it takes input of the design to be drawn. The drawing pen and the colour storage system are connected so that the powder can move.

### Sub system 4
|-|Sub System 1|Sub System 2|Sub System 3|
|-|-|-|-|
|Energy interaction|1|1|1|
|Data interaction|1|0|1|
|Material interaction|0|0|0|
|Spatial Interaction|1|0|0|

Justification:  The cleaning system will interact with drawing system to know if drawing is completed or no. The Drawing system and cleaning system is connected spatially and power is shared between all the sub-systems.

