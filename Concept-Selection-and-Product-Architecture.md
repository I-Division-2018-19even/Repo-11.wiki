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
![Cd1](https://user-images.githubusercontent.com/46894997/52657669-2f907a00-2f1f-11e9-85d4-4af8952ec213.jpg)

## Clustering of Sub-functions and functions in glass box
![clustering](https://user-images.githubusercontent.com/46894997/57192228-c6cc0300-6f4b-11e9-828f-068456234788.png)


## Identified Sub System List

|SI.No| Sub System Name|
|-|-|
|1|Input System|
|2|Y-axis |
|3|X-axis and dropping unit|

## Functional Tree vs Component Hierarchy

![component](https://user-images.githubusercontent.com/46894997/52945602-1ad93980-3398-11e9-86c9-439f1076a329.png)
 

## System Interaction Details Table
###  Sub System 1
|-|Sub System 2|Sub System 3|
|-|-|-|
|Energy Interaction|1|1|
|Data Interaction|1|1|
|Material Interaction|0|0|
|Spatial Interaction|0|0|

Justification: 
The input system will send the instructions on the movement of the motors and dropper to the drawing system, the system will send data according to the design input given by the user. 
It generates the required set of instruction to draw that particular design.
The input system will send the stored powder to the drawing system.
There will be only interaction of data and energy between input system and other systems.



### Sub System 2
|-|Sub System 1|Sub System 3|
|-|-|-|
|Energy Interaction|1|1|
|Material Interaction|0|0|
|Data Interaction|1|1|
|Spatial Interaction|0|1|

Justification: 
The y-axis sub-system will take input of the instruction from the user and move accordingly.
The x-axis sub-system is housed on the y-axis sub-system so there is an spatial interaction and it even data interaction is present in this. 

### Sub system 3
|-|Sub System 1|Sub System 2|
|-|-|-|
|Energy interaction|1|1|
|Data interaction|1|1|
|Material interaction|0|0|
|Spatial Interaction|0|1|

Justification:  
The x-axis is placed on the y-axis so there is spatial interaction and the data of when the x-axis should move after the y-axis is done by the data interaction.
The x-axis will move and drop/open the dropper according to the data or the design that the user has given in the input system.

