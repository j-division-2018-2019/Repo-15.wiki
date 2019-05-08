# Motion Control Sub-System

## Fabrication Plan

We are required to create a model which can move on a rope carrying some payload.
The body may be created by acrylic sheet as it is rugged and light weight.
so we fabricated an acrylic body with 20cm*10cm*7cm dimension by  laser cutting an acrylic sheet of 3mm thickness. 

## Interaction aspect details

### Interaction of subsystem 1 with other subsystems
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

## Simulink program

![simulink out](https://user-images.githubusercontent.com/47087402/56941669-993e1e80-6b33-11e9-8c5e-4ce36e2705b6.PNG)

![simulink chart](https://user-images.githubusercontent.com/47087402/56941677-9f33ff80-6b33-11e9-90af-cf46327fbbf0.PNG)


## Picture of Subsystem  

![final assembly](https://user-images.githubusercontent.com/47087402/56941437-313b0880-6b32-11e9-8a03-d8db5b0e2913.jpeg)

## Testing Phase

We fabricated our legs using laser cutting acrylic sheets and designed four bar mechanism using linkage software.
And tested using bo motors.