## Weights assigned to prioritized objectives
|Objectives|Weights|
|-|-|
|User Friendly|8|
|Portable|6|
|Safety|6|
|Sowing|9|

## PUGH Chart
|Objectives|Weights|Design 1|Design 2|Design 3|Design 4|
|-|-|-|-|-|-|
|User Friendly|8|-|Datum|-|+|
|Portable|6|0|Datum|-|+|
|Safety|6|0|Datum|-|+|
|Sowing (Ploughing and Seed dropping/planting)|9|+|Datum|-|+|
|+ Score|-|9|0|8|29|
|- Score|-|8|0|21|0|
|Total|-|1|0|-13|29|

## JUSTIFICATION OF PUGH CHART

|Design|Objective|Score Given|Justification|
|-|-|-|-|
| |User Friendly|-|As it includes complicated  displacement mechanism( Treads).|
|1|Portable|0|As it is as Potable as the Datum.|
| |Safety|0|As User can not touch any moving part It is as safe as Datum.|
| |Sowing|+|As it has a simpler Ploughing and Seed dropping mechanism compared to that of Datum’s.|
| | | | |
| |User Friendly|-|As it include complicated displacement mechanism( Treads).|
|3|Portable|-|Due to the rotating Top it is very hard to transport. There is a chance of breakdown of the whole system during Transportation.|
| |Safety|-|As there is a high chance of user accidently touching the rotating top part during operation.|
| |Sowing|-|As it is just sprinkling the seed in the air and also not ploughing the earth.|
| | | | |
| |User Friendly| + | As it can communicate to the user wirelessly and also it contains a simple mechanism for displacement as well as sowing.|
|4| Portable| + | As there is very less chance of failure during transportation.|
| |Safety| + |As the ploughing mechanism is smartly placed slightly right to the wheel also User can not touch any moving part.|
| |Sowing| + |As it has a simpler Ploughing and Seed dropping mechanism compared to that of Datum’s.|

## SELECTED DESIGN

Comparing the score from the PUGH chart. Design 4 is the most suitable Design for seed sowing.

![](https://github.com/h-division-2018-2019-even/Repo-3/blob/master/Design%20Concept%204.jpg?raw=true)

## Clustering of sub-functions and functions into sub-systems in glass box

![](https://github.com/h-division-2018-2019-even/Repo-3/blob/master/Slide1.JPG)

## Clustering of functions into sub-systems in functional tree
![](https://github.com/h-division-2018-2019-even/Repo-3/blob/master/Functional%20Tree%20Newest.jpg)

## Functional Tree vs Component Hierarchy
### Functional Tree
![](https://github.com/h-division-2018-2019-even/Repo-3/blob/master/Functional%20Tree%20Newest.jpg)
### Component Hierarchy
![](https://github.com/h-division-2018-2019-even/Repo-3/blob/master/Component%20Hierarchy.png)

## System Interaction details table

||Subsystem-1|||
|:---|:---|:---|:---|
||Subsystem-2|Subsystem-3|Subsystem-4|
|Energy Interaction|No|No|No|
|Data Interaction|No|No|No|
|Material Interaction|No|Yes|Yes|
|Spatial Interaction|No|No|No|

### EXPLANATION - 
Sub-system 1 shares material with sub-system 3 and 4 in form of seeds and water. 

||Subsystem-2|||
|:---|:---|:---|:---|
||Subsystem-1|Subsystem-3|Subsystem-4|
|Energy Interaction|No|Yes|Yes|
|Data Interaction|No|Yes|Yes|
|Material Interaction|No|No|No|
|Spatial Interaction|No|No|NO|

### EXPLANATION - 
Sub-system 2 shares data and energy with sub system 3 and 4.

||Subsystem-3|||
|:---|:---|:---|:---|
||Subsystem-1|Subsystem-2|Subsystem-4|
|Energy Interaction|No|Yes|No|
|Data Interaction|No|Yes|Yes|
|Material Interaction|Yes|No|No|
|Spatial Interaction|No|No|NO|

### EXPLANATION - 
Sub system 3 shares energy and data with sub system 2. It receives material from sub system 1. It shares data with sub system 4.