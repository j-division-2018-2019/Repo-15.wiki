# Remote Control Subsystem

## Fabrication plan

We require a device which can connect with the robot through bluetooth or wifi and control it.
So we made an application which connects device and bot with bluetooth where user can control its movements.

## Interaction aspect details

### Interaction of subsystem 4 with other subsystems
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

## Picture of application

![app](https://user-images.githubusercontent.com/47087402/56940790-29796500-6b2e-11e9-824e-682f2ec1ec57.PNG)