# CONCEPTUAL DESIGN


## PROBLEM DEFINITON
The robot should move on rope with stability and should be able to lift payload of at least 50 gms. Robot should be easy to carry i.e. it should fit within 20 * 20 * 20 cms dimensions and should not weigh more than 1 kgs. It should be user friendly. The robot should not cost more than Rs. 4000. It should last for at least 3 hrs on a single charge. It should cover a distance of five meters over the rope in one run carrying the payload. The robot should not slip over from the sides and should keep the payload safe from any damage. It should also detect any obstacle in front of it and notify the user if it detects it and should stop the motion immediately. The controls given to the user should have an option of emergency stop and the robot should have a mechanism to stop the motion on pressing the stop button by the user. It should also be able to lift the payload by itself and transport it over the rope. For easy access, the robot should be remotely controlled.
***

## BLACK BOX

![blackbox revised](https://user-images.githubusercontent.com/47087402/52988622-004da180-3426-11e9-8725-f1c3d4e242ce.png)

***
## USER INTERACTION TABLE
User Input|System Behaviour
-|-
1 Turn on the robot(via remote control)|- 
2 Place the payload on pickup location|3 Pickup the payload
-|4 Store the payload
5 Input the desired movement direction(via remote control)|6 Start the movement in input direction
7 Place obstacle in the way|8 Apply emergency brakes along with notification
-|9 Pause for 5 seconds and continue motion in the same direction.
-|10 Drop the payload after the motion is completed.
11 Collect payload|-
12 Turn off the robot|-
***
## FUNCTION TREE
![functin chart revised](https://user-images.githubusercontent.com/47087402/52988624-02affb80-3426-11e9-9f9a-2238252b7dea.png)
***
## GLASS BOX
![glass revised](https://user-images.githubusercontent.com/47087402/52989143-18bebb80-3428-11e9-9683-e44cb175249b.png)

***


## MORPHOLOGICAL CHART
***
FUNCTIONS|MEANS OF ACHIEVING 1|MEANS OF ACHIEVING 2|MEANS OF ACHIEVING 3|MEANS OF ACHIEVING 4
-|-|-|-|-
MOVEMENT|Four bar mechanism|Wheel based mechanism|Piston based mechanism|Chain mechanism
Carrying the payload|Hand gripper|Hook|Platform with vertical movement|
Notification on obstacle sensing|Buzzer|Led light|Message to the user|
Obstacle sensing|IR sensor|Ultrasonic sensor||
Controlling|Mobile|Laptop|Tablet|Remote
Power input|Battery|DC adapter|Solar cell powered|

## CONCEPTUAL DESIGNS

### Design 1:![new doc 2019-02-18 23 52 37_1](https://user-images.githubusercontent.com/47087402/52970725-edfa4600-33da-11e9-8a60-8c16320ebf82.jpg)
Wheel motion

### Design 2:![new doc 2019-02-18 23 52 37_2](https://user-images.githubusercontent.com/47087402/52970730-f2266380-33da-11e9-85e1-8ca86aac19c9.jpg)
Four bar mechanism

### Design 3:![new doc 2019-02-18 23 52 37_3](https://user-images.githubusercontent.com/47087402/52970737-f5b9ea80-33da-11e9-96f7-50e541242793.jpg)
Chain Mechanism

### Design 4: ![new doc 2019-02-18 23 52 37_4](https://user-images.githubusercontent.com/47087402/52970751-fbafcb80-33da-11e9-9637-81182285f15e.jpg)
Piston mechanism
***

