# Obstacle Detection Subsystem

## Fabrication Plan

No special fabrication of parts are required in this subsystem. Space is required int the model for implementation of sensors which help to detect the obstacle.

## Interaction aspect details

### Interaction of subsystem 3 with other subsystems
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

## Simulink Program

![simulink chart](https://user-images.githubusercontent.com/47087402/56941782-5466b780-6b34-11e9-9f38-8aaf8a31cfd2.PNG)

![simulink out](https://user-images.githubusercontent.com/47087402/56941778-503a9a00-6b34-11e9-9dcd-3103b4f04453.PNG)

## Picture of Subsystem