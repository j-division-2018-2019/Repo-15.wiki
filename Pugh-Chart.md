## Assign Weightage for the objectives stated
**Objectives**|**Weightage**|
-|-
Stability|9
Safety(payload)|8
Rugged|6
Remote Control|5
User Friendly|4 

## PUGH CHART
OBJECTIVES|WEIGHTAGE|DESIGN IDEA 1|DESIGN IDEA 2|DESIGN IDEA 3|DESIGN IDEA 4
|-|-|-|-|-|-
Stability|9|+|+|+|Datum
Safety(of payload)|8|+|0|+|Datum
Rugged|6|-|+|++|Datum
Remote Control|5|0|0|0|Datum
User Friendly|4|+|+|-|Datum
+Score||21|19|29|0
-Score||6|0|4|0
Total||15|19|25|0

### The Best selected concept is **Design Idea 3**
***
## Justifications
 *Design Idea No.*|*Objective*|*Score given*|***Justification***
|-|-|-|-|
| **1** ||||
| |Stability|+|There is locking mechanism in the front arm and the body is supported by an extra hook at the rear.
| |Safety|+|Due to much stable motion and platform with sides raised for payload carrying is much safer
| |Rugged|-|The body is open and total weight of the body is concentrated only at two points on the rope.
| |Remote control|0|The motion is totally remote controlled|
| |User Friendly|+|It is compact in size
|**2**||||
| |Stability|+|There is smooth linear motion of the arms provided with supporting hook|
| |Safety|0|Stable motion of the robot helps the payload to be safe|
| |Rugged|+|Body weight is concentrated at 3 points i.e much less friction
| |Remote Control|0|The motion is totally remote controlled
| |User Friendly|+|Aesthetically pleasing
|**3**||||
| |Stability|+|It is stable due to its 4 arms which are controlled by a very stable chain mechanism
| |Safety|+|It houses a pulley mechanism which has raised sides for payload safety
| |Rugged|++|It has a rigid structure along with the strong chain which unlike belt, doesn't slip
| |Remote control|0|The model is remotely operational
| |User Friendly|-|A little heavier than the other 4 models
|**4**||||
| |Stability|Datum
| |Safety|Datum
| |Rugged|Datum
| |Remote control|Datum
| |User Friendly|Datum


## Identified Sub systems list:

**Sl.No**|**Sub system names**|**Allotted to**
 -|-|-
1|Motion Control Unit|Kuljeet and Jinesh
2|Payload Handling|Hrithik
3|Emergency Stop & Obstacle Detection|Karthik
4|Remote Control|Hrithik


## Interaction Details

### Sub System 1
-|Sub System 2|Sub System 3|Sub System 4|
-|-|-|-
Energy  Interaction|1|1|0
Data Interaction|1|1|1
Material Interaction|0|0|0
Spatial Interaction|1|0|0

**Explanation:**

There is energy interaction between subsystem 1 & 2, subsystem 1 provides power for payload movements.

There is energy interaction between subsystem 1 & 3, subsystem 1 cuts the power of subsystem 3.

There is data interaction between subsystem 1 & 2, subsystem 2 uses movement control of subsystem 1 to pick and drop the payload.

There is data interaction between subsystem 1 & 3, subsystem 1 uses signal from subsystem 3 to stop the robot.

There is data interaction between subsystem 1 & 4, subsystem 1 is controlled by subsystem 4.

There is spatial interaction between subsystem 1 & 2,subsystem 1 controls the rope motion which is connected to the payload.

### Sub System 2
-|Sub System 1|Sub System 3|Sub System 4|
-|-|-|-
Energy  Interaction|1|0|0
Data Interaction|1|0|1
Material Interaction|0|0|0
Spatial Interaction|1|0|0

**Explanation:**

There is energy interaction between subsystem 1 & 2, subsystem 1 provides power for payload movements.

There is data interaction between subsystem 1 & 2, subsystem 2 uses movement control of subsystem 1 to pick and drop payload.

There is data interaction between subsystem 2 & 4, subsystem 2 uses controls inputed of subsystem 1 to pick and drop payload.

There is spatial interaction between subsystem 1 & 2,subsystem 1 controls the rope motion which is connected to the payload.

### Sub System 3
-|Sub System 1|Sub System 2|Sub System 4|
-|-|-|-
Energy  Interaction|1|0|0
Data Interaction|1|0|1
Material Interaction|0|0|0
Spatial Interaction|0|0|0

**Explanation:**

There is energy interaction between subsystem 1 & 3, subsystem 1 cuts the power of subsystem 3.

There is data interaction between subsystem 1 & 3, subsystem 1 uses signal from subsystem 3 to stop the robot.

There is data interaction between subsystem 3 & 4, subsystem 3 uses signal from subsystem 4 to stop the robot.

### Sub System 4
-|Sub System 1|Sub System 2|Sub System 3|
-|-|-|-
Energy  Interaction|0|0|0
Data Interaction|1|1|1
Material Interaction|0|0|0
Spatial Interaction|0|0|0

**Explanation:**

There is data interaction between subsystem 1 & 4, subsystem 1 is controlled by subsystem 4.

There is data interaction between subsystem 2 & 4, subsystem 2 uses controls inputed of subsystem 1 to pick and drop payload.

There is data interaction between subsystem 3 & 4, subsystem 3 uses signal from subsystem 4 to stop the robot.